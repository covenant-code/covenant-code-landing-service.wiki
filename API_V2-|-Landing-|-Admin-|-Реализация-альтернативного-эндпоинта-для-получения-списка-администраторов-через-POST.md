# Техническое задание: Реализация альтернативного эндпоинта для получения списка администраторов через POST

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура получения списка администраторов через POST](#3-архитектура-получения-списка-администраторов-через-post)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)
8. [Сравнение с GET методом](#8-сравнение-с-get-методом)

## 1. Цель задачи

Создать альтернативный защищенный REST API эндпоинт для получения постраничного списка администраторов через HTTP POST метод. Эндпоинт должен принимать параметры фильтрации в теле запроса (JSON), что позволяет передавать более сложные структуры данных и обходить ограничения длины URL. Метод использует ту же бизнес-логику, что и GET эндпоинт, но с передачей фильтров через тело запроса.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `POST`
- **URL**: `/api/v1/admin/users/filter`
- **Тип содержимого запроса**: `application/json`
- **Тип ответа**: `application/json`
- **Аутентификация**: требуется (bearer token)
- **Роли**: SUPER_ADMIN, ADMIN (MODERATOR и SUPPORT не имеют доступа)

### 2.2 Параметры запроса
**Параметры пути:** Отсутствуют

**Параметры query (для пагинации):**
| Параметр | Тип | Обязательный | Описание | Значение по умолчанию | Пример |
|----------|-----|--------------|----------|----------------|--------|
| `page` | int | Нет | Номер страницы (начиная с 0) | `0` | `1` |
| `size` | int | Нет | Размер страницы (количество элементов) | `20` | `50` |

**Тело запроса (JSON - AdminFilterRqDto):**
| Поле | Тип | Обязательное | Валидация | Описание | Пример |
|------|-----|--------------|-----------|----------|--------|
| `search` | String | Нет | - | Поиск по email, имени, фамилии, телефону | `"Иван"` |
| `role` | String | Нет | Должен быть одним из значений enum | Фильтр по роли администратора | `"ADMIN"` |
| `active` | Boolean | Нет | - | Фильтр по активности | `true` |
| `department` | String | Нет | - | Фильтр по отделу/департаменту | `"Техническая поддержка"` |
| `sortBy` | String | Нет | Одно из допустимых полей | Поле для сортировки | `"lastName"` |
| `sortOrder` | String | Нет | `"asc"` или `"desc"` | Направление сортировки | `"asc"` |

**Допустимые значения:**
- **Роли (role)**: SUPER_ADMIN, ADMIN, MODERATOR, SUPPORT
- **Поля сортировки (sortBy)**: `createdAt`, `lastLoginAt`, `firstName`, `lastName`, `email`
- **Направление сортировки (sortOrder)**: `asc`, `desc`

### 2.3 Выходные данные (Response)
**Успешный ответ (HTTP 200):**
```json
{
  "success": true,
  "result": {
    "content": [
      {
        "id": "uuid",
        "email": "string",
        "firstName": "string",
        "lastName": "string",
        "phone": "string",
        "department": "string",
        "role": "enum",
        "active": "boolean",
        "lastLoginAt": "LocalDateTime",
        "createdAt": "LocalDateTime",
        "fullName": "string"
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 20,
      "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
      }
    },
    "totalElements": 50,
    "totalPages": 3,
    "last": false,
    "size": 20,
    "number": 0,
    "sort": {
      "sorted": true,
      "unsorted": false,
      "empty": false
    },
    "numberOfElements": 20,
    "first": true,
    "empty": false
  }
}
```

**Ошибочные ответы:**
| HTTP | Код ошибки | Причина |
|------|------------|---------|
| 400 | VALIDATION_ERROR | Невалидные данные в теле запроса |
| 401 | UNAUTHORIZED | Отсутствует или неверный токен аутентификации |
| 403 | FORBIDDEN | Недостаточно прав |
| 500 | INTERNAL_ERROR | Внутренняя ошибка сервера |

### 2.4 Особенности авторизации
| Роль | Доступ | Комментарий |
|------|--------|-------------|
| SUPER_ADMIN | ✅ Полный доступ | Может видеть всех администраторов |
| ADMIN | ✅ Полный доступ | Может видеть всех администраторов |
| MODERATOR | ❌ Нет доступа | Не имеет доступа к управлению администраторами |
| SUPPORT | ❌ Нет доступа | Не имеет доступа к управлению администраторами |
| USER | ❌ Нет доступа | Не имеет доступа к административной панели |

## 3. Архитектура получения списка администраторов через POST

### 3.1 Компоненты
1. **AdminUserController** - REST контроллер для обработки HTTP POST запросов
2. **AdminUserServiceImpl** - сервисный слой с бизнес-логикой (общий с GET методом)
3. **AdminUserRepository** - Spring Data JPA репозиторий с поддержкой Specification
4. **AdminUserSpecification** - класс с динамическими спецификациями для фильтрации
5. **AdminMapper** - MapStruct маппер для преобразования Entity в DTO
6. **ExceptionFactory** - фабрика для создания исключений
7. **Spring Validation** - для валидации входных данных

### 3.2 Особенности реализации через POST
1. **Передача фильтров в теле запроса**:
   - Позволяет передавать более сложные структуры
   - Нет ограничений по длине URL
   - Удобно для сложных фильтров со множеством условий

2. **Валидация данных**:
   - Аннотация `@Valid` автоматически проверяет DTO
   - Возможность добавления кастомных валидаторов
   - Возврат детализированных ошибок валидации

3. **Сортировка через тело запроса**:
   - Параметры `sortBy` и `sortOrder` передаются в DTO
   - Позволяет клиенту полностью контролировать сортировку через одно тело запроса

4. **Переиспользование бизнес-логики**:
   - Используется тот же сервисный метод `getAllAdmins()`
   - Та же спецификация фильтрации `AdminUserSpecification.filter()`
   - Та же логика маппинга и пагинации

### 3.3 Поток данных
```
POST /api/v1/admin/users/filter?page=0&size=20 → AdminUserController.getAllAdminsWithFilter()
                     │
                     ├── Извлечение параметров пагинации из query:
                     │    page, size
                     │
                     ├── Валидация тела запроса (@Valid @RequestBody)
                     │    │
                     │    └── Если невалидно → HTTP 400 с деталями ошибок
                     │
                     ├── Создание объекта пагинации: PageRequest.of(page, size)
                     │    │
                     │    ├── Если sortBy и sortOrder указаны в DTO:
                     │    │    Sort.by(direction, sortBy)
                     │    │    включить в PageRequest
                     │    │
                     │    └── Если не указаны → без сортировки
                     │
                     ▼
           AdminUserService.getAllAdmins(filterDto, pageable)
                     │
                     ├── Создание спецификации фильтрации:
                     │    AdminUserSpecification.filter(filterDto)
                     │    │
                     │    ├── Если search не пустой → LIKE по email, firstName, lastName, phone
                     │    ├── Если role не пустой → равенство с AdminRole
                     │    ├── Если active не null → равенство с Boolean
                     │    └── Если department не пустой → равенство строки
                     │
                     ├── Выполнение запроса с пагинацией и фильтрацией:
                     │    adminUserRepository.findAll(specification, pageable)
                     │
                     ├── Преобразование результата через маппер:
                     │    .map(adminMapper::toDto)
                     │
                     ├── Обработка исключений:
                     │    Любое исключение → ExceptionFactory.internalError()
                     │
                     ▼
           Page<AdminRsDto>
```

## 4. Алгоритм выполнения

### 4.1 Добавление метода в контроллер
1. **Расположение**: Метод уже существует в классе `AdminUserController`
2. **Имя метода**: `getAllAdminsWithFilter(AdminFilterRqDto filter, int page, int size)`
3. **Аннотации**:
   - `@PostMapping("/filter")` - указывает на HTTP POST метод с путем `/filter`
   - `@Valid @RequestBody` - валидация тела запроса как JSON
   - `@RequestParam` с `defaultValue` для параметров пагинации
   - `@Parameter` для документации Swagger
   - `@Operation` - документация для Swagger/OpenAPI:
     - `summary`: "Получить список администраторов с фильтром (POST)"
     - `description`: "Альтернативный метод для получения списка администраторов с фильтром через тело запроса"
   - `@ApiResponses` - документирование возможных ответов
   - `@PreAuthorize("hasRole('SUPER_ADMIN') or hasRole('ADMIN')")` - ограничение по ролям

### 4.2 Реализация метода контроллера
1. **Параметры**:
   - `@Valid @RequestBody AdminFilterRqDto filter` - фильтры в теле запроса
   - `@RequestParam(defaultValue = "0") int page` - номер страницы
   - `@RequestParam(defaultValue = "20") int size` - размер страницы

2. **Создание пагинации**:
   - Проверить, есть ли `sortBy` и `sortOrder` в DTO фильтра
   - Если есть: `Sort sort = Sort.by(Sort.Direction.fromString(filter.getSortOrder()), filter.getSortBy())`
   - Если нет: использовать пагинацию без сортировки
   - `Pageable pageable = PageRequest.of(page, size, sort)` (или без sort)

3. **Вызов сервиса**:
   - `adminUserService.getAllAdmins(filter, pageable)`

4. **Возврат результата**:
   - `return ResponseEntity.ok(ResponseWrapper.success(admins))`

### 4.3 Обработка валидации
1. **Spring Validation**:
   - Аннотация `@Valid` активирует валидацию DTO
   - Ошибки валидации автоматически преобразуются в HTTP 400

2. **Возможные аннотации валидации для DTO**:
   - `@Pattern(regexp = "...")` для строковых полей
   - `@Size(min = ..., max = ...)` для ограничения длины
   - `@NotNull` для обязательных полей (если потребуется)
   - Кастомные валидаторы для проверки enum значений

### 4.4 Реализация сервиса (`AdminUserServiceImpl.getAllAdmins`)
*Сервисный метод полностью идентичен GET версии:*
1. **Аннотации**:
   - `@Override` - реализация интерфейса
   - `@Transactional(readOnly = true)` - оптимизация для запросов только чтения

2. **Логика метода**:
   - В блоке try-catch:
     - Создание спецификации: `AdminUserSpecification.filter(filter)`
     - Выполнение запроса: `adminUserRepository.findAll(specification, pageable)`
     - Преобразование в DTO: `.map(adminMapper::toDto)`
     - Возврат результата: `return page`

3. **Обработка исключений**:
   - `catch (Exception e)`
   - Вызов: `ExceptionFactory.internalError("Ошибка при получении списка администраторов")`
   - Исключение пробрасывается дальше

### 4.5 Реализация спецификации (`AdminUserSpecification.filter`)
*Полностью идентична GET версии:*
1. **Создание Specification**:
   - Статический метод `filter(AdminFilterRqDto filter)`
   - Возвращает `Specification<AdminUser>`

2. **Построение предикатов**:
   - Создать список `List<Predicate> predicates`
   - Добавлять условия только если параметры фильтра не null/пустые

3. **Условия фильтрации**:
   - **Поиск (`search`)**
   - **Роль (`role`)**
   - **Активность (`active`)**
   - **Отдел (`department`)**

4. **Объединение условий**:
   - `return criteriaBuilder.and(predicates.toArray(new Predicate[0]))`

## 5. Примеры запросов и ответов

### 5.1 Простой запрос с фильтром по поиску
**Request:**
```http
POST /api/v1/admin/users/filter?page=0&size=20
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{
  "search": "Иван"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "content": [
      {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "email": "ivan.admin@covenantcode.ru",
        "firstName": "Иван",
        "lastName": "Иванов",
        "phone": "+79161234567",
        "department": "Техническая поддержка",
        "role": "ADMIN",
        "active": true,
        "lastLoginAt": "2024-01-15T14:30:00",
        "createdAt": "2024-01-01T10:00:00",
        "fullName": "Иван Иванов"
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 20,
      "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
      }
    },
    "totalElements": 1,
    "totalPages": 1,
    "last": true,
    "size": 20,
    "number": 0,
    "sort": {
      "sorted": false,
      "unsorted": true,
      "empty": true
    },
    "numberOfElements": 1,
    "first": true,
    "empty": false
  }
}
```

### 5.2 Сложный фильтр с сортировкой
**Request:**
```http
POST /api/v1/admin/users/filter?page=0&size=10
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{
  "search": "поддержка",
  "role": "SUPPORT",
  "active": true,
  "department": "Техническая поддержка",
  "sortBy": "lastName",
  "sortOrder": "asc"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "content": [
      {
        "id": "323e4567-e89b-12d3-a456-426614174002",
        "email": "alexeev@covenantcode.ru",
        "firstName": "Алексей",
        "lastName": "Алексеев",
        "phone": "+79161234569",
        "department": "Техническая поддержка",
        "role": "SUPPORT",
        "active": true,
        "lastLoginAt": "2024-01-13T16:45:00",
        "createdAt": "2024-01-03T08:30:00",
        "fullName": "Алексей Алексеев"
      },
      {
        "id": "423e4567-e89b-12d3-a456-426614174003",
        "email": "sidorova@covenantcode.ru",
        "firstName": "Анна",
        "lastName": "Сидорова",
        "phone": "+79161234570",
        "department": "Техническая поддержка",
        "role": "SUPPORT",
        "active": true,
        "lastLoginAt": "2024-01-14T11:20:00",
        "createdAt": "2024-01-04T09:15:00",
        "fullName": "Анна Сидорова"
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 10,
      "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
      }
    },
    "totalElements": 2,
    "totalPages": 1,
    "last": true,
    "size": 10,
    "number": 0,
    "sort": {
      "sorted": true,
      "unsorted": false,
      "empty": false
    },
    "numberOfElements": 2,
    "first": true,
    "empty": false
  }
}
```

### 5.3 Пустой фильтр (все администраторы)
**Request:**
```http
POST /api/v1/admin/users/filter?page=1&size=5
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{}
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "content": [
      {
        "id": "523e4567-e89b-12d3-a456-426614174004",
        "email": "user5@covenantcode.ru",
        "firstName": "Мария",
        "lastName": "Кузнецова",
        "phone": "+79161234571",
        "department": "Модерация",
        "role": "MODERATOR",
        "active": false,
        "lastLoginAt": null,
        "createdAt": "2024-01-05T10:00:00",
        "fullName": "Мария Кузнецова"
      },
      {
        "id": "623e4567-e89b-12d3-a456-426614174005",
        "email": "user6@covenantcode.ru",
        "firstName": "Сергей",
        "lastName": "Попов",
        "phone": "+79161234572",
        "department": "Администрация",
        "role": "ADMIN",
        "active": true,
        "lastLoginAt": "2024-01-12T13:45:00",
        "createdAt": "2024-01-06T11:30:00",
        "fullName": "Сергей Попов"
      }
    ],
    "pageable": {
      "pageNumber": 1,
      "pageSize": 5,
      "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
      }
    },
    "totalElements": 12,
    "totalPages": 3,
    "last": false,
    "size": 5,
    "number": 1,
    "sort": {
      "sorted": false,
      "unsorted": true,
      "empty": true
    },
    "numberOfElements": 5,
    "first": false,
    "empty": false
  }
}
```

### 5.4 Невалидный запрос (неправильная роль)
**Request:**
```http
POST /api/v1/admin/users/filter
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{
  "role": "INVALID_ROLE",
  "sortOrder": "invalid_direction"
}
```

**Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "description": "Ошибка валидации",
    "message": "Некорректные данные фильтра",
    "details": {
      "role": "Недопустимое значение роли. Допустимые значения: SUPER_ADMIN, ADMIN, MODERATOR, SUPPORT",
      "sortOrder": "Недопустимое направление сортировки. Допустимые значения: asc, desc"
    }
  }
}
```

### 5.5 SQL для тестирования
*(Идентичен GET версии)*
```sql
-- Тестовые данные
INSERT INTO admin_users (id, email, first_name, last_name, phone, department, role, active, last_login_at, created_at) VALUES
('123e4567-e89b-12d3-a456-426614174000', 'super.admin@covenantcode.ru', 'Александр', 'Смирнов', '+79161234570', 'Администрация', 'SUPER_ADMIN', true, NOW() - INTERVAL '1 hour', NOW() - INTERVAL '30 days'),
('223e4567-e89b-12d3-a456-426614174001', 'admin@covenantcode.ru', 'Иван', 'Иванов', '+79161234567', 'Техническая поддержка', 'ADMIN', true, NOW() - INTERVAL '2 hours', NOW() - INTERVAL '25 days');

