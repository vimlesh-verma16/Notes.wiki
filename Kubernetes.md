## Kubernetes commands

```bash
# Get details of all running pods across all namespaces
kubectl get pods --all-namespaces --field-selector=status.phase=Running 

# Stop a pod by scaling its deployment to 0 replicas
kubectl scale deployment [service name] --replicas=0 -n default  # Example: consumerai-stt-service 

#Restart service
kubectl scale deployment consumerai-stt-service --replicas=1
