<img width="568" height="99" alt="image" src="https://github.com/user-attachments/assets/c968501e-991b-4e09-891e-412101f7e779" /># Лаб 8. Kubernetes - kustomize


# Задание:

1. Произвести доработку приложения, вынести имя сервера в переменную окружения
2. Добавить оверлейную кастомизацию для запуска приложения flask+redis в prod и dev окружениях.

# Выполнение:

### Установка k3s:

```Bash
curl -sfL https://get.k3s.io | sh -
```

<img width="1001" height="349" alt="image" src="https://github.com/user-attachments/assets/b48315ca-0495-4983-898e-ed3816e12189" />


Чтобы запускать команду kubectl без sudo, выдадим права на чтение конфигурационного файла:

```Bash
sudo chmod 644 /etc/rancher/k3s/k3s.yaml
```

Проверим, что кластер запущен и готов:

```Bash
kubectl get nodes
```

<img width="498" height="60" alt="image" src="https://github.com/user-attachments/assets/02c65e13-e4f3-426a-a0db-8e28444bc9c4" />



### Создание структуры каталогов:

```Bash
mkdir -p kustomize/base/flask_redis
mkdir -p kustomize/dev
mkdir -p kustomize/prod
cp ~/lab6/flask-redis/app.py kustomize/base/flask_redis/
cp ~/lab6/flask-redis/requirements.txt kustomize/base/flask_redis/
cp ~/lab6/flask-redis/Dockerfile kustomize/base/flask_redis/
```


### Запустим сборку образа `flask:v2`:

```Bash
cd kustomize
sudo docker build -t flask:v2 base/flask_redis/
```


### Изменим `app.py`:


```Bash
nano kustomize/base/flask_redis/app.py
```

```Python
import os
import socket
import redis
from flask import Flask, Response
from prometheus_client import Counter, generate_latest, CONTENT_TYPE_LATEST

DB_HOST = os.getenv('REDIS_HOST', 'redis')
MY_ENV = os.getenv('ENV', 'unknown')

app = Flask(__name__)
cache = redis.Redis(host=DB_HOST, port=6379)

VISITS_COUNTER = Counter('flask_site_visits_total', 'Total number of site visits')

def get_hit_count():
    retries = 5
    while True:
        try:
            return cache.incr('hits')
        except redis.exceptions.ConnectionError as exc:
            if retries == 0:
                raise exc
            retries -= 1
            time.sleep(0.5)

@app.route('/')
def hello():
    count = get_hit_count()
    VISITS_COUNTER.inc()
    return 'Hello World! I have been seen {} times. My name is: {} My env: {}\n'.format(count, socket.gethostname(), MY_ENV)

@app.route('/metrics')
def metrics():
    return Response(generate_latest(), mimetype=CONTENT_TYPE_LATEST)

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Запустим сборку ещё раз:

```Bash
sudo docker build -t flask:v2 base/flask_redis/
```

<img width="776" height="537" alt="image" src="https://github.com/user-attachments/assets/e5fe20dc-5e5b-4b72-8f10-25aaf4729cd8" />



### Импортируем собранный образ внутрь K3s:

```Bash
sudo docker save flask:v2 | sudo k3s ctr -n k8s.io images import -
```

<img width="932" height="100" alt="image" src="https://github.com/user-attachments/assets/54bec98b-3513-4682-a265-2da57ba93405" />



### Установка `kompose`:

```Bash
sudo snap install kompose
```


### Подготовка базовых манифестов:

```Bash
cd ~/lab8/kustomize/base
touch redis.yml
touch redis-service.yml
touch flask.yml
touch flask-service.yml
```

### Создаем деплоймент для Redis (`redis.yml`):

```YAML
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:alpine
          ports:
            - containerPort: 6379
```


### Создадим сервис для Redis (`redis-service.yml`):

```YAML
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
```


### Создадим деплоймент для Flask (`flask.yml`):

```YAML
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: flask-app
  template:
    metadata:
      labels:
        app: flask-app
    spec:
      containers:
        - name: flask
          image: flask:v2
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 5000
```


### Создадим сервис для Flask (`flask-service.yml`):

```YAML
apiVersion: v1
kind: Service
metadata:
  name: service-devops
  labels:
    app: flask-app
    svc: flask-front
