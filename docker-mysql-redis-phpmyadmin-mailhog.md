```yml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: mysql_db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: mydatabase
      MYSQL_USER: myuser
      MYSQL_PASSWORD: mypassword
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - backend_network
    command: --default-authentication-plugin=mysql_native_password

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      PMA_ARBITRARY: 1
      UPLOAD_LIMIT: 300M
    ports:
      - "8080:80"
    networks:
      - backend_network
    depends_on:
      - mysql

  redis:
    image: redis:7-alpine
    container_name: redis_cache
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - backend_network
    command: redis-server --appendonly yes --requirepass redispassword

  redis-commander:
    image: rediscommander/redis-commander:latest
    container_name: redis_commander
    restart: unless-stopped
    environment:
      REDIS_HOSTS: local:redis:6379:0:redispassword
      REDIS_PASSWORD: redispassword
      HTTP_USER: admin
      HTTP_PASSWORD: admin
    ports:
      - "8081:8081"
    networks:
      - backend_network
    depends_on:
      - redis

  mailhog:
    image: mailhog/mailhog:latest
    container_name: mailhog
    restart: unless-stopped
    ports:
      - "1025:1025"   # SMTP server
      - "8025:8025"   # Web interface
    networks:
      - backend_network

networks:
  backend_network:
    driver: bridge

volumes:
  mysql_data:
    driver: local
  redis_data:
    driver: local
```
## MySQL:
Хост: localhost (или mysql из других контейнеров)

Порт: 3306

Root пароль: rootpassword

База данных: mydatabase

Пользователь: myuser

Пароль пользователя: mypassword

## phpMyAdmin:
URL: http://localhost:8080

Логин: root (или myuser)

Пароль: rootpassword (или mypassword)

## Redis:
Хост: localhost (или redis из других контейнеров)

Порт: 6379

Пароль: redispassword

Команда подключения: redis-cli -a redispassword

## Redis Commander (Web UI для Redis):
URL: http://localhost:8081

Логин: admin

Пароль: admin

## MailHog:
SMTP сервер: localhost:1025 (для отправки писем)

Web интерфейс: http://localhost:8025 (для просмотра писем)

Хост для других контейнеров: mailhog:1025

## Особенности:
Redis настроен с паролем и персистентностью данных

MailHog перехватывает всю исходящую почту и показывает её в веб-интерфейсе

Все сервисы находятся в одной сети backend_network и могут обращаться друг к другу по именам сервисов

Добавлен Redis Commander для удобного управления Redis через браузер