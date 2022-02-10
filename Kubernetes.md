# Kubernetes is ...

Оркестрация контейнеров решает задачи управления жизненным циклом приложения:
- автоматизация развертывания;
- обеспечивает избыточность и доступность контейнеров (минимальное время простоя сервисов);
- масштабирует контейнеры в зависимости от нагрузки;
- выполняет проверку работоспособности и реагирует на сбои.

Kubernetes - инструмент оркестрации контейнеров, отлинчо зарекомендовавщий себя на рынке.

Kubernetes позволяет использовать любые стеки технологий, "все что может быть контейнеризированно, может работать в Kubernetes". Kubernetes не предоставляет CI/CD-интрументов, поэтому их можно выбрать самим.

Развернутый Kubernetes называется кластером. Кластер Kubernetes состоит из:
- Kubernetes Control Plane;
- Kubernetes Nodes.

## Kubernetes Control Plane

Панель управления Kubernetes состоит из модулей, которые принимают решения о работе кластера (например, планирование рабочей нагрузки).

В состав панели упарвления входят контроллеры Kubernetes (kube-controller-manager), которые поддерживают заданное состояние кластера.

## Kubernetes Nodes

Узлы Kubernetes (физические или виртуальные машины) управляются панелью управления и запускают Pod'ы. 

> В облаке узлы создаются провайдером.

Узел Kubernetes состоит из:
- kubelet (общается с сервером Kubernetes API для получения инструкций, стартует containers runtime для запуска Pod'ов);
- kube-proxy (сетевой прокси, позволяющий обмениваться данными модулям на узлах)

## Объекты Kubernetes

Объекты Kubernetes - сущность Kubernetes, которая создается пользователем, а Kubernetes следит за тем чтоб эта сущность постоянно существовала (работала) (пока пользователь ее не остановит).

Объекты Kubernetes:
- Pod
- Namespace
- Deploy
- ConfigMap
- Volume

Объекты состоят их 2 полей:
- *spec* - определяет требуемое состояние для объекта (предоставляется пользователем);
- *status* - определяет фактическое состояние (предоставляется Kubernetes).

> Задача Kubernetes постоянно приводить *status* в соответствие *spec*

### Namespaces

Namespace'ы позволяют разделить физический кластер на несколько виртуальных сред (кластеров).

> Namespace'ы полезны, когда несколько команд или пользователей хотят использовать один и тот же клстер, или когда нужно поддерживать 2 проекта одновременно.

Namespace *kube-system* - это служебное пространство, которое используется Kubernetes (в него пользователю не надо ничего класть).

Объекты находящиеся в одном namespace должны иметь уникальные имена для текущего namespace. Способом группировки объектов являются - *label*.

### Pod

Pod - это наименьшая единица в кластере. По сути, является единственным экземпляром приложения или процессом.

Обычно Pod содержит один контейнер, хотя в некоторых случаях может содержать несколько плотно связанных контейнеров.

Pod позволяет горизонтально масштабировать приложение.

Pod описывается в простом YAML-файле:

```yaml
apiVersion: v1
kind: Pod  # создаваемый объект
metadata:
    name: nginx
spec:
    containers:  # контейнеры, которые будут запущены в Pod
    - name: nginx
        image: nginx:1.7.9  # образ, который будет выполняться
        ports:
        - containerPort: 80
```

> Pod должен иметь хотябы 1 контейнер

### ReplicaSet

ReplicaSet представляет собой группу идентичных блоков (Pod). При помощи ReplicaSet можно горизонтально масштабировать приложение.

YAML-файл ReplicaSet:
```yaml
apiVersion: apps/v1
kind: ReplicaSet  # создаем объект ReplicaSet
metadata:
  name: nginx-replicaset
  labels:
    app: nginx
spec:
  replicas: 3  # количество реплик, работающих в любой момент времени
  selector:  # идентификация модулей
    matchLabels:
      app: nginx
  template:  # описание создаваемого объекта (фактически Pod)
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.7.9
        ports:
        - containerPort: 80
```

`selector` - поле, которое определяет идентификацию модулей (как будут отмечены модули этой ReplicaSet). Эта метка позволяет Kubernetes отслеживать состояние модулей.

Метка в `matchLabels` (`app: nginx`) совпадает с меткой в `lables` template'а (т.е. Pod'а).

