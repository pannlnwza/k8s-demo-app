# K8s Demo App

A Kubernetes deployment demo with a simple web application and MongoDB database running on Minikube. Following [this tutorial](https://www.youtube.com/watch?v=s_o8dwzRlu4).


Run these commands to start Minikube, deploy the application, and access it:
```bash
minikube start
kubectl apply -f .
minikube service webapp-service
```

### Notes
- Create `mongo-secret.yaml` with your credentials before applying (not tracked in git).
- On macOS with Docker driver, use `minikube service` to access the app via localhost tunnel.

