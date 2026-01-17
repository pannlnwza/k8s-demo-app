# K8s Demo App

A Kubernetes deployment demo with a web application and MongoDB database. Following [this tutorial](https://www.youtube.com/watch?v=s_o8dwzRlu4).

Note: Create `mongo-secret.yaml` with your credentials before applying (not tracked in git).

### Local (Minikube)
```bash
minikube start
kubectl apply -f .
minikube tunnel
```
Access via `kubectl get svc webapp-service` external IP.

### Azure (AKS)
```bash
az group create --name k8s-demo --location southeastasia
az aks create --resource-group k8s-demo --name k8s-demo-cluster --node-count 1 --generate-ssh-keys
az aks get-credentials --resource-group k8s-demo --name k8s-demo-cluster
kubectl apply -f .
```
Access via `kubectl get svc webapp-service` external IP.


