\# Lesson 03 - Docker Compose для course-app



\## Завдання

Описати Compose файл для course-app з підключенням Redis як зовнішнього сховища.



\## Структура файлів

\- `docker-compose.yaml` — Compose файл з двома сервісами

\- `Dockerfile` — збірка образу застосунку

\- `requirements.txt` — залежності Python

\- `src/main.py` — вихідний код застосунку



\## docker-compose.yaml

Два сервіси:

\- \*\*app\*\* — Python FastAPI застосунок на порту 8080

\- \*\*redis\*\* — Redis 7 як зовнішнє сховище



\## Змінні середовища

\- `APP\_STORE=redis` — використовуємо Redis як бекенд

\- `APP\_REDIS\_URL=redis://redis:6379/0` — URL підключення до Redis



\# Запуск

docker compose up -d



\# Перевірка стану

docker compose ps



\# Логи

docker compose logs -f



\# Зупинка

docker compose down

```



\## Результат

\- http://localhost:8080 — застосунок працює

\- http://localhost:8080/healthz — healthcheck повертає 200 OK

\- Redis підключений як зовнішнє сховище

