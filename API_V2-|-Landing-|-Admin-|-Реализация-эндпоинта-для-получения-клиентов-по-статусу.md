# Техническое задание: Реализация эндпоинта для получения клиентов по статусу

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура получения по статусу](#3-архитектура-получения-по-статусу)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Цель задачи

Создать защищенный REST API эндпоинт для получения списка клиентов с определенным статусом. Эндпоинт должен принимать статус в качестве параметра пути, валидировать его и возвращать отфильтрованный список клиентов, отсортированный по дате создания.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `GET`
- **URL**: `/api/v1/admin/clients/status/{status}`
- **Тип содержимого**: `application/json`
- **Аутентификация**: требуется
- **Роли**: ADMIN, MODERATOR, SUPPORT
- **Параметр пути**: `status` (строка - значение статуса)

### 2.2 Допустимые значения статуса
| Значение | Описание на русском | Статус в системе |
|----------|---------------------|------------------|
| `NEW` | Новые заявки | Status.NEW |
| `PROCESSED` | В обработке | Status.PROCESSED |
| `DONE` | Обработано | Status.DONE |

### 2.3 Выходные данные (Response)
**Успешный ответ (HTTP 200):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | true |
| `result` | List<ClientsAdminRsDto> | Список клиентов с указанным статусом |

**Ошибочный ответ (HTTP 400 - некорректный статус):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | false |
| `error.code` | String | "VALIDATION_ERROR" |
| `error.description` | String | "Ошибка валидации" |
| `error.message` | String | "Некорректный статус: {переданное значение}" |

**Ошибочный ответ (HTTP 500 - внутренняя ошибка):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | false |
| `error.code` | String | "INTERNAL_ERROR" |
| `error.description` | String | "Внутренняя ошибка сервера" |
| `error.message` | String | "Ошибка при получении клиентов по статусу" |

## 3. Архитектура получения по статусу

### 3.1 Компоненты
1. **AdminClientsController** - контроллер для обработки запроса
2. **ClientsService** - сервисный слой с бизнес-логикой
3. **ClientsRepository** - репозиторий с методом поиска по статусу
4. **ClientsMapper** - маппер Entity ↔ DTO
5. **ExceptionFactory** - фабрика для создания исключений

### 3.2 Поток данных
```
HTTP GET /status/{status} → AdminClientsController
                              │
                              ▼
                ClientsService.getClientsByStatus(status)
                              │
                              ├── Преобразование строки → Status enum
                              │
                              ├── Если некорректный статус → ValidationException
                              │
                              ▼
               ClientsRepository.findByStatus(statusEnum, sort)
                              │
                              ▼
               ClientsMapper.toAdminResponseList(clients)
                              │
                              ▼
            ResponseWrapper<List<ClientsAdminRsDto>>
```

## 4. Алгоритм выполнения

### 4.1 Добавление метода в существующий контроллер
1. **Расположение**: Метод добавляется в класс `AdminClientsController`
2. **Метод**: `getClientsByStatus(String status)`
3. **Путь**: `/status/{status}` (полный путь: `/api/v1/admin/clients/status/{status}`)

### 4.2 Аннотации метода
- `@GetMapping("/status/{status}")` - HTTP GET метод с параметром пути
- `@Operation` - описание для Swagger:
  - `summary`: "Получить клиентов по статусу"
  - `description`: "Возвращает список клиентов с указанным статусом"
- `@ApiResponses` - документация ответов:
  - `200`: "Успешно получен список клиентов"
  - `400`: "Некорректный статус"
  - `401`: "Требуется аутентификация"
  - `403`: "Недостаточно прав"
- `@Parameter` - описание параметра `status` с допустимыми значениями

### 4.3 Реализация метода
1. **Параметр**: `@PathVariable String status` - строка статуса из пути
2. **Вызов сервиса**: `clientsService.getClientsByStatus(status)`
3. **Возврат результата**: `ResponseWrapper.success(clients)`

### 4.4 Сервис (`ClientsServiceImpl`)
1. **Метод `getClientsByStatus`**:
   - Аннотация: `@Transactional(readOnly = true)`
   - Преобразование строки в Enum: `Status.valueOf(status.toUpperCase())`
   - Обработка `IllegalArgumentException`: выбрасывание `ValidationException`
   - Получение данных: `clientsRepository.findByStatus(statusEnum, Sort.by("createdAt").descending())`
   - Маппинг: `clientsMapper.toAdminResponseList(clients)`
   - Обработка общих исключений: выбрасывание `internalError`

### 4.5 Репозиторий (`ClientsRepository`)
1. **Добавление метода**: `findByStatus(Status status, Sort sort)`
   - Возвращает: `List<Clients>`
   - Принимает параметр сортировки
   - Автоматически генерируется Spring Data JPA

### 4.6 Маппер (`ClientsMapper`)
1. **Проверка метода**: `toAdminResponseList(List<Clients> clients)`
   - Должен быть уже реализован для предыдущих задач
   - Преобразует список Entity в список DTO

### 4.7 Обработка исключений
1. **ValidationException** - при некорректном значении статуса
2. **BusinessException** - при внутренних ошибках сервера
3. **Глобальный обработчик** преобразует исключения в соответствующие HTTP статусы

## 5. Примеры запросов и ответов

### 5.1 Успешный запрос (статус NEW)
**Request:**
```
GET /api/v1/admin/clients/status/NEW
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "name": "Иван Петров",
      "email": "ivan@example.com",
      "phone": "+79161234567",
      "message": "Интересуюсь курсом",
      "courseType": "BACKEND",
      "status": "NEW",
      "priority": "MEDIUM",
      "statusLabel": "Новые",
      "priorityLabel": "Средний",
      "source": "Лендинг",
      "createdAt": "2024-01-15T14:30:00Z",
      "updatedAt": "2024-01-15T14:30:00Z",
      "processedAt": null,
      "processedBy": null,
      "formattedCreatedAt": "15.01.2024 14:30",
      "formattedUpdatedAt": "15.01.2024 14:30",
      "formattedProcessedAt": null
    },
    {
      "id": "223e4567-e89b-12d3-a456-426614174001",
      "name": "Анна Смирнова",
      "email": "anna@example.com",
      "phone": "+79161234568",
      "message": null,
      "courseType": "FRONTEND",
      "status": "NEW",
      "priority": "HIGH",
      "statusLabel": "Новые",
      "priorityLabel": "Высокий",
      "source": "Лендинг",
      "createdAt": "2024-01-14T10:15:00Z",
      "updatedAt": "2024-01-14T10:15:00Z",
      "processedAt": null,
      "processedBy": null,
      "formattedCreatedAt": "14.01.2024 10:15",
      "formattedUpdatedAt": "14.01.2024 10:15",
      "formattedProcessedAt": null
    }
  ]
}
```

### 5.2 Некорректный статус
**Request:**
```
GET /api/v1/admin/clients/status/INVALID_STATUS
```

**Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "description": "Ошибка валидации",
    "message": "Некорректный статус: INVALID_STATUS"
  }
}
```

### 5.3 Пустой список (нет клиентов со статусом)
**Request:**
```
GET /api/v1/admin/clients/status/DONE
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": []
}
```

### 5.4 Регистронезависимость
**Request (нижний регистр):**
```
GET /api/v1/admin/clients/status/new
```
**Request (смешанный регистр):**
```
GET /api/v1/admin/clients/status/Processed
```

**Response:** Оба запроса работают корректно благодаря `toUpperCase()`

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`AdminClientsControllerTest`)
1. **Тест успешного получения по статусу**
   - Мок сервиса с возвратом списка DTO
   - Проверка HTTP 200, структуры ResponseWrapper
   - Проверка вызова сервиса с правильным статусом

2. **Тест с некорректным статусом**
   - Мок сервиса с `ValidationException`
   - Проверка пробрасывания исключения

3. **Тест регистронезависимости**
   - Проверка работы с разными регистрами статуса

### 6.2 Тесты сервиса (`ClientsServiceImplTest`)
1. **Тест `getClientsByStatus` - успешный**
   - Мок репозитория с возвратом списка клиентов
   - Мок маппера с возвратом списка DTO
   - Проверка преобразования статуса в верхний регистр
   - Проверка сортировки по `createdAt DESC`

2. **Тест с некорректным статусом**
   - Проверка выбрасывания `ValidationException`
   - Проверка сообщения об ошибке

3. **Тест пустого результата**
   - Мок репозитория с пустым списком
   - Проверка возврата пустого списка DTO

4. **Тест обработки исключений БД**
   - Мок репозитория с исключением
   - Проверка выбрасывания `internalError`

### 6.3 Тесты репозитория (`ClientsRepositoryTest`)
1. **Тест `findByStatus` с сортировкой**
   - Создание тестовых данных в БД
   - Проверка фильтрации по статусу
   - Проверка сортировки по дате создания

2. **Тест разных статусов**
   - Проверка работы для всех значений Status enum

### 6.4 Интеграционные тесты (`AdminClientsControllerIntegrationTest`)
1. **Успешный GET запрос с корректным статусом**
   - Создание тестовых клиентов с разными статусами
   - Аутентификация пользователя
   - Проверка фильтрации и сортировки

2. **Запрос с некорректным статусом**
   - Проверка HTTP 400
   - Проверка структуры ошибки

3. **Запрос с разными регистрами**
   - Проверка работы `new`, `NEW`, `New`

4. **Запрос без аутентификации**
   - Проверка HTTP 401

5. **Запрос с недостаточными правами**
   - Проверка HTTP 403

### 6.5 Тесты обработки исключений
1. **Тест `ValidationException`**
   - Проверка кода ошибки "VALIDATION_ERROR"
   - Проверка HTTP статуса 400

2. **Тест `BusinessException` для внутренних ошибок**
   - Проверка кода ошибки "INTERNAL_ERROR"
   - Проверка HTTP статуса 500

## 7. Критерии успеха

1. ✅ Метод `getClientsByStatus` добавлен в `AdminClientsController`
2. ✅ Используются правильные аннотации для Swagger документации
3. ✅ Метод принимает `@PathVariable String status`
4. ✅ Возвращается `ResponseWrapper<List<ClientsAdminRsDto>>`
5. ✅ Реализован метод `getClientsByStatus` в сервисе
6. ✅ Реализован метод `findByStatus` в репозитории
7. ✅ Проверка существования метода `toAdminResponseList` в маппере
8. ✅ Преобразование строки статуса в Enum с `toUpperCase()`
9. ✅ Обработка `IllegalArgumentException` через `ExceptionFactory.validationError`
10. ✅ Обработка общих исключений через `ExceptionFactory.internalError`
11. ✅ Сортировка по `createdAt DESC`
12. ✅ Регистронезависимость параметра статуса
13. ✅ Endpoint защищен аутентификацией и ролями
14. ✅ Документация Swagger включает допустимые значения статуса
15. ✅ HTTP 400 при некорректном статусе
16. ✅ HTTP 200 с пустым списком при отсутствии клиентов
17. ✅ Созданы модульные тесты для контроллера
18. ✅ Созданы модульные тесты для сервиса
19. ✅ Созданы интеграционные тесты
20. ✅ Все тесты проходят успешно

---

**Примечание**: Для production можно рассмотреть добавление пагинации для этого endpoint, особенно если ожидается большое количество клиентов с определенными статусами. Также можно добавить кэширование результатов, так как данные о клиентах по статусу могут запрашиваться часто. При необходимости можно расширить функциональность для поддержки нескольких статусов через разделитель (например, `/status/NEW,PROCESSED`).