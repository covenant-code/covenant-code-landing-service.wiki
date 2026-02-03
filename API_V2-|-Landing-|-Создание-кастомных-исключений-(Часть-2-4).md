# Техническое задание: Создание кастомных исключений (Часть 2/4)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что должно получиться](#2-что-должно-получиться)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)

## 1. Цель задачи

Создать три кастомных исключения для обработки ошибок паролей администраторов, недостатка прав и дублирования клиентских заявок.

## 2. Что должно получиться

### 2.1 Пакет
```
ru.covenant.code.landing.exceptions
```

### 2.2 Классы
1. **AdminPasswordException** - ошибки связанные с паролями администраторов
2. **AdminPermissionException** - недостаток прав доступа
3. **ClientDuplicateException** - дублирование клиентских данных

## 3. Алгоритм выполнения

### 3.1 Создайте AdminPasswordException

**Наследование**: `extends BusinessException`

**Конструктор**:
- Принимает `String message`
- Вызывает родительский конструктор с:
  - errorCode: `"ADMIN_PASSWORD_ERROR"`
  - description: `"Ошибка пароля администратора"`
  - message: переданный параметр
  - httpStatus: `HttpStatus.BAD_REQUEST`
  - details: `null`

**Статические фабричные методы**:
1. `wrongCurrentPassword()` - возвращает исключение с сообщением `"Текущий пароль неверен"`
2. `passwordsNotMatch()` - возвращает исключение с сообщением `"Новые пароли не совпадают"`
3. `sameAsOld()` - возвращает исключение с сообщением `"Новый пароль должен отличаться от старого"`

### 3.2 Создайте AdminPermissionException

**Наследование**: `extends BusinessException`
**Поля**: 
- `requiredPermission` (String) - требуемая роль/право
- `currentPermission` (String) - текущая роль/право

**Конструктор**:
- Принимает `String requiredPermission`, `String currentPermission`
- Вызывает родительский конструктор с:
  - errorCode: `"ADMIN_PERMISSION_DENIED"`
  - description: `"Недостаточно прав"`
  - message: `"Требуется роль '{requiredPermission}', текущая роль '{currentPermission}'"`
  - httpStatus: `HttpStatus.FORBIDDEN`
  - details: `Map` с requiredPermission и currentPermission
- Инициализирует поля класса

### 3.3 Создайте ClientDuplicateException

**Наследование**: `extends BusinessException`
**Поля**:
- `email` (String) - дублирующийся email
- `phone` (String) - дублирующийся телефон

**Конструктор**:
- Принимает `String email`, `String phone`
- Вызывает родительский конструктор с:
  - errorCode: `"CLIENT_DUPLICATE"`
  - description: `"Дубликат заявки"`
  - message: `"Заявка с email '{email}' или телефоном '{phone}' уже существует"`
  - httpStatus: `HttpStatus.CONFLICT`
  - details: `Map` с email и phone
- Инициализирует поля класса

### 3.4 Проверка работы
```java
// Пример использования
throw AdminPasswordException.wrongCurrentPassword();
throw new AdminPermissionException("ADMIN", "USER");
throw new ClientDuplicateException("test@test.com", "+79991112233");
```

**Критерии успеха**:
1. Все классы наследуются от BusinessException
2. AdminPasswordException имеет статические фабричные методы
3. AdminPermissionException хранит информацию о требуемых и текущих правах
4. ClientDuplicateException хранит email и телефон
5. Правильные HTTP статусы:
   - BAD_REQUEST для паролей
   - FORBIDDEN для прав доступа
   - CONFLICT для дубликатов
6. Сообщения форматируются с подстановкой параметров