spec:
  type: LoadBalancer
  selector:
    app: flask-app
  ports:
    - name: flask-port
      port: 12345
      targetPort: 5000
  externalIPs:
    - 10.0.2.4
```


### Создадим базовую кастомизацию `base/kustomization.yaml`:

```Bash
nano kustomization.yaml
```

Объединим все 4 базовых ресурса и наложим на них общий лейбл `app: devops-course-2026`

```YAML
labels:
  - includeSelectors: true
    pairs:
      app: 'devops-course-2026'

resources:
  - flask-service.yml
  - flask.yml
  - redis-service.yml
  - redis.yml
```


### Настройка DEV окружения:

```Bash
cd ../dev
nano kustomization.yaml
```

Указываем на базовые ресурсы, добавляем префикс `dev-`, лейбл `environment: dev` и подключаем два патча:

```YAML
resources:
  - ../base

namePrefix: dev-

labels:
  - includeSelectors: true
    pairs:
      environment: dev

patches:
  - path: service-patch.yaml
    target:
      labelSelector: 'svc=flask-front'
  - path: deployment-patch.yaml
```


#### Создадим патч изменения порта `service-patch.yaml`:

```Bash
nano service-patch.yaml
```

```YAML
- op: replace
  path: /spec/ports/0/port
  value: 54321
```


#### Создадим патч деплоя `deployment-patch.yaml`:

Он увеличит количество реплик Flask до **2** и передаст переменные окружения, чтобы `dev-`версия Flask подключалась к базе данных `dev-redis`

```Bash
nano deployment-patch.yaml
```

```YAML
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: flask
          env:
            - name: REDIS_HOST
              value: 'dev-redis'
            - name: ENV
              value: 'DEVELOPMENT'
```


### Настроим PROD окружение:

```Bash
cd ../prod
```


#### Создаем файл `kustomization.yaml` для `prod`:

Добавляем префикс `prod-`, лейбл `environment: prod` и подключаем патч на переменные окружения:

```YAML
resources:
  - ../base

namePrefix: prod-

labels:
  - includeSelectors: true
    pairs:
      environment: prod

patches:
  - path: deployment-patch.yaml
```


#### Создадим патч деплоя `deployment-patch.yaml`:

Передадим переменные окружения для подключения к продакшн-базе `prod-redis`. Количество реплик останется стандартным (1)

```Bash
nano deployment-patch.yaml
```

```YAML
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  template:
    spec:
      containers:
        - name: flask
          env:
            - name: REDIS_HOST
              value: 'prod-redis'
            - name: ENV
              value: 'PRODUCTION'
```


# Запуск и проверка:

```Bash
cd ~/lab8/kustomize
```


### Проверяем сборку манифестов без деплоя в кластер:

```Bash
kubectl kustomize dev
kubectl kustomize prod
```


### Развернём оба окружения параллельно в K3s-кластере:

```Bash
kubectl apply -k dev/
kubectl apply -k prod/
```


### Проверим запущенные поды и сервисы:

```Bash
kubectl get pods
kubectl get services
```


Сделаем запросы к обоим сервисам.
В K3s встроен балансировщик, сервисы будут доступны напрямую по внешнему IP-адресу Ubuntu (10.0.2.4):


```Bash
cd ~/lab8
cp -r ~/lab6/prometheus-grafana/ ~/lab8/
cd prometheus-grafana
mv docker-compose.yml docker-compose.yml.bak # резервная копию рабочего docker-compose.yml
nano docker-compose.yml # Создадим временный файл конфигурации
```

### `docker-compose.yml`:

```YAML
version: '3'

