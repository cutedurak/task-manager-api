# task-manager-api
# Task Manager API

Backend-сервис для управления задачами с аналитикой пользовательской активности.

## Стек
- Python, FastAPI
- PostgreSQL
- SQLAlchemy
- JWT auth
- Docker

## Функциональность
- Регистрация и авторизация пользователей
- CRUD для задач
- Фильтрация и пагинация
- Аналитика:
  - статистика задач
  - продуктивность пользователя
  - агрегации по датам

## API

### Auth
POST /auth/register  
POST /auth/login  

### Tasks
GET /tasks  
POST /tasks  
GET /tasks/{id}  
PUT /tasks/{id}  
DELETE /tasks/{id}  

### Analytics
GET /tasks/stats  
GET /tasks/productivity  

## Запуск

```bash
git clone ...
docker-compose up --build
