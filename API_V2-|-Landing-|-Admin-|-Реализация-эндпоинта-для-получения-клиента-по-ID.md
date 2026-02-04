# Техническое задание: Реализация эндпоинта для получения клиента по ID

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура получения данных](#3-архитектура-получения-данных)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Цель задачи

Создать защищенный REST API эндпоинт для получения детальной информации о конкретном клиенте по его уникальному идентификатору. Эндпоинт должен возвращать полные данные клиента в формате, подходящем для административной панели.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `GET`
- **URL**: `/api/v1/admin/clients/{id}`
- **Тип содержимого**: `application/json`
- **Аутентификация**: требуется
- **Роли**: ADMIN, MODERATOR, SUPPORT
- **Параметр пути**: `id` (UUID клиента)

### 2.2 Выходные данные (Response)
**Успешный ответ (HTTP 200):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | true |
| `result` | ClientsAdminRsDto | Полные данные клиента |

**Ошибочный ответ (HTTP 404):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | false |
| `error.code` | String | "CLIENT_NOT_FOUND" |
| `error.description` | String | "Заявка не найдена" |
| `error.message` | String | "Заявка с ID {id} не найдена" |
| `error.details` | Object | `{"clientId": "uuid"}` |

### 2.3 Структура ответа ClientsAdminRsDto
- **Основная информация**: `id`, `name`, `email`, `phone`, `message`
- **Классификация**: `courseType`, `status`, `priority`
- **Локализованные метки**: `statusLabel`, `priorityLabel` (русские названия)
- **Источник**: `source`
- **Даты в ISO формате**: `createdAt`, `updatedAt`, `processedAt`
- **Отформатированные даты**: `formattedCreatedAt`, `formattedUpdatedAt`, `formattedProcessedAt`
- **Обработчик**: `processedBy`

## 3. Архитектура получения данных

### 3.1 Компоненты
1. **AdminClientsController** - контроллер для обработки запроса
2. **ClientsService** - сервисный слой с бизнес-логикой
3. **ClientsRepository** - репозиторий для доступа к данным
4. **ClientsMapper** - маппер Entity ↔ DTO
5. **ExceptionFactory** - фабрика для создания исключений

### 3.2 Поток данных
```
HTTP GET /api/v1/admin/clients/{id} → AdminClientsController
                                       │
                                       ▼
                              ClientsService.getClientById(id)
                                       │
                                       ▼
                       ClientsRepository.findById(id)
                                       │
                                       ├── Если найден → Clients
                                       │
                                       └── Если не найден → ClientNotFoundException
                                       │
                                       ▼
                          ClientsMapper.toAdminResponse()
                                       │
                                       ▼
                   ResponseWrapper<ClientsAdminRsDto>
```

## 4. Алгоритм выполнения

### 4.1 Добавление метода в существующий контроллер
1. **Расположение**: Метод добавляется в класс `AdminClientsController`
2. **Метод**: `getClientById(UUID id)`
3. **Путь**: `/{id}` (полный путь: `/api/v1/admin/clients/{id}`)

### 4.2 Аннотации метода
- `@GetMapping("/{id}")` - HTTP GET метод с параметром пути
- `@Operation` - описание для Swagger:
  - `summary`: "Получить клиента по ID"
  - `description`: "Возвращает детальную информацию о клиенте по его идентификатору"
- `@ApiResponses` - документация ответов:
  - `200`: "Клиент найден"
  - `404`: "Клиент не найден"
  - `401`: "Требуется аутентификация"
  - `403`: "Недостаточно прав"
- `@Parameter` - описание параметра `id` для Swagger

### 4.3 Реализация метода
1. **Параметр**: `@PathVariable UUID id` - UUID из пути запроса
2. **Вызов сервиса**: `clientsService.getClientById(id)`
3. **Возврат результата**: `ResponseWrapper.success(client)`

### 4.4 Сервис (`ClientsServiceImpl`)
1. **Метод `getClientById`**:
   - Аннотация: `@Transactional(readOnly = true)`
   - Поиск клиента: `clientsRepository.findById(id)`
   - Если не найден: `ExceptionFactory.clientNotFound(id)`
   - Маппинг: `clientsMapper.toAdminResponse(client)`

### 4.5 Маппер (`ClientsMapper`)
1. **Метод `toAdminResponse`**:
   - Основные поля: прямое маппирование
   - Локализованные метки: `getStatusLabel`, `getPriorityLabel`
   - Даты: `offsetDateTimeToString` (ISO формат)
   - Форматированные даты: `formatOffsetDateTime` (человекочитаемый формат)

### 4.6 Репозиторий (`ClientsRepository`)
1. **Стандартный метод**: `findById(UUID id)` унаследован от `JpaRepository`
2. **Возвращает**: `Optional<Clients>`

### 4.7 Обработка исключений
1. **ClientNotFoundException** - создается через `ExceptionFactory.clientNotFound(id)`
2. **Глобальный обработчик** (`GlobalExceptionHandler`) преобразует в ResponseWrapper с HTTP 404

## 5. Примеры запросов и ответов

### 5.1 Успешный запрос (клиент найден)
**Request:**
```
GET /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000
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
    "message": "Хотел бы узнать подробнее о курсе по Backend разработке",
    "courseType": "BACKEND",
    "status": "PROCESSED",
    "priority": "HIGH",
    "statusLabel": "В обработке",
    "priorityLabel": "Высокий",
    "source": "Лендинг",
    "createdAt": "2024-01-15T14:30:00Z",
    "updatedAt": "2024-01-16T10:15:00Z",
    "processedAt": "2024-01-16T10:15:00Z",
    "processedBy": "admin@covenantcode.ru",
    "formattedCreatedAt": "15.01.2024 14:30",
    "formattedUpdatedAt": "16.01.2024 10:15",
    "formattedProcessedAt": "16.01.2024 10:15"
  }
}
```

### 5.2 Клиент не найден
**Request:**
```
GET /api/v1/admin/clients/00000000-0000-0000-0000-000000000000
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

### 5.3 Неверный формат UUID
**Request:**
```
GET /api/v1/admin/clients/invalid-uuid
```

**Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "BAD_REQUEST",
    "description": "Некорректный запрос",
    "message": "Неверный формат UUID"
  }
}
```

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`AdminClientsControllerTest`)
1. **Тест успешного получения клиента**
   - Мок сервиса с возвратом DTO
   - Проверка HTTP 200, структуры ResponseWrapper
   - Проверка вызова сервиса с правильным UUID

