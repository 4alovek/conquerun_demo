# Conquerun

> Геолокационное fitness-приложение с механикой захвата территории — микс **Strava × Pokémon GO / Ingress**.
> Пользователь записывает GPS-трек пробежки / прогулки / велозаезда, а сервер «закрашивает» за ним
> гексагоны **H3** на карте по правилу «последний прошедший владеет клеткой».

🔗 **Живое демо API (Swagger):** https://conquerun.ru/docs
*(MVP-бэкенд развёрнут в Docker; можно зарегистрироваться, отправить трек и получить захваченные клетки)*

---

## ✨ Что это и зачем

Главная цель — мотивировать людей больше двигаться через игровые механики. Это не клон Strava:
реальные перемещения превращаются в борьбу за территорию на общей карте мира.

---

## 🧱 Стек

| Слой | Технологии |
|---|---|
| **Backend** | Python 3.13, FastAPI (async), SQLAlchemy 2 (async / asyncpg), Alembic, Pydantic v2 |
| **Гео / данные** | PostgreSQL + **PostGIS**, **H3** (hexagonal grid, res 10 ≈ 66 м) |
| **Auth** | JWT (access + refresh), Argon2 (pwdlib) |
| **Mobile** | React Native (Expo dev build), TypeScript, MapLibre + OSM, h3-js, expo-location, expo-task-manager, expo-sqlite, TanStack Query |
| **Инфра** | Docker, Docker Compose |
| **Качество** | Pytest (async), Ruff |

---

## 🏗️ Архитектура (MVP)

Backend — **модульный монолит** с вертикальными срезами: каждый модуль (`auth`, `users`, `activities`,
`territory`, `leaderboards`) содержит свои router / service / repository / models. Модуль обращается к *сервису* другого модуля (публичный интерфейс), но не лезет в чужой репозиторий/таблицы напрямую — это
готовый «шов» для упрощения будущего выноса в отдельные сервисы без переписывания бизнес-логики.

```mermaid
flowchart TD
    subgraph Mobile["📱 Mobile · React Native + Expo"]
        GPS[Запись GPS<br/>expo-location] --> BUF[Офлайн-буфер<br/>expo-sqlite]
        BUF --> SYNC[Sync]
        MAP[Карта · MapLibre + OSM<br/>гексы через h3-js]
    end

    subgraph API["⚙️ Backend · FastAPI (модульный монолит)"]
        AUTH[auth<br/>JWT access/refresh]
        USERS[users]
        ACT[activities<br/>приём трека]
        TERR[territory<br/>h3_grid · processing]
        LB[leaderboards]
        ACT --> TERR
        TERR --> LB
    end

    subgraph Store["🗄️ Хранилище"]
        PG[(PostgreSQL + PostGIS)]
    end

    SYNC -->|"POST /activities + JWT"| ACT
    MAP -->|"GET /territory?bbox"| TERR
    AUTH --- USERS
    ACT --> PG
    TERR --> PG
    LB --> PG
```

> ℹ️ Очереди/воркеры (Celery, RabbitMQ), Redis-кэш и S3 спроектированы в архитектуре, но **отложены до 0.2** —
> на MVP обработка трека выполняется синхронно внутри `POST /activities`, ответ сразу содержит `captured_count`.

### Поток обработки трека

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant M as Mobile
    participant A as FastAPI /activities
    participant T as TerritoryProcessing
    participant DB as PostgreSQL + PostGIS

    U->>M: Старт активности (run/walk/bike)
    M->>M: Сбор GPS, буфер в SQLite
    M->>A: POST /activities { points } + JWT
    A->>DB: save activity (LINESTRING), raw_points
    A->>T: process(activity)
    T->>T: точки → H3-клетки, заполнение разрывов, dedupe
    T->>DB: UPSERT territory_cells (последний победитель)
    A-->>M: 201 { captured_count, distance_m, duration_s }
    M->>A: GET /territory?bbox → рендер гексов на карте
```

---

## 🔌 API (MVP)

| Метод | Путь | Назначение |
|---|---|---|
| `POST` | `/auth/register` · `/auth/login` · `/auth/refresh` | JWT-аутентификация |
| `GET` | `/users/me` | текущий пользователь |
| `POST` | `/activities` | приём GPS-трека, захват территории |
| `GET` | `/activities` · `/activities/{id}` | история активностей |
| `GET` | `/territory?bbox=…` | H3-клетки в области карты + владелец |
| `GET` | `/territory/me` | мои клетки |
| `GET` | `/leaderboards?type=all\|run\|walk\|bike` | рейтинг по числу клеток |

Полная схема — в Swagger: https://conquerun.ru/docs

---

## 🧠 Ключевые решения

- **H3-гексагоны вместо PostGIS-полигонов для игровой логики.** Клетка - `BIGINT`-индекс, захват — это
  `UPSERT` одной строки. Просто, быстро, и устойчиво к GPS-шуму; PostGIS используется для геометрии трека и bbox-запросов.
- **«Последний победитель»** — одна строка-владелец на клетку (`territory_cells`), без истории конфликтов на MVP.
- **Тонкий API.** Роутер только валидирует вход и зовёт сервис; бизнес-логика не смешана с HTTP.
- **Минимальный payload карты.** `/territory` отдаёт список H3-индексов + `owner_id`, полигоны строит клиент через `h3-js`.
- **Базовый античит уже на MVP** — отсиваются точки со скоростью > v_max и телепорты между точками.

---

## 📸 Скриншоты
![map](./screenshots/Screenshot_2026-06-25-14-12-59-322_com.conquerun.app.jpg)
![history](./screenshots/Screenshot_2026-06-25-14-13-02-691_com.conquerun.app.jpg)
![leaderboard](./screenshots/Screenshot_2026-06-25-14-13-09-973_com.conquerun.app.jpg)
---

## 🗺️ Дорожная карта

- **0.1 (MVP, готово):** auth, запись/приём трека, захват H3-территории, карта, рейтинг.
- **0.2:** полноценный античит, миссии и предметы, асинхронная обработка (Celery + RabbitMQ), Redis-кэш рейтингов, push (FCM/APNs).
- **1.0:** PvP за клетки, командный режим, интеграции (Strava/Garmin), масштабирование на k8s.
