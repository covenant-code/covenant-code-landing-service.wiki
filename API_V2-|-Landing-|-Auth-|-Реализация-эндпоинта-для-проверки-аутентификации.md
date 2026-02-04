# Техническое задание: Реализация эндпоинта для проверки аутентификации

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура получения информации о пользователе](#3-архитектура-получения-информации-о-пользователе)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Цель задачи

Создать REST API эндпоинт, который возвращает информацию о текущем аутентифицированном пользователе. Эндпоинт должен извлекать данные пользователя из системы аутентификации Spring Security и возвращать их в структурированном формате.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `GET`
- **URL**: `/api/admin/current-user`
- **Тип содержимого**: `application/json`
- **Аутентификация**: требуется
- **Роли**: любая аутентифицированная роль (ADMIN, MODERATOR, SUPPORT, и т.д.)

### 2.2 Параметры запроса
Нет параметров запроса. Информация о пользователе извлекается из токена аутентификации.

### 2.3 Выходные данные (Response)
**Успешный ответ (HTTP 200):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | true |
| `result` | AdminRsDto | Данные текущего пользователя |

**Структура `AdminRsDto`:**
| Поле | Тип | Описание |
|------|-----|----------|
| `id` | UUID | Уникальный идентификатор пользователя |
| `email` | String | Email пользователя |
| `fullName` | String | Полное имя пользователя |
| `role` | String | Роль пользователя (ADMIN, MODERATOR, SUPPORT) |
| `roleLabel` | String | Локализованное название роли |
| `enabled` | boolean | Активен ли пользователь |
| `createdAt` | OffsetDateTime | Дата и время создания аккаунта |
| `formattedCreatedAt` | String | Отформатированная дата создания |

**Ошибочные ответы:**
| HTTP | Код ошибки | Причина |
|------|------------|---------|
| 401 | UNAUTHORIZED | Пользователь не аутентифицирован |
| 403 | FORBIDDEN | Недостаточно прав (если потребуется) |
| 500 | INTERNAL_ERROR | Внутренняя ошибка сервера |

## 3. Архитектура получения информации о пользователе

### 3.1 Компоненты
1. **CurrentUserController** - контроллер для обработки запроса
2. **AdminUserService** - сервисный слой для работы с пользователями
3. **AdminUserRepository** - репозиторий для доступа к данным пользователей
4. **AdminMapper** - маппер для преобразования Entity → DTO
5. **SecurityContextHolder** - контекст безопасности Spring для получения текущего пользователя

### 3.2 Поток данных
```
GET /current-user → CurrentUserController
                     │
                     ▼
          SecurityContextHolder.getContext()
                     │
                     ├── Получение Authentication объекта
                     │    │
                     │    ├── Если нет аутентификации → 401 UNAUTHORIZED
                     │    │
                     │    └── Получение username/email из Principal
                     │
                     ▼
          AdminUserService.getCurrentUserInfo()
                     │
                     ├── Поиск пользователя по email
                     │    │
                     │    └── Если не найден → UserNotFoundException
                     │
                     ├── Маппинг Entity → AdminRsDto
                     │
                     ▼
          ResponseWrapper<AdminRsDto>
```

## 4. Алгоритм выполнения

### 4.1 Добавление метода в существующий контроллер
1. **Расположение**: Метод добавляется в класс `CurrentUserController`
2. **Метод**: `getCurrentUserInfo()`
3. **Путь**: `/current-user` (полный путь: `/api/admin/current-user`)

### 4.2 Аннотации метода
- `@GetMapping("/current-user")` - HTTP GET метод
- `@Operation` - описание для Swagger:
  - `summary`: "Получить информацию о текущем пользователе"
  - `description`: "Возвращает данные текущего аутентифицированного пользователя"
- `@ApiResponses` - документация ответов:
  - `200`: "Информация о пользователе получена"
  - `401`: "Пользователь не аутентифицирован"
  - `403`: "Недостаточно прав"

### 4.3 Реализация метода
1. **Вызов сервиса**: `adminUserService.getCurrentUserInfo()`
2. **Возврат результата**: `ResponseEntity.ok(ResponseWrapper.success(userInfo))`

### 4.4 Получение текущего пользователя из контекста безопасности
1. **Использование `SecurityContextHolder`**:
   - `SecurityContextHolder.getContext().getAuthentication()`
   - Проверка: `authentication != null && authentication.isAuthenticated()`
   - Получение имени пользователя: `authentication.getName()`

2. **Альтернативный подход (через параметр метода)**:
   - Можно добавить параметр: `@AuthenticationPrincipal UserDetails userDetails`
   - Spring Security автоматически внедрит объект текущего пользователя

### 4.5 Сервис (`AdminUserServiceImpl`)
1. **Метод `getCurrentUserInfo`**:
   - Получение email текущего пользователя (из Authentication)
   - Поиск пользователя: `adminUserRepository.findByEmail(email)`
   - Если не найден: `ExceptionFactory.userNotFound(email)`
   - Маппинг в DTO: `adminMapper.toAdminResponse(user)`
   - Возврат DTO

2. **Обработка неаутентифицированного пользователя**:
   - Если `authentication == null` или `!authentication.isAuthenticated()`
   - Выбросить `UnauthorizedException` или вернуть HTTP 401 через контроллер

### 4.6 Маппер (`AdminMapper`)
1. **Метод `toAdminResponse`**:
   - `@Mapping(target = "roleLabel", expression = "java(getRoleLabel(user.getRole()))")`
   - `@Mapping(target = "formattedCreatedAt", expression = "java(formatDate(user.getCreatedAt()))")`
   - Преобразует все основные поля пользователя

2. **Вспомогательные методы**:
   - `getRoleLabel(String role)` - возвращает локализованное название роли
   - `formatDate(OffsetDateTime date)` - форматирует дату в читаемый вид

### 4.7 Обработка исключений
1. **UnauthorizedException** - пользователь не аутентифицирован (HTTP 401)
2. **UserNotFoundException** - пользователь не найден в БД (HTTP 404)
3. **AccessDeniedException** - недостаточно прав (HTTP 403)

## 5. Примеры запросов и ответов

### 5.1 Успешный запрос (администратор)
**Request:**
```
GET /api/admin/current-user
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "admin@covenantcode.ru",
    "fullName": "Иванов Иван Иванович",
    "role": "ADMIN",
    "roleLabel": "Администратор",
    "enabled": true,
    "createdAt": "2024-01-10T09:15:00Z",
    "formattedCreatedAt": "10.01.2024 09:15"
  }
}
```

### 5.2 Успешный запрос (модератор)
**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "email": "moderator@covenantcode.ru",
    "fullName": "Петрова Анна Сергеевна",
    "role": "MODERATOR",
    "roleLabel": "Модератор",
    "enabled": true,
    "createdAt": "2024-01-12T14:30:00Z",
    "formattedCreatedAt": "12.01.2024 14:30"
  }
}
```

### 5.3 Пользователь не аутентифицирован
**Request:**
```
GET /api/admin/current-user
(без заголовка Authorization)
```

**Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "description": "Требуется аутентификация",
    "message": "Пользователь не аутентифицирован",
    "details": {}
  }
}
```