2. **Тест клиента не найден**
   - Мок сервиса с `ClientNotFoundException`
   - Проверка, что исключение пробрасывается дальше

3. **Тест параметра пути**
   - Проверка валидации UUID формата
   - Проверка аннотации `@PathVariable`

### 6.2 Тесты сервиса (`ClientsServiceImplTest`)
1. **Тест `getClientById` - клиент найден**
   - Мок репозитория с возвратом `Optional.of(client)`
   - Мок маппера с возвратом DTO
   - Проверка вызова `findById` с правильным ID
   - Проверка вызова маппера

2. **Тест `getClientById` - клиент не найден**
   - Мок репозитория с `Optional.empty()`
   - Проверка выбрасывания `ClientNotFoundException`
   - Проверка, что исключение создано через `ExceptionFactory`

3. **Тест транзакционности**
   - Проверка аннотации `@Transactional(readOnly = true)`

### 6.3 Тесты маппера (`ClientsMapperTest`)
1. **Тест `toAdminResponse` с полными данными**
   - Создание тестового клиента со всеми полями
   - Проверка маппинга всех полей
   - Проверка форматирования дат

2. **Тест `toAdminResponse` с null значениями**
   - Клиент с null в `processedAt` и `processedBy`
   - Проверка корректной обработки null

3. **Тест квалифицированных методов**
   - Проверка `getStatusLabel` для всех статусов
   - Проверка `getPriorityLabel` для всех приоритетов
   - Проверка форматирования дат

### 6.4 Интеграционные тесты (`AdminClientsControllerIntegrationTest`)
1. **Успешный GET запрос с существующим ID**
   - Создание тестового клиента в БД
   - Аутентификация пользователя с нужной ролью
   - Запрос по реальному ID
   - Проверка HTTP 200 и всех полей ответа

2. **Запрос с несуществующим ID**
   - Проверка HTTP 404 и структуры ошибки
   - Проверка кода ошибки "CLIENT_NOT_FOUND"

3. **Запрос с неверным форматом ID**
   - Проверка HTTP 400
   - Проверка сообщения об ошибке валидации

4. **Запрос без аутентификации**
   - Проверка HTTP 401 или редиректа

5. **Запрос с недостаточными правами**
   - Аутентификация пользователя с ролью USER
   - Проверка HTTP 403

### 6.5 Тесты обработки исключений
1. **Тест `ClientNotFoundException`**
   - Проверка всех полей исключения
   - Проверка HTTP статуса NOT_FOUND
   - Проверка деталей в `error.details`

## 7. Критерии успеха

1. ✅ Метод `getClientById` добавлен в `AdminClientsController`
2. ✅ Используются правильные аннотации для Swagger документации
3. ✅ Метод принимает `@PathVariable UUID id`
4. ✅ Возвращается `ResponseWrapper<ClientsAdminRsDto>`
5. ✅ Реализован метод `getClientById` в сервисе
6. ✅ Используется `ExceptionFactory.clientNotFound()` для отсутствующего клиента
7. ✅ Маппер `toAdminResponse` корректно преобразует Entity → DTO
8. ✅ Все поля DTO заполняются, включая локализованные метки
9. ✅ Даты предоставляются в двух форматах: ISO и отформатированном
10. ✅ Endpoint защищен аутентификацией и ролями
11. ✅ Обработка ошибок через глобальный обработчик исключений
12. ✅ HTTP 404 при отсутствии клиента с корректной структурой ошибки
13. ✅ Созданы модульные тесты для контроллера
14. ✅ Созданы модульные тесты для сервиса
15. ✅ Созданы тесты маппера
16. ✅ Созданы интеграционные тесты
17. ✅ Все тесты проходят успешно
18. ✅ Swagger UI отображает endpoint с параметром пути
19. ✅ Документация включает все возможные коды ответов
20. ✅ UUID параметр правильно документирован в Swagger

---

**Примечание**: Для production можно рассмотреть добавление кэширования для часто запрашиваемых клиентов. Также можно добавить проверку прав доступа к конкретному клиенту (например, если у разных администраторов разные права на просмотр клиентов). При необходимости можно расширить ответ дополнительной информацией, такой как история изменений статуса.