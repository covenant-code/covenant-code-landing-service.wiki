# Техническое задание: Реализация эндпоинта для обновления статуса клиента

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура обновления статуса](#3-архитектура-обновления-статуса)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Цель задачи

Создать защищенный REST API эндпоинт для изменения статуса клиента. Эндпоинт должен принимать новый статус, проверять допустимость перехода статусов, обновлять данные клиента в базе данных и возвращать обновленные данные.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `PUT`
- **URL**: `/api/v1/admin/clients/{id}/status`
- **Тип содержимого**: `application/json`
- **Аутентификация**: требуется
- **Роли**: ADMIN, MODERATOR, SUPPORT

### 2.2 Параметры запроса
**Параметр пути:**
| Параметр | Тип | Описание |
|----------|-----|----------|
| `id` | UUID | Уникальный идентификатор клиента |

**Тело запроса (JSON):**
| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|--------------|-----------|----------|
| `status` | String | Да | `@ValidEnum(enumClass=Status.class)` | Новый статус клиента |
| `processedBy` | String | Нет | - | Имя администратора, обработавшего заявку |

### 2.3 Допустимые переходы статусов
| Текущий статус → Новый статус | Разрешено | Комментарий |
|-----------------------------|-----------|-------------|
| NEW → PROCESSED | ✅ | Нормальный переход |
| NEW → DONE | ✅ | Пропуск обработки |
| PROCESSED → DONE | ✅ | Завершение обработки |
| DONE → [любой кроме DONE] | ❌ | Запрещено менять завершенный статус |
| [любой] → [тот же самый] | ✅ | Повторная установка того же статуса |

### 2.4 Выходные данные (Response)
**Успешный ответ (HTTP 200):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | true |
| `result` | ClientsAdminRsDto | Обновленные данные клиента |

**Ошибочные ответы:**
| HTTP | Код ошибки | Причина |
|------|------------|---------|
| 400 | VALIDATION_ERROR | Невалидный статус в запросе |
| 400 | INVALID_CLIENT_STATUS | Недопустимое изменение статуса |
| 404 | CLIENT_NOT_FOUND | Клиент не найден |
| 500 | INTERNAL_ERROR | Внутренняя ошибка сервера |

## 3. Архитектура обновления статуса

### 3.1 Компоненты
1. **AdminClientsController** - контроллер для обработки запроса
2. **ClientsService** - сервисный слой с бизнес-логикой
3. **ClientsRepository** - репозиторий для доступа к данным
4. **ClientsMapper** - маппер для обновления Entity
5. **ExceptionFactory** - фабрика для создания исключений

### 3.2 Поток данных
```
PUT /{id}/status → AdminClientsController
                     │
                     ▼
           ClientsService.updateStatus(id, dto)
                     │
                     ├── Поиск клиента по ID
                     │    │
                     │    └── Если не найден → ClientNotFoundException
                     │
                     ├── Валидация перехода статусов
                     │    │
                     │    └── Если невалидно → InvalidClientStatusException
                     │
                     ├── Маппинг обновлений через ClientsMapper
                     │
                     ├── Сохранение в БД
                     │
                     ├── Логирование изменения
                     │
                     ├── Маппинг Entity → DTO ответа
                     │
                     ▼
           ResponseWrapper<ClientsAdminRsDto>
```

## 4. Алгоритм выполнения

### 4.1 Добавление метода в существующий контроллер
1. **Расположение**: Метод добавляется в класс `AdminClientsController`
2. **Метод**: `updateStatus(UUID id, ClientsStatusRqDto statusDto)`
3. **Путь**: `/{id}/status` (полный путь: `/api/v1/admin/clients/{id}/status`)

### 4.2 Аннотации метода
- `@PutMapping("/{id}/status")` - HTTP PUT метод
- `@Operation` - описание для Swagger:
  - `summary`: "Обновить статус клиента"
  - `description`: "Изменяет статус клиента на указанный"
- `@ApiResponses` - документация ответов:
  - `200`: "Статус успешно обновлен"
  - `400`: "Некорректные данные запроса"
  - `404`: "Клиент не найден"
  - `401`: "Требуется аутентификация"
  - `403`: "Недостаточно прав"

### 4.3 Реализация метода
1. **Параметры**:
   - `@PathVariable UUID id` - ID клиента
   - `@Valid @RequestBody ClientsStatusRqDto statusDto` - DTO с новым статусом
2. **Вызов сервиса**: `clientsService.updateStatus(id, statusDto)`
3. **Возврат результата**: `ResponseWrapper.success(client)`

### 4.4 DTO запроса (`ClientsStatusRqDto`)
1. **Валидация**: `@ValidEnum(enumClass=Status.class)` - проверка допустимого статуса
2. **Метод `getStatusEnum()`**:
   - Преобразует строку статуса в Enum
   - Обрабатывает регистр (toUpperCase())
   - Возвращает null при некорректном значении

### 4.5 Сервис (`ClientsServiceImpl`)
1. **Метод `updateStatus`**:
   - Аннотация: `@Transactional`
   - Поиск клиента: `clientsRepository.findById(id)`
   - Если не найден: `ExceptionFactory.clientNotFound(id)`
   - Валидация перехода: `validateStatusChange(currentStatus, newStatus)`
   - Обновление через маппер: `clientsMapper.updateStatus(client, statusDto)`
   - Сохранение: `clientsRepository.save(client)`
   - Логирование изменения статуса
   - Маппинг ответа: `clientsMapper.toAdminResponse(savedClient)`
   - Обработка исключений: оборачивание в `PersistenceException.update`

2. **Метод `validateStatusChange`**:
   - Проверка: нельзя изменить статус DONE на любой другой
   - Если проверка не пройдена: `ExceptionFactory.invalidClientStatus(current, new)`

### 4.6 Маппер (`ClientsMapper`)
1. **Метод `updateStatus`**:
   - `@Mapping(target = "status", source = "statusDto.statusEnum")`
   - `@Mapping(target = "processedBy", source = "statusDto.processedBy")`
   - `@Mapping(target = "processedAt", expression = "java(setProcessedAt(statusDto))")`
   - `@Mapping(target = "updatedAt", expression = "java(java.time.OffsetDateTime.now())")`
   - `@BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)`

2. **Метод `toAdminResponse`**:
   - Используется для формирования ответа
   - Включает форматирование дат и локализованные метки

### 4.7 Обработка исключений
1. **ClientNotFoundException** - клиент не найден (HTTP 404)
2. **InvalidClientStatusException** - недопустимое изменение статуса (HTTP 400)
3. **ValidationException** - невалидный статус в запросе (HTTP 400)
4. **PersistenceException** - ошибка сохранения в БД (HTTP 500)

## 5. Примеры запросов и ответов

### 5.1 Успешное обновление статуса
**Request:**
```
PUT /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000/status
Content-Type: application/json

{
  "status": "PROCESSED",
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
    "email": "ivan@example.com",
    "phone": "+79161234567",
    "message": "Интересуюсь курсом",
    "courseType": "BACKEND",
    "status": "PROCESSED",
    "priority": "MEDIUM",
    "statusLabel": "В обработке",
    "priorityLabel": "Средний",
    "source": "Лендинг",
    "createdAt": "2024-01-15T14:30:00Z",
    "updatedAt": "2024-01-16T11:20:00Z",
    "processedAt": "2024-01-16T11:20:00Z",
    "processedBy": "admin@covenantcode.ru",
    "formattedCreatedAt": "15.01.2024 14:30",
    "formattedUpdatedAt": "16.01.2024 11:20",
    "formattedProcessedAt": "16.01.2024 11:20"
  }
}
```

### 5.2 Недопустимое изменение статуса
**Request:**
```
PUT /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000/status
Content-Type: application/json

{
  "status": "NEW",
  "processedBy": "admin@covenantcode.ru"
}
```
(если текущий статус клиента DONE)

**Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CLIENT_STATUS",
    "description": "Некорректное изменение статуса",
    "message": "Невозможно изменить статус с 'DONE' на 'NEW'",
    "details": {
      "currentStatus": "DONE",
      "attemptedStatus": "NEW"
    }
  }
}
```

### 5.3 Клиент не найден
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

### 5.4 Невалидный статус
**Request:**
```
PUT /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000/status
Content-Type: application/json

