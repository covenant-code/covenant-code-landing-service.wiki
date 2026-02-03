# Техническое задание: Реализация публичного эндпоинта POST /api/v1/clients

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)
4. [Примеры запросов и ответов](#4-примеры-запросов-и-ответов)
5. [Требования к тестам](#5-требования-к-тестам)
6. [Критерии успеха](#6-критерии-успеха)

## 1. Цель задачи

Создать публичный REST API эндпоинт для обработки заявок клиентов с лендинга. Эндпоинт должен принимать данные клиента, валидировать их, сохранять в базу данных, отправлять уведомления через WebSocket и возвращать структурированный ответ.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `POST`
- **URL**: `/api/v1/clients`
- **Тип содержимого**: `application/json`

### 2.2 Входные данные (Request)

| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|--------------|-----------|----------|
| `name` | String | Да | `@NotBlank`, `@ValidName`, 2-50 символов | Имя клиента |
| `email` | String | Да | `@NotBlank`, `@ValidEmail` | Email клиента |
| `phone` | String | Нет | `@ValidPhone` | Телефон в формате +7XXXXXXXXXX |
| `message` | String | Нет | до 1000 символов | Сообщение/комментарий |
| `courseType` | String | Да | `@NotNull`, `@ValidEnum(enumClass=CourseType.class)` | Тип курса (FULLSTACK, FRONTEND, BACKEND) |
| `source` | String | Нет | - | Источник заявки (по умолчанию "Лендинг") |

### 2.3 Выходные данные (Response)

Успешный ответ (HTTP 201):

| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | true |
| `result.id` | UUID | ID созданной заявки |
| `result.name` | String | Имя клиента |
| `result.email` | String | Email клиента |
| `result.courseType` | String | Тип курса |
| `result.status` | Status | Статус заявки |
| `result.createdAt` | OffsetDateTime | Дата создания |
| `result.message` | String | Сообщение для клиента |

Ошибочный ответ (HTTP 400):

| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | false |
| `error.code` | String | Код ошибки (например, VALIDATION_ERROR) |
| `error.description` | String | Описание ошибки |
| `error.message` | String | Детальное сообщение |
| `error.details` | Object | Детали ошибки валидации |

### 2.4 Валидация значений courseType
| Значение | Отображение |
|----------|-------------|
| FULLSTACK | Fullstack разработка |
| FRONTEND | Frontend разработка |
| BACKEND | Backend разработка |

## 3. Алгоритм выполнения

### 3.1 Создание структуры пакетов
```
ru.covenant.code.landing
├── controller
│   └── ClientsController.java
├── service
│   ├── ClientsService.java (интерфейс)
│   └── impl
│       └── ClientsServiceImpl.java
├── dto
│   ├── client
│   │   ├── request
│   │   │   └── ClientsRqDto.java
│   │   └── response
│   │       └── ClientsCreateRsDto.java
├── repository
│   └── ClientsRepository.java
└── mapper
    └── clients
        └── ClientsMapper.java
```

### 3.2 Контроллер (`ClientsController`)
1. Аннотации: `@RestController`, `@RequestMapping`, `@RequiredArgsConstructor`, `@Tag`
2. Метод `createApplication`:
   - Аннотации: `@PostMapping`, `@Operation`, `@ApiResponses`
   - Принимает: `@Valid @RequestBody ClientsRqDto`
   - Вызывает: `clientsService.create(clientsRqDto)`
   - Возвращает: `ResponseEntity<ResponseWrapper<ClientsCreateRsDto>>` со статусом 201

### 3.3 DTO запроса (`ClientsRqDto`)
1. Аннотации: `@Getter`, `@Setter`, `@Schema`
2. Поля с валидационными аннотациями и описаниями для Swagger
3. Метод `getCourseTypeEnum()` для преобразования строки в Enum

### 3.4 DTO ответа (`ClientsCreateRsDto`)
1. Все необходимые поля с аннотациями `@Schema`
2. Поле `message` с дефолтным значением

### 3.5 Сервис (`ClientsServiceImpl`)
1. Аннотации: `@Slf4j`, `@Service`, `@RequiredArgsConstructor`
2. Зависимости: `ClientsRepository`, `ClientsMapper`, `WebSocketPublisher`
3. Метод `create`:
   - Аннотация `@Transactional`
   - Проверка дубликатов по email через репозиторий
   - При дубликате → бросает `ClientDuplicateException`
   - Маппинг DTO → Entity через `ClientsMapper`
   - Сохранение в БД
   - Логирование создания
   - Маппинг Entity → DTO ответа
   - Публикация WebSocket событий: 
     - `APPLICATION_CREATED` с данными заявки
     - `STATS_UPDATED` с обновленной статистикой
   - Обработка исключений: повторный вызов бизнес-исключений, оборачивание других в `PersistenceException`

### 3.6 Репозиторий (`ClientsRepository`)
1. Расширяет `JpaRepository<Clients, UUID>`
2. Добавляет метод `existsByEmail(String email)`

### 3.7 Маппер (`ClientsMapper`)
1. Аннотация: `@Mapper(componentModel = "spring")`
2. Методы маппинга:
   - `toNewEntity` (DTO → Entity) с установкой дефолтных значений
   - `toCreateResponse` (Entity → DTO ответа)
   - `toAdminResponse` (Entity → DTO для админки)

## 4. Примеры запросов и ответов

### 4.1 Успешный запрос
**Request:**
```json
{
  "name": "Иван Петров",
  "email": "ivan.petrov@example.com",
  "phone": "+79161234567",
  "message": "Интересуюсь курсом по бэкенду",
  "courseType": "BACKEND"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "result": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Иван Петров",
    "email": "ivan.petrov@example.com",
    "courseType": "BACKEND",
    "status": "NEW",
    "createdAt": "2024-01-15T14:30:00+03:00",
    "message": "Заявка успешно создана. Мы свяжемся с вами в ближайшее время!"
  }
}
```

### 4.2 Ошибка валидации
**Request (некорректный email):**
```json
{
  "name": "Иван",
  "email": "неправильный-email",
  "courseType": "FRONTEND"
}
```

**Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "description": "Ошибка валидации данных",
    "message": "Проверьте правильность заполнения полей",
    "details": {
      "email": "Некорректный формат email"
    }
  }
}
```

### 4.3 Ошибка дубликата
**Request (существующий email):**
```json
{
  "name": "Анна",
  "email": "существующий@email.com",
  "courseType": "FULLSTACK"
}
```

**Response (409 Conflict):**
```json
{
  "success": false,
  "error": {
    "code": "CLIENT_DUPLICATE",
    "description": "Дубликат заявки",
    "message": "Заявка с email 'существующий@email.com' или телефоном 'null' уже существует",
    "details": {
      "email": "существующий@email.com",
      "phone": null
    }
  }
}
```

### 4.4 Ошибка неверного типа курса
**Request:**
```json
{
  "name": "Сергей",
  "email": "sergey@example.com",
  "courseType": "INVALID_COURSE"
}
```

**Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "description": "Ошибка валидации данных",
    "message": "Проверьте правильность заполнения полей",
    "details": {
      "courseType": "Недопустимый тип курса. Допустимые значения: FULLSTACK, FRONTEND, BACKEND"
    }
  }
}
```

## 5. Требования к тестам

### 5.1 Модульные тесты для сервиса (`ClientsServiceImplTest`)
1. **Тест успешного создания заявки**
   - Моки: репозиторий, маппер, WebSocketPublisher
   - Проверка: сохранение в БД, возврат DTO, вызов WebSocket

2. **Тест дубликата email**
   - Настройка мока `existsByEmail` → true
   - Проверка: выбрасывание `ClientDuplicateException`

3. **Тест обработки исключений БД**
   - Настройка мока `save` → выбрасывание RuntimeException
   - Проверка: оборачивание в `PersistenceException`

4. **Тест с необязательными полями**
   - Запрос без phone и message
   - Проверка: корректное сохранение null значений

### 5.2 Тесты валидации DTO (`ClientsRqDtoTest`)
1. **Корректные данные** → проходит валидация
2. **Пустое имя** → ошибка валидации
3. **Некорректный email** → ошибка валидации
4. **Некорректный телефон** → ошибка валидации
5. **Неверный courseType** → ошибка валидации
6. **Длинное сообщение** (более 1000 символов) → ошибка валидации

### 5.3 Интеграционные тесты (`ClientsControllerIntegrationTest`)
1. **Успешный POST запрос** → HTTP 201, корректный ответ
2. **Валидационные ошибки** → HTTP 400, структурированная ошибка
3. **Дубликат email** → HTTP 409, правильный код ошибки
4. **Проверка Swagger документации** → наличие описания endpoint

### 5.4 Тесты WebSocket публикации
1. **Создание заявки** → вызов `publishApplicationCreated`
2. **Обновление статистики** → вызов `publishStatsUpdated`

## 6. Критерии успеха

1. ✅ Контроллер создан с аннотациями для Swagger
2. ✅ Валидация DTO использует все созданные кастомные аннотации
3. ✅ Сервис проверяет дубликаты и обрабатывает исключения
4. ✅ Используется `ExceptionFactory` для создания исключений
5. ✅ Ответ оборачивается в `ResponseWrapper`
6. ✅ WebSocket публикация событий при создании
7. ✅ Созданы все необходимые DTO с аннотациями Swagger
8. ✅ Репозиторий содержит метод `existsByEmail`
9. ✅ Маппер корректно преобразует Entity ↔ DTO
10. ✅ Обработка ошибок через глобальный обработчик
11. ✅ Созданы модульные тесты для сервиса
12. ✅ Созданы тесты валидации DTO
13. ✅ Созданы интеграционные тесты контроллера
14. ✅ Все тесты проходят успешно
15. ✅ Swagger UI отображает endpoint корректно
16. ✅ Происходить добавление в БД

---

**Примечание**: При создании тестов убедитесь, что тестируются все сценарии, включая edge cases. WebSocket публикация должна проверяться через моки, а не реальное подключение. Интеграционные тесты должны использовать `@SpringBootTest` с тестовой БД (H2).