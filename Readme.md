# Техническое Задание: Агрегатор фильмов с автопереводом и Live-комментариями

## 1. Цель проекта
Разработать высоконагруженную систему для просмотра информации о фильмах и обсуждения их в реальном времени. Ключевая особенность — автоматическая локализация контента (описания, сюжеты) с английского языка (IMDb) на выбранный пользователем язык "на лету" с использованием локальной нейросети и асинхронной архитектуры.

Цель обучения: Практическое освоение связки .NET + Microservices Architecture + Message Brokers + TDD.

## 2. Стек технологий

### Backend & Infrastructure
*   **Платформа**: .NET 8/9
*   **Архитектура**: Minimal API + Worker Services
*   **База данных**: PostgreSQL (хранение сущностей и JSONB документов)
*   **ORM**: Dapper (для высокопроизводительного чтения/записи)
*   **Message Broker**: RabbitMQ (асинхронная связь API <-> Worker)
*   **Caching**: Redis (кеширование популярных фильмов, SignalR Backplane)
*   **AI Translation**: LibreTranslate (в Docker контейнере)
*   **Real-time**: SignalR (уведомления и чат)

### Frontend
*   **Framework**: Angular 16+ (Standalone Components, Signals)
*   **Styling**: Tailwind CSS
*   **State Management**: RxJS + Signals

### DevOps
*   **Containerization**: Docker, Docker Compose
*   **Testing**: xUnit, Microsoft.AspNetCore.Mvc.Testing (Integration Tests)

---

## 3. Архитектура системы (Docker Services)

Система состоит из 5 ключевых контейнеров, описанных в `docker-compose.yml`:

1.  **`app-api`**:
    *   Публичный REST API.
    *   Обработка запросов от Frontend.
    *   Чтение из Redis/Postgres.
    *   Отправка задач в RabbitMQ.
    *   SignalR Hub.
2.  **`app-worker`**:
    *   Фоновый процессинг.
    *   Чтение очереди `translation_tasks` из RabbitMQ.
    *   HTTP-запросы к контейнеру `translator`.
    *   Запись переводов в Postgres.
3.  **`translator`**:
    *   LibreTranslate API.
    *   Выполняет ML-перевод текста.
4.  **`postgres`**:
    *   Хранение данных (Movies, Comments).
5.  **`redis`**:
    *   Кеш "горячих" данных.
    *   Счетчики просмотров (Sorted Set).
    *   Очередь сообщений SignalR.

---

## 4. Функциональные требования

### 4.1. Модуль Фильмов (Movies)
*   **Импорт по ID (Admin/System)**:
    *   Метод `POST /api/admin/import/{imdbId}`.
    *   Загрузка данных из внешнего IMDb API.
    *   Сохранение "сырой" английской версии в БД.
    *   Автоматическая постановка задачи на перевод в RabbitMQ.
*   **Просмотр (User)**:
    *   Метод `GET /api/movies/{id}?lang={code}`.
    *   Логика: `Redis` -> `DB (Local)` -> `IMDb (External)`.
    *   Если перевода нет, отдается английская версия, а задача на перевод отправляется в фон.
*   **Умное кеширование**:
    *   Хранение Топ-1000 популярных фильмов в Redis.
    *   Вытеснение редко просматриваемых фильмов (Eviction Policy).

### 4.2. Модуль Автоперевода (Worker)
*   Слушает очередь RabbitMQ.
*   При получении задачи переводит поля `Title`, `Plot`, `Description` через LibreTranslate.
*   Обновляет JSONB поле `Translations` в таблице `Movies`.
*   Отправляет уведомление `MovieUpdated` через SignalR.

### 4.3. Модуль Комментариев (Comments)
*   **Написание**:
    *   Пользователь отправляет комментарий.
    *   API сохраняет во временный буфер или сразу отправляет в RabbitMQ (для сглаживания пиков).
    *   Ответ пользователю — мгновенный (202 Accepted).
*   **Live-Update**:
    *   Все пользователи на странице фильма видят новые комментарии без перезагрузки (SignalR).

---

## 5. Структура Базы Данных (PostgreSQL)

### Таблица `Movies`
| Column | Type | Description |
| :--- | :--- | :--- |
| `Id` | `text` | PK, IMDb ID (e.g., tt0133093) |
| `OriginalData` | `jsonb` | Полный ответ от IMDb API |
| `Translations` | `jsonb` | Локализованные версии `{"ru": {...}, "es": {...}}` |
| `ViewCount` | `bigint` | Общее количество просмотров |
| `LastUpdated` | `timestamp` | Дата последнего обновления |

### Таблица `Comments`
| Column | Type | Description |
| :--- | :--- | :--- |
| `Id` | `uuid` | PK |
| `MovieId` | `text` | FK к Movies |
| `UserId` | `text` | Имя/ID автора |
| `Text` | `text` | Текст комментария |
| `CreatedAt` | `timestamp` | Дата создания |

---

## 6. План разработки (Roadmap)

1.  **Инфраструктура**:
    *   Настроить `docker-compose.yml` (Postgres, Redis, RabbitMQ, LibreTranslate).
    *   Проверить доступность портов.
2.  **Backend Core (TDD Start)**:
    *   Создать Solution.
    *   Написать интеграционный тест: `ImportMovie_Should_SaveToDb_And_PublishTask`.
    *   Реализовать `IMDbService`, `MovieRepository` (Dapper).
3.  **Messaging & Worker**:
    *   Реализовать `RabbitMqProducer` в API.
    *   Реализовать `TranslationConsumer` в Worker Service.
    *   Настроить связь с LibreTranslate.
4.  **API Endpoints**:
    *   Реализовать Minimal API endpoints (`/import`, `/movies`, `/comments`).
    *   Подключить Redis Cache.
5.  **Frontend**:
    *   Инициализация Angular проекта + Tailwind.
    *   Сервис `MovieService` с интерцептором языка (`?lang=ru`).
    *   SignalR клиент для обновлений.
