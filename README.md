# Kubernetes Monitoring Platform

A junior-level DevOps portfolio project demonstrating
Kubernetes deployment, application recovery and monitoring
using a local Kind cluster.

## Objective

Deploy and monitor an IT asset inventory application
using Kubernetes, PostgreSQL, Prometheus and Grafana.

The application image is reused from my previous
Docker and GitHub Actions CI/CD project.

## Technologies

- Kubernetes and Kind
- Docker Desktop
- FastAPI
- PostgreSQL 16
- Helm
- Prometheus and PromQL
- Grafana
- Git and GitHub

## Architecture

[View architecture diagram](docs/diagrams/architecture.md)

- Single-node Kubernetes cluster.
- FastAPI Deployment with two replicas.
- PostgreSQL StatefulSet with persistent storage.
- Internal communication through Kubernetes Services.
- Separate namespaces for application and monitoring.

[View operations runbook](docs/runbooks/operations.md)

## Deployment

Run the following commands from the repository root
using PowerShell.

### 1. Create the cluster

```powershell
kind create cluster --name monitoring-lab --config cluster/kind-config.yaml --image kindest/node:v1.37.0 --wait 180s

kubectl get nodes
```

### 2. Deploy the application

```powershell
kubectl apply -f k8s/namespace.yaml

kubectl create secret generic inventory-db-secret --from-literal="POSTGRES_PASSWORD=$([guid]::NewGuid().ToString('N'))" -n inventory

kubectl apply -f k8s/database/
kubectl rollout status statefulset/postgres -n inventory

kubectl apply -f k8s/app/
kubectl rollout status deployment/inventory-api -n inventory
```

The Secret creation command is intended for a fresh cluster.

### 3. Install monitoring

```powershell
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack --version 96.11.1 --namespace monitoring --create-namespace -f monitoring/values.yaml --wait --timeout 8m
```

## Local Access

Run each port-forward command in a separate terminal.

```powershell
kubectl port-forward svc/inventory-api 8080:80 -n inventory

kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring

kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
```

| Service | URL |
|---|---|
| Inventory API | http://localhost:8080 |
| Health endpoint | http://localhost:8080/health |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

Grafana credentials are stored in the Kubernetes Secret
`monitoring-grafana`.

The custom dashboard can be imported from:

[Grafana Dashboard JSON](monitoring/dashboards/application-overview.json)

## Validation

| Test | Result |
|---|---|
| Application connectivity | Passed |
| PostgreSQL data persistence | Passed |
| Pod self-healing | Passed |
| Manual scaling | Passed |
| Failed rollout and rollback | Passed |
| Prometheus metric collection | Passed for workload metrics |
| Grafana dashboard | Passed |
| Scaling visualization | Passed |

## Monitoring Evidence

### Application Overview

![Dashboard](docs/evidence/02-grafana-custom-dashboard.png)

### Scaling Test

![Scaling](docs/evidence/03-grafana-scaling-test.png)

## Known Limitations

- Local single-node environment, not production HA.
- No database replication or monitoring data persistence.
- Monitoring covers Kubernetes workload metrics,
  not application-specific HTTP metrics.
- kube-proxy metrics are unavailable because its
  endpoint listens on the node loopback address.

## Cleanup

```powershell
kind delete cluster --name monitoring-lab
```

This removes the cluster, workloads and local cluster data.

## Author

Bryan Castilla

Cloud & DevOps Portfolio Project