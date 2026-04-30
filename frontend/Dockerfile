# ========================================
# Этап 1: Установка зависимостей
# ========================================
FROM node:18-alpine AS deps

WORKDIR /app

COPY package*.json ./
RUN npm install --only=production

# ========================================
# Этап 2: Сборка приложения
# ========================================
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY public ./public
COPY src ./src

# Сборка production версии
RUN npm run build

# ========================================
# Этап 3: Production образ
# ========================================
FROM nginx:alpine AS production

# Удаляем дефолтную конфигурацию
RUN rm /etc/nginx/conf.d/default.conf

# Копируем нашу конфигурацию
COPY nginx.conf /etc/nginx/conf.d/

# Копируем собранное приложение
COPY --from=builder /app/build /usr/share/nginx/html

# Nginx запускается от root, но worker процессы от nginx
# Устанавливаем правильные права
RUN chown -R nginx:nginx /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost/ || exit 1

CMD ["nginx", "-g", "daemon off;"]