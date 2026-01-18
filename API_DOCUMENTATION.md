# API Documentation

## Base URL
```
http://127.0.0.1:8000/api/
```

## Authentication
Используется JWT токены. Передавайте токен в заголовке:
```
Authorization: Bearer {access_token}
```

## Endpoints

### 1. Регистрация пользователя
**POST** `/register/`

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securepassword123"
}
```

**Response (201):**
```json
{
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "email": "user@example.com"
  }
}
```

---

### 2. Получение токенов
**POST** `/token/`

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securepassword123"
}
```

**Response (200):**
```json
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

---

### 3. Обновление Access токена
**POST** `/token/refresh/`

**Request:**
```json
{
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

**Response (200):**
```json
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

---

### 4. Просмотр своего профиля
**GET** `/profile/`

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response (200):**
```json
{
  "id": 1,
  "email": "user@example.com",
  "date_joined": "2026-01-18T14:25:30Z"
}
```

---

### 5. Получение всех задач
**GET** `/tasks/`

**Response (200):**
```json
[
  {
    "id": 1,
    "title": "Название задачи",
    "description": "Описание задачи",
    "is_completed": false,
    "owner": 1,
    "owner_email": "user@example.com",
    "created_at": "2026-01-18T14:25:30Z"
  }
]
```

---

### 6. Получение одной задачи по ID
**GET** `/tasks/{id}/`

**Response (200):**
```json
{
  "id": 1,
  "title": "Название задачи",
  "description": "Описание задачи",
  "is_completed": false,
  "owner": 1,
  "owner_email": "user@example.com",
  "created_at": "2026-01-18T14:25:30Z"
}
```

---

### 7. Создание задачи
**POST** `/tasks/`

**Headers:**
```
Authorization: Bearer {access_token}
```

**Request:**
```json
{
  "title": "Новая задача",
  "description": "Описание новой задачи",
  "is_completed": false
}
```

**Response (201):**
```json
{
  "id": 1,
  "title": "Новая задача",
  "description": "Описание новой задачи",
  "is_completed": false,
  "owner": 1,
  "owner_email": "user@example.com",
  "created_at": "2026-01-18T14:25:30Z"
}
```

---

### 8. Обновление задачи
**PUT/PATCH** `/tasks/{id}/`

**Headers:**
```
Authorization: Bearer {access_token}
```

**Request (PATCH):**
```json
{
  "title": "Обновленная задача",
  "is_completed": true
}
```

**Response (200):**
```json
{
  "id": 1,
  "title": "Обновленная задача",
  "description": "Описание новой задачи",
  "is_completed": true,
  "owner": 1,
  "owner_email": "user@example.com",
  "created_at": "2026-01-18T14:25:30Z"
}
```

---

### 9. Удаление задачи
**DELETE** `/tasks/{id}/`

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response (204):** No Content

---

## Проверка доступа

- ✅ Получение списка задач: **доступно всем пользователям**
- ✅ Получение одной задачи: **доступно всем пользователям**
- ✅ Создание задачи: **только авторизованные пользователи**
- ✅ Обновление задачи: **только автор задачи**
- ✅ Удаление задачи: **только автор задачи**
- ✅ Просмотр профиля: **только авторизованные пользователи**

## Примеры запросов с curl

### Регистрация
```bash
curl -X POST http://127.0.0.1:8000/api/register/ \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "password123"}'
```

### Получение токенов
```bash
curl -X POST http://127.0.0.1:8000/api/token/ \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "password123"}'
```

### Получение профиля
```bash
curl -X GET http://127.0.0.1:8000/api/profile/ \
  -H "Authorization: Bearer {access_token}"
```

### Создание задачи
```bash
curl -X POST http://127.0.0.1:8000/api/tasks/ \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{"title": "Моя задача", "description": "Описание", "is_completed": false}'
```
