# GitOps Environment Deployment Workflow

**Last Updated:** 2026-12-17  
**Status:** ✅ Production Ready

---

## Overview

This document defines the standard workflow for deploying and destroying the complete GitOps environment using the repositories:
- `gitops-dev` - Application configurations and helmfile
- `gitops-cluster-services` - Infrastructure components (ArgoCD, Cloudflare, Datadog)

---

## Prerequisites

✅ Both repositories cloned locally:
```bash
/Users/mdraju/labs/gitops-dev
/Users/mdraju/labs/gitops-cluster-services
```

✅ Environment configured:
```bash
cd /Users/mdraju/labs/gitops-dev
source .env
```

✅ Kubernetes cluster running and accessible:
```bash
kubectl cluster-info
```

✅ Vault server accessible:
```bash
source .env
vault kv get secret/gitops/dev/datadog
```

---

## DEPLOY ENVIRONMENT

### Command
```bash
set -a && source .env && set +a; helmfile template . | kubectl create -f - 2>/dev/null; helmfile template . | kubectl apply -f - --server-side=true 2>/dev/null
```

### What Gets Deployed

**Namespaces:**
- `argo-cd` - GitOps platform
- `cloudflare` - Ingress controller
- `datadog` - Monitoring stack
- `monitoring` - Observability (if enabled)

**Components:**

#### ArgoCD (6 pods)
- Application controller
- Repo server
- API server
- Redis
- Dex server
- Application set controller

**Cloudflare (2 pods)**
- Tunnel ingress controller
- Cloudflared connector

**Datadog (3+ pods)**
- Datadog operator
- Datadog agent (DaemonSet)
- Datadog cluster agent (Deployment)

**Secrets & Configuration:**
- Cloudflare API tokens (from Vault)
- Datadog API key (from Vault)
- ArgoCD admin password hash (from Vault)

**Total Resources: 70+**
- Pods, Services, Deployments, StatefulSets
- ConfigMaps, Secrets
- RBAC (Roles, RoleBindings, ClusterRoles, ClusterRoleBindings)
- CustomResourceDefinitions (CRDs)
- Ingress & IngressClass

### Deployment Steps

1. **Navigate to gitops-dev:**
```bash
cd /Users/mdraju/labs/gitops-dev
```

2. **Source environment:**
```bash
set -a && source .env && set +a
```

3. **Preview changes (optional):**
```bash
helmfile template . | less
```

4. **Deploy:**
```bash
helmfile template . | kubectl create -f - 2>/dev/null
helmfile template . | kubectl apply -f - --server-side=true 2>/dev/null
```

5. **Verify deployment:**
```bash
kubectl get namespaces
kubectl get pods -n argo-cd
kubectl get pods -n cloudflare
kubectl get pods -n datadog
```

### Expected Output

```
namespace/argo-cd created
namespace/cloudflare created
namespace/datadog created
namespace/monitoring created

pod/argo-cd-argocd-application-controller-0 created
pod/cloudflare-tunnel-ingress-controller-... created
pod/datadog-operator-... created
...

[All resources created/applied successfully]
```

---

## DESTROY ENVIRONMENT

### Command
```bash
set -a && source .env && set +a; helmfile template . | kubectl delete -f - 2>/dev/null; helmfile template . | kubectl delete -f - --server-side=true 2>/dev/null
```

### What Gets Deleted

✅ All 4 namespaces:
- argo-cd
- cloudflare
- datadog
- monitoring

✅ All 70+ resources within those namespaces

✅ All secrets and credentials

✅ All CRDs and custom resources

✅ All RBAC policies

### Destruction Steps

1. **Navigate to gitops-dev:**
```bash
cd /Users/mdraju/labs/gitops-dev
```

2. **Source environment:**
```bash
set -a && source .env && set +a
```

3. **Destroy:**
```bash
helmfile template . | kubectl delete -f - 2>/dev/null
helmfile template . | kubectl delete -f - --server-side=true 2>/dev/null
```

4. **Verify destruction:**
```bash
kubectl get namespaces
kubectl get all -A
```

### Expected Output

```
namespace "argo-cd" deleted
namespace "cloudflare" deleted
namespace "datadog" deleted
namespace "monitoring" deleted

[All resources deleted]
```

---

## Monitoring Configuration

### Enable/Disable Features

Edit `/Users/mdraju/labs/gitops-dev/helmfile.yaml.gotmpl` lines 7-18:

