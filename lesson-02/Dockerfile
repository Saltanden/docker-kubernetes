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

# Копіюємо тільки бінарник іх 1-го етапу
COPY --from=builder /bin/app /app

# Запуск під нерут-користувачем (65534 = nobody, без useradd)
USER 65534:65534

# Відкриваємо порт
EXPOSE 8080

ENTRYPOINT ["/app"]