# Техническое задание: Создание фабрики исключений

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что должно получиться](#2-что-должно-получиться)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)
4. [Требования к тестам](#4-требования-к-тестам)

## 1. Цель задачи

Создать централизованную фабрику для создания всех типов бизнес-исключений приложения. Фабрика должна упрощать создание исключений и обеспечивать единообразие. Также необходимо создать тесты для проверки работы всех созданных исключений.

## 2. Что должно получиться

### 2.1 Фабрика исключений
**Класс**: `ExceptionFactory`
**Пакет**: `ru.covenant.code.landing.exceptions`

### 2.2 Тесты
**Класс**: `ExceptionFactoryTest`
**Пакет**: `ru.covenant.code.landing.exceptions` (папка test)

## 3. Алгоритм выполнения

### 3.1 Создание фабрики исключений

#### 3.1.1 Структура класса
- **Модификатор**: `public final class`
- **Конструктор**: приватный (чтобы нельзя было создать экземпляр)
- **Статические методы**: все методы публичные статические

#### 3.1.2 Группы методов

**1. Методы для клиентов:**
- `clientNotFound(UUID clientId)` - создает `ClientNotFoundException`
- `invalidClientStatus(String current, String attempted)` - создает `InvalidClientStatusException`
- `clientDuplicate(String email, String phone)` - создает `ClientDuplicateException`

**2. Методы для администраторов:**
- `adminNotFound(UUID adminId)` - создает `AdminNotFoundException`
- `adminEmailDuplicate(String email)` - создает `AdminEmailDuplicateException`
- `adminPermissionDenied(String required, String current)` - создает `AdminPermissionException`
- `adminPasswordWrong()` - создает `AdminPasswordException.wrongCurrentPassword()`
- `adminPasswordsNotMatch()` - создает `AdminPasswordException.passwordsNotMatch()`
- `adminPasswordSameAsOld()` - создает `AdminPasswordException.sameAsOld()`

**3. Общие методы:**
- `validationError(String message)` - создает `ValidationException`
- `notFound(String resourceType, String resourceId)` - создает `ResourceNotFoundException`
- `persistenceError(String entity, String operation, Throwable cause)` - создает `PersistenceException`

**4. Статические методы для быстрого создания (прямое создание BusinessException):**
- `unauthorized(String message)` - код: `UNAUTHORIZED`, статус: `401`
- `forbidden(String message)` - код: `FORBIDDEN`, статус: `403`
- `badRequest(String message)` - код: `BAD_REQUEST`, статус: `400`
- `internalError(String message)` - код: `INTERNAL_ERROR`, статус: `500`

#### 3.1.3 Важные моменты
- Все методы возвращают тип `BusinessException`
- Для создания используйте соответствующие конструкторы исключений
- Для `PersistenceException` используйте соответствующие статические методы
- Сообщения в методах быстрого создания должны быть описательными

### 3.2 Создание тестового класса

#### 3.2.1 Настройка тестов
- Используйте JUnit 5
- Аннотация: `@SpringBootTest`
- Создайте класс `ExceptionFactoryTest`

#### 3.2.2 Тесты для каждой группы методов

**Тест 1: Исключения для клиентов**
- Проверьте создание `ClientNotFoundException` с корректным ID
- Проверьте создание `InvalidClientStatusException` с разными статусами
- Проверьте создание `ClientDuplicateException` с email и телефоном

**Тест 2: Исключения для администраторов**
- Проверьте создание `AdminNotFoundException`
- Проверьте создание `AdminEmailDuplicateException`
- Проверьте создание `AdminPermissionException` с разными ролями
- Проверьте все три статических метода для паролей

**Тест 3: Общие исключения**
- Проверьте создание `ValidationException` с разными сообщениями
- Проверьте создание `ResourceNotFoundException` с разными типами ресурсов
- Проверьте создание `PersistenceException` с причиной

**Тест 4: Статические методы быстрого создания**
- Проверьте все 4 метода: unauthorized, forbidden, badRequest, internalError
- Убедитесь, что возвращаются правильные коды ошибок
- Убедитесь, что возвращаются правильные HTTP статусы

#### 3.2.3 Конкретные проверки в каждом тесте
- Проверьте, что исключение не null
- Проверьте код ошибки (errorCode)
- Проверьте описание ошибки (description)
- Проверьте HTTP статус (httpStatus)
- Проверьте детали (details), если они есть
- Проверьте дополнительные поля конкретных исключений

## 4. Требования к тестам

### 4.1 Тест для ClientNotFoundException
```java
@Test
void testClientNotFound() {
    UUID clientId = UUID.randomUUID();
    BusinessException exception = ExceptionFactory.clientNotFound(clientId);
    
    assertThat(exception).isInstanceOf(ClientNotFoundException.class);
    assertThat(exception.getErrorCode()).isEqualTo("CLIENT_NOT_FOUND");
    assertThat(exception.getHttpStatus()).isEqualTo(HttpStatus.NOT_FOUND);
    
    ClientNotFoundException clientEx = (ClientNotFoundException) exception;
    assertThat(clientEx.getClientId()).isEqualTo(clientId);
}
```

### 4.2 Тест для всех статических методов паролей
```java
@Test
void testAdminPasswordExceptions() {
    BusinessException wrongPass = ExceptionFactory.adminPasswordWrong();
    BusinessException notMatch = ExceptionFactory.adminPasswordsNotMatch();
    BusinessException sameAsOld = ExceptionFactory.adminPasswordSameAsOld();
    
    assertThat(wrongPass.getMessage()).contains("неверен");
    assertThat(notMatch.getMessage()).contains("не совпадают");
    assertThat(sameAsOld.getMessage()).contains("отличаться");
}
```

### 4.3 Тест для всех быстрых методов
```java
@Test
void testQuickCreationMethods() {
    BusinessException unauthorized = ExceptionFactory.unauthorized("Need login");
    BusinessException forbidden = ExceptionFactory.forbidden("No access");
    BusinessException badRequest = ExceptionFactory.badRequest("Invalid data");
    BusinessException internalError = ExceptionFactory.internalError("DB error");
    
    assertThat(unauthorized.getErrorCode()).isEqualTo("UNAUTHORIZED");
    assertThat(forbidden.getHttpStatus()).isEqualTo(HttpStatus.FORBIDDEN);
    assertThat(badRequest.getDescription()).isEqualTo("Некорректный запрос");
    assertThat(internalError.getHttpStatus()).isEqualTo(HttpStatus.INTERNAL_SERVER_ERROR);
}
```

### 4.4 Проверка деталей исключений
```java
@Test
    void testExceptionDetails() {
        UUID adminId = UUID.randomUUID();
        AdminNotFoundException exception (AdminNotFoundException)ExceptionFactory.adminNotFound(adminId);

        Map<String, String> details = (Map<String, String>) exception.getDetails();
        assertThat(details).containsEntry("adminId", adminId.toString());
    }
```

**Критерии успеха**:
1. ✅ Фабрика создана как final класс с приватным конструктором
2. ✅ Все методы фабрики статические и возвращают BusinessException
3. ✅ Реализованы все методы для клиентов, администраторов и общие
4. ✅ Реализованы 4 метода быстрого создания
5. ✅ Создан тестовый класс с @SpringBootTest
6. ✅ Тесты покрывают все методы фабрики
7. ✅ Тесты проверяют все важные аспекты исключений
8. ✅ Используются понятные утверждения (assertions)
9. ✅ Тесты не выбрасывают исключения
10. ✅ Все тесты проходят успешно