-- Запрос, который будет сгенерирован для фильтра:
-- {
--   "search": "Иван",
--   "role": "ADMIN",
--   "active": true,
--   "sortBy": "createdAt",
--   "sortOrder": "desc"
-- }
SELECT * FROM admin_users 
WHERE (LOWER(email) LIKE '%иван%' 
   OR LOWER(first_name) LIKE '%иван%' 
   OR LOWER(last_name) LIKE '%иван%' 
   OR LOWER(phone) LIKE '%иван%')
   AND role = 'ADMIN' 
   AND active = true
ORDER BY created_at DESC 
LIMIT 20 OFFSET 0;
```

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`AdminUserControllerTest`)
1. **Тест успешного получения списка через POST**
   - Мок сервиса с возвратом Page<AdminRsDto>
   - Проверка HTTP 200
   - Проверка вызова сервиса с правильными параметрами
   - Проверка передачи фильтров из тела запроса

2. **Тест валидации входных данных**
   - Отправка невалидного DTO (неправильная роль)
   - Проверка HTTP 400
   - Проверка структуры ошибки валидации

3. **Тест пагинации через query параметры**
   - Разные значения page и size
   - Проверка создания правильного Pageable

4. **Тест сортировки через DTO**
   - Указание sortBy и sortOrder в теле запроса
   - Проверка создания Sort объекта
   - Проверка приоритета сортировки из DTO над query параметрами

5. **Тест авторизации**
   - Проверка доступности для SUPER_ADMIN и ADMIN
   - Проверка HTTP 403 для MODERATOR и SUPPORT
   - Проверка HTTP 401 без аутентификации

### 6.2 Тесты сервиса (`AdminUserServiceImplTest`)
*(Идентичны тестам для GET метода)*
1. **Тест успешного получения с фильтрами через DTO**
2. **Тест с различными комбинациями фильтров**
3. **Тест обработки исключений**
4. **Тест пагинации и сортировки**

### 6.3 Тесты спецификации (`AdminUserSpecificationTest`)
*(Идентичны тестам для GET метода)*
1. **Тест всех типов фильтров**
2. **Тест комбинированных фильтров**
3. **Тест граничных случаев**

### 6.4 Интеграционные тесты (`AdminUserControllerIntegrationTest`)
1. **Успешный POST запрос с фильтрами**
   - Создание тестовых администраторов в H2
   - Аутентификация пользователя с ролью ADMIN
   - Отправка POST запроса с JSON телом
   - Проверка HTTP 200 и корректности данных

2. **Тест валидации**
   - Отправка невалидного JSON
   - Проверка HTTP 400
   - Проверка деталей ошибок валидации

3. **Тест пустого тела запроса**
   - Отправка `{}`
   - Проверка что возвращаются все администраторы

4. **Тест сортировки через DTO**
   - Проверка приоритета sortBy/sortOrder из DTO
   - Сравнение с GET методом

5. **Тест авторизации**
   - Проверка доступа для разных ролей
   - Проверка без токена

### 6.5 Сравнительные тесты
1. **Сравнение POST и GET методов**
   - Одинаковые фильтры должны возвращать одинаковые результаты
   - Проверка корректности работы обеих версий

## 7. Критерии успеха

1. ✅ Эндпоинт доступен по пути `/api/v1/admin/users/filter`
2. ✅ Используется HTTP метод POST
3. ✅ Фильтры передаются в теле запроса как JSON
4. ✅ Пагинация передается через query параметры page и size
5. ✅ Поддерживается валидация входных данных через `@Valid`
6. ✅ Сортировка может быть указана в DTO (sortBy, sortOrder)
7. ✅ Реализована строгая авторизация (только SUPER_ADMIN и ADMIN)
8. ✅ Используется тот же сервисный метод `getAllAdmins()` что и в GET версии
9. ✅ Используется та же спецификация фильтрации `AdminUserSpecification.filter()`
10. ✅ Возвращается корректная структура Page<AdminRsDto>
11. ✅ Обработка исключений через ExceptionFactory.internalError()
12. ✅ Документация Swagger описывает метод как альтернативу GET
13. ✅ Валидационные ошибки возвращаются с деталями (HTTP 400)
14. ✅ Пустое тело запроса `{}` обрабатывается корректно
15. ✅ Созданы модульные тесты для контроллера
16. ✅ Созданы тесты валидации входных данных
17. ✅ Созданы интеграционные тесты
18. ✅ Тестируется сортировка через DTO
19. ✅ Все тесты проходят успешно
20. ✅ Документация четко объясняет разницу между GET и POST методами

## 8. Сравнение с GET методом

### Преимущества POST метода:
1. **Более сложные фильтры**: Можно передавать сложные структуры данных
2. **Нет ограничений длины**: Подходит для длинных поисковых запросов
3. **Безопасность**: Параметры не отображаются в URL и логах
4. **Единый источник сортировки**: sortBy и sortOrder в одном месте (DTO)

### Преимущества GET метода:
1. **Кэширование**: GET запросы могут кэшироваться на разных уровнях
2. **Закладки**: URL можно сохранить как закладку
3. **Простота отладки**: Параметры видны в URL
4. **Идемпотентность**: GET является идемпотентным методом

### Рекомендации по использованию:
- **Использовать GET**: Для простых фильтров, когда нужна возможность кэширования или создания закладок
- **Использовать POST**: Для сложных фильтров, длинных поисковых запросов, когда безопасность передаваемых данных важна

### Примеры когда POST предпочтительнее:
1. Поиск с длинным текстом (например, поиск по заметкам или комментариям)
2. Фильтрация по множеству параметров (более 5-7 параметров)
3. Когда параметры содержат конфиденциальную информацию
4. Когда нужна сложная логика фильтрации с вложенными объектами

---

**Дополнительные рекомендации для студентов:**

1. **Единообразие API**: Оба метода (GET и POST) должны возвращать одинаковые результаты для одинаковых фильтров.

2. **Документация**: Четко документируйте разницу между методами и рекомендации по использованию.

3. **Валидация**: Добавьте аннотации валидации в `AdminFilterRqDto` для улучшения пользовательского опыта.

4. **Дефолтные значения**: Убедитесь, что обработка дефолтных значений сортировки работает корректно в обоих методах.

5. **Безопасность**: Не забудьте проверить, что пользователи не могут фильтровать данные, к которым у них нет доступа.

6. **Производительность**: Учитывайте, что POST запросы обычно не кэшируются, что может повлиять на производительность.

7. **Обратная совместимость**: При изменении структуры DTO убедитесь, что старые клиенты продолжают работать.

8. **Логирование**: Рассмотрите возможность логирования сложных фильтров для отладки и аналитики.