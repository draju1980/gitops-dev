# TaskFlow App

This folder deploys the **TaskFlow** full-stack application (Frontend, FastAPI Backend, PostgreSQL, and Redis) via ArgoCD (`helmfile` plugin), exposed externally through a **Cloudflare Tunnel Ingress**.

## Architecture

```text
Client
  └─▶ Cloudflare Tunnel Ingress (https://taskflow-<clusterName>.<clusterDomain>)
        ├─▶ /     ──▶ Frontend Web UI (port 3000, metrics :9101)
        └─▶ /api  ──▶ Backend API (FastAPI, port 8000, metrics :9100)
                        ├─▶ PostgreSQL (port 5432, 2Gi local-path PVC)
                        └─▶ Redis (port 6379, 256MB allkeys-lru)
```

---

## 1. Prerequisites — Vault Secrets

Store the required secrets at `secret/gitops/dev/taskflow`:

```sh
vault kv put secret/gitops/dev/taskflow \
  JWT_SECRET="$(openssl rand -hex 32)" \
  POSTGRES_USER="taskflow" \
  POSTGRES_PASSWORD="$(openssl rand -hex 24)" \
  POSTGRES_DB="taskflow"
```

* **`POSTGRES_PASSWORD`**: Use alphanumeric/hex characters (avoid `@`, `:`, `/`, `?`, `#`, `%`) because it is interpolated directly into `DATABASE_URL`.
* Cluster name and domain are read from `secret/gitops/dev/argocd` (`clustername`, `clusterdomain`).

---

## 2. Deploy via ArgoCD

Apply the ArgoCD `Application` manifest after pushing your changes to `master`:

```sh
kubectl apply -f taskflow/application.yaml
```

Check rollout status:

```sh
kubectl get pods -n taskflow
kubectl get ingress -n taskflow
```

---

## 3. Accessing TaskFlow

* **Web UI:**
  ```text
  https://taskflow-<clusterName>.<clusterDomain>/
  ```
* **Backend API:**
  ```text
  https://taskflow-<clusterName>.<clusterDomain>/api
  ```
* **Local port-forward (without Cloudflare):**
  ```sh
  # Frontend
  kubectl port-forward -n taskflow svc/frontend 3000:3000
  # Backend API
  kubectl port-forward -n taskflow svc/backend 8000:8000
  ```

---

## 4. Components & Endpoints

| Component | Image | Ports | Health / Metrics |
| :--- | :--- | :--- | :--- |
| **Frontend** | `ghcr.io/draju1980/todo-app-frontend:latest` | `3000` (HTTP), `9101` (metrics) | `/healthz`, `/metrics` |
| **Backend** | `ghcr.io/draju1980/todo-app-backend:latest` | `8000` (HTTP), `9100` (metrics) | `/healthz`, `/metrics` |
| **PostgreSQL** | `postgres:15-alpine` | `5432` | `pg_isready` (`2Gi` `local-path` PVC) |
| **Redis** | `redis:7-alpine` | `6379` | `redis-cli ping` (`256mb` LRU cache) |

> **Note:** The backend runs `python -m app.seed` on startup and currently has `DEBUG=true` and `ENABLE_DEBUG_ENDPOINTS=true` enabled in `taskflow/helmfile.yaml.gotmpl`.

---

## 5. Troubleshooting

* **Check pod logs:**
  ```sh
  kubectl logs -n taskflow deploy/backend -f
  kubectl logs -n taskflow deploy/frontend -f
  kubectl logs -n taskflow deploy/postgres
  kubectl logs -n taskflow deploy/redis
  ```
* **Verify backend health inside the cluster:**
  ```sh
  kubectl exec -n taskflow deploy/backend -- curl -s http://localhost:8000/healthz
  ```
