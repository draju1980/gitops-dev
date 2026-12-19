# LiteLLM Gateway (k3d + Mac GPU)

This folder deploys **LiteLLM Proxy** with **PostgreSQL** and a **Cloudflare Tunnel Ingress** via ArgoCD (`helmfile` plugin), routing inference requests from your k3d cluster to native Apple Silicon GPU model servers running on your MacBook (`host.k3d.internal`).

## Architecture

```text
Client
  └─▶ Cloudflare Tunnel Ingress (https://litellm-<clusterName>.<clusterDomain>)
        └─▶ LiteLLM Proxy (k3d: litellm namespace, port 4000)
              ├─▶ PostgreSQL (virtual keys, spend tracking, UI state)
              └─▶ host.k3d.internal
                    ├─▶ :11434  Ollama (Metal GPU)
                    └─▶ :8000   mlx-lm / vllm-mlx (Metal GPU)
```

> **Why `host.k3d.internal`?** k3d runs Kubernetes inside Linux containers, which cannot access Apple's Metal GPU directly. Running Ollama or `mlx-lm` natively on macOS gives full Metal GPU acceleration while exposing an OpenAI-compatible gateway in Kubernetes.

---

## 1. Prerequisites

### A. Store Secrets in Vault

Add the required secrets at `secret/gitops/dev/litellm`:

```sh
vault kv put secret/gitops/dev/litellm \
  LITELLM_MASTER_KEY="sk-$(openssl rand -hex 24)" \
  LITELLM_SALT_KEY="$(openssl rand -hex 24)" \
  POSTGRES_USER="litellm" \
  POSTGRES_PASSWORD="$(openssl rand -hex 24)" \
  POSTGRES_DB="litellm"
```

* **`LITELLM_MASTER_KEY`**: Super-admin key (must start with `sk-`). Used for Admin UI login, `/key/generate`, and admin API calls.
* **`LITELLM_SALT_KEY`**: Encryption key for credentials stored in Postgres. **Do not change this after initial deployment**, or LiteLLM will be unable to decrypt existing DB records.
* **`POSTGRES_PASSWORD`**: Use alphanumeric/hex characters (avoid `@`, `:`, `/`, `?`, `#`, `%`) because it is interpolated into `DATABASE_URL`.

### B. Start Your Mac GPU Backend

Start your native macOS inference server bound to `0.0.0.0` so k3d pods can reach it via `host.k3d.internal`:

**Option 1 — Ollama (port `11434`, small dev model ~400MB):**
```sh
OLLAMA_HOST=0.0.0.0:11434 ollama serve
# In another terminal, pull the small dev model:
ollama pull qwen2.5:0.5b
```

**Option 2 — `mlx-lm` OpenAI-compatible server (port `8000`):**
```sh
mlx_lm.server --model mlx-community/Qwen2.5-0.5B-Instruct-4bit --host 0.0.0.0 --port 8000
```

---

## 2. Deploy via ArgoCD

Apply the ArgoCD `Application` manifest after pushing your changes to `master`:

```sh
kubectl apply -f litellm/application.yaml
```

Check rollout status:

```sh
kubectl get pods -n litellm
kubectl get ingress -n litellm
```

---

## 3. Accessing the LiteLLM Admin UI

1. Open the Admin UI in your browser:
   ```text
   https://litellm-<clusterName>.<clusterDomain>/ui
   ```
   *(Or port-forward locally without Cloudflare: `kubectl port-forward -n litellm svc/litellm 4000:4000` and open `http://localhost:4000/ui`.)*

2. **Sign in:**
   * **Username:** `admin` (default when `UI_USERNAME` is not set)
   * **Password / API Key:** Your `LITELLM_MASTER_KEY` (`sk-...`) from Vault:
     ```sh
     vault kv get -field=LITELLM_MASTER_KEY secret/gitops/dev/litellm
     ```

From the Admin UI you can:
* Create and revoke **Virtual Keys** for apps/users with budgets and rate limits.
* Add or test models dynamically (persisted in Postgres because `STORE_MODEL_IN_DB=True` is enabled).
* View request logs, token usage, and latency.

---

## 4. Using the OpenAI-Compatible API

### List Available Models

```sh
export LITELLM_URL="https://litellm-<clusterName>.<clusterDomain>"
export LITELLM_KEY="<your-virtual-key-or-master-key>"

curl -s "$LITELLM_URL/v1/models" \
  -H "Authorization: Bearer $LITELLM_KEY" | jq
```

### Chat Completions

```sh
curl -s "$LITELLM_URL/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LITELLM_KEY" \
  -d '{
    "model": "qwen2.5-0.5b",
    "messages": [
      {"role": "user", "content": "Hello from k3d!"}
    ]
  }' | jq
```

### Pointing Clients (OpenAI SDK / Continue / Cursor / Open WebUI)

Configure any OpenAI-compatible client with:
* **Base URL:** `https://litellm-<clusterName>.<clusterDomain>/v1`
* **API Key:** A Virtual Key generated in the Admin UI (recommended) or `LITELLM_MASTER_KEY`
* **Model:** `qwen2.5-0.5b` (or `mlx-local`)

---

## 5. Creating Virtual Keys (CLI)

Instead of sharing `LITELLM_MASTER_KEY`, generate scoped virtual keys for each app:

```sh
curl -s -X POST "$LITELLM_URL/key/generate" \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "key_alias": "dev-app",
    "models": ["qwen2.5-0.5b"],
    "max_budget": 10.0,
    "rpm_limit": 60
  }' | jq
```

---

## 6. Adding More Models

* **Declarative (GitOps):** Add entries under `model_list` in `litellm/helmfile.yaml.gotmpl` and push to `master`.
* **Dynamic (UI/API):** Add models directly in the Admin UI under **Models → Add Model** (stored in Postgres via `STORE_MODEL_IN_DB=True`).

---

## 7. Troubleshooting

* **Connection refused to `host.k3d.internal`:**
  * Verify Ollama/`mlx-lm` is bound to `0.0.0.0`, not `127.0.0.1`:
    ```sh
    lsof -i :11434
    ```
  * Test connectivity from inside the `litellm` pod:
    ```sh
    kubectl exec -n litellm deploy/litellm -- python3 -c "import urllib.request; print(urllib.request.urlopen('http://host.k3d.internal:11434/api/tags').status)"
    ```
* **Pod failing readiness probe (`/health/readiness`):**
  * Check Postgres is healthy (`kubectl logs -n litellm deploy/postgres`) and `DATABASE_URL` credentials match Vault.
* **Check LiteLLM proxy logs:**
  ```sh
  kubectl logs -n litellm deploy/litellm -f
  ```
