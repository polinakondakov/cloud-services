Используемые технологии
Python 3.12
FastAPI
Docker
Kubernetes
Minikube
kubectl

minikube start --driver=docker - запуск Kubernetes

docker build -t service-a:1.0 ./service-a - сборка Docker образа
docker build -t service-b:1.0 ./service-b - сборка Docker образа

minikube image load service-a:1.0 - загрузка образа в minikube
minikube image load service-b:1.0 - загрузка образа в minikube

kubectl apply -f kubernetes/deployment-a.yaml - создание Deployment
kubectl apply -f kubernetes/deployment-b.yaml - создание Deployment

kubectl apply -f kubernetes/service-a.yaml - создание Service
kubectl apply -f kubernetes/service-b.yaml - создание Service

minikube service service-a --url - получение URL приложения
minikube service service-b --url - получение URL приложения

**Использованные команды Kubectl**

1. kubectl get deployments - просмотр Deployment
2. kubectl get pods - просмотр Pod
3. kubectl get services - просмотр Service
4. kubectl get nodes - просмотр узлов
5. kubectl apply -f - создание и обновление ресурсов из YAML
6. kubectl describe pods - подробная информация о Pod
7. kubectl describe deployment - подробная информация о Deployment
8. kubectl logs - просмотр логов приложения
9. kubectl scale - изменение количества реплик приложения
10. kubectl scale deployment service-a --replicas=3 - увеличить количество реплик сервиса А до трёх, после выполнения команды Kubernetes запустил три Pod
