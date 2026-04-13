# Lesson 02 - Dockerfile для simple-app

## Завдання: Написати Dockerfile для Go-застосунку simple-app з multi-stage build.

## Dockerfile

# 1-й етап побудова образу (легкий alpine)
FROM golang:1.23-alpine AS builder
WORKDIR /app

# Копіюємо тільки файли залежностей і запускаємо (тобто оптимізація кеша)
COPY go.mod go.sum ./
RUN go mod download

# Копіюємо весь код
COPY . .

# Збираємо go-бінарник
RUN go build -o /bin/app .

# 2-й етап, готуємо фінальний імідж із пустишки scratch
FROM scratch

# Копіюємо тільки бінарник із 1-го етапу
COPY --from=builder /bin/app /app

# Запуск під нерут-користувачем (стандартний nobody)
USER 65534:65534

# Відкриваємо порт
EXPOSE 8080
ENTRYPOINT ["/app"]

## Як multi-stage зменшив розмір образу

golang:1.23-alpine (builder) ~300 MB
Фінальний образ (scratch) ~6 MB
Економія ~98%

## Команди збірки та запуску

# Збірка образу
docker build -t simple-app .

# Запуск контейнера
docker run -d -p 8080:8080 simple-app

# Результат
- Застосунок працює на http://localhost:8080
- Розмір фінального образу: 6.12 MB
