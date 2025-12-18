# TODO Service

Микросервис на FastAPI для управления списком задач с
хранением данных в SQLite.

## Запуск через Docker

docker build -t todo-service:local .

docker volume create todo_data

docker run --rm -p 8000:80 -v todo_data:/app/data --name todo-service todo-service:local

## Документация

http://localhost:8000/docs
