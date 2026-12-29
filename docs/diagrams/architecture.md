# Architecture

## Overview

The platform runs on a single-node Kubernetes cluster
using Kind and Docker Desktop.

The inventory application and monitoring stack run
in separate namespaces.

```mermaid
flowchart TB
    USER["User / Web Browser"]

    subgraph HOST["Windows Host - Docker Desktop"]
        subgraph KIND["Kind - Single-Node Kubernetes Cluster"]

            subgraph INV["Namespace: inventory"]
                SVC["Service: inventory-api<br/>ClusterIP - Port 80"]

                API1["FastAPI Pod 1<br/>Port 8000"]
                API2["FastAPI Pod 2<br/>Port 8000"]

                DBSVC["Headless Service: db<br/>Port 5432"]
                DB["PostgreSQL 16<br/>StatefulSet - postgres-0"]
                PVC["PersistentVolumeClaim<br/>1 GiB"]

                CFG["ConfigMap"]
                SECRET["Secret"]

                SVC --> API1
                SVC --> API2

                API1 --> DBSVC
                API2 --> DBSVC

                DBSVC --> DB
                DB --> PVC

                CFG -. Configuration .-> API1
                CFG -. Configuration .-> API2
                CFG -. Configuration .-> DB

                SECRET -. Credentials .-> API1
                SECRET -. Credentials .-> API2
                SECRET -. Credentials .-> DB
            end

            subgraph SYSTEM["Kubernetes System Components"]
                KAPI["Kubernetes API Server"]
                KUBELET["Kubelet / cAdvisor"]
            end

            subgraph MON["Namespace: monitoring"]
                KSM["kube-state-metrics"]
                PROM["Prometheus"]
                GRAF["Grafana"]
                OP["Prometheus Operator"]

                KSM -->|Reads resource state| KAPI
                PROM -->|Scrapes metrics| KSM
                PROM -->|Scrapes metrics| KUBELET
                GRAF -->|PromQL queries| PROM
                OP -. Manages .-> PROM
            end
        end
    end

    USER -. Port forwarding 8080 .-> SVC
    USER -. Port forwarding 3000 .-> GRAF
    USER -. Port forwarding 9090 .-> PROM
```

## Architecture Notes

- FastAPI runs as a Deployment with two replicas.
- PostgreSQL runs as a single-replica StatefulSet.
- Database storage uses a local PersistentVolumeClaim.
- Internal services provide stable DNS-based discovery.
- ConfigMaps and Secrets separate configuration from images.
- Prometheus collects Kubernetes state and container metrics.
- Grafana visualizes replicas, CPU and memory utilization.
- Helm manages the monitoring stack.
- Local access is provided through kubectl port-forward.
- Port forwarding through a Service selects a backing Pod
  and does not demonstrate Service load balancing.

## Environment Limitations

- Single-node development environment.
- No node-level high availability.
- PostgreSQL uses local storage without replication.
- Monitoring storage is ephemeral.
- No public ingress or cloud infrastructure.
```