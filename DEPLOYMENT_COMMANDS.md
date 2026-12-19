# Standard Deployment & Destruction Commands

## Prerequisites
```bash
# Always run from gitops-dev directory and source environment
cd /Users/mdraju/labs/gitops-dev
source .env
```

---

## DEPLOY Environment

### Full Deployment (Recommended)
```bash
set -a && source .env && set +a; helmfile template . | kubectl create -f - 2>/dev/null; helmfile template . | kubectl apply -f - --server-side=true 2>/dev/null
```

### Dry-run / Preview Changes
```bash
cd /Users/mdraju/labs/gitops-dev && source .env && helmfile -f helmfile.yaml.gotmpl diff
```

### Template Only (No Deploy)
```bash
cd /Users/mdraju/labs/gitops-dev && source .env && helmfile -f helmfile.yaml.gotmpl template > /tmp/deployment.yaml
```

---

## DESTROY Environment

### Complete Destruction (Recommended Method)
```bash
set -a && source .env && set +a; helmfile template . | kubectl delete -f - 2>/dev/null; helmfile template . | kubectl delete -f - --server-side=true 2>/dev/null
```

### Destroy Specific Release
```bash
# Destroy Datadog
cd /Users/mdraju/labs/gitops-dev && source .env && helm uninstall datadog-operator datadog-secret datadog-agent -n datadog && kubectl delete namespace datadog

# Destroy Grafana
cd /Users/mdraju/labs/gitops-dev && source .env && helm uninstall grafana-alloy alloy-config-map grafana-cloud-secret -n monitoring

# Destroy ArgoCD
cd /Users/mdraju/labs/gitops-dev && source .env && helmfile -f helmfile.yaml.gotmpl destroy -l name=argo-cd

# Destroy Cloudflare
cd /Users/mdraju/labs/gitops-dev && source .env && helmfile -f helmfile.yaml.gotmpl destroy -l name=cloudflare-tunnel-ingress-controller
```

---

## VERIFY Deployment

### Check All Namespaces
```bash
kubectl get namespaces
```

### Check Datadog (if enabled)
```bash
kubectl get pods -n datadog
kubectl get datadogagent -n datadog
kubectl get secrets -n datadog
```

### Check Grafana (if enabled)
```bash
kubectl get pods -n monitoring
kubectl get daemonset -n monitoring
```

### Check ArgoCD
```bash
kubectl get pods -n argo-cd
kubectl get ingress -n argo-cd
```

### Check Cloudflare
```bash
kubectl get pods -n cloudflare
kubectl get secrets -n cloudflare
```

---

## TROUBLESHOOTING

### View Helmfile Status
```bash
cd /Users/mdraju/labs/gitops-dev && source .env && helmfile -f helmfile.yaml.gotmpl list
```

### Debug Specific Release
```bash
cd /Users/mdraju/labs/gitops-dev && source .env && helmfile -f helmfile.yaml.gotmpl status <release-name>
```

### View Release History
```bash
helm history <release-name> -n <namespace>
```

### Rollback Release
```bash
helm rollback <release-name> -n <namespace>
```

---

## Switching Monitoring Solutions

### From Datadog → Grafana Cloud
```bash
# 1. Edit helmfile
# Change: datadog.enabled: false
# Change: grafanaCloud.enabled: true

# 2. Deploy changes
cd /Users/mdraju/labs/gitops-dev && source .env && helmfile -f helmfile.yaml.gotmpl sync

# 3. Verify
kubectl get pods -n datadog      # Should be empty
kubectl get pods -n monitoring   # Should have grafana-alloy
```

### From Grafana Cloud → Datadog
```bash
# 1. Edit helmfile
# Change: grafanaCloud.enabled: false
# Change: datadog.enabled: true

# 2. Deploy changes
cd /Users/mdraju/labs/gitops-dev && source .env && helmfile -f helmfile.yaml.gotmpl sync

# 3. Verify
kubectl get pods -n monitoring  # Should be empty
kubectl get pods -n datadog     # Should have datadog pods
```

---

## Important Notes

⚠️ **DO NOT USE:**
- `kubectl apply -f` (use helmfile instead)
- Manual helm install/upgrade (use helmfile sync)

✅ **ALWAYS USE:**
- `set -a && source .env && set +a; helmfile template . | kubectl create -f - && helmfile template . | kubectl apply -f - --server-side=true` for deployment
- `set -a && source .env && set +a; helmfile template .` for preview/template
- `set -a && source .env && set +a; helmfile template . | kubectl delete -f -` for destruction

---

## One-Liners Reference

| Action | Command |
|--------|---------|
| Deploy | `set -a && source .env && set +a; helmfile template . \| kubectl create -f - 2>/dev/null; helmfile template . \| kubectl apply -f - --server-side=true 2>/dev/null` |
| Destroy | `set -a && source .env && set +a; helmfile template . \| kubectl delete -f - 2>/dev/null; helmfile template . \| kubectl delete -f - --server-side=true 2>/dev/null` |
| Preview | `set -a && source .env && set +a; helmfile template . \| less` |
| List | `cd /Users/mdraju/labs/gitops-dev && source .env && helmfile -f helmfile.yaml.gotmpl list` |
| Verify | `kubectl get namespaces && kubectl get pods -A` |

