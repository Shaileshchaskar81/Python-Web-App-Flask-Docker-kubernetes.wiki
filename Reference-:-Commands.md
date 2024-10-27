Build Image --

docker build -t flask-k8s-app:latest .

Tag Build Image and Push Image --

docker tag flask-k8s-app:latest atharvakhedekar/flask-k8s-app:latest
docker push atharvakhedekar/flask-k8s-app:latest

Deploy App --
kubectl apply -f flask-deployment.yaml

Deploy Service --
kubectl apply -f flask-service.yaml

Confirm all deployments and services is up and running  --
kubectl get all

Delete Deployment, Service and pod --
kubectl delete deployment.apps/flask-deployment
kubectl delete service/flask-service
kubectl delete pod/flask-deployment-6494b66876-kgspq