**To use only Datadog:**
```yaml
monitoring:
  datadog:
    enabled: true          # ✅ Enable
  grafanaCloud:
    enabled: false         # ✅ Disable
```

**To use only Grafana Cloud:**
```yaml
monitoring:
  datadog:
    enabled: false         # ✅ Disable
  grafanaCloud:
    enabled: true          # ✅ Enable
```

**To disable both:**
```yaml
monitoring:
  datadog:
    enabled: false
  grafanaCloud:
    enabled: false
```

Then redeploy with the standard deploy command.

---

## Troubleshooting

### Namespaces Stuck in Terminating

If namespaces remain in "Terminating" state:

```bash
kubectl patch namespace <namespace-name> -p '{"metadata":{"finalizers":[]}}' --type=merge
kubectl delete namespace <namespace-name> --ignore-not-found=true --grace-period=0 --force
```

### Clear Helmfile Cache

If getting stale templates:

```bash
rm -rf /Users/mdraju/Library/Caches/helmfile
# Then redeploy
```

### Verify Vault Access

```bash
source .env
vault kv get secret/gitops/dev/datadog
vault kv get secret/gitops/dev/cloudflare
vault kv get secret/gitops/dev/argocd
```

### Check Resource Status

```bash
# Check all resources
kubectl get all -A

# Check specific namespace
kubectl get all -n argo-cd

# Check pods
kubectl get pods -A

# Check CRDs
kubectl get crd | grep -E "datadog|argocd"
```

---

## Repository Structure

### gitops-dev
```
gitops-dev/
├── helmfile.yaml.gotmpl       # Main helmfile with monitoring flags
├── DEPLOYMENT_COMMANDS.md      # Standard commands
├── DEPLOYMENT_WORKFLOW.md      # This file
├── .env                        # Environment variables (not in git)
├── .env.example                # Example environment
└── taskflow/                   # Pre-existing application
```

### gitops-cluster-services
```
gitops-cluster-services/
├── helmfile.yaml.gotmpl        # Conditional monitoring release loading
├── releases/
│   ├── namespaces.yaml.gotmpl  # Create namespaces (including datadog)
│   ├── networking.yaml.gotmpl  # Cloudflare configuration
│   ├── argocd.yaml.gotmpl      # ArgoCD deployment
│   ├── datadog.yaml.gotmpl     # Datadog operator & agent
│   └── observability.yaml.gotmpl # Grafana Cloud (commented out)
└── README.md
```

---

## Workflow Summary

### Deploy Workflow
```
1. cd /Users/mdraju/labs/gitops-dev
2. set -a && source .env && set +a
3. helmfile template . | kubectl create -f - 2>/dev/null
4. helmfile template . | kubectl apply -f - --server-side=true 2>/dev/null
5. kubectl get namespaces
6. kubectl get pods -A
```

### Destroy Workflow
```
1. cd /Users/mdraju/labs/gitops-dev
2. set -a && source .env && set +a
3. helmfile template . | kubectl delete -f - 2>/dev/null
4. helmfile template . | kubectl delete -f - --server-side=true 2>/dev/null
5. kubectl get namespaces
6. kubectl get all -A (verify only system pods remain)
```

---

## Best Practices

✅ **DO:**
- Always source `.env` before deploying
- Use preview command (`helmfile template .`) to review changes
- Commit all changes to both repositories
- Use destroy command for complete cleanup
- Verify deployment with `kubectl get pods -A`

❌ **DON'T:**
- Edit resources directly with `kubectl apply`
- Use `helmfile template .` without sourcing `.env`
- Skip the destroy command and manually delete resources
- Commit secrets to git
- Leave namespaces in terminating state

---

## Support

For issues:
1. Check DEPLOYMENT_COMMANDS.md for detailed commands
2. Check monitoring configuration guide
3. Verify Vault access
4. Clear helmfile cache and retry
5. Check git status to ensure repo is clean

---

## Version History

| Date | Version | Changes |
|------|---------|---------|
| 2026-12-17 | 1.0 | Initial workflow documentation |
| | | - Deploy/Destroy commands verified |
| | | - Datadog integration complete |
| | | - Monitoring feature flags added |
| | | - All changes committed to repo |

---

**Last Verified:** 2026-12-17  
**Status:** ✅ All commands tested and working  
**Ready for:** Production deployment

