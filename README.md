# Платформа бронирования помещений в вузе

Мобильное приложение для бронирования аудиторий в ИГЭУ им. В.И. Ленина.

## Стек технологий

- **Клиент:** React Native 0.74 + Expo SDK 51 + TypeScript
- **Backend:** Node.js 20 + Express 4 + Prisma ORM
- **БД:** PostgreSQL 16
- **Аутентификация:** JWT + bcrypt
- **Push-уведомления:** Firebase Cloud Messaging

## Запуск проекта

### Установка зависимостей

```bash
cd frontend && npm install
cd ../backend && npm install
```

### Настройка БД

1. Установите PostgreSQL 16
2. Создайте базу данных `booking`
3. Скопируйте `.env.example` в `.env` и заполните переменные
4. Примените миграции:

```bash
cd backend && npx prisma migrate dev
```

### Запуск

```bash
# Backend
cd backend && npm run dev

# Frontend (в отдельном терминале)
cd frontend && expo start
```

## Документация

- [Архитектура](../../wiki/Архитектура)
- [Настройка окружения](../../wiki/Настройка-окружения)
- [REST API](../../wiki/REST-API)
- [Регламент работы с Git](../../wiki/Регламент-Git)

## Автор

Видакова Е.С., группа 1-45м, ИГЭУ
