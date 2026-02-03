# Техническое задание: Реализация API для выхода из системы

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)
4. [Примеры запросов и ответов](#4-примеры-запросов-и-ответов)
5. [Требования к тестам](#5-требования-к-тестам)
6. [Критерии успеха](#6-критерии-успеха)

## 1. Цель задачи

Создать REST API endpoint для завершения сессии администратора через API. Метод должен очищать контекст безопасности и возвращать успешный ответ без данных.

## 2. Контракт API

### 2.1 Эндпоинт выхода
- **Метод**: `POST`
- **URL**: `/api/admin/logout`
- **Тип содержимого**: `application/json`
- **Аутентификация**: требуется (только для аутентифицированных пользователей)

### 2.2 Выходные данные (Response)
**Успешный выход (HTTP 200):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | true |
| `result` | null | Отсутствует |

### 2.3 Особенности
- Endpoint защищен аутентификацией
- CSRF защита отключена (как и для `/api/admin/login`)
- Очищает SecurityContext текущего потока
- Не инвалидирует сессию на сервере (это делает Spring Security)

## 3. Алгоритм выполнения

### 3.1 Добавление метода в существующий контроллер
1. **Расположение**: Метод добавляется в класс `AdminAuthController`
2. **Метод**: `logout()`
3. **Путь**: `/logout` (полный путь: `/api/admin/logout`)

### 3.2 Аннотации метода
- `@PostMapping("/logout")` - HTTP POST метод
- `@Operation` - описание для Swagger:
  - `summary`: "Выход из системы (API)"
  - `description`: "Завершает текущую сессию пользователя через REST API"
- `@ApiResponses` - документация ответов:
  - `responseCode = "200"` - успешный ответ
  - `content` - схема ResponseWrapper

### 3.3 Реализация метода
1. **Очистка контекста**: `SecurityContextHolder.clearContext()`
2. **Возврат результата**: `ResponseWrapper.success()`
3. **ResponseEntity**: HTTP 200 OK

### 3.4 Интеграция с Spring Security
1. **Настройка SecurityConfig**:
   - Endpoint должен требовать аутентификации
   - CSRF защита должна быть отключена (совместно с `/api/admin/login`)

2. **Проверка конфигурации** в `SecurityConfig`:
   ```java
   .csrf(csrf -> csrf
       .ignoringRequestMatchers(
           // ...
           "/api/admin/logout"  // Добавить к списку
           // ...
       )
   )
   ```

### 3.5 Важные моменты
1. Метод использует POST для соответствия принципам REST
2. Очищается только контекст текущего потока
3. Сессия на сервере остается до истечения таймаута
4. Клиент должен самостоятельно удалить cookie JSESSIONID
5. Для полного завершения сессии можно использовать `HttpSession.invalidate()`

## 4. Примеры запросов и ответов

### 4.1 Успешный выход из системы
**Request:**
```
POST /api/admin/logout
Content-Type: application/json
Cookie: JSESSIONID=abc123
```

**Response (200 OK):**
```json
{
  "success": true
}
```

### 4.2 Попытка выхода без аутентификации
**Request:**
```
POST /api/admin/logout
Content-Type: application/json
```

**Response (401 Unauthorized или 302 Redirect):**
- Без cookie сессии клиент будет перенаправлен на страницу логина
- Или получит 401 если настроена базовая аутентификация

### 4.3 Сравнение с веб-логаутом
**Веб-интерфейс**: `GET /logout` (Spring Security по умолчанию)
**API**: `POST /api/admin/logout` (кастомный endpoint)

## 5. Требования к тестам

### 5.1 Модульные тесты для контроллера (`AdminAuthControllerTest`)
1. **Тест успешного выхода**
   - Настройка аутентификации в SecurityContext
   - Вызов метода `logout()`
   - Проверка: SecurityContext очищен
   - Проверка: возвращается ResponseWrapper.success()

2. **Тест выхода без аутентификации**
   - SecurityContext пустой
   - Проверка: метод все равно возвращает успех

### 5.2 Интеграционные тесты (`AdminAuthControllerIntegrationTest`)
1. **Аутентифицированный POST запрос к /api/admin/logout**
   - Предварительная аутентификация пользователя
   - Отправка запроса с cookie JSESSIONID
   - Проверка: HTTP 200, успешный ответ
   - Проверка: последующие запросы требуют аутентификации

2. **Запрос без аутентификации**
   - Проверка: HTTP 401 или 302 в зависимости от настроек

### 5.3 Тесты SecurityConfig
1. **Проверка CSRF исключения**
   - Endpoint `/api/admin/logout` должен быть в списке игнорируемых
   - Проверка через `SecurityFilterChain`

2. **Проверка требований аутентификации**
   - Endpoint должен требовать аутентификации
   - Проверка через тестирование SecurityFilterChain

### 5.4 Тест очистки SecurityContext
1. **Проверка состояния до и после**
   ```java
   @Test
   void testSecurityContextCleared() {
       // Установка аутентификации
       Authentication auth = new UsernamePasswordAuthenticationToken("user", "pass");
       SecurityContextHolder.getContext().setAuthentication(auth);
       
       // Вызов logout
       controller.logout();
       
       // Проверка очистки
       assertNull(SecurityContextHolder.getContext().getAuthentication());
   }
   ```

## 6. Критерии успеха

1. ✅ Метод `logout()` добавлен в `AdminAuthController`
2. ✅ Используются правильные аннотации для Swagger документации
3. ✅ Метод очищает `SecurityContextHolder.clearContext()`
4. ✅ Возвращается `ResponseWrapper.success()` без данных
5. ✅ HTTP статус 200 при успешном выполнении
6. ✅ Endpoint требует аутентификации (защищен)
7. ✅ CSRF защита отключена для `/api/admin/logout`
8. ✅ Метод использует POST HTTP метод
9. ✅ Описание в Swagger понятно и информативно
10. ✅ Endpoint добавлен в SecurityConfig исключения CSRF
11. ✅ Созданы модульные тесты для контроллера
12. ✅ Созданы интеграционные тесты
13. ✅ Тестируется очистка SecurityContext
14. ✅ Все тесты проходят успешно
15. ✅ Swagger UI отображает endpoint корректно

---

**Примечание**: Этот endpoint предназначен для API клиентов. Для веб-интерфейса Spring Security предоставляет стандартный `/logout`. В production среде можно рассмотреть добавление дополнительных мер безопасности, таких как проверка происхождения запроса или использование токенов вместо сессий для API.