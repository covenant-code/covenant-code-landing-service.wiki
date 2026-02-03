# Техническое задание: Реализация API аутентификации администраторов

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура аутентификации](#3-архитектура-аутентификации)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Цель задачи

Создать систему API аутентификации администраторов, включая REST endpoint для входа, сервис для обновления времени последнего входа и настройку Spring Security. Реализовать интеграцию между Spring Security, пользовательским сервисом и базой данных.

## 2. Контракт API

### 2.1 Эндпоинт аутентификации
- **Метод**: `POST`
- **URL**: `/api/admin/login`
- **Тип содержимого**: `application/json`
- **CSRF защита**: отключена для этого endpoint

### 2.2 Входные данные (Request)
| Поле | Тип | Обязательное | Валидация | Описание |
|------|-----|--------------|-----------|----------|
| `email` | String | Да | `@NotBlank`, `@ValidEmail` | Email администратора |
| `password` | String | Да | `@NotBlank` | Пароль администратора |

### 2.3 Выходные данные (Response)
**Успешная аутентификация (HTTP 200):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | true |
| `result.success` | boolean | true |
| `result.message` | String | "Авторизация успешна" |
| `result.authenticated` | boolean | true |
| `result.email` | String | Email пользователя |
| `result.role` | String | Роль пользователя (SUPER_ADMIN, ADMIN, MODERATOR, SUPPORT) |

**Ошибочная аутентификация (HTTP 401):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | false |
| `error.code` | String | "AUTHENTICATION_FAILED" или "AUTHENTICATION_ERROR" |
| `error.description` | String | Описание ошибки |
| `error.message` | String | Детальное сообщение |

## 3. Архитектура аутентификации

### 3.1 Компоненты
1. **AdminAuthController** - REST контроллер для аутентификации
2. **AdminUserServiceImpl** - сервис для работы с администраторами
3. **AdminUserRepository** - репозиторий для доступа к данным
4. **AdminUserDetailsService** - сервис для загрузки пользователей Spring Security
5. **SecurityConfig** - конфигурация безопасности

### 3.2 Поток аутентификации
```
Клиент → POST /api/admin/login → AdminAuthController
                                    │
                                    ▼
                            AuthenticationManager
                                    │
                                    ▼
                        AdminUserDetailsService (loadUserByUsername)
                                    │
                                    ▼
                         AdminUserRepository (findByEmail)
                                    │
                                    ▼
                    Проверка активности пользователя
                                    │
                                    ▼
                    Создание UserDetails с ролью
                                    │
                                    ▼
                  Установка Authentication в SecurityContext
                                    │
                                    ▼
                AdminUserServiceImpl.updateLastLogin()
                                    │
                                    ▼
                Формирование ответа клиенту
```

## 4. Алгоритм выполнения

### 4.1 Создание структуры пакетов
```
ru.covenant.code.landing
├── controller
│   └── AdminAuthController.java
├── service
│   └── admin
│       ├── AdminUserService.java (интерфейс)
│       └── impl
│           └── AdminUserServiceImpl.java
├── dto
│   └── admin
│       ├── request
│       │   └── AdminLoginRqDto.java
│       └── response
│           └── AdminLoginRsDto.java
├── repository
│   └── AdminUserRepository.java
└── security
    └── service
        └── AdminUserDetailsService.java
```

### 4.2 Контроллер (`AdminAuthController`)
1. **Аннотации**: `@RestController`, `@RequestMapping`, `@RequiredArgsConstructor`, `@Tag`
2. **Зависимости**: `AuthenticationManager`, `AdminUserServiceImpl`
3. **Метод `login`**:
   - Валидация DTO через `@Valid`
   - Аутентификация через `AuthenticationManager`
   - Установка `Authentication` в `SecurityContext`
   - Обновление времени последнего входа
   - Формирование ответа с ролью пользователя
   - Обработка исключений `BadCredentialsException` и общих исключений

### 4.3 DTO запроса (`AdminLoginRqDto`)
1. **Аннотации**: `@Data`, `@Schema`
2. **Валидация**: `@NotBlank`, `@ValidEmail` для email, `@NotBlank` для password
3. **Описание Swagger**: примеры значений и обязательность

### 4.4 DTO ответа (`AdminLoginRsDto`)
1. **Аннотации**: `@Data`, `@Builder`, `@Schema`
2. **Поля**: `success`, `message`, `authenticated`, `email`, `role`
3. **Допустимые значения role**: SUPER_ADMIN, ADMIN, MODERATOR, SUPPORT

### 4.5 Сервис (`AdminUserServiceImpl`)
1. **Добавление метода** `updateLastLogin(String email)`:
   - Аннотация `@Transactional`
   - Поиск пользователя по email через репозиторий
   - Установка текущего времени в `lastLoginAt`
   - Сохранение обновленного пользователя
   - Обработка исключений с логированием

### 4.6 Репозиторий (`AdminUserRepository`)
1. **Добавление метода** `findByEmail(String email)`:
   - Возвращает `Optional<AdminUser>`
   - Используется в сервисе и `AdminUserDetailsService`

### 4.7 Сервис Spring Security (`AdminUserDetailsService`)
1. **Реализация** `UserDetailsService`:
   - Загрузка пользователя по email через репозиторий
   - Проверка активности пользователя (`isActive()`)
   - Создание `UserDetails` с ролью в формате `ROLE_*`
   - Логирование процесса

### 4.8 Конфигурация безопасности (`SecurityConfig`)
1. **Настройки для `/api/admin/login`**:
   - Разрешение доступа без аутентификации: `.requestMatchers("/api/admin/login").permitAll()`
   - Отключение CSRF для endpoint: `.ignoringRequestMatchers("/api/admin/login")`
   - Настройка формы логина: `.loginProcessingUrl("/api/admin/login")`

## 5. Примеры запросов и ответов

### 5.1 Успешная аутентификация
**Request:**
```json
{
  "email": "admin@covenantcode.ru",
  "password": "admin123"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "success": true,
    "message": "Авторизация успешна",
    "authenticated": true,
    "email": "admin@covenantcode.ru",
    "role": "ADMIN"
  }
}
```

### 5.2 Неверные учетные данные
**Request:**
```json
{
  "email": "admin@covenantcode.ru",
  "password": "wrongpassword"
}
```

**Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": {
    "code": "AUTHENTICATION_FAILED",
    "description": "Неверные учетные данные",
    "message": "Проверьте email и пароль"
  }
}
```

### 5.3 Заблокированный пользователь
**Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": {
    "code": "AUTHENTICATION_ERROR",
    "description": "Ошибка аутентификации",
    "message": "Учетная запись заблокирована"
  }
}
```