### 5.4 Пользователь не найден в базе данных
(Редкий случай, когда пользователь есть в токене, но удален из БД)

**Response (404 Not Found):**
```json
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "description": "Пользователь не найден",
    "message": "Пользователь с email admin@covenantcode.ru не найден",
    "details": {
      "email": "admin@covenantcode.ru"
    }
  }
}
```

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`CurrentUserControllerTest`)
1. **Тест успешного получения информации**
   - Мок аутентифицированного пользователя
   - Мок сервиса с возвратом AdminRsDto
   - Проверка HTTP 200, структуры ResponseWrapper
   - Проверка вызова сервиса

2. **Тест неаутентифицированного пользователя**
   - Мок SecurityContext с null authentication
   - Проверка HTTP 401
   - Проверка структуры ошибки

3. **Тест с разными ролями пользователей**
   - ADMIN, MODERATOR, SUPPORT
   - Проверка корректности данных в ответе

### 6.2 Тесты сервиса (`AdminUserServiceImplTest`)
1. **Тест успешного получения информации**
   - Мок SecurityContext с аутентификацией
   - Мок репозитория с пользователем
   - Проверка вызова репозитория с правильным email
   - Проверка вызова маппера
   - Проверка возвращаемого DTO

2. **Тест пользователя не найден**
   - Мок репозитория с `Optional.empty()`
   - Проверка выбрасывания `UserNotFoundException`

