# Inventory Frontend

A minimal static inventory dashboard for the FastAPI + PostgreSQL inventory API.

## Features
- API connection status
- Total item, stock-unit, and inventory-value summaries
- Inventory table
- Create inventory items through `POST /items`
- Docker image and Kubernetes manifests

## Run locally

Set the API URL in `config.js`:

```js
window.APP_CONFIG = { API_BASE_URL: "http://localhost:8000" };
```

Serve the directory with any static web server, for example:

```bash
python -m http.server 5500
```

Open http://localhost:5500.

The backend must allow this frontend origin in its CORS configuration. For a deployed frontend, add its exact origin to the backend's `ALLOWED_ORIGINS` environment variable.

## Docker

```bash
docker build -t inventory-frontend .
docker run --rm -p 8080:80 inventory-frontend
```

Open http://localhost:8080.

## GitHub Actions CI/CD

Workflow: `.github/workflows/cicd.yml`

1. Validates required frontend files and JavaScript syntax on pushes and pull requests.
2. Builds a Docker image and pushes `latest` and the commit-SHA tag to GitHub Container Registry (GHCR) on pushes to `main`.
3. Deploys to Kubernetes when the repository secret `KUBE_CONFIG` is configured.

### Configure deployment

1. In GitHub repository Settings → Secrets and variables → Actions, add a repository secret named `KUBE_CONFIG`. Its value must be the base64-encoded kubeconfig for a cluster reachable from GitHub-hosted runners.
2. Ensure the cluster can pull the GHCR image. For a private package, create an imagePullSecret and reference it in the Deployment; public packages can be pulled without credentials.
3. The workflow creates/updates the `inventory` namespace resources and waits for rollout.

To encode kubeconfig:

```bash
base64 -w 0 ~/.kube/config
```

### Access the service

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
