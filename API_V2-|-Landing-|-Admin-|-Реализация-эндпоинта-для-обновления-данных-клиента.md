# Техническое задание: Реализация эндпоинта для обновления данных клиента

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура обновления данных клиента](#3-архитектура-обновления-данных-клиента)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Цель задачи

Создать защищенный REST API эндпоинт для обновления данных существующего клиента. Эндпоинт должен принимать обновленные данные клиента, выполнять валидацию, обновлять запись в базе данных и уведомлять подключенные клиенты через WebSocket об изменениях.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `PUT`
- **URL**: `/api/v1/admin/clients/{id}`
- **Тип содержимого**: `application/json`
- **Тип ответа**: `application/json`
- **Аутентификация**: требуется (bearer token)
- **Роли**: ADMIN, MODERATOR, SUPPORT

### 2.2 Параметры запроса
**Параметр пути:**
| Параметр | Тип | Описание | Пример |
|----------|-----|----------|--------|
| `id` | UUID | Уникальный идентификатор клиента | `123e4567-e89b-12d3-a456-426614174000` |

**Тело запроса (JSON - ClientsUpdateRqDto):**
| Поле | Тип | Обязательное | Валидация | Описание | Пример |
|------|-----|--------------|-----------|----------|--------|
| `name` | String | Да | `@NotBlank`, `@ValidName` (только буквы) | Имя клиента | `"Иван"` |
| `email` | String | Да | `@NotBlank`, `@ValidEmail` | Email клиента | `"ivan@example.com"` |
| `phone` | String | Нет | `@ValidPhone` | Телефон клиента | `"+79161234567"` |
| `message` | String | Нет | `maxLength = 1000` | Сообщение/комментарий | `"Хочу узнать детали курса"` |
| `courseType` | String | Нет | `@ValidEnum(CourseType.class)` | Тип курса | `"BACKEND"` |
| `status` | String | Нет | `@ValidEnum(Status.class)` | Статус заявки | `"PROCESSED"` |
| `priority` | String | Нет | `@ValidEnum(Priority.class)` | Приоритет заявки | `"MEDIUM"` |
| `source` | String | Нет | - | Источник заявки | `"Лендинг"` |
| `processedBy` | String | Нет | - | Администратор | `"admin@covenantcode.ru"` |

**Допустимые значения enum:**
- **CourseType**: FULLSTACK, FRONTEND, BACKEND
- **Status**: NEW, PROCESSED, DONE
- **Priority**: HIGH, MEDIUM, LOW

### 2.3 Выходные данные (Response)
**Успешный ответ (HTTP 200):**
```json
{
  "success": true,
  "result": {
    "id": "uuid",
    "name": "string",
    "email": "string",
    "phone": "string",
    "message": "string",
    "courseType": "enum",
    "status": "enum",
    "priority": "enum",
    "statusLabel": "string",
    "priorityLabel": "string",
    "source": "string",
    "createdAt": "string",
    "updatedAt": "string",
    "processedAt": "string",
    "processedBy": "string",
    "formattedCreatedAt": "string",
    "formattedUpdatedAt": "string",
    "formattedProcessedAt": "string"
  }
}
```

**Ошибочные ответы:**
| HTTP | Код ошибки | Причина |
|------|------------|---------|
| 400 | VALIDATION_ERROR | Невалидные данные в запросе |
| 404 | CLIENT_NOT_FOUND | Клиент с указанным ID не существует |
| 500 | PERSISTENCE_ERROR | Ошибка при сохранении в БД |
| 401 | UNAUTHORIZED | Отсутствует или неверный токен аутентификации |
| 403 | FORBIDDEN | Недостаточно прав для выполнения операции |

## 3. Архитектура обновления данных клиента

### 3.1 Компоненты
1. **AdminClientsController** - REST контроллер для обработки HTTP запросов
2. **ClientsServiceImpl** - сервисный слой с бизнес-логикой
3. **ClientsRepository** - Spring Data JPA репозиторий для работы с БД
4. **ClientsMapper** - MapStruct маппер для преобразования между Entity и DTO
5. **WebSocketPublisher** - компонент для отправки WebSocket уведомлений
6. **ExceptionFactory** - фабрика для создания кастомных исключений
7. **Custom Validators** (`@ValidName`, `@ValidEmail`, `@ValidPhone`, `@ValidEnum`) - аннотации валидации

### 3.2 Поток данных
```
PUT /{id} → AdminClientsController.updateClient()
                     │
                     ▼
        ClientsService.updateClient(id, dto)
                     │
                     ├── Поиск клиента по ID в БД
                     │    │
                     │    └── Если не найден → ClientNotFoundException (404)
                     │
                     ├── Вызов validateClientUpdate(dto)
                     │    │
                     │    └── Дополнительная бизнес-валидация
                     │
                     ├── Маппинг обновлений через ClientsMapper.updateEntity()
                     │    │
                     │    ├── Обновление основных полей
                     │    ├── Установка processedBy и processedAt
                     │    └── Автоматическое обновление updatedAt
                     │
                     ├── Сохранение обновленного клиента в БД
                     │    │
                     │    └── При ошибке → PersistenceException (500)
                     │
                     ├── Логирование операции
                     │
                     ├── Маппинг Entity → ClientsAdminRsDto
                     │
                     ├── WebSocket уведомления:
                     │    │
                     │    ├── publishApplicationUpdated()
                     │    └── publishStatsUpdated()
                     │
                     ▼
           ResponseWrapper<ClientsAdminRsDto>
```

## 4. Алгоритм выполнения

### 4.1 Добавление метода в контроллер
1. **Расположение**: Метод уже существует в классе `AdminClientsController`
2. **Имя метода**: `updateClient(UUID id, ClientsUpdateRqDto updateDto)`
3. **Аннотации**:
   - `@PutMapping("/{id}")` - указывает на HTTP PUT метод
   - `@Operation` - документация для Swagger/OpenAPI:
     - `summary`: "Обновить данные клиента"
     - `description`: "Обновляет информацию о клиенте"
   - `@ApiResponses` - документирование возможных ответов
   - `@Parameter` - описание параметра пути `id`
   - `@Valid @RequestBody` - активация валидации DTO

### 4.2 Валидация входных данных (ClientsUpdateRqDto)
1. **Автоматическая валидация** (через Spring Validation):
   - `name`: не пустое, содержит только буквы
   - `email`: не пустое, валидный формат email
   - `phone`: опционально, но если указан - валидный формат
   - `courseType`, `status`, `priority`: должны быть допустимыми значениями enum
   - `message`: максимум 1000 символов

2. **Методы преобразования в enum**:
   - `getCourseTypeEnum()`: преобразует строку в `CourseType` или возвращает null
   - `getStatusEnum()`: преобразует строку в `Status` или возвращает null
   - `getPriorityEnum()`: преобразует строку в `Priority` или возвращает null
   - Все методы обрабатывают регистр (toUpperCase()) и возвращают null при ошибке

### 4.3 Реализация сервиса (ClientsServiceImpl.updateClient)
1. **Поиск клиента**:
   - Использовать `clientsRepository.findById(id)`
   - Если клиент не найден, вызвать `ExceptionFactory.clientNotFound(id)`

2. **Дополнительная валидация** (метод `validateClientUpdate`):
   - Проверить, что email содержит символ "@" (базовая проверка)
   - При необходимости добавить другие бизнес-правила

3. **Маппинг обновлений**:
   - Вызвать `clientsMapper.updateEntity(client, dto)`
   - Маппер автоматически обновит поля, игнорируя null значения

4. **Сохранение в БД**:
   - Вызвать `clientsRepository.save(client)`
   - Обернуть в try-catch для обработки исключений БД

5. **Логирование**:
   - Записать в лог информацию об обновлении (ID и processedBy)

6. **Преобразование в DTO ответа**:
   - Вызвать `clientsMapper.toAdminResponse(updatedClient)`

7. **WebSocket уведомления**:
   - Вызвать `webSocketPublisher.publishApplicationUpdated(responseDto)`
   - Получить свежую статистику: `getStats()`
   - Вызвать `webSocketPublisher.publishStatsUpdated(stats)`

8. **Обработка исключений**:
   - `BusinessException` - пробрасывать дальше
   - Другие исключения - оборачивать в `PersistenceException.update()`

### 4.4 Маппинг (ClientsMapper)
1. **Метод `updateEntity`**:
   - `@Mapping(target = "id", ignore = true)` - ID не обновляется
   - `@Mapping(target = "courseType", source = "dto.courseTypeEnum")` - с игнорированием null
   - `@Mapping(target = "status", source = "dto.statusEnum")` - с игнорированием null
   - `@Mapping(target = "priority", source = "dto.priorityEnum")` - с игнорированием null
   - `@Mapping(target = "source", source = "dto.source")` - с игнорированием null
   - `@Mapping(target = "updatedAt", expression = "java(java.time.OffsetDateTime.now())")` - всегда обновлять

2. **Метод `@AfterMapping setProcessed`**:
   - Если `processedBy` указан и не пустой:
     - Установить `client.setProcessedBy(dto.getProcessedBy())`
     - Установить `client.setProcessedAt(OffsetDateTime.now())`

3. **Метод `toAdminResponse`**:
   - Маппинг основных полей Entity в DTO
   - Преобразование статуса и приоритета в локализованные метки
   - Форматирование дат в строки и отформатированные строки

### 4.5 WebSocket уведомления
1. **`publishApplicationUpdated`**:
   - Создать Map с ключами: `"type" = "APPLICATION_UPDATED"`, `"application" = application`
   - Отправить через `messagingTemplate.convertAndSend("/topic/applications", message)`
   - Вывести в консоль для отладки

2. **`publishStatsUpdated`**:
   - Создать Map с ключами: `"type" = "STATS_UPDATED"`, `"stats" = stats`
   - Отправить через `messagingTemplate.convertAndSend("/topic/applications", message)`
   - Вывести в консоль для отладки

### 4.6 Обработка исключений
1. **ClientNotFoundException** (HTTP 404):
   - Сообщение: "Заявка с ID {id} не найдена"
   - Создается через `ExceptionFactory.clientNotFound(id)`

2. **PersistenceException** (HTTP 500):
   - Сообщение: "Ошибка при выполнении операции 'обновление' для сущности 'клиент'"
   - Создается через `PersistenceException.update("клиент", e)`

3. **ValidationException** (HTTP 400):
   - Возникает автоматически при невалидных данных в DTO
   - Также может быть создана через `ExceptionFactory.validationError()`

## 5. Примеры запросов и ответов

### 5.1 Успешное обновление всех полей
**Request:**
```http
PUT /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{
  "name": "Иван Петров",
  "email": "ivan.petrov@example.com",
  "phone": "+79161234567",
  "message": "Интересуюсь курсом по бэкенду, есть вопросы по программе",
  "courseType": "BACKEND",
  "status": "PROCESSED",
  "priority": "HIGH",
  "source": "Лендинг",
  "processedBy": "admin@covenantcode.ru"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Иван Петров",
    "email": "ivan.petrov@example.com",
    "phone": "+79161234567",
    "message": "Интересуюсь курсов по бэкенду, есть вопросы по программе",
    "courseType": "BACKEND",
    "status": "PROCESSED",
    "priority": "HIGH",
    "statusLabel": "В обработке",
    "priorityLabel": "Высокий",
    "source": "Лендинг",
    "createdAt": "2024-01-15T14:30:00Z",
    "updatedAt": "2024-01-16T11:45:00Z",
    "processedAt": "2024-01-16T11:45:00Z",
    "processedBy": "admin@covenantcode.ru",
    "formattedCreatedAt": "15.01.2024 14:30",
    "formattedUpdatedAt": "16.01.2024 11:45",
    "formattedProcessedAt": "16.01.2024 11:45"
  }
}
```

### 5.2 Частичное обновление (только некоторые поля)
**Request:**
```http
PUT /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{
  "name": "Иван Петров",
  "email": "ivan@example.com",
  "phone": "+79161234567",
  "status": "DONE"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Иван Петров",
    "email": "ivan@example.com",
    "phone": "+79161234567",
    "message": "Старое сообщение сохраняется",
    "courseType": "BACKEND",
    "status": "DONE",
    "priority": "MEDIUM",
    "statusLabel": "Завершено",
    "priorityLabel": "Средний",
    "source": "Лендинг",
    "createdAt": "2024-01-15T14:30:00Z",
    "updatedAt": "2024-01-16T11:50:00Z",
    "processedAt": "2024-01-15T14:30:00Z",
    "processedBy": null,
    "formattedCreatedAt": "15.01.2024 14:30",
    "formattedUpdatedAt": "16.01.2024 11:50",
    "formattedProcessedAt": "15.01.2024 14:30"
  }
}
```

### 5.3 Клиент не найден
**Request:**
```http
PUT /api/v1/admin/clients/00000000-0000-0000-0000-000000000000
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{
  "name": "Иван",
  "email": "ivan@example.com"
}
```

**Response (404 Not Found):**
```json
{
  "success": false,
  "error": {
    "code": "CLIENT_NOT_FOUND",
    "description": "Заявка не найдена",
    "message": "Заявка с ID 00000000-0000-0000-0000-000000000000 не найдена",
    "details": {
      "clientId": "00000000-0000-0000-0000-000000000000"
    }
  }
}
```

### 5.4 Невалидные данные
**Request:**
```http
PUT /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{
  "name": "",
  "email": "invalid-email",
  "courseType": "INVALID_TYPE"
}
```

**Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "description": "Ошибка валидации",
    "message": "Ошибка валидации запроса",
    "details": {
      "name": "Имя обязательно",
      "email": "Неверный формат email",
      "courseType": "Недопустимый тип курса. Допустимые значения: FULLSTACK, FRONTEND, BACKEND"
    }
  }
}
```

### 5.5 SQL для тестирования
```sql
-- Создание тестового клиента
INSERT INTO clients (
    id, name, email, phone, message, course_type, status, priority, source,
    created_at, updated_at, processed_at, processed_by
) VALUES (
    '123e4567-e89b-12d3-a456-426614174000',
    'Тестовый Клиент',
    'test@example.com',
    '+79161234567',
    'Тестовое сообщение',
    'BACKEND',
    'NEW',
    'MEDIUM',
    'Лендинг',
    NOW() - INTERVAL '2 days',
    NOW() - INTERVAL '2 days',
    NULL,
    NULL
);

