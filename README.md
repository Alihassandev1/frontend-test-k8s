# Inventory Frontend

A minimal static inventory dashboard for the FastAPI + PostgreSQL inventory API.

## Features
- API connection status
- Total item, stock-unit, and inventory-value summaries
- Inventory table
- Create inventory items through `POST /items`
- Docker image and Kubernetes manifests
- Runtime API URL injection (the same image can run in different environments)

## Runtime API configuration

The frontend does **not** bake the backend URL into the Docker image.

At container startup, `docker-entrypoint/40-runtime-config.sh` reads the `API_BASE_URL` environment variable and generates `/usr/share/nginx/html/config.js` from `config.js.template`. The browser then reads:

```js
window.APP_CONFIG.API_BASE_URL
```

### Run locally with Docker

Pass the backend URL when starting the container:

```bash
docker build -t inventory-frontend .
docker run --rm -p 8080:80 \
  -e API_BASE_URL=http://host.docker.internal:8000 \
  inventory-frontend
```

Open http://localhost:8080. On Linux, if `host.docker.internal` is not available, use the host's reachable IP address (or add Docker's `host-gateway` mapping).

For local static development without Docker, edit `config.js` and serve the directory:

```js
window.APP_CONFIG = { API_BASE_URL: "http://localhost:8000" };
```

### Kubernetes

The Deployment reads `API_BASE_URL` from the `inventory-frontend-config` ConfigMap. Set the value to the backend URL that the **user's browser can reach**:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: inventory-frontend-config
  namespace: inventory
data:
  API_BASE_URL: "https://api.example.com"
```

Apply the namespace, ConfigMap, and Deployment:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/inventory-frontend -n inventory
```

If your namespace is already present, applying the namespace manifest again is harmless.

**Important networking detail:** this URL is inserted into JavaScript and the HTTP request is made by the visitor's browser. Therefore, a Kubernetes-only DNS name such as `http://inventory-api:8000` normally will **not** work in the browser. Use an externally reachable backend URL (Ingress, LoadBalancer, or another public/reachable endpoint). The backend must also allow the frontend's origin in its CORS configuration.

When you change the ConfigMap, restart the frontend Pods so the startup script regenerates `config.js`:

```bash
kubectl rollout restart deployment/inventory-frontend -n inventory
kubectl rollout status deployment/inventory-frontend -n inventory
```

You can verify the generated runtime configuration with:

```bash
kubectl exec -n inventory deploy/inventory-frontend -- \
  cat /usr/share/nginx/html/config.js
```

## GitHub Actions CI/CD

Workflow: `.github/workflows/cicd.yml`

1. Validates required frontend/runtime-configuration files and JavaScript syntax on pushes and pull requests.
2. Builds a Docker image and pushes `latest` and the commit-SHA tag to GitHub Container Registry (GHCR) on pushes to `main`.

The image is environment-independent. Configure `API_BASE_URL` in Kubernetes; do not rebuild the image just to change the backend URL.

## Access the service

The Kubernetes Service is NodePort `30080`. Once deployed and network rules allow it, open:

```
http://<KUBERNETES-NODE-IP>:30080
```

## API contract

The UI expects:
- `GET /items` → JSON array of items
- `POST /items` → accepts `name`, `description`, `price`, `quantity`
- `GET /health` → health check

If your API uses a different response shape or route, update the JavaScript in `index.html`.
