# Техническое задание: Реализация эндпоинта для получения списка администраторов

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура получения списка администраторов](#3-архитектура-получения-списка-администраторов)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Цель задачи

Создать защищенный REST API эндпоинт для получения постраничного списка администраторов системы. Эндпоинт должен поддерживать пагинацию, сортировку по различным полям, фильтрацию по поисковому запросу, роли, активности и отделу. Реализация должна использовать Spring Data JPA Specification для динамического построения запросов на основе фильтров.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `GET`
- **URL**: `/api/v1/admin/users`
- **Тип содержимого**: Не требуется (нет тела запроса)
- **Тип ответа**: `application/json`
- **Аутентификация**: требуется (bearer token)
- **Роли**: SUPER_ADMIN, ADMIN (MODERATOR и SUPPORT не имеют доступа)

### 2.2 Параметры запроса
**Параметры query (обязательные для пагинации):**
| Параметр | Тип | Обязательный | Описание | Значение по умолчанию | Пример |
|----------|-----|--------------|----------|----------------|--------|
| `page` | int | Нет | Номер страницы (начиная с 0) | `0` | `0` |
| `size` | int | Нет | Размер страницы (количество элементов) | `20` | `20` |
| `sortBy` | String | Нет | Поле для сортировки | `createdAt` | `email` |
| `sortOrder` | String | Нет | Направление сортировки | `desc` | `asc` |

**Параметры query (опциональные для фильтрации через `AdminFilterRqDto`):**
| Параметр | Тип | Описание | Пример |
|----------|-----|----------|--------|
| `search` | String | Поиск по email, имени, фамилии, телефону (регистронезависимый, содержит) | `"Иван"` |
| `role` | String | Фильтр по роли администратора | `"ADMIN"` |
| `active` | Boolean | Фильтр по активности | `true` |
| `department` | String | Фильтр по отделу/департаменту | `"Техническая поддержка"` |
| `sortBy` | String | Поле для сортировки (переопределяет параметр из URL) | `"lastName"` |
| `sortOrder` | String | Направление сортировки (переопределяет параметр из URL) | `"asc"` |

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
| 401 | UNAUTHORIZED | Отсутствует или неверный токен аутентификации |
| 403 | FORBIDDEN | Недостаточно прав (роль MODERATOR, SUPPORT или ниже) |
| 500 | INTERNAL_ERROR | Внутренняя ошибка сервера |

### 2.4 Особенности авторизации
| Роль | Доступ к списку администраторов | Комментарий |
|------|----------------------------------|-------------|
| SUPER_ADMIN | ✅ Полный доступ | Может видеть всех администраторов |
| ADMIN | ✅ Полный доступ | Может видеть всех администраторов |
| MODERATOR | ❌ Нет доступа | Не имеет доступа к управлению администраторами |
| SUPPORT | ❌ Нет доступа | Не имеет доступа к управлению администраторами |
| USER | ❌ Нет доступа | Не имеет доступа к административной панели |

## 3. Архитектура получения списка администраторов

### 3.1 Компоненты
1. **AdminUserController** - REST контроллер для обработки HTTP GET запросов
2. **AdminUserServiceImpl** - сервисный слой с бизнес-логикой
3. **AdminUserRepository** - Spring Data JPA репозиторий с поддержкой Specification
4. **AdminUserSpecification** - класс с динамическими спецификациями для фильтрации
5. **AdminMapper** - MapStruct маппер для преобразования Entity в DTO
6. **ExceptionFactory** - фабрика для создания исключений

### 3.2 Поддерживаемые фильтры
1. **Поисковый фильтр (`search`)**:
   - Ищет по полям: email, firstName, lastName, phone
   - Регистронезависимый поиск
   - Использует оператор LIKE с шаблоном `%search%`

2. **Фильтр по роли (`role`)**:
   - Точное совпадение с enum значением AdminRole
   - Поддерживает все роли: SUPER_ADMIN, ADMIN, MODERATOR, SUPPORT

3. **Фильтр по активности (`active`)**:
   - Boolean фильтр для поля активности
   - Если `true` - только активные администраторы
   - Если `false` - только неактивные администраторы

4. **Фильтр по отделу (`department`)**:
   - Точное совпадение с названием отдела
   - Учитывает регистр

### 3.3 Поток данных
```
GET /api/v1/admin/users?params → AdminUserController.getAllAdmins()
                     │
                     ├── Извлечение параметров пагинации:
                     │    page, size, sortBy, sortOrder
                     │
                     ├── Создание объекта сортировки: Sort.by(direction, sortBy)
                     │
                     ├── Создание объекта пагинации: PageRequest.of(page, size, sort)
                     │
                     ▼
           AdminUserService.getAllAdmins(filter, pageable)
                     │
                     ├── Создание спецификации фильтрации:
                     │    AdminUserSpecification.filter(filter)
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
2. **Имя метода**: `getAllAdmins(int page, int size, String sortBy, String sortOrder, AdminFilterRqDto filter)`
3. **Аннотации**:
   - `@GetMapping` - указывает на HTTP GET метод
   - `@RequestParam` с `defaultValue` для параметров пагинации
   - `@Parameter` для документации Swagger
   - `@Operation` - документация для Swagger/OpenAPI:
     - `summary`: "Получить список администраторов"
     - `description`: "Возвращает постраничный список администраторов с возможностью сортировки и фильтрации"
   - `@ApiResponses` - документирование возможных ответов
   - `@PreAuthorize("hasRole('SUPER_ADMIN') or hasRole('ADMIN')")` - ограничение по ролям

### 4.2 Реализация метода контроллера
1. **Параметры**:
   - `@RequestParam(defaultValue = "0") int page`
   - `@RequestParam(defaultValue = "20") int size`
   - `@RequestParam(defaultValue = "createdAt") String sortBy`
   - `@RequestParam(defaultValue = "desc") String sortOrder`
   - `AdminFilterRqDto filter` - автоматическое маппинг из query параметров

2. **Создание пагинации**:
   - `Sort sort = Sort.by(Sort.Direction.fromString(sortOrder), sortBy)`
   - `Pageable pageable = PageRequest.of(page, size, sort)`

3. **Вызов сервиса**:
   - `adminUserService.getAllAdmins(filter, pageable)`

4. **Возврат результата**:
   - `return ResponseEntity.ok(ResponseWrapper.success(admins))`

### 4.3 Реализация сервиса (`AdminUserServiceImpl.getAllAdmins`)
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

### 4.4 Реализация спецификации (`AdminUserSpecification.filter`)
1. **Создание Specification**:
   - Статический метод `filter(AdminFilterRqDto filter)`
   - Возвращает `Specification<AdminUser>`

2. **Построение предикатов**:
   - Создать список `List<Predicate> predicates`
   - Добавлять условия только если параметры фильтра не null/пустые

3. **Условия фильтрации**:
   - **Поиск (`search`)**:
     ```java
     String searchPattern = "%" + filter.getSearch().toLowerCase() + "%";
     predicates.add(criteriaBuilder.or(
         criteriaBuilder.like(criteriaBuilder.lower(root.get("email")), searchPattern),
         criteriaBuilder.like(criteriaBuilder.lower(root.get("firstName")), searchPattern),
         criteriaBuilder.like(criteriaBuilder.lower(root.get("lastName")), searchPattern),
         criteriaBuilder.like(criteriaBuilder.lower(root.get("phone")), searchPattern)
     ));
     ```
   - **Роль (`role`)**:
     ```java
     predicates.add(criteriaBuilder.equal(root.get("role"),
         AdminRole.valueOf(filter.getRole().toUpperCase())));
     ```
   - **Активность (`active`)**:
     ```java
     predicates.add(criteriaBuilder.equal(root.get("active"), filter.getActive()));
     ```
   - **Отдел (`department`)**:
     ```java
     predicates.add(criteriaBuilder.equal(root.get("department"), filter.getDepartment()));
     ```

4. **Объединение условий**:
   - `return criteriaBuilder.and(predicates.toArray(new Predicate[0]))`

### 4.5 Расширение репозитория (`AdminUserRepository`)
Репозиторий должен наследовать два интерфейса:
```java
public interface AdminUserRepository extends 
    JpaRepository<AdminUser, UUID>,
    JpaSpecificationExecutor<AdminUser> {
    
    // Дополнительные методы при необходимости
}
```

- `JpaRepository` - базовые CRUD операции
- `JpaSpecificationExecutor` - поддержка выполнения спецификаций

### 4.6 Реализация маппера (`AdminMapper`)
1. **Интерфейс маппера**:
   - `@Mapper(componentModel = "spring")`
   - MapStruct автоматически сгенерирует реализацию

2. **Метод `toDto`**:
   - `@Mapping(source = "active", target = "active")`
   - `@Mapping(source = "lastLoginAt", target = "lastLoginAt")`
   - `@Mapping(source = "createdAt", target = "createdAt")`
   - Остальные поля маппятся автоматически по имени

3. **Вычисляемое поле `fullName`**:
   - В классе `AdminRsDto` определен метод `getFullName()`
   - Он автоматически вызывается при сериализации в JSON
   - Возвращает конкатенацию firstName и lastName

### 4.7 Обработка исключений
1. **BusinessException** (HTTP 500):
   - Создается через `ExceptionFactory.internalError()`
   - Возникает при любых непредвиденных ошибках в сервисе

2. **AccessDeniedException** (HTTP 403):
   - Автоматически обрабатывается Spring Security
   - Возникает при попытке доступа пользователя с ролью MODERATOR или SUPPORT

3. **InvalidDataAccessApiUsageException** (может возникнуть):
   - При неверных параметрах сортировки (несуществующее поле)
   - При неверных значениях enum в фильтрах

## 5. Примеры запросов и ответов

### 5.1 Получение первой страницы с сортировкой по дате создания
**Request:**
```http
GET /api/v1/admin/users?page=0&size=20&sortBy=createdAt&sortOrder=desc
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "content": [
      {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "email": "admin@covenantcode.ru",
        "firstName": "Иван",
        "lastName": "Иванов",
        "phone": "+79161234567",
        "department": "Техническая поддержка",
        "role": "ADMIN",
        "active": true,
        "lastLoginAt": "2024-01-15T14:30:00",
        "createdAt": "2024-01-01T10:00:00",
        "fullName": "Иван Иванов"
      },
      {
        "id": "223e4567-e89b-12d3-a456-426614174001",
        "email": "moderator@covenantcode.ru",
        "firstName": "Петр",
        "lastName": "Петров",
        "phone": "+79161234568",
        "department": "Модерация",
        "role": "MODERATOR",
        "active": true,
        "lastLoginAt": "2024-01-14T11:20:00",
        "createdAt": "2024-01-02T09:00:00",
        "fullName": "Петр Петров"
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
    "totalElements": 45,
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

### 5.2 Поиск администраторов по имени и фильтр по роли
**Request:**
```http
GET /api/v1/admin/users?search=Иван&role=ADMIN&active=true
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

*(Сортировка и пагинация используют значения по умолчанию)*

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
        "sorted": true,
        "unsorted": false,
        "empty": false
      }
    },
    "totalElements": 1,
    "totalPages": 1,
    "last": true,
    "size": 20,
    "number": 0,
    "sort": {
      "sorted": true,
      "unsorted": false,
      "empty": false
    },
    "numberOfElements": 1,
    "first": true,
    "empty": false
  }
}
```

### 5.3 Фильтрация по отделу и сортировка по фамилии
**Request:**
```http
GET /api/v1/admin/users?department=Техническая%20поддержка&sortBy=lastName&sortOrder=asc
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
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
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "email": "ivanov@covenantcode.ru",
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
        "sorted": true,
        "unsorted": false,
        "empty": false
      }
    },
    "totalElements": 2,
    "totalPages": 1,
    "last": true,
    "size": 20,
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

### 5.4 Пустой результат
**Request:**
```http
GET /api/v1/admin/users?search=НетТакогоИмени&active=false
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "content": [],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 20,
      "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
      }
    },
    "totalElements": 0,
    "totalPages": 0,
    "last": true,
    "size": 20,
    "number": 0,
    "sort": {
      "sorted": true,
      "unsorted": false,
      "empty": false
    },
    "numberOfElements": 0,
    "first": true,
    "empty": true
  }
}
```

### 5.5 SQL для тестирования
```sql
-- Создание тестовых администраторов
INSERT INTO admin_users (id, email, first_name, last_name, phone, department, role, active, last_login_at, created_at) VALUES
('123e4567-e89b-12d3-a456-426614174000', 'super.admin@covenantcode.ru', 'Александр', 'Смирнов', '+79161234570', 'Администрация', 'SUPER_ADMIN', true, NOW() - INTERVAL '1 hour', NOW() - INTERVAL '30 days'),
('223e4567-e89b-12d3-a456-426614174001', 'admin@covenantcode.ru', 'Иван', 'Иванов', '+79161234567', 'Техническая поддержка', 'ADMIN', true, NOW() - INTERVAL '2 hours', NOW() - INTERVAL '25 days'),
('323e4567-e89b-12d3-a456-426614174002', 'moderator@covenantcode.ru', 'Петр', 'Петров', '+79161234568', 'Модерация', 'MODERATOR', true, NOW() - INTERVAL '3 hours', NOW() - INTERVAL '20 days'),
('423e4567-e89b-12d3-a456-426614174003', 'support1@covenantcode.ru', 'Анна', 'Сидорова', '+79161234569', 'Техническая поддержка', 'SUPPORT', true, NOW() - INTERVAL '4 hours', NOW() - INTERVAL '15 days'),
('523e4567-e89b-12d3-a456-426614174004', 'support2@covenantcode.ru', 'Мария', 'Кузнецова', '+79161234571', 'Техническая поддержка', 'SUPPORT', false, NULL, NOW() - INTERVAL '10 days'),
('623e4567-e89b-12d3-a456-426614174005', 'inactive.admin@covenantcode.ru', 'Сергей', 'Попов', '+79161234572', 'Администрация', 'ADMIN', false, NOW() - INTERVAL '10 days', NOW() - INTERVAL '5 days');