> Не рекомендуется создавать ReplicaSet напрямую. Вместо этого лучше создавать Deployment, который "под капотом" реализует ReplicaSet.

### Deployment

Deployment - запускают несколько реплик приложения (создавая ReplicaSet) и предоставляет дополнительные возможности управления поверх них.

Минимальное определение Deployment похоже на ReplicaSet:
```yaml
apiVersion: apps/v1
kind: Deployment  # создаем объект Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.7.9
        ports:
        - containerPort: 80
```

Одной из ключевых функций Deployment - циклическое обновление. Для обновления потребуется новый Deployment (определяющее новый template Pod'а). При обновлении Kubernetes будет масштабировать новый Deployment, до указанного количества реплик, а после уменьшит старый Deployment до нуля.

## Kubernetes CLI (kubectl)

kubectl - инструмент командной строки Kubernetes.

kubectl можно пользоваться в:
- императивном стиле (например: `kubectl run nginx —image nginx`);
- декларативном стиле (с помощью YAML-файлов);

YAML-файл хранит конфигурацию объектов, а с помощью команд kubectl они применяются.

|Команда|Описание|
|-|-|
|`kubectl config get-clasters`|Получить инфо о текущем кластере|
|`kubectl config get-context`|Получить инфо о текущем контексте(это группа параметров доступа, включая кластер, пользователя и пространство имен)|

`kubectl apply -f file.yaml` применит конфигурацию в file.yaml (вне зависимости от того, нужно ли создать эти объекты или обновить их).

|Команда|Описание|
|-|-|
|`kubectl get [kind]`|Получить список одного или нескольких ресурсов|
|`kubectl describe [kind] [name]`|Получить подробное описание о конкретном ресурсе|
|`kubectl delete [kind] [name]`|Удалить конкретном ресурсе|

Пример:
- `kubectl get deployments --namespace kube-system` - получить список deployment'ов в kube-system namespace
- `kubectl describe deployment kube-dns-amd64 --namespace kube-system` - получить описание деплоймента kube-dns-amd64

|Команда|Описание|
|-|-|
|`kubectl expose [kind]/[kind_name]`|Создать IP-адрес, достпуный внутри кластера для ресурса|

# Управление приложением с Kuberbetes

Основные концепции управления приложением:
- ReplicaSet;
- Auto-scaling (автомастабирование);
- Rolling updates (обновления);
- ConfigMaps и Secrets;
- привязки служб.

## ReplicaSet

ReplicaSet позволяет создать заданное количество реплик приложения и поддерживать их количество (перезапускать при сбое).

ReplicaSet создается автоматически при создания Development. 

> Если вызвать `kubectl describe [pod-name]` то в строке *Controlled by* будет отображенно каким ReplicaSet упарвляется данный Pod.

`kubectl scale deploy [deploy_name] --replicas=3` - масштабировать deploy до 3 реплик

## Autoscaling

HPA (Horizontal Pod Autoscaler) - позволяет масштабировать приложение на основе трафика. 

Можно настроить требуемое состояние HPA (CPU или MEM) и Kubernetes будет проверять показатели Pod'ов и мастабировать приложение в соостветствии с ним.

HPA можно создать с помощью CLI:
```
kubectl autoscale deploy [deploy_name] --min=2 --max=5 --cpu-percent=10
```
где:
- `min` и `max` - минимальное и максимальное количество реплик
- `cpu-precent` - пороговое значение загрузки CPU одного Pod

... или с помощью YAML-файла:
```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:  # deploy, который будем скелить
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1  # минимальное кол-во реплик
  maxReplicas: 10  # максимальное кол-во реплик
  targetCPUUtilizationPercentage: 50  # пиковая загрузка CPU Pod'а
```

## RollingUpdate

RollingUpdate - способ автоматизированного и контролируемого развертывания изменений приложений.

RollingUpdate позволяет откатиться в случае проблем с обновлением.

Для подготовки к обновлениям нужно:
- добавить `livenessProbe` и `readinessProbe`

    Проба `livenessProbe` нужна, чтоб обнаружить что приложение поломалось.
    ```yaml
    livenessProbe:
      httpGet:  # используем HTTP GET для пробы
        path: /health
        port: 8000
      initialDelaySeconds: 3  # сколько ждать перед первой пробой
      periodSeconds: 3  # период выполнения пробы
    ```

    Проба `readinessProbe` нужна, чтоб отложить обслуживание трафика приложением. (Если, например, приложению требуется инициализация. Мы не хотим останавливать приложение, но и принимать клиентские запросы.)

    ```yaml
    readinessProbe:
      httpGet:
        path: /greeting
        port: 8000
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 5  # время ожидания пробы
      failureThreshold: 3  # кол-во попыток перед падением пробы
    ```

    >  *подробнее:* https://kubernetes.io/ru/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/

- добавить стратегию в `spec` Development

    ```yaml
    strategy:
    type: RollingUpdate  # стратегия обновления
    rollingUpdate:
      maxSurge: 1  # сколько Pod'ов можно добавлять одновременно
      maxUnavailable: 0  # сколько Pod'ов может быть недоступно во время обновления
    ```

При проблемах в обновленной версии приложения можно откатить:
```
kubectl rollout undo deployment/[deploy_name]
```

## ConfigMaps и Secrets

ConfigMaps и Secrets позволяют хранить переменные окружения (ключ-значения) или конфгурации, которые могут использовать Pod'ы.

ConfigMaps хранят неконфеденциальные данные, Secrets - конфиденциальные.

ConfigMaps может быть создан с помощью:
- строковых литералов;
- файлов с парами key=value;
- YAML-файла с конфигурацией ConfigMap.

ConfigMaps и Secrets применяются к модулю или deployment'у перед запуском.

### Создание ConfigMaps строковым литералом

Создаем ConfigMap
```
kubectl create configmap my-config --from-literal=MESSAGE="hello world from literal"
```

Добавляем в Deployment информацию о созданной переменной:
```yaml
env:
- name: MESSAGE
  valueFrom:
    configMapKeyRef:  # ссылаемся на ConfigMap
      name: my-config  # имя ConfigMap
      key: MESSAGE
```

### Создание ConfigMaps с помощью файла

Создаем файл `my.properties`:
```plane
# my.properties file
MESSAGE=hello world from file
```

И создаем ConfigMaps с указанием этого файла:
```
kubectl create cm my-config --from-file=my.properties
```

### Создание ConfigMaps из YAML-файлов

```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: my-configmap
data:
  MESSAGE: hello world from yaml file
```

### Создание Secret строковым литералом

```
kubectl create secret generic my-secret --from-literal=API_KEY=masdhfeisfeohwejr02uur2
```

> Чтоб увидель Secret из консоли нужно использовать команду `kubectl get secret my-secret -o yaml`

Чтоб использовать переменные окружения из Secrets в Development:

```yaml
env:
- name: API_KEY
  valueFrom:
    secretKeyRef:
      name: my-secret
      key: API_KEY
```

### Создание Secret с помощью монтирования тома

Нужно добавить монтирование тома в Development:
```yaml
volumeMounts:
- name: api-creds
  mountPath: "/etc/api"
  readOnly: true
volumes:
- name: api-creds
  secret:
    secretName: api-creds
```

Секрет будет монтирован в `/etc/api/api-creds`.