3. **Тест неаутентифицированного пользователя**
   - Мок SecurityContext без аутентификации
   - Проверка выбрасывания `UnauthorizedException`

### 6.3 Тесты безопасности
1. **Доступ без аутентификации**
   - Запрос без токена
   - Проверка HTTP 401

2. **Доступ с невалидным токеном**
   - Запрос с истекшим/неправильным токеном
   - Проверка HTTP 401

3. **Доступ с разными ролями**
   - Проверка, что все роли имеют доступ к эндпоинту

### 6.4 Тесты маппера (`AdminMapperTest`)
1. **Тест `toAdminResponse` для ADMIN**
   - Проверка всех полей в DTO
   - Проверка roleLabel для ADMIN

2. **Тест `toAdminResponse` для MODERATOR**
   - Проверка roleLabel для MODERATOR

3. **Тест форматирования даты**
   - Проверка метода `formatDate`

### 6.5 Интеграционные тесты (`CurrentUserControllerIntegrationTest`)
1. **Успешный GET запрос с токеном ADMIN**
   - Аутентификация пользователя с ролью ADMIN
   - Отправка запроса на `/api/admin/current-user`
   - Проверка HTTP 200 и структуры ответа
   - Проверка всех полей в ответе

2. **Успешный GET запрос с токеном MODERATOR**
   - Аналогично для роли MODERATOR

3. **Запрос без аутентификации**
   - Отправка запроса без заголовка Authorization
   - Проверка HTTP 401

4. **Запрос с невалидным токеном**
   - Отправка запроса с неправильным токеном
   - Проверка HTTP 401

## 7. Критерии успеха

1. ✅ Метод `getCurrentUserInfo` добавлен в `CurrentUserController`
2. ✅ Используется `@GetMapping("/current-user")` с правильным путем
3. ✅ Добавлены аннотации Swagger (`@Operation`, `@ApiResponses`)
4. ✅ Метод возвращает `ResponseEntity<ResponseWrapper<AdminRsDto>>`
5. ✅ Реализован метод `getCurrentUserInfo` в `AdminUserService`
6. ✅ Извлечение email/username из `SecurityContextHolder`
7. ✅ Поиск пользователя по email через `AdminUserRepository`
8. ✅ Обработка случая, когда пользователь не найден в БД
9. ✅ Использование маппера `AdminMapper.toAdminResponse()`
10. ✅ Возврат локализованных меток (roleLabel)
11. ✅ Форматирование дат (formattedCreatedAt)
12. ✅ Обработка неаутентифицированного пользователя (HTTP 401)
13. ✅ Все исключения обрабатываются через `ExceptionFactory`
14. ✅ Созданы модульные тесты для контроллера
15. ✅ Созданы модульные тесты для сервиса
16. ✅ Созданы тесты безопасности
17. ✅ Созданы интеграционные тесты
18. ✅ Все тесты проходят успешно
19. ✅ Swagger документация доступна и корректна
20. ✅ Эндпоинт работает с существующей системой аутентификации

---

**Примечание**: Этот эндпоинт полезен для фронтенд-приложений, чтобы определить, кто вошел в систему и отобразить соответствующую информацию в интерфейсе. В будущем можно расширить DTO дополнительной информацией, такой как аватар, последний вход, настройки пользователя и т.д. Также можно добавить кэширование для часто запрашиваемых данных пользователя.