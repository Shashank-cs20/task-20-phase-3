Step 1 — Prerequisites + Plan

!/bin/bash
 scripts/pilot-precheck.sh
set -euo pipefail

PASS=0; FAIL=0

check() {
  local desc=$1 cmd=$2
  if eval "$cmd" &>/dev/null; then
    echo "✅ $desc"; ((PASS++))
  else
    echo "❌ $desc"; ((FAIL++))
  fi
}

check "kubectl connected"       "kubectl get nodes"
check "production namespace"    "kubectl get namespace production"
check "db running"              "kubectl get pods -n production | grep db | grep Running"
check "redis running"           "kubectl get pods -n production | grep cache | grep Running"
check "prometheus healthy"      "curl -sf http://prometheus:9090/-/healthy"
check "grafana healthy"         "curl -sf http://grafana:3000/api/health"
check "prod health"             "curl -sf https://prod.placemux.com/health"
check "aws cost explorer"       "aws ce get-cost-and-usage --time-period Start=$(date +%Y-%m-01),End=$(date +%Y-%m-%d) --granularity MONTHLY --metrics BlendedCost"
check "tenants table exists"    "kubectl exec -it <db-pod> -n production -- psql -U placemux -c 'SELECT COUNT(*) FROM tenants;'"

echo ""
echo "=== $PASS passed, $FAIL failed ==="
[ $FAIL -eq 0 ] || exit 1

 docs/pilot-plan.md

Stage A — The bar
The pilot tenant is isolated, observable, supportable
and its costs are known.

Blast radius

| Stage | What changes                   | Blast radius                      | Rollback                          |
|-------|--------------------------------|-----------------------------------|-----------------------------------|
| B     | Pilot namespace + provisioning | Pilot only — prod untouched       | kubectl delete namespace pilot-*  |
| C     | SLO + cost dashboards          | Dashboards only — no infra change | Delete Grafana dashboards         |
| D     | Support plan docs + alerts     | Docs + alert rules                | kubectl delete prometheusrule     |
| E     | Live demo                      | Pilot tenant load only            | Stop load test                    |

bash scripts/pilot-precheck.sh

Step 2 — Pilot tenant provisioning (Stage B)

!/bin/bash
 scripts/provision-pilot.sh
set -euo pipefail

PILOT_SLUG=${1:-"pilot-acme"}
PILOT_TIER=${2:-"enterprise"}

echo "=== provisioning pilot: $PILOT_SLUG ==="

kubectl create namespace $PILOT_SLUG \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl label namespace $PILOT_SLUG \
  tenant=$PILOT_SLUG tier=$PILOT_TIER environment=pilot

