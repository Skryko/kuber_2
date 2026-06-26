Понял. Вот более человеческий вариант: проще, спокойнее, без ощущения “методички от робота”. Скриншоты оставил как места для вставки.

# Домашнее задание по Kubernetes
В этой работе я запускал приложения в Kubernetes через `Deployment`, настраивал доступ к ним через `Service`, масштабировал количество реплик и проверял работу `initContainer`.
Работа выполнялась в Minikube.
---
## Структура репозитория
```text
.
├── README.md
└── manifests
    ├── task1-deployment.yaml
    ├── task1-service.yaml
    ├── task1-test-pod.yaml
    ├── task2-deployment.yaml
    └── task2-service.yaml

⸻

Задание 1. Deployment из двух контейнеров и доступ через Service

Что нужно было сделать

В первом задании нужно было создать Deployment, в котором один Pod содержит два контейнера:

* nginx;
* multitool.

После запуска нужно было увеличить количество реплик до двух, создать Service и проверить, что из другого Pod можно обратиться к приложению через curl.

⸻

Манифесты

* Deployment nginx + multitool⁠￼
* Service для приложения⁠￼
* Pod для проверки curl⁠￼

⸻

Создание Deployment

Сначала я создал Deployment:

kubectl apply -f manifests/task1-deployment.yaml

Проверил, что Pod запустился:

kubectl get pods -o wide

На этом этапе была запущена одна реплика приложения.

Скриншот:

Вставить скриншот вывода `kubectl get pods -o wide` до масштабирования.

⸻

Ошибка с двумя контейнерами в одном Pod

В этом задании есть важный момент: оба контейнера находятся внутри одного Pod.

Контейнеры внутри одного Pod используют общую сеть. Это значит, что они имеют один общий IP-адрес и не могут одновременно слушать один и тот же порт.

nginx по умолчанию использует порт 80.

У multitool тоже может быть занят порт 80, поэтому появляется конфликт портов.

Чтобы это исправить, для контейнера multitool были указаны другие порты:

env:
  - name: HTTP_PORT
    value: "8080"
  - name: HTTPS_PORT
    value: "11443"

После этого схема стала такой:

nginx     -> 80
multitool -> 8080

После исправления оба контейнера в Pod успешно запустились.

⸻

Масштабирование приложения

После запуска одной реплики я увеличил количество реплик до двух:

kubectl scale deployment nginx-multitool --replicas=2

Проверил результат:

kubectl get pods -o wide

В выводе видно, что появились две реплики приложения:

nginx-multitool-...   2/2   Running
nginx-multitool-...   2/2   Running

Значение 2/2 показывает, что в каждом Pod работают оба контейнера: nginx и multitool.

Скриншот:

Вставить скриншот вывода `kubectl get pods -o wide` после масштабирования.

⸻

Создание Service

Чтобы обращаться к приложению не напрямую по IP Pod, а через постоянное имя, я создал Service.

kubectl apply -f manifests/task1-service.yaml

Проверил Service:

kubectl get svc

Скриншот:

Вставить скриншот вывода `kubectl get svc`.

Service ищет нужные Pod по меткам.

В Service указан selector:

selector:
  app: nginx-multitool

У Pod, которые создает Deployment, есть такая же метка:

labels:
  app: nginx-multitool

За счет этого Service понимает, на какие Pod нужно отправлять трафик.

⸻

Проверка доступа из другого Pod

Для проверки я создал отдельный Pod с multitool:

kubectl apply -f manifests/task1-test-pod.yaml

Проверил, что он запущен:

kubectl get pods

После этого из тестового Pod выполнил запрос к Service:

kubectl exec multitool-test -- curl http://nginx-multitool-service

В ответ пришла стандартная страница nginx:

Welcome to nginx!

Скриншот:

Вставить скриншот вывода команды `kubectl exec multitool-test -- curl http://nginx-multitool-service`.

Это подтверждает, что доступ из одного Pod к приложению в других Pod через Service работает.

⸻

Задание 2. Запуск nginx только после появления Service

Что нужно было сделать

