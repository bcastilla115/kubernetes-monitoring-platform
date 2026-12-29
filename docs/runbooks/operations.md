# Operations Runbook

## Check Cluster Health

```powershell
kubectl get nodes
kubectl get pods -n inventory
kubectl get pods -n monitoring
kubectl get pvc -n inventory
```

## Troubleshooting

```powershell
kubectl get events -n inventory
kubectl logs deployment/inventory-api -n inventory --tail=50
kubectl logs postgres-0 -n inventory --tail=50
```

## Manual Scaling

```powershell
kubectl scale deployment inventory-api --replicas=3 -n inventory
kubectl scale deployment inventory-api --replicas=2 -n inventory
```

## Application Rollback

```powershell
kubectl rollout history deployment/inventory-api -n inventory
kubectl rollout undo deployment/inventory-api -n inventory
kubectl rollout status deployment/inventory-api -n inventory
```

After rollback, verify that the running deployment
matches the intended Git configuration.

## Database Validation

```powershell
kubectl exec -n inventory postgres-0 -- psql -U inventory_app -d it_inventory -c "SELECT * FROM assets;"
```

## Known Monitoring Issue

Prometheus reports the kube-proxy metrics target as down.

Root cause: the metrics endpoint listens on
127.0.0.1:10249 inside the Kubernetes node.

The kube-proxy Pod is running. Application workload
monitoring remains operational.

The default configuration is retained for this local lab.

## Cleanup

```powershell
kind delete cluster --name monitoring-lab
```

Warning: this removes the cluster and its local data.