{
  "status": "INVALID_STATUS"
}
```

**Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "description": "Ошибка валидации",
    "message": "Недопустимый статус. Допустимые значения: NEW, PROCESSED, DONE",
    "details": {
      "status": "Недопустимый статус. Допустимые значения: NEW, PROCESSED, DONE"
    }
  }
}
```

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`AdminClientsControllerTest`)
1. **Тест успешного обновления статуса**
   - Мок сервиса с возвратом DTO
   - Проверка HTTP 200, структуры ResponseWrapper
   - Проверка вызова сервиса с правильными параметрами

2. **Тест различных ошибок**
   - `ClientNotFoundException` → HTTP 404
   - `InvalidClientStatusException` → HTTP 400
   - `ValidationException` → HTTP 400

3. **Тест валидации DTO**
   - Проверка работы аннотации `@Valid`

### 6.2 Тесты сервиса (`ClientsServiceImplTest`)
1. **Тест успешного обновления**
   - Мок репозитория с клиентом в статусе NEW
   - Проверка вызова `validateStatusChange`
   - Проверка вызова маппера `updateStatus`
   - Проверка сохранения в репозитории
   - Проверка логирования

2. **Тест недопустимого перехода статуса**
   - Клиент в статусе DONE
   - Попытка изменения на PROCESSED
   - Проверка выбрасывания `InvalidClientStatusException`