-- Проверка данных до обновления
SELECT * FROM clients WHERE id = '123e4567-e89b-12d3-a456-426614174000';

-- Проверка данных после обновления
SELECT * FROM clients WHERE id = '123e4567-e89b-12d3-a456-426614174000';
```

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`AdminClientsControllerTest`)
1. **Тест успешного обновления**
   - Мок сервиса, возвращающего DTO
   - Проверка HTTP 200
   - Проверка структуры ResponseWrapper
   - Проверка вызова сервиса с правильными параметрами

2. **Тест валидации DTO**
   - Пустое имя → HTTP 400
   - Невалидный email → HTTP 400
   - Невалидный курс → HTTP 400
   - Проверка работы аннотаций `@Valid`

3. **Тест ошибок сервиса**
   - `ClientNotFoundException` → HTTP 404
   - `PersistenceException` → HTTP 500

### 6.2 Тесты сервиса (`ClientsServiceImplTest`)
1. **Тест успешного обновления всех полей**
   - Мок репозитория с существующим клиентом
   - Проверка вызова маппера `updateEntity`
   - Проверка сохранения в репозитории
   - Проверка логирования
   - Проверка WebSocket вызовов

2. **Тест частичного обновления**
   - Обновление только статуса
   - Проверка, что другие поля не изменились
   - Проверка установки processedAt при указании processedBy

3. **Тест клиента не найден**
   - Мок репозитория с `Optional.empty()`
   - Проверка выбрасывания `ClientNotFoundException`

4. **Тест дополнительной валидации**
   - Email без "@" → `ValidationException`
   - Проверка вызова `validateClientUpdate`

5. **Тест обработки исключений БД**
   - Мок репозитория с исключением при сохранении
   - Проверка выбрасывания `PersistenceException.update`

### 6.3 Тесты маппера (`ClientsMapperTest`)
1. **Тест `updateEntity` с полным DTO**
   - Проверка обновления всех полей
   - Проверка игнорирования null значений
   - Проверка автоматической установки updatedAt

2. **Тест `updateEntity` с частичным DTO**
   - Проверка, что неуказанные поля не меняются
   - Проверка работы `@AfterMapping setProcessed`

3. **Тест `toAdminResponse`**
   - Проверка маппинга всех полей Entity в DTO
   - Проверка форматирования дат
   - Проверка локализованных меток статуса и приоритета

### 6.4 Интеграционные тесты (`AdminClientsControllerIntegrationTest`)
1. **Успешный PUT запрос**
   - Создание тестового клиента в тестовой БД
   - Аутентификация тестового пользователя
   - Отправка запроса на обновление
   - Проверка HTTP 200
   - Проверка обновленных данных в ответе
   - Проверка изменений в БД

2. **Запрос с невалидными данными**
   - Отправка пустого имени
   - Проверка HTTP 400 и структуры ошибки
   - Проверка, что данные в БД не изменились

3. **Запрос неавторизованным пользователем**
   - Отправка без токена
   - Проверка HTTP 401

4. **Запрос пользователем без прав**
   - Аутентификация пользователя с ролью USER
   - Проверка HTTP 403

### 6.5 Тесты WebSocket (`WebSocketPublisherTest`)
1. **Тест `publishApplicationUpdated`**
   - Мок `messagingTemplate`
   - Проверка вызова `convertAndSend` с правильными параметрами
   - Проверка структуры отправляемого сообщения

2. **Тест `publishStatsUpdated`**
   - Мок `messagingTemplate`
   - Проверка вызова `convertAndSend` с правильными параметрами
   - Проверка типа сообщения "STATS_UPDATED"

## 7. Критерии успеха

1. ✅ Эндпоинт доступен по пути `/api/v1/admin/clients/{id}`
2. ✅ Используется HTTP метод PUT
3. ✅ Реализована аутентификация и авторизация (роли ADMIN, MODERATOR, SUPPORT)
4. ✅ Входные данные валидируются автоматически через аннотации
5. ✅ При невалидных данных возвращается HTTP 400 с описанием ошибок
6. ✅ При отсутствии клиента возвращается HTTP 404
7. ✅ При успешном обновлении возвращается HTTP 200 с обновленными данными
8. ✅ Реализована бизнес-логика в сервисном слое
9. ✅ Используется MapStruct для маппинга между Entity и DTO
10. ✅ При обновлении автоматически устанавливается `updatedAt`
11. ✅ При указании `processedBy` устанавливаются `processedBy` и `processedAt`
12. ✅ Null значения в DTO игнорируются при обновлении
13. ✅ Операция обернута в транзакцию (`@Transactional`)
14. ✅ Реализовано логирование операции
15. ✅ Отправляются WebSocket уведомления об обновлении и изменении статистики
16. ✅ Обработаны исключения БД с возвратом HTTP 500
17. ✅ Созданы модульные тесты для контроллера
18. ✅ Созданы модульные тесты для сервиса
19. ✅ Созданы тесты для маппера
20. ✅ Созданы интеграционные тесты

---

**Примечания для студентов:**
- Обратите внимание на работу с `@Valid` аннотациями - Spring автоматически валидирует DTO
- Enum поля в DTO приходят как строки, преобразуйте их через методы `getXxxEnum()`
- WebSocket уведомления отправляются асинхронно, не блокируя основной поток
- Для тестирования используйте Mockito для мокинга зависимостей
- Проверьте, что транзакция работает правильно (включите логирование SQL)