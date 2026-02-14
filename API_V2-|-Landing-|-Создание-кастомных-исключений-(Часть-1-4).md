# Техническое задание: Создание кастомных исключений (Часть 1/4)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что должно получиться](#2-что-должно-получиться)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)

## 1. Цель задачи

Создать три кастомных исключения для унифицированной обработки ошибок в API.

## 2. Что должно получиться

### 2.1 Пакет
```
ru.covenant.code.landing.exceptions
```

### 2.2 Классы
1. **BusinessException** - базовое исключение для всех бизнес-ошибок
2. **AdminNotFoundException** - когда администратор не найден по ID
3. **AdminEmailDuplicateException** - когда email администратора уже используется

## 3. Алгоритм выполнения

### 3.1 Создайте базовый класс BusinessException

**Аннотации**: `@Getter`
**Наследование**: `extends RuntimeException`

**Поля**:
- `errorCode` (String) - код ошибки
- `description` (String) - описание ошибки  
- `message` (String) - сообщение  
- `httpStatus` (HttpStatus) - HTTP статус
- `details` (Object) - дополнительные данные

**Конструкторы**:
1. С 4 параметрами: errorCode, description, message, httpStatus
2. С 5 параметрами: + details

### 3.2 Создайте AdminNotFoundException

**Наследование**: `extends BusinessException`
**Поле**: `adminId` (UUID)

**Конструктор**:
- Принимает `UUID adminId`
- Вызывает родительский конструктор с:
  - errorCode: `"ADMIN_NOT_FOUND"`
  - description: `"Администратор не найден"`
  - message: `"Администратор с ID {adminId} не найден"`
  - httpStatus: `HttpStatus.NOT_FOUND`
  - details: `Map.of("adminId", adminId.toString())`

### 3.3 Создайте AdminEmailDuplicateException

**Наследование**: `extends BusinessException`
**Поле**: `email` (String)

**Конструктор**:
- Принимает `String email`
- Вызывает родительский конструктор с:
  - errorCode: `"ADMIN_EMAIL_DUPLICATE"`
  - description: `"Email уже используется"`
  - message: `"Администратор с email '{email}' уже существует"`
  - httpStatus: `HttpStatus.CONFLICT`
  - details: `Map.of("email", email)`

### 3.4 Проверка работы
```java
// Пример использования
throw new AdminNotFoundException(UUID.randomUUID());
throw new AdminEmailDuplicateException("admin@test.com");
```

**Критерии успеха**:
1. Классы созданы в правильном пакете
2. Наследование настроено корректно
3. Конструкторы правильно вызывают родительские
4. Все поля имеют геттеры
5. Коды ошибок и HTTP статусы соответствуют требованиям