services:
  blackbox:
    image: prom/blackbox-exporter:latest
    ports:
      - "9115:9115"

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
```

### Запустим конвертацию в чарт:

```Bash
kompose convert --chart
```

<img width="1065" height="212" alt="image" src="https://github.com/user-attachments/assets/3dfd7a7f-4642-4b6e-bde6-30b7304f87cd" />



### Переименуем созданную папку `compose` в `promgra`:

```Bash
mv docker-compose promgra
```


### Восстановим оригинальный `docker-compose.yml`:

```Bash
mv docker-compose.yml.bak docker-compose.yml
```


### Отредактируем `Chart.yaml`, чтобы указать там новое имя чарта `name: promgra`:

```Bash
nano promgra/Chart.yaml
```


### Настроим сервис Grafana под шаблонизацию:

```Bash
nano promgra/templates/grafana-service.yaml
```

```YAML
apiVersion: v1
kind: Service
metadata:
  annotations:
    kompose.cmd: /snap/kompose/19/kompose-linux-amd64 convert --chart
    kompose.version: 1.21.0 (992df58d8)
  creationTimestamp: null
  labels:
    io.kompose.service: grafana
  name: grafana
spec:
  type: LoadBalancer
  ports:
    - name: "3000"
      port: {{ .Values.EXTERNAL_PORT }}
      targetPort: 3000
  externalIPs:
    - {{ .Values.EXTERNAL_IP }}
  selector:
    io.kompose.service: grafana
status:
  loadBalancer: {}
```


### Создадим файл настроек по умолчанию `values.yaml`:

```Bash
nano promgra/values.yaml
```

```YAML
EXTERNAL_IP: 10.0.2.4
EXTERNAL_PORT: 3113
GF_ADMIN_PASSWORD: HiGrafana
```


### Проверим чарт на ошибки:

```Bash
helm lint promgra
helm template promgra ./promgra/
```

<img width="568" height="99" alt="image" src="https://github.com/user-attachments/assets/f4e66d2e-fe4b-4c60-90d3-2afd192a7c3d" />



### Упаковываем и устанавливаем релиз в кластер:

1. Упакуем папку `promgra` в архив:

```Bash
helm package promgra
```

<img width="928" height="41" alt="image" src="https://github.com/user-attachments/assets/21cea578-2884-4f5e-a416-b21b392c8882" />



2. Установим релиз под именем `promgra` из этого архива

```Bash
sudo chmod 644 /etc/rancher/k3s/k3s.yaml # Выдача прав пользователю на чтение файла конфигурации K3s
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml # Путь к конфигурационному файлу для текущего терминала
echo "export KUBECONFIG=/etc/rancher/k3s/k3s.yaml" >> ~/.bashrc # Записывает переменную в файл автозапуска профиля .bashrc
helm install promgra ./promgra-0.1.0.tgz
helm list
```

<img width="1255" height="175" alt="image" src="https://github.com/user-attachments/assets/44070f8b-3549-41ad-9e44-f938eec78a48" />

<img width="1121" height="64" alt="image" src="https://github.com/user-attachments/assets/e0b1775f-7d12-4516-abe9-e401fa165bff" />


# Проверим статус запуска подов и сервисов:

```Bash
kubectl get pods
kubectl get services
```

<img width="603" height="196" alt="image" src="https://github.com/user-attachments/assets/956e9627-ea8a-447b-960a-53d6f867f55b" />

<img width="877" height="197" alt="image" src="https://github.com/user-attachments/assets/2a00bdae-1494-4dfc-9aec-46df1f9ccc81" />

<img width="918" height="81" alt="image" src="https://github.com/user-attachments/assets/dcddcc10-8fe3-4793-9185-0df5742f0ea2" />

<img width="539" height="766" alt="image" src="https://github.com/user-attachments/assets/b4327660-5f6a-48e8-ab55-541698495975" />


### Проброс порта:

<img width="641" height="198" alt="image" src="https://github.com/user-attachments/assets/3a3ae90e-d675-436f-a390-4142f032fccb" />

<img width="644" height="278" alt="image" src="https://github.com/user-attachments/assets/10b5cc43-4eff-4e55-8360-3a04cdb58347" />