-- Пример запросов, которые генерирует спецификация:

-- Поиск по "Иван" (регистронезависимый, содержит)
SELECT * FROM admin_users 
WHERE LOWER(email) LIKE '%иван%' 
   OR LOWER(first_name) LIKE '%иван%' 
   OR LOWER(last_name) LIKE '%иван%' 
   OR LOWER(phone) LIKE '%иван%';

-- Фильтр по роли ADMIN и активности true
SELECT * FROM admin_users 
WHERE role = 'ADMIN' AND active = true;

-- Фильтр по отделу "Техническая поддержка"
SELECT * FROM admin_users 
WHERE department = 'Техническая поддержка';

-- Комбинированный фильтр
SELECT * FROM admin_users 
WHERE (LOWER(email) LIKE '%поддержка%' 
   OR LOWER(first_name) LIKE '%поддержка%' 
   OR LOWER(last_name) LIKE '%поддержка%' 
   OR LOWER(phone) LIKE '%поддержка%')
   AND role = 'SUPPORT' 
   AND active = true 
   AND department = 'Техническая поддержка'
ORDER BY created_at DESC 
LIMIT 20 OFFSET 0;
```

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`AdminUserControllerTest`)
1. **Тест успешного получения списка**
   - Мок сервиса с возвратом Page<AdminRsDto>
   - Проверка HTTP 200
   - Проверка структуры ResponseWrapper
   - Проверка вызова сервиса с правильными параметрами

2. **Тест параметров пагинации**
   - Разные значения page, size
   - Разные поля сортировки и направления
   - Проверка создания правильного Pageable

3. **Тест авторизации**
   - Проверка доступности для SUPER_ADMIN и ADMIN
   - Проверка HTTP 403 для MODERATOR и SUPPORT
   - Проверка HTTP 401 без аутентификации

4. **Тест обработки исключений**
   - Мок сервиса с BusinessException
   - Проверка корректной обработки ошибок

### 6.2 Тесты сервиса (`AdminUserServiceImplTest`)
1. **Тест успешного получения с фильтрами**
   - Мок репозитория с возвратом Page<AdminUser>
   - Проверка вызова репозитория с правильной спецификацией
   - Проверка преобразования через маппер
   - Проверка транзакции readOnly

2. **Тест с различными фильтрами**
   - Только поиск (search)
   - Только фильтр по роли (role)
   - Только фильтр по активности (active)
   - Только фильтр по отделу (department)
   - Комбинированные фильтры
   - Пустые фильтры

3. **Тест обработки исключений**
   - Мок репозитория, выбрасывающего исключение
   - Проверка выбрасывания BusinessException
   - Проверка сообщения об ошибке

4. **Тест пагинации**
   - Проверка передачи pageable в репозиторий
   - Тест edge cases: отрицательная страница, нулевой размер

### 6.3 Тесты спецификации (`AdminUserSpecificationTest`)
1. **Тест фильтра поиска**
   - Проверка создания LIKE предикатов
   - Проверка регистронезависимости
   - Проверка всех полей: email, firstName, lastName, phone

2. **Тест фильтра по роли**
   - Проверка преобразования строки в AdminRole
   - Проверка uppercase преобразования
   - Проверка равенства (equal)

3. **Тест фильтра по активности**
   - Проверка для true
   - Проверка для false
   - Проверка что null игнорируется

4. **Тест фильтра по отделу**
   - Проверка точного совпадения
   - Проверка учета регистра

5. **Тест комбинированных фильтров**
   - Поиск + роль
   - Активность + отдел
   - Все фильтры одновременно
   - Проверка объединения через AND

### 6.4 Тесты маппера (`AdminMapperTest`)
1. **Тест `toDto`**
   - Проверка маппинга всех полей
   - Проверка вычисляемого поля fullName
   - Проверка с null значениями

2. **Тест с разными данными**
   - Активный администратор
   - Неактивный администратор
   - Администратор без lastLoginAt
   - Администратор без телефона

### 6.5 Интеграционные тесты (`AdminUserControllerIntegrationTest`)
1. **Успешный GET запрос со всеми параметрами**
   - Создание тестовых администраторов в H2
   - Аутентификация пользователя с ролью ADMIN
   - Отправка GET запроса с разными параметрами
   - Проверка HTTP 200
   - Проверка корректности данных и пагинации

2. **Тест фильтрации**
   - Проверка поиска по имени
   - Проверка фильтра по роли
   - Проверка фильтра по активности
   - Проверка фильтра по отделу
   - Проверка комбинированных фильтров

3. **Тест сортировки**
   - Сортировка по createdAt (desc/asc)
   - Сортировка по lastName
   - Сортировка по email
   - Проверка некорректного поля сортировки

4. **Тест авторизации**
   - Проверка доступа для SUPER_ADMIN
   - Проверка доступа для ADMIN
   - Проверка HTTP 403 для MODERATOR
   - Проверка HTTP 401 без токена

### 6.6 Тесты производительности (опционально)
1. **Тест с большим объемом данных**
   - Проверка времени выполнения с 1000+ записей
   - Проверка корректности пагинации

2. **Тест индексов**
   - Проверка наличия индексов на полях фильтрации
   - Рекомендуемые индексы:
     - `email` (поиск)
     - `first_name`, `last_name` (поиск и сортировка)
     - `role`, `active`, `department` (фильтрация)
     - `created_at` (сортировка по умолчанию)

## 7. Критерии успеха

1. ✅ Эндпоинт доступен по пути `/api/v1/admin/users`
2. ✅ Используется HTTP метод GET
3. ✅ Реализована строгая авторизация (только SUPER_ADMIN и ADMIN)
4. ✅ Поддерживается пагинация с параметрами page, size
5. ✅ Поддерживается сортировка по полям: createdAt, lastLoginAt, firstName, lastName, email
6. ✅ Реализована фильтрация через AdminFilterRqDto:
   - Поиск по email, имени, фамилии, телефону
   - Фильтр по роли
   - Фильтр по активности
   - Фильтр по отделу
7. ✅ Используется Spring Data JPA Specification для динамических запросов
8. ✅ Репозиторий наследует JpaRepository и JpaSpecificationExecutor
9. ✅ Реализован класс AdminUserSpecification с методом filter()
10. ✅ Преобразование Entity в DTO через AdminMapper
11. ✅ Вычисляемое поле fullName в AdminRsDto
12. ✅ Возвращается корректная структура Page<AdminRsDto>
13. ✅ Операция выполняется в транзакции только для чтения
14. ✅ Обработка исключений через ExceptionFactory.internalError()
15. ✅ Документация Swagger описывает все параметры и ответы
16. ✅ Созданы модульные тесты для контроллера
17. ✅ Созданы модульные тесты для сервиса
18. ✅ Созданы тесты спецификации
19. ✅ Созданы интеграционные тесты
20. ✅ Все тесты проходят успешно

---

**Дополнительные рекомендации для студентов:**

1. **Оптимизация запросов**: При большом количестве записей LIKE запросы могут быть медленными. Рассмотрите полнотекстовый поиск (Full-Text Search) в PostgreSQL.

2. **Кэширование**: Список администраторов меняется редко, можно добавить кэширование на уровне сервиса.

3. **Безопасность**: Убедитесь, что пользователи не могут видеть хеши паролей или другие чувствительные данные.

4. **Валидация параметров**: Добавьте валидацию для параметров пагинации (например, максимальный размер страницы).

5. **Дополнительные фильтры**: В будущем можно добавить фильтрацию по дате создания (диапазон дат), последнему входу и т.д.

6. **Сортировка по вычисляемым полям**: Для сортировки по fullName потребуется дополнительная логика, так как это вычисляемое поле.

7. **Экспорт данных**: Рассмотрите возможность экспорта списка администраторов в CSV/Excel.

8. **Аудит**: Логируйте запросы к списку администраторов для аудита безопасности.

9. **Rate limiting**: Ограничьте количество запросов к этому эндпоинту для предотвращения злоупотреблений.

10. **Документация API**: Убедитесь, что все параметры фильтрации хорошо документированы для фронтенд-разработчиков.