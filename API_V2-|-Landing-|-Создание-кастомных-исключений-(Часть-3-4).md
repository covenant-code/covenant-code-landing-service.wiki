# Техническое задание: Создание кастомных исключений (Часть 3/4)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что должно получиться](#2-что-должно-получиться)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)

## 1. Цель задачи

Создать три кастомных исключения для обработки ошибок, связанных с клиентами: поиск, валидация данных и изменение статусов.

## 2. Что должно получиться

### 2.1 Пакет
```
ru.covenant.code.landing.exceptions
```

### 2.2 Классы
1. **ClientNotFoundException** - клиент/заявка не найдена по ID
2. **ClientValidationException** - ошибки валидации данных клиента
3. **InvalidClientStatusException** - некорректное изменение статуса клиента

## 3. Алгоритм выполнения

### 3.1 Создайте ClientNotFoundException

**Наследование**: `extends BusinessException`
**Поле**: `clientId` (UUID)

**Конструктор**:
- Принимает `UUID clientId`
- Вызывает родительский конструктор с:
  - errorCode: `"CLIENT_NOT_FOUND"`
  - description: `"Заявка не найдена"`
  - message: `"Заявка с ID {clientId} не найдена"`
  - httpStatus: `HttpStatus.NOT_FOUND`
  - details: `Map` с clientId в строковом формате
- Инициализирует поле `clientId`

### 3.2 Создайте ClientValidationException

**Наследование**: `extends BusinessException`
**Поле**: `validationErrors` (Map<String, String>) - карта ошибок валидации

**Основной конструктор**:
- Принимает `String message`, `Map<String, String> validationErrors`
- Вызывает родительский конструктор с:
  - errorCode: `"CLIENT_VALIDATION_ERROR"`
  - description: `"Ошибка валидации данных клиента"`
  - message: переданный параметр
  - httpStatus: `HttpStatus.BAD_REQUEST`
  - details: переданная карта validationErrors
- Инициализирует поле `validationErrors`

**Статический фабричный метод**:
- `of(String field, String error)` - создает исключение для одной ошибки валидации
- Формирует сообщение: `"Ошибка валидации поля '{field}': {error}"`
- Создает Map с одним элементом: поле → ошибка

### 3.3 Создайте InvalidClientStatusException

**Наследование**: `extends BusinessException`
**Поля**:
- `currentStatus` (String) - текущий статус клиента
- `attemptedStatus` (String) - статус, на который пытались изменить

**Конструктор**:
- Принимает `String currentStatus`, `String attemptedStatus`
- Вызывает родительский конструктор с:
  - errorCode: `"INVALID_CLIENT_STATUS"`
  - description: `"Некорректное изменение статуса"`
  - message: `"Невозможно изменить статус с '{currentStatus}' на '{attemptedStatus}'"`
  - httpStatus: `HttpStatus.BAD_REQUEST`
  - details: `Map` с currentStatus и attemptedStatus
- Инициализирует поля класса

### 3.4 Проверка работы
```java
// Пример использования
throw new ClientNotFoundException(UUID.randomUUID());
throw ClientValidationException.of("email", "Некорректный формат");
throw new InvalidClientStatusException("NEW", "PROCESSED");
```

**Критерии успеха**:
1. Все классы наследуются от BusinessException
2. ClientNotFoundException хранит UUID клиента
3. ClientValidationException имеет статический метод `of()` для удобного создания
4. InvalidClientStatusException хранит текущий и целевой статусы
5. Правильные HTTP статусы:
   - NOT_FOUND для отсутствующего клиента
   - BAD_REQUEST для валидации и некорректных статусов
6. Сообщения форматируются с подстановкой параметров
7. Детали передаются в формате Map<String, String>