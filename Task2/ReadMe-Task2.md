## Часть 1 - HPA по памяти.
1. Разворачиваем minikube

```bash
minikube start  --cpus 4 --memory 8192
minikube addons enable metrics-server
minikube addons enable ingress
minikube tunnel
```

2. Разворачиваем deplyment и hpa. Также понадобился ingress.

```bash
kubectl apply -f Deployment.yaml
kubectl apply -f hpa.yaml
kubectl apply -f ingress.yaml
```

3. Создание нагрузки
Запускаем locust из папки, где лежит locustfile.py

4. Результаты

Cм. screenshots:
![Логи](Logs_hpa.png)
и
![Дашбоард](Dashboard.png)


## Часть 2 - HPA по RPS

1. Развертываем minikube
см. часть 1

2. Kubernetes
Используем hpa_custom.yaml вместо hpa.yaml:

```bash
kubectl apply -f Deployment.yaml
kubectl apply -f hpa_custom.yaml
kubectl apply -f ingress.yaml
```

3. Установка prometeus-operator

```bash
  helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
  helm repo update
  helm install prometheus-operator prometheus-community/kube-prometheus-stack
```

4. Установка Prometeus adapter c параметрами из локального файла values.yaml.

```bash
  helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
  helm install my-prometheus-adapter prometheus-community/prometheus-adapter -f values.yaml
```


5. Результаты

Cм. screenshots:
![Логи](Logs_hpa_RPS.png)
и
![График](Prometheus_RPS.png)