### 5.4 Несуществующий пользователь
**Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": {
    "code": "AUTHENTICATION_ERROR",
    "description": "Ошибка аутентификации",
    "message": "Пользователь не найден: unknown@example.com"
  }
}
```

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`AdminAuthControllerTest`)
1. **Тест успешной аутентификации**
   - Моки: `AuthenticationManager`, `AdminUserServiceImpl`
   - Проверка: HTTP 200, корректный ответ с ролью
   - Проверка: вызов `updateLastLogin`

2. **Тест неверных учетных данных**
   - Настройка мока `AuthenticationManager` → `BadCredentialsException`
   - Проверка: HTTP 401, код ошибки "AUTHENTICATION_FAILED"

3. **Тест заблокированного пользователя**
   - Настройка мока `AuthenticationManager` → `DisabledException`
   - Проверка: HTTP 401, сообщение о блокировке

### 6.2 Модульные тесты для сервиса (`AdminUserServiceImplTest`)
1. **Тест `updateLastLogin`**
   - Мок репозитория
   - Проверка: установка текущего времени в `lastLoginAt`
   - Проверка: сохранение пользователя

2. **Тест `updateLastLogin` для несуществующего пользователя**
   - Настройка мока `findByEmail` → `Optional.empty()`
   - Проверка: метод не падает с исключением

### 6.3 Модульные тесты для `AdminUserDetailsService`
1. **Тест успешной загрузки пользователя**
   - Мок репозитория с активным пользователем
   - Проверка: создание `UserDetails` с правильной ролью

2. **Тест заблокированного пользователя**
   - Мок репозитория с неактивным пользователем
   - Проверка: выбрасывание `DisabledException`

3. **Тест несуществующего пользователя**
   - Настройка мока `findByEmail` → `Optional.empty()`
   - Проверка: выбрасывание `UsernameNotFoundException`

### 6.4 Интеграционные тесты (`AdminAuthControllerIntegrationTest`)
1. **Успешный POST запрос с правильными данными**
   - Предварительное создание пользователя в тестовой БД
   - Проверка: HTTP 200, установка cookie JSESSIONID
   - Проверка: обновление `lastLoginAt` в БД

2. **Запрос с неверным паролем**
   - Проверка: HTTP 401, правильный код ошибки

3. **Запрос с несуществующим email**
   - Проверка: HTTP 401, сообщение о несуществующем пользователе

### 6.5 Тесты безопасности (`SecurityConfigTest`)
1. **Проверка доступности `/api/admin/login` без аутентификации**
2. **Проверка отключения CSRF для endpoint**
3. **Проверка формы логина на тот же URL**

## 7. Критерии успеха

1. ✅ Создан контроллер `AdminAuthController` с аннотациями Swagger
2. ✅ Реализован метод `login` с обработкой аутентификации
3. ✅ Используется `AuthenticationManager` для проверки учетных данных
4. ✅ Установка `Authentication` в `SecurityContextHolder`
5. ✅ Реализован метод `updateLastLogin` в `AdminUserServiceImpl`
6. ✅ Добавлен метод `findByEmail` в `AdminUserRepository`
7. ✅ Реализован `AdminUserDetailsService` для Spring Security
8. ✅ Созданы DTO `AdminLoginRqDto` и `AdminLoginRsDto` с валидацией
9. ✅ Настроен `SecurityConfig` для доступа к `/api/admin/login`
10. ✅ CSRF защита отключена для endpoint аутентификации
11. ✅ Форма логина и API endpoint используют один URL
12. ✅ Обработка исключений с возвратом структурированных ошибок
13. ✅ Роль пользователя извлекается из authorities
14. ✅ Все тексты на русском языке
15. ✅ Созданы модульные тесты для всех компонентов
16. ✅ Созданы интеграционные тесты
17. ✅ Все тесты проходят успешно
18. ✅ Swagger UI отображает endpoint корректно
19. ✅ После успешной аутентификации устанавливается cookie JSESSIONID
20. ✅ Время последнего входа обновляется в БД

---

**Примечание**: API аутентификация и форма логина используют один endpoint для упрощения. Spring Security автоматически устанавливает сессию и cookie при успешной аутентификации. Для production рекомендуется добавить rate limiting для защиты от brute force атак и использовать HTTPS.