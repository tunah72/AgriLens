# Deploy AgriLens on AWS EC2

The [AgriLens application](https://agrilens-ai.duckdns.org) runs on one EC2 instance with Docker Compose. DuckDNS points to an Elastic IP, and Caddy obtains and renews the HTTPS certificate. Caddy sends web pages to Next.js and `/api/v1` requests to FastAPI, including uploads and annotated images.

| Service | Access |
| --- | --- |
| Next.js and FastAPI `/api/v1` | Public through Caddy over HTTPS |
| Swagger, ReDoc, OpenAPI and backend health | EC2 loopback port `8000` or an SSH tunnel |
| PostgreSQL, Redis and RustFS object storage | Internal Docker network |
| MLflow | Optional `mlops` profile with internal access |

## 1. Provision the instance and DNS

AgriLens uses `m7i-flex.large` (2 vCPUs, 8 GiB RAM) in Singapore (`ap-southeast-1`), Ubuntu Server 24.04 LTS x86_64 and a 40 GiB gp3 root volume. Launch it in a public subnet with a route to an Internet Gateway and select an SSH key pair.

| Inbound TCP port | Source | Purpose |
| --- | --- | --- |
| `22` | Your public IPv4 address with `/32` | Administration |
| `80` | `0.0.0.0/0` | Certificate validation and HTTP redirect |
| `443` | `0.0.0.0/0` | HTTPS |

Allocate and associate an Elastic IP in the instance's region, then enter it as the DuckDNS subdomain's **current ip**. Verify that the subdomain's A record resolves to the Elastic IP. With an IPv4-only deployment, leave the AAAA record empty. [AWS Elastic IP instructions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-eips.html) · [DuckDNS](https://www.duckdns.org/)

```bash
dig +short @1.1.1.1 agrilens-ai.duckdns.org A
dig +short @1.1.1.1 agrilens-ai.duckdns.org AAAA
chmod 400 ~/Downloads/agrilens.pem
ssh -i ~/Downloads/agrilens.pem ubuntu@ELASTIC_IP
```

## 2. Install Docker and start the stack

On EC2, [install Docker Engine and the Compose plugin from Docker's Ubuntu repository](https://docs.docker.com/engine/install/ubuntu/). Use a current Compose plugin that supports the `!reset` and `!override` tags. [Compose file merging](https://docs.docker.com/reference/compose-file/merge/)

```bash
git clone https://github.com/tunah72/AgriLens.git ~/agrilens
cd ~/agrilens
test -s artifacts/yolo26_seg_joint/yolo26n_seg_joint_int8.onnx
```

Create the environment file once on a fresh instance. Set `AGRILENS_DOMAIN` to your DuckDNS hostname and keep the generated credentials for subsequent deploys.

```bash
umask 077
if [ ! -e .env ]; then
  cat > .env <<ENV
AGRILENS_DOMAIN=agrilens-ai.duckdns.org
SECRET_KEY=$(openssl rand -hex 32)
POSTGRES_PASSWORD=$(openssl rand -hex 24)
MINIO_USER=agrilensstorage
MINIO_PASSWORD=$(openssl rand -hex 24)
ENV
fi
```

The [EC2 Compose override](../deployment/ec2/compose.yml) builds the frontend with the relative API URL `/api/v1`. It uses RustFS for S3-compatible storage with a dedicated volume. The backend continues to use the internal `minio:9000` endpoint. For a redeploy that needs existing MinIO objects, migrate the objects through an S3 client before switching storage.

```bash
dc() { sudo docker compose -f docker-compose.yml -f deployment/ec2/compose.yml "$@"; }

dc config --quiet
dc up -d --build --wait --wait-timeout 180
dc ps
```

FastAPI runs Alembic migrations at startup. Caddy provisions HTTPS when DNS and inbound HTTP/HTTPS are reachable. [Caddy Automatic HTTPS](https://caddyserver.com/docs/automatic-https)

## 3. Verify the live application from outside EC2

Open the HTTPS homepage, then upload a sample image. The rice fixture below returned `BrownSpot` and an annotated image on the deployed instance.

```bash
BASE=https://agrilens-ai.duckdns.org
curl -fsS -o /dev/null "$BASE/"
curl -fsS "$BASE/api/v1/knowledge"
curl -fsS -F 'file=@artifacts/yolo26_seg_joint/label_qa/rice_rice_0000394.jpg;type=image/jpeg' \
  "$BASE/api/v1/predict?crop=rice"
curl -sS -o /dev/null -w '%{http_code}\n' "$BASE/docs"
```

Verify that the `annotated_image_url` from the prediction loads on the same domain and that the last command returns `404`. The public browser workflow consists of opening the homepage, uploading a rice or coffee leaf image and opening the segmentation overlay.

## 4. Private access and operations

Open an SSH tunnel from your computer, then visit `http://127.0.0.1:18080/docs`. The same tunnel serves `/openapi.json` and `/health`.

```bash
ssh -N -L 127.0.0.1:18080:127.0.0.1:8000 \
  -i ~/Downloads/agrilens.pem ubuntu@ELASTIC_IP
```

| Symptom | What to check |
| --- | --- |
| HTTPS fails | Check the A record, inbound ports `80` and `443` and `dc logs --tail=80 caddy`. |
| Homepage or API returns `502` | Check `dc ps` and `dc logs --tail=80 frontend backend`. |
| Upload returns `503` | Check `dc logs --tail=80 backend minio postgres` and the mounted ONNX model file. |
| Browser requests go to `localhost` | Rebuild with both Compose files and verify the frontend build argument is `/api/v1`. |

Docker named volumes store PostgreSQL data, objects and Caddy certificates. Retain the volumes and `.env` when rebuilding. To back up PostgreSQL with the default database user, run `dc exec -T postgres pg_dump -U admin plant_disease > agrilens.sql`. Back up the RustFS objects separately for a complete restore.

Stopping EC2 pauses compute charges. EBS storage and the Elastic IP continue to accrue charges while allocated. For a permanent teardown, save any data you need, terminate the instance, check for retained volumes and release the Elastic IP. [AWS guidance on stopping resources](https://docs.aws.amazon.com/cost-management/latest/userguide/coh-stop-idle-resources.html)
