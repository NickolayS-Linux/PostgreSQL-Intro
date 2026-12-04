Домашнее задание

Установлено: на хостовую машину Ubuntu 24.04.

PostgreSQL в Minikube

**Цель:**

**развернуть PostgreSQL в локальном Kubernetes-кластере Minikube, обеспечить её доступность и масштабируемость;**

Запустим minikube

<img width="921" height="234" alt="изображение" src="https://github.com/user-attachments/assets/8a98d3e1-8793-46e3-95f5-36529cea51df" />

Проверbv работоспособность кластера:

kubectl get nodes

<img width="921" height="59" alt="изображение" src="https://github.com/user-attachments/assets/51a6e9a1-a8a0-46da-9c8d-ac1124257844" />

Создание пространства имен (namespace)

Хорошей практикой будет выделить отдельный namespace для базы:

kubectl create namespace postgres

<img width="921" height="59" alt="изображение" src="https://github.com/user-attachments/assets/e93efce7-06b5-487e-a7a7-78d5031443d7" />

Деплой PostgreSQL с использованием StatefulSet
Почему StatefulSet, а не Deployment?

StatefulSet — это контроллер, который предоставляет уникальные, постоянные идентификаторы для каждого экземпляра пода. 
Именно это важно для баз данных: каждый инстанс должен быть связан с своим Volume, чтобы сохранить данные даже после пересоздания пода.

Описание компонентов

Для запуска вам потребуется создать следующие объекты:

    ConfigMap — базовая конфигурация PostgreSQL
    Secret — безопасное хранение паролей
    PersistentVolumeClaim (PVC) — подключение внешнего хранилища
    StatefulSet — сам PostgreSQL сервер
    Service — доступ к базе данных извне или из других подов

Рассмотрим эти этапы подробно.

Создание Secret для пароля

Хорошим стилем считается не хранить пароли в открытом виде в манифестах. Вот так можно создать секрет:

kubectl create secret generic postgres-secret --from-literal=POSTGRES_PASSWORD=Ghbdtn_190 -n postgres

<img width="921" height="76" alt="изображение" src="https://github.com/user-attachments/assets/5ace5e4a-449e-4946-95a1-078fa0f19061" />

PersistentVolume и PersistentVolumeClaim

В production-кластерах Kubernetes обычно использует динамическое выделение PV. Пример PVC:

<img width="921" height="236" alt="изображение" src="https://github.com/user-attachments/assets/eb8bb7b1-fe1a-4cfc-936e-6c9d5afb51d2" />

Конфигурация StatefulSet для PostgreSQL

Вот пример конфигурации StatefulSet:

<img width="921" height="724" alt="изображение" src="https://github.com/user-attachments/assets/ac4c3e4f-c7bd-405a-b04e-597ea83cf4e9" />

В этом примере:

    Контейнер получает пароль из секретного хранилища
    Данные монтируются в отдельный том, чтобы сохранялись между рестартами

Создание Service для PostgreSQL

Чтобы другие приложения могли обращаться к базе, создаbv соответствующий сервис:

<img width="921" height="236" alt="изображение" src="https://github.com/user-attachments/assets/f9ba3b6b-c3b8-4ede-80f2-754497e8d252" />

Применение манифестов

Объединю наши манифесты в одну директорию и примению их командой:

Применение манифестов

<img width="921" height="93" alt="изображение" src="https://github.com/user-attachments/assets/ef192332-c126-4ef2-a5cb-1d5b6be7ca66" />

Проверка работы кластера

Теперь давайте посмотрим, что происходит при запуске:

<img width="921" height="75" alt="изображение" src="https://github.com/user-attachments/assets/20b83310-8610-4eb2-90c5-9511ae9e3feb" />

<img width="1109" height="75" alt="изображение" src="https://github.com/user-attachments/assets/04afd3be-ef47-47ca-b7bc-91384e23c9c9" />

Подключение к базе изнутри кластера

Давайте проверим, что база доступна:

<img width="1557" height="346" alt="изображение" src="https://github.com/user-attachments/assets/41ce1bb4-7a74-46f9-b390-87cc9332e973" />

<img width="1557" height="128" alt="изображение" src="https://github.com/user-attachments/assets/f44f97ff-a27f-4813-b09d-6d4c16084343" />

<img width="1557" height="97" alt="изображение" src="https://github.com/user-attachments/assets/579f9515-e00d-4ef1-b047-1322fbdab7f1" />

Мы попали в консоль psql внутри кластера

ДЗ выполнено

