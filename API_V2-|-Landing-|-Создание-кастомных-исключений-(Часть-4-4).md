# Техническое задание: Создание кастомных исключений (Часть 4/4)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что должно получиться](#2-что-должно-получиться)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)

## 1. Цель задачи

Создать три кастомных исключения для обработки общих ошибок: сохранения данных, отсутствия ресурсов и общих ошибок валидации.

## 2. Что должно получиться

### 2.1 Пакет
```
ru.covenant.code.landing.exceptions
```

### 2.2 Классы
1. **PersistenceException** - ошибки при сохранении/обновлении/удалении данных
2. **ResourceNotFoundException** - универсальное исключение для любых ресурсов
3. **ValidationException** - общие ошибки валидации

## 3. Алгоритм выполнения

### 3.1 Создайте PersistenceException

**Наследование**: `extends BusinessException`
**Поля**:
- `entityName` (String) - имя сущности
- `operation` (String) - операция (сохранение, обновление, удаление)

**Конструктор**:
- Принимает `String entityName`, `String operation`, `Throwable cause`
- Вызывает родительский конструктор с:
  - errorCode: `"PERSISTENCE_ERROR"`
  - description: `"Ошибка сохранения данных"`
  - message: `"Ошибка при выполнении операции '{operation}' для сущности '{entityName}'"`
  - httpStatus: `HttpStatus.INTERNAL_SERVER_ERROR`
  - details: `Map` с entityName, operation и причиной (cause message)
- Инициализирует поля `entityName` и `operation`

**Статические фабричные методы**:
1. `save(String entityName, Throwable cause)` - для операции сохранения
2. `update(String entityName, Throwable cause)` - для операции обновления
3. `delete(String entityName, Throwable cause)` - для операции удаления

### 3.2 Создайте ResourceNotFoundException

**Наследование**: `extends BusinessException`
**Поля**:
- `resourceType` (String) - тип ресурса (например, "Пользователь", "Заявка")
- `resourceId` (String) - идентификатор ресурса

**Конструктор**:
- Принимает `String resourceType`, `String resourceId`
- Вызывает родительский конструктор с:
  - errorCode: `"RESOURCE_NOT_FOUND"`
  - description: `"Ресурс не найден"`
  - message: `"{resourceType} с идентификатором '{resourceId}' не найден"`
  - httpStatus: `HttpStatus.NOT_FOUND`
  - details: `Map` с resourceType и resourceId
- Инициализирует поля `resourceType` и `resourceId`

### 3.3 Создайте ValidationException

**Наследование**: `extends BusinessException`

**Конструктор**:
- Принимает `String message`
- Вызывает родительский конструктор с:
  - errorCode: `"VALIDATION_ERROR"`
  - description: `"Ошибка валидации"`
  - message: переданный параметр
  - httpStatus: `HttpStatus.BAD_REQUEST`
  - details: `null`

### 3.4 Проверка работы
```java
// Пример использования
throw PersistenceException.save("Client", new RuntimeException("Constraint violation"));
throw new ResourceNotFoundException("Пользователь", "123");
throw new ValidationException("Email обязателен для заполнения");
```

**Критерии успеха**:
1. Все классы наследуются от BusinessException
2. PersistenceException имеет статические методы для стандартных операций
3. ResourceNotFoundException является универсальным для любых ресурсов
4. ValidationException используется для общих ошибок валидации
5. Правильные HTTP статусы:
   - INTERNAL_SERVER_ERROR для ошибок сохранения
   - NOT_FOUND для отсутствующих ресурсов
   - BAD_REQUEST для ошибок валидации
6. Сообщения форматируются с подстановкой параметров
7. PersistenceException включает информацию о причине (cause)