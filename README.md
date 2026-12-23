# DevOps: Kubernetes Practice

A small set of Kubernetes manifests used to practice deploying a multi-tier app (MongoDB + Mongo Express admin UI + Nginx) to a cluster.

## What's in here

- `mongodb-deployment.yaml` / `mongodb-configmap.yaml` / `mongodb-secret.yaml` — a MongoDB deployment with its config and secret (the committed secret file uses placeholder values, not real credentials).
- `mongo-express-deployment.yaml` — Mongo Express, a web-based admin UI for MongoDB, wired to talk to the Mongo deployment above.
- `nginx-deployment.yaml` — an Nginx deployment, used as a reverse proxy / static front in front of the stack.

## What this practices

- Writing Deployments, Services, ConfigMaps and Secrets as separate, composable manifests.
- Wiring pods together by service name (internal DNS) rather than hardcoded IPs.
- Keeping credentials out of plain YAML via Kubernetes Secrets (base64-encoded, not encrypted — fine for learning, not for production).

## Running it

```bash
kubectl apply -f mongodb-secret.yaml
kubectl apply -f mongodb-configmap.yaml
kubectl apply -f mongodb-deployment.yaml
kubectl apply -f mongo-express-deployment.yaml
kubectl apply -f nginx-deployment.yaml
```

Requires a running Kubernetes cluster (minikube, kind, or any managed cluster) and `kubectl` configured against it.

---

Developed by Nfor Nde Nyambi — https://nde.ndetek.com