PILOT_ID=$(kubectl exec -it <db-pod> -n production -- psql -U placemux -t -c \
  "INSERT INTO tenants (slug, name, tier, dedicated_namespace)
   VALUES ('$PILOT_SLUG','Pilot: $PILOT_SLUG','$PILOT_TIER','$PILOT_SLUG')
   ON CONFLICT (slug) DO UPDATE SET tier='$PILOT_TIER'
   RETURNING id;" | tr -d ' \n')

echo "pilot_id: $PILOT_ID"

kubectl exec -it <db-pod> -n production -- psql -U placemux -c \
  "INSERT INTO tenant_resource_config (tenant_id, cpu_limit, memory_limit, max_replicas, db_pool_max)
   VALUES ('$PILOT_ID','2000m','2Gi',10,25)
   ON CONFLICT (tenant_id) DO UPDATE
   SET cpu_limit='2000m', memory_limit='2Gi', max_replicas=10, db_pool_max=25;"

kubectl exec -it <db-pod> -n production -- psql -U placemux -c \
  "INSERT INTO tenant_rate_limits (tenant_id, rps, rpm, rpd, burst)
   VALUES ('$PILOT_ID', 500, 15000, 250000, 100)
   ON CONFLICT (tenant_id) DO UPDATE
   SET rps=500, rpm=15000, rpd=250000, burst=100;"

cat << EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: pilot-quota
  namespace: $PILOT_SLUG
spec:
  hard:
    requests.cpu:    "8"
    requests.memory: 8Gi
    limits.cpu:      "16"
    limits.memory:   16Gi
    pods:            "30"
EOF

cat << EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: pilot-isolation
  namespace: $PILOT_SLUG
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: production
      ports:
        - port: 5432
        - port: 6379
    - ports:
        - port: 53
          protocol: UDP
        - port: 443
EOF

cat << EOF | kubectl apply -f -
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: pilot-monitor
  namespace: $PILOT_SLUG
  labels:
    tenant: $PILOT_SLUG
spec:
  selector:
    matchLabels:
      app: my-app
  namespaceSelector:
    matchNames: [$PILOT_SLUG]
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
EOF

API_KEY=$(openssl rand -hex 32)
kubectl exec -it <db-pod> -n production -- psql -U placemux -c \
  "INSERT INTO api_partners (name, api_key, tier)
   VALUES ('$PILOT_SLUG','$API_KEY','enterprise')
   ON CONFLICT (name) DO UPDATE SET api_key='$API_KEY';"

echo "=== pilot provisioned ==="
echo "slug:    $PILOT_SLUG"
echo "id:      $PILOT_ID"
echo "api_key: $API_KEY"
kubectl get all -n $PILOT_SLUG

 k8s/pilot/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: pilot-hpa
  namespace: pilot-acme
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Pods
          value: 2
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300

bash scripts/provision-pilot.sh pilot-acme enterprise
kubectl apply -f k8s/pilot/hpa.yaml

Step 3 — SLO + cost dashboards (Stage C)

 k8s/production/pilot-slo-alerts.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: pilot-slo-alerts
  namespace: production
spec:
  groups:
    - name: pilot-slo
      rules:
        - record: pilot:request_success_rate:5m
          expr: |
            sum(rate(tenant_requests_total{tenant="pilot-acme",status!~"5.."}[5m]))
            / sum(rate(tenant_requests_total{tenant="pilot-acme"}[5m]))
        - record: pilot:latency_p95:5m
          expr: |
            histogram_quantile(0.95,
              sum by(le)(rate(tenant_latency_seconds_bucket{tenant="pilot-acme"}[5m])))
        - alert: PilotAvailabilitySLOBreach
          expr: pilot:request_success_rate:5m < 0.999
          for: 5m
          labels:
            severity: critical
            tenant:   pilot-acme
          annotations:
            summary:  "Pilot tenant availability below 99.9% SLO"
            runbook:  "docs/pilot-runbook.md#availability-breach"
        - alert: PilotLatencySLOBreach
          expr: pilot:latency_p95:5m > 0.2
          for: 5m
          labels:
            severity: critical
            tenant:   pilot-acme
          annotations:
            summary:  "Pilot tenant p95 latency above 200ms SLO"
            runbook:  "docs/pilot-runbook.md#latency-breach"
        - alert: PilotErrorRateHigh
          expr: |
            rate(tenant_requests_total{tenant="pilot-acme",status=~"5.."}[5m])
            / rate(tenant_requests_total{tenant="pilot-acme"}[5m]) > 0.01
          for: 2m
          labels:
            severity: critical
            tenant:   pilot-acme
          annotations:
            summary:  "Pilot error rate >1%"
            runbook:  "docs/pilot-runbook.md#error-rate"
        - alert: PilotCostSpike
          expr: |
            sum(increase(tenant_cost_usd_total{tenant="pilot-acme"}[1h])) > 10
          for: 5m
          labels:
            severity: warning
            tenant:   pilot-acme
          annotations:
            summary:  "Pilot cost spike >$10/hr"
            runbook:  "docs/pilot-runbook.md#cost-spike"

{
  "title": "Pilot Tenant: pilot-acme",
  "uid":   "pilot-acme-dashboard",
  "tags":  ["pilot", "tenant", "slo"],
  "panels": [
    {
      "title": "Availability (SLO: 99.9%)",
      "type":  "stat",
      "targets": [{
        "expr": "pilot:request_success_rate:5m * 100"
      }],
      "thresholds": { "steps": [
        {"color":"red",   "value": 0   },
        {"color":"yellow","value": 99  },
        {"color":"green", "value": 99.9}
      ]}
    },
    {
      "title": "p95 Latency (SLO: <200ms)",
      "type":  "stat",
      "targets": [{
        "expr": "pilot:latency_p95:5m * 1000"
      }],
      "thresholds": { "steps": [
        {"color":"green", "value": 0  },
        {"color":"yellow","value": 150},
        {"color":"red",   "value": 200}
      ]}
    },
    {
      "title":   "Request Rate",
      "type":    "graph",
      "targets": [{"expr": "sum(rate(tenant_requests_total{tenant=\"pilot-acme\"}[1m]))*60"}]
    },
    {
      "title":   "Error Rate",
      "type":    "graph",
      "targets": [{
        "expr": "rate(tenant_requests_total{tenant=\"pilot-acme\",status=~\"5..\"}[5m])/rate(tenant_requests_total{tenant=\"pilot-acme\"}[5m])*100"
      }]
    },
    {
      "title":   "Cost (24hr)",
      "type":    "stat",
      "targets": [{"expr": "sum(increase(tenant_cost_usd_total{tenant=\"pilot-acme\"}[24h]))"}]
    },
    {
      "title":   "Cost per Request",
      "type":    "stat",
      "targets": [{
        "expr": "sum(rate(tenant_cost_usd_total{tenant=\"pilot-acme\"}[1h]))/sum(rate(tenant_requests_total{tenant=\"pilot-acme\"}[1h]))"
      }]
    },
    {
      "title":   "Active Pods",
      "type":    "stat",
      "targets": [{"expr": "kube_deployment_status_replicas_available{namespace=\"pilot-acme\"}"}]
    },
    {
      "title":   "Rate Limit Hits",
      "type":    "graph",
      "targets": [{"expr": "rate(tenant_rate_limited_total{tenant=\"pilot-acme\"}[5m])"}]
    },
    {
      "title":   "Error Budget Remaining",
      "type":    "gauge",
      "targets": [{
        "expr": "(1 - (1 - pilot:request_success_rate:5m) / 0.001) * 100"
      }]
    }
  ]
}

!/bin/bash
 scripts/import-pilot-dashboard.sh
set -euo pipefail

curl -sf -X POST http://grafana:3000/api/dashboards/import \
  -H "Content-Type: application/json" \
  -u admin:$GRAFANA_PASSWORD \
  -d "{\"dashboard\": $(cat k8s/pilot/dashboard.json), \"overwrite\": true}"

echo "dashboard imported"

kubectl apply  -f k8s/production/pilot-slo-alerts.yaml
bash scripts/import-pilot-dashboard.sh

Step 4 — Support plan (Stage D)

 docs/pilot-support-plan.md

 Pilot Tenant: pilot-acme

 SLOs
| SLO           | Target | Alert threshold | Window |
|---------------|--------|-----------------|--------|
| Availability  | 99.9%  | <99.9% for 5min | 30d    |
| p95 latency   | <200ms | >200ms for 5min | 30d    |
| Error rate    | <0.1%  | >1% for 2min    | 30d    |
| Cost/request  | <$0.001| >$10/hr         | daily  |

 Support tiers
| Severity | Response time | Channel             |
|----------|---------------|---------------------|
| P1       | 15 minutes    | PagerDuty + Slack   |
| P2       | 1 hour        | Slack               |
| P3       | 4 hours       | Email               |
| P4       | 1 day         | Ticket              |

 On-call contacts
Primary: @devops-oncall (PagerDuty)
Escalation: @tech-lead (after 20min no ack)
Tenant contact: pilot-support@acme.com

 Weekly review checklist
- [ ] Review SLO breach events
- [ ] Review cost report
- [ ] Review rate limit hits
- [ ] Review error logs
- [ ] Send weekly health digest to tenant

!/bin/bash
 scripts/pilot-health-digest.sh
set -euo pipefail

TENANT="pilot-acme"
TO=${1:-"pilot-support@acme.com"}

AVAILABILITY=$(curl -s 'http://prometheus:9090/api/v1/query' \
  --data-urlencode "query=avg_over_time(pilot:request_success_rate:5m[7d])*100" \
  | jq -r '.data.result[0].value[1] // "n/a"')

P95=$(curl -s 'http://prometheus:9090/api/v1/query' \
  --data-urlencode "query=avg_over_time(pilot:latency_p95:5m[7d])*1000" \
  | jq -r '.data.result[0].value[1] // "n/a"')

COST=$(curl -s 'http://prometheus:9090/api/v1/query' \
  --data-urlencode "query=sum(increase(tenant_cost_usd_total{tenant=\"$TENANT\"}[7d]))" \
  | jq -r '.data.result[0].value[1] // "0"')

INCIDENTS=$(kubectl exec -it <db-pod> -n production -- psql -U placemux -t -c \
  "SELECT COUNT(*) FROM flag_audit
   WHERE changed_by LIKE '%$TENANT%'
   AND created_at > NOW()-INTERVAL '7 days';" | tr -d ' \n')

cat << EOF
Weekly Health Digest: $TENANT
Week ending: $(date +%Y-%m-%d)

SLO Summary
  Availability: ${AVAILABILITY}% (target: 99.9%)
  p95 latency:  ${P95}ms (target: <200ms)

Cost
  7-day total:  \$${COST}
  Cost/request: $(echo "scale=6; $COST / 1000000" | bc)

Incidents: $INCIDENTS
EOF

aws ses send-email \
  --source "noreply@placemux.com" \
  --destination "ToAddresses=$TO" \
  --message "Subject={Data=Weekly Pilot Health: $TENANT},Body={Text={Data=$(bash scripts/pilot-health-digest.sh $TO 2>&1)}}"

echo "digest sent to $TO"

 k8s/production/pilot-digest-cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: pilot-weekly-digest
  namespace: production
spec:
  schedule: "0 9 * * 1"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: digest
              image: yourusername/my-app:latest
              command: ["/bin/bash", "scripts/pilot-health-digest.sh"]
              envFrom:
                - secretRef:
                    name: app-secrets

kubectl apply -f k8s/production/pilot-slo-alerts.yaml
kubectl apply -f k8s/production/pilot-digest-cronjob.yaml

Step 5 — End-to-end demo (Stage E)

!/bin/bash
 scripts/pilot-demo.sh
set -euo pipefail

PILOT="pilot-acme"

echo "=== 1. pre-check ==="
bash scripts/pilot-precheck.sh

echo "=== 2. provision pilot ==="
bash scripts/provision-pilot.sh $PILOT enterprise
PILOT_ID=$(kubectl exec -it <db-pod> -n production -- psql -U placemux -t -c \
  "SELECT id FROM tenants WHERE slug='$PILOT';" | tr -d ' \n')
echo "pilot_id: $PILOT_ID"

echo "=== 3. verify isolation ==="
kubectl get namespace $PILOT
kubectl get networkpolicy -n $PILOT
kubectl get resourcequota -n $PILOT
kubectl run test --image=busybox --restart=Never -n $PILOT -- sleep 30 &
sleep 3
kubectl exec test -n $PILOT -- nc -zv -w3 my-app.production.svc.cluster.local 3000 \
  && echo "❌ not isolated" || echo "✅ isolated from prod"
kubectl delete pod test -n $PILOT 2>/dev/null || true

echo "=== 4. baseline — pilot health ==="
curl -sf "https://$PILOT.placemux.com/health" \
  -H "X-Api-Key: $PILOT_API_KEY" | jq .
curl -sf "https://$PILOT.placemux.com/jobs/search?q=engineer" \
  -H "X-Api-Key: $PILOT_API_KEY" | jq '{total}'

echo "=== 5. show dashboards live ==="
echo "Grafana dashboard: http://grafana:3000/d/pilot-acme-dashboard"
curl -sf "http://grafana:3000/api/dashboards/uid/pilot-acme-dashboard" \
  -u admin:$GRAFANA_PASSWORD | jq '.dashboard.title'

echo "=== 6. generate real load ==="
k6 run - << 'EOF'
import http   from 'k6/http';
import { check, sleep } from 'k6';
export const options = {
  vus: 50, duration: '2m',
  thresholds: { http_req_duration: ['p(95)<200'], http_req_failed: ['rate<0.001'] }
};
export default function () {
  const r = http.get('https://pilot-acme.placemux.com/jobs/search?q=engineer',
    { headers: { 'X-Api-Key': __ENV.PILOT_KEY } });
  check(r, { 'status 200': r => r.status === 200 });
  sleep(1);
}
EOF

echo "=== 7. live SLO metrics ==="
curl -s 'http://prometheus:9090/api/v1/query' \
  --data-urlencode 'query=pilot:request_success_rate:5m * 100' \
  | jq -r '"availability: " + .data.result[0].value[1] + "%"'

curl -s 'http://prometheus:9090/api/v1/query' \
  --data-urlencode 'query=pilot:latency_p95:5m * 1000' \
  | jq -r '"p95: " + .data.result[0].value[1] + "ms"'

echo "=== 8. cost report ==="
curl -s 'http://prometheus:9090/api/v1/query' \
  --data-urlencode "query=sum(increase(tenant_cost_usd_total{tenant=\"$PILOT\"}[24h]))" \
  | jq -r '"cost 24hr: $" + .data.result[0].value[1]'

echo "=== 9. break pilot — scale to 0 ==="
kubectl scale deployment my-app --replicas=0 -n $PILOT 2>/dev/null || true
sleep 10
CODE=$(curl -s -o /dev/null -w "%{http_code}" \
  "https://$PILOT.placemux.com/health" -H "X-Api-Key: $PILOT_API_KEY")
echo "health during outage: $CODE"

curl -s http://prometheus:9090/api/v1/alerts \
  | jq '.data.alerts[] | select(.labels.tenant=="pilot-acme") | {name:.labels.alertname,state}'

echo "=== 10. recover ==="
kubectl scale deployment my-app --replicas=2 -n $PILOT 2>/dev/null || true
kubectl rollout status deployment/my-app -n $PILOT 2>/dev/null || true
sleep 15
curl -sf "https://$PILOT.placemux.com/health" \
  -H "X-Api-Key: $PILOT_API_KEY" | jq .

echo "=== 11. prod unaffected during pilot outage ==="
curl -sf https://prod.placemux.com/health | jq .
curl -sf "https://acme.placemux.com/jobs/search?q=engineer" \
  -H "Authorization: Bearer $TOKEN" | jq '{total}'

echo "=== 12. weekly digest preview ==="
bash scripts/pilot-health-digest.sh pilot-support@acme.com

echo "=== 13. support escalation test ==="
curl -s http://prometheus:9090/api/v1/alerts \
  | jq '[.data.alerts[] | select(.labels.tenant=="pilot-acme") | {name:.labels.alertname,severity:.labels.severity,state}]'

bash scripts/pilot-demo.sh

Expected output:

pre-check          all passed ✅
provisioned        pilot-acme namespace, quota, netpol, DB record
isolated           nc → connection refused ✅
health             200 OK, api_key authenticated
dashboard          pilot-acme-dashboard loaded in Grafana
load test          p95 <200ms, error rate 0%
availability       >99.9%
p95 latency        <200ms
cost               $X.XX (24hr)
pilot outage       503 on pilot, alerts firing
prod unaffected    200 OK on prod and acme tenant
recovery           pilot back in <30s
digest             health report generated with real metrics


<img width="1536" height="1024" alt="ss3020" src="https://github.com/user-attachments/assets/a41583d3-6c84-45cf-9995-b46b1525ecb9" />
