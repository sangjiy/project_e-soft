# Task Manager

Простое веб-приложение для управления задачами. Можно создавать задачи, просматривать список, менять статус и удалять.

Стек: React, Node.js (Express), PostgreSQL, Python, Docker.

## Структура проекта

- `database/schema.sql` — SQL-скрипт, который создаёт таблицу `tasks`
- `backend/` — сервер на Express (API)
- `frontend/` — сайт на React
- `python/export_tasks.py` — скрипт, который выгружает задачи в CSV
- `docker-compose.yml` — запуск всего проекта в Docker

## Что делает каждый файл

### БД

- `database/schema.sql` — создаёт таблицу `tasks` с полями id, title, description, status, created_at. Статус может быть только new, in_progress или done.

### Backend

- `package.json` — список библиотек и команды запуска
- `.env.example` — пример настроек (порт и адрес базы данных)
- `src/server.js` — запускает сервер
- `src/app.js` — настраивает приложение и подключает маршруты
- `src/config/db.js` — подключение к PostgreSQL
- `src/routes/tasks.js` — адреса API (GET, POST, PUT, DELETE)
- `src/controllers/tasksController.js` — код для каждого запроса: проверка данных и работа с базой
- `src/middleware/errorHandler.js` — обработка ошибок, чтобы сервер отвечал понятным сообщением
- `scripts/initDb.js` — создаёт таблицу в базе по файлу schema.sql

### Frontend

- `package.json` — библиотеки и команды запуска
- `vite.config.js` — настройки Vite, запросы на `/api` отправляются на сервер (порт 3000)
- `index.html` — главная страница
- `src/main.jsx` — точка входа React
- `src/App.jsx` — главный компонент, тут вся логика работы с задачами
- `src/api.js` — функции для запросов к серверу
- `src/components/TaskForm.jsx` — форма создания задачи
- `src/components/TaskTable.jsx` — таблица задач, выбор статуса и кнопка удаления
- `src/styles.css` — стили

### Python

- `export_tasks.py` — берёт все задачи из PostgreSQL и сохраняет в файл tasks.csv
- `requirements.txt` — нужные библиотеки
- `.env.example` — пример настроек для подключения к базе

### Docker

- `docker-compose.yml` — запускает базу данных, backend и frontend в контейнерах, а также Python-скрипт экспорта
- `backend/Dockerfile` — собирает образ backend
- `frontend/Dockerfile` — собирает React и кладёт сайт в nginx
- `frontend/nginx.conf` — настройки nginx, запросы на `/api` идут в контейнер backend
- `python/Dockerfile` — образ для скрипта экспорта
- `.dockerignore` — файлы, которые не попадают в образы

### Остальное

- `.gitignore` — файлы, которые не нужно загружать в Git
- `git_commits.sh` — скрипт для создания коммитов

## Что нужно установить

- Node.js 18 или новее
- PostgreSQL
- Python 3.9 или новее


## Запуск через Docker

Нужен установленный Docker Desktop (он должен быть запущен).
В папке проекта (где лежит `docker-compose.yml`):

```bash
docker compose up -d --build
```

Первый раз сборка идёт несколько минут. Когда всё запустится, сайт будет доступен на http://localhost:8090, а API на http://localhost:3000/tasks.

Таблица создаётся сама из `database/schema.sql` при первом запуске базы. Файлы `.env` для Docker не нужны, настройки лежат в `docker-compose.yml`.

Выгрузка задач в CSV через Docker:

```bash
docker compose run --rm export
```

Файл `tasks.csv` появится в папке `python`.

Остановить всё:

```bash
docker compose down
```

Чтобы заодно удалить данные базы: `docker compose down -v`.

### Проверка Docker

```bash
docker ps
docker compose logs backend
docker compose logs db
docker compose logs frontend
```

В `docker ps` должны быть три контейнера: `tasks_db`, `tasks_backend` и `tasks_frontend`. В логах backend должна быть строка `API запущен`.

### API

- `GET /tasks` — получить все задачи
- `POST /tasks` — создать задачу 
- `PUT /tasks/:id` — изменить статус 
- `DELETE /tasks/:id` — удалить задачу

Если что-то не так, сервер возвращает ошибку в виде `{ "error": "текст ошибки" }`.

### Выгрузка задач в CSV

```bash
docker compose run --rm export
```
## Запуск без Docker (если нужно)

### Backend
cd backend
npm install
cp .env.example .env
npm run db:init
npm run dev

### Frontend
cd frontend
npm install
npm run dev

### Python
cd python
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python export_tasks.py