3. **Тест клиента не найден**
   - Мок репозитория с `Optional.empty()`
   - Проверка выбрасывания `ClientNotFoundException`

4. **Тест обработки исключений БД**
   - Мок репозитория с исключением при сохранении
   - Проверка выбрасывания `PersistenceException.update`

### 6.3 Тесты валидации перехода статусов
1. **Все допустимые переходы**
   - NEW → PROCESSED, NEW → DONE, PROCESSED → DONE
   - Проверка успешного прохождения валидации

2. **Недопустимые переходы**
   - DONE → NEW, DONE → PROCESSED
   - Проверка выбрасывания исключения

3. **Повторная установка того же статуса**
   - NEW → NEW, PROCESSED → PROCESSED, DONE → DONE
   - Проверка успешного прохождения

### 6.4 Тесты маппера (`ClientsMapperTest`)
1. **Тест `updateStatus`**
   - Проверка установки нового статуса
   - Проверка установки `processedBy`
   - Проверка установки `updatedAt`
   - Проверка установки `processedAt` при изменении статуса

2. **Тест `toAdminResponse` после обновления**
   - Проверка всех полей в DTO ответа
   - Проверка форматирования обновленных дат

### 6.5 Интеграционные тесты (`AdminClientsControllerIntegrationTest`)
1. **Успешный PUT запрос**
   - Создание тестового клиента в БД
   - Аутентификация пользователя
   - Отправка запроса на обновление статуса
   - Проверка HTTP 200 и обновленных данных
   - Проверка изменений в БД

2. **Запрос с недопустимым переходом**
   - Клиент в статусе DONE
   - Попытка изменения статуса
   - Проверка HTTP 400 и структуры ошибки

3. **Запрос с невалидным статусом**
   - Проверка HTTP 400 и валидационной ошибки

4. **Запрос без аутентификации**
   - Проверка HTTP 401

## 7. Критерии успеха

1. ✅ Метод `updateStatus` добавлен в `AdminClientsController`
2. ✅ Используются правильные аннотации для Swagger документации
3. ✅ Метод принимает `@PathVariable UUID id` и `@Valid @RequestBody ClientsStatusRqDto`
4. ✅ Возвращается `ResponseWrapper<ClientsAdminRsDto>`
5. ✅ Реализован метод `updateStatus` в сервисе
6. ✅ Создан DTO `ClientsStatusRqDto` с валидацией статуса
7. ✅ Реализована логика валидации переходов статусов
8. ✅ Используется маппер `updateStatus` для обновления Entity
9. ✅ Устанавливается `updatedAt` при обновлении
10. ✅ Устанавливается `processedAt` при изменении статуса
11. ✅ Логирование изменения статуса
12. ✅ Обработка всех исключений через `ExceptionFactory`
13. ✅ HTTP 400 при недопустимом изменении статуса
14. ✅ HTTP 400 при невалидном статусе в запросе
15. ✅ HTTP 404 при отсутствии клиента
16. ✅ Созданы модульные тесты для контроллера
17. ✅ Созданы модульные тесты для сервиса
18. ✅ Созданы тесты валидации переходов статусов
19. ✅ Созданы интеграционные тесты
20. ✅ Все тесты проходят успешно

---

**Примечание**: Для production можно расширить логику валидации переходов статусов (например, добавить проверку ролей для определенных переходов). Можно также добавить историю изменений статусов в отдельную таблицу для аудита. При необходимости можно расширить DTO запроса дополнительными полями, такими как комментарий к изменению статуса.