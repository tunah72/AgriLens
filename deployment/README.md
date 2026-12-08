# AgriLens Deployment Architecture & Guides

This directory contains configuration templates, Kubernetes Helm charts, environment blueprints, and deployment scripts for **AgriLens**.

---

## 1. Deployment Strategies

AgriLens supports three primary deployment topologies:

### Topology A: Single-Node VM / AWS EC2 (Docker Compose) — *Recommended for Quick Launch*
The live AgriLens application uses this topology on one EC2 instance. Caddy serves Next.js and routes `/api/v1` to FastAPI. The EC2 override keeps PostgreSQL, Redis and RustFS on the Docker network and exposes Swagger on EC2 loopback for SSH tunneling.

- [EC2 deployment guide](../docs/DEPLOYMENT_EC2.md)
- [Base Docker Compose file](../docker-compose.yml) and [EC2 override](ec2/compose.yml)
- [Caddy configuration](ec2/Caddyfile)

### Topology B: Kubernetes / K3s Native Manifests (`k8s/`)
For enterprise cloud deployment using standard Kubernetes manifests on K3s with Traefik Ingress, automated Let's Encrypt SSL certificates, DuckDNS domain routing, and isolated `agrilens` namespace:
- Manifest directory: **[`k8s/`](../k8s/)**
- Deployment guide: **[`k8s/README.md`](../k8s/README.md)**
- Ingress & Cert-Manager: **[`k8s/ingress.yaml`](../k8s/ingress.yaml)** & **[`k8s/cluster-issuer.yaml`](../k8s/cluster-issuer.yaml)**

### Topology C: Multi-Node Kubernetes / K3s (Helm Chart)
For deploying via Helm charts with templated values across multi-node environments:
- Helm Chart definition: **[`deployment/helm/Chart.yaml`](helm/Chart.yaml)**
- Configurable values: **[`deployment/helm/values.yaml`](helm/values.yaml)**
- Storage verification script: **[`deployment/scripts/verify-storage.sh`](scripts/verify-storage.sh)**
- K3s bootstrap script: **[`deployment/scripts/setup-k3s.sh`](scripts/setup-k3s.sh)**
- Traefik ingress proxy: **[`deployment/traefik/traefik.yml`](traefik/traefik.yml)**
---

## 2. EC2 Runtime Services

| Service | Port | Internal DNS | Role |
| :--- | :---: | :--- | :--- |
| **Frontend** | `3000` | `frontend` | Next.js 15 presentation layer with segmentation visualizer |
| **Backend** | `8000` | `backend` | FastAPI REST API & ONNX Runtime instance segmentation engine |
| **PostgreSQL** | `5432` | `postgres` | User credentials, image metadata, and diagnostic records |
| **Redis** | `6379` | `redis` | Knowledge base cache, sliding-window rate limiting, token blacklist |
| **S3-compatible storage** | `9000` | `minio` | RustFS on EC2, storing foliage photos and segmentation masks |
| **MLflow** | `5000` | `mlflow` | Experiment tracking and artifacts, optional on EC2 |

---

## 3. Quick EC2 Deployment Summary

Prepare the instance, DNS and `.env` using the [EC2 deployment guide](../docs/DEPLOYMENT_EC2.md), then run this command from the repository root.

```bash
sudo docker compose -f docker-compose.yml -f deployment/ec2/compose.yml up -d --build --wait
```

The backend applies its migrations on startup. Caddy obtains the HTTPS certificate after the hostname resolves to the Elastic IP.
