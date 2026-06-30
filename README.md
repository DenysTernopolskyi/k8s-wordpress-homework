## Environment
- Ubuntu 26.04 (VM, ARM64)
- Docker
- minikube v1.38.1
- kubectl v1.36.2
- Helm v3.21.2

## Steps

1. Install Docker, kubectl, minikube, Helm
2. Start minikube cluster:
minikube start --driver=docker --cpus=2 --memory=3072
3. Add Bitnami Helm repo:
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
4. Create namespace:
kubectl create namespace wordpress
5. Install WordPress using Helm:
helm install my-wordpress bitnami/wordpress 
--namespace wordpress 
-f values.yaml
6. Verify pods are running:
kubectl get pods -n wordpress
7. Access the application:
kubectl port-forward -n wordpress svc/my-wordpress 8081:80
   Then open: http://localhost:8081

## Result
WordPress was successfully deployed and is accessible, showing the default "Hello world!" post.

Admin panel: http://localhost:8081/wp-admin
- Username: admin
- Password: admin123
EOF
