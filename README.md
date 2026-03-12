# TP 3 : Orchestration avec Kubernetes

## Installation

```bash
minikube start --driver=docker
kubectl apply -f service-user/Service.yaml
kubectl apply -f service-order/Service.yaml
kubectl apply -f Deployment.yaml
kubectl get pods
minikube tunnel
kubectl get svc
```

## Tester les services

```bash
GET http://<EXTERNAL-IP-service-user>:80/users
GET http://<EXTERNAL-IP-service-order>:80/orders
```