Во втором задании нужно было создать Deployment с nginx, но сделать так, чтобы основной контейнер nginx не запускался сразу.

Он должен был стартовать только после того, как появится нужный Service.

Для этого использовался initContainer на базе busybox.

⸻

Манифесты

* Deployment nginx с initContainer⁠￼
* Service для nginx⁠￼

⸻

Как работает initContainer

initContainer запускается перед основным контейнером.

Пока initContainer не завершится успешно, основной контейнер не стартует.

В этом задании initContainer проверяет, доступен ли Service:

nginx-init-service.default.svc.cluster.local

Пока Service не найден, initContainer продолжает ждать.

Когда Service появляется, initContainer завершается, и после этого запускается основной контейнер nginx.

⸻

Создание Deployment без Service

Сначала я создал только Deployment:

kubectl apply -f manifests/task2-deployment.yaml

После этого проверил состояние Pod:

kubectl get pods

Pod находился в состоянии:

nginx-init-...   0/1   Init:0/1

Скриншот:

Вставить скриншот вывода `kubectl get pods`, где видно состояние `Init:0/1`.

Такое состояние означает, что основной контейнер nginx еще не запущен. Сначала должен успешно выполниться initContainer.

⸻

Проверка логов initContainer

Я посмотрел логи initContainer:

kubectl logs nginx-init-... -c wait-for-service

В логах было видно, что Service уже находится по полному DNS-имени:

Name:   nginx-init-service.default.svc.cluster.local
Address: 10.110.43.115

Но при проверке короткого имени nginx-init-service утилита nslookup из busybox дополнительно проверяла другие варианты имени и возвращала NXDOMAIN.

Из-за этого initContainer продолжал ждать, хотя Service уже был создан.

Скриншот:

Вставить скриншот логов initContainer до исправления.

⸻

Исправление проверки Service

Чтобы проверка работала корректно, я указал полное DNS-имя Service:

nginx-init-service.default.svc.cluster.local

Фрагмент из манифеста:

command:
  - sh
  - -c
  - |
    until nslookup nginx-init-service.default.svc.cluster.local; do
      echo "Waiting for nginx-init-service..."
      sleep 2
    done
    echo "Service nginx-init-service is available"

После изменения манифеста я применил его повторно:

kubectl apply -f manifests/task2-deployment.yaml

Чтобы Pod пересоздался уже с новой командой initContainer, был выполнен restart Deployment:

kubectl rollout restart deployment nginx-init

⸻

Создание Service

Service был создан командой:

kubectl apply -f manifests/task2-service.yaml

Проверил его наличие:

kubectl get svc

⸻

Проверка состояния после исправления

После создания Service и исправления DNS-проверки Pod перешел в состояние Running.

kubectl get pods

Ожидаемое состояние:

nginx-init-...   1/1   Running

Скриншот:

Вставить скриншот вывода `kubectl get pods`, где видно состояние `1/1 Running`.

Состояние 1/1 Running означает, что initContainer успешно завершился, а основной контейнер nginx запустился.

⸻

Логи после успешного запуска

Дополнительно я проверил логи initContainer:

kubectl logs -l app=nginx-init -c wait-for-service

В логах видно, что Service найден:

Name:   nginx-init-service.default.svc.cluster.local
Address: 10.110.43.115
Service nginx-init-service is available

Скриншот:

Вставить скриншот логов initContainer после успешного запуска.

⸻

Итог

В результате работы были выполнены оба задания.

В первом задании я создал Deployment с двумя контейнерами в одном Pod, исправил конфликт портов, увеличил количество реплик до двух и проверил доступ к приложению через Service из отдельного Pod.

Во втором задании я настроил запуск nginx через initContainer. Основной контейнер не стартовал до выполнения условия. После создания Service и корректной проверки DNS initContainer завершился, и nginx успешно запустился.

В ходе работы были отработаны основные механизмы Kubernetes:

* создание Deployment;
* масштабирование реплик;
* работа с несколькими контейнерами в одном Pod;
* связь labels и selectors;
* создание Service;
* проверка доступа между Pod;
* использование initContainer для проверки условий перед запуском основного контейнера.

