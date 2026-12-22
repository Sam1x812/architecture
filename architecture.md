# Архитектура сервиса (C4)

## 1. Краткое описание системы

**Система:** Tasks Management System (сервис управления задачами).  
Система позволяет пользователю создавать задачи, просматривать список, обновлять статус/текст и удалять задачи через API. Данные хранятся в PostgreSQL, а часто запрашиваемые данные (список задач, задача по id) кэшируются в Redis для снижения нагрузки на базу.

**Для кого:** пользователь (студент/сотрудник), который ведёт список задач через веб-клиент, мобильное приложение или Postman/curl.

## 2. Основной пользовательский сценарий

Пользователь создаёт новую задачу и затем запрашивает список задач:
1. Клиент отправляет `POST /tasks` через API Gateway.
2. API Gateway перенаправляет запрос в Tasks API Service.
3. Tasks API Service сохраняет задачу в PostgreSQL.
4. При `GET /tasks` сервис сначала проверяет Redis cache; при промахе читает из PostgreSQL, возвращает ответ и обновляет кэш.

## 3. C4 Level 1 — Context

**Участники:**
- **User (Task Manager)** — создаёт и отслеживает задачи.
- **Tasks Management System** — система управления задачами (наш сервис).
- **External Client (Postman/Web UI)** — средство, через которое пользователь обращается к системе.

**Взаимодействия:**
- User -> External Client: работает с задачами.
- External Client -> Tasks Management System: HTTP/JSON запросы (CRUD).

## 4. C4 Level 2 — Container

**Контейнеры:**
- **Client (Web/Mobile/Postman)** — интерфейс пользователя.
- **API Gateway / Load Balancer** — единая точка входа, маршрутизация запросов к API.
- **Tasks API Service (.NET)** — бизнес-логика и CRUD API.
- **PostgreSQL (DB)** — основное хранилище задач.
- **Redis (Cache)** — кэш часто запрашиваемых данных.

**Взаимодействия:**
- Client -> API Gateway / Load Balancer: HTTPS/HTTP запросы.
- API Gateway / Load Balancer -> Tasks API Service: проксирование HTTP-запросов.
- Tasks API Service -> PostgreSQL: чтение/запись задач (SQL).
- Tasks API Service -> Redis: чтение/запись кэша (GET/SET/DEL).

## 5. C4 Level 3 — Component (внутри Tasks API Service)

**Компоненты:**
- **Tasks Controller / Endpoints** — принимает HTTP-запросы, валидирует входные данные.
- **Task Service** — бизнес-логика (создание, обновление, удаление, работа с кэшем).
- **Task Repository** — доступ к данным PostgreSQL (CRUD через EF Core/DbContext).
- **Cache Adapter** — работа с Redis (получение/сохранение/инвалидация кэша).
- **DTO/Validation** — модели запросов/ответов и проверка данных.

**Взаимодействия:**
- Tasks Controller / Endpoints -> Task Service: вызов бизнес-операций.
- Task Service -> Task Repository: операции с задачами.
- Task Service -> Cache Adapter: проверка/обновление/очистка кэша.
- Task Repository -> PostgreSQL: SQL-запросы.
- Cache Adapter -> Redis: cache get/set/invalidate.

## 6. Почему выбран Redis (дополнительный компонент)

Выбран **Redis cache**, потому что для сервиса задач типичны частые повторяющиеся запросы на чтение (`GET /tasks`, `GET /tasks/{id}`), а сами данные меняются не слишком часто. Redis:
- уменьшает нагрузку на PostgreSQL;
- ускоряет ответы API на повторных запросах;
- просто интегрируется в Docker Compose как отдельный сервис;
- позволяет инвалидировать кэш при создании/обновлении/удалении задачи.

Альтернативы (queue, file/object storage) для этого сценария менее подходят: очередь нужна для асинхронных фоновых задач, а object storage — для файлов/медиа, которых в сервисе задач нет.
