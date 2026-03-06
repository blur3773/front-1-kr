# 🛍️ IT Store — Интернет-магазин

Full-stack приложение для управления товарами интернет-магазина с REST API и Swagger документацией.

![Screenshot](screens/photo1.png)

---

## 📖 Описание

Проект состоит из двух частей:
- **Бэкенд** — Express.js сервер с REST API для управления товарами
- **Фронтенд** — React приложение с современным интерфейсом

---

## 🚀 Быстрый старт

### 1. Установка зависимостей

```bash
# Установка зависимостей бэкенда
npm install

# Установка зависимостей фронтенда
cd kr1
npm install
cd ..
```

### 2. Запуск сервера

**Терминал 1 — Бэкенд:**
```bash
node server.js
```
Сервер запустится на http://localhost:3000

**Терминал 2 — Фронтенд:**
```bash
cd kr1
npm run dev
```
Приложение откроется на http://localhost:5173

---

## 📡 API Endpoints

| Метод | Endpoint | Описание |
|-------|----------|----------|
| `GET` | `/` | Главная страница |
| `GET` | `/api-docs` | Swagger документация |
| `GET` | `/api/products` | Получить все товары |
| `GET` | `/api/products/:id` | Получить товар по ID |
| `POST` | `/api/products` | Создать товар |
| `PATCH` | `/api/products/:id` | Обновить товар |
| `DELETE` | `/api/products/:id` | Удалить товар |

---

## 🛠️ Технологии

### Frontend
- **React 19** — UI библиотека
- **Vite** — сборка проекта
- **SCSS** — стили
- **Axios** — HTTP-запросы

### Backend
- **Express.js** — веб-фреймворк
- **Swagger UI** — документация API
- **nanoid** — генерация уникальных ID

---

## 📸 Скриншоты

![Магазин](screens/photo2.png)
![Товары](screens/photo3.png)

---

## 📁 Структура проекта

```
front 1 kr/
├── server.js           # Бэкенд с API и Swagger
├── app.js              # Простой бэкенд (альтернатива)
├── package.json        # Зависимости
├── README.md           # Документация
├── screens/            # Скриншоты проекта
└── kr1/                # Фронтенд (React + Vite)
    ├── src/
    │   ├── api/        # API клиент
    │   ├── components/ # React компоненты
    │   └── pages/      # Страницы приложения
    └── package.json
```

---

## 👨‍💻 Автор

Проект создан для демонстрации навыков full-stack разработки.
