# Техническое задание: Создание кастомных валидаторов (Часть 1/2)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что должно получиться](#2-что-должно-получиться)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)
4. [Контракт и проверка](#4-контракт-и-проверка)
5. [Критерии успеха](#5-критерии-успеха)

## 1. Цель задачи

Создать три кастомные аннотации валидации и соответствующие им валидаторы для проверки:
1. Совпадения паролей
2. Корректности диапазона дат
3. Формата email адреса

## 2. Что должно получиться

### 2.1 Пакетная структура
```
ru.covenant.code.landing.validation
├── constraints
│   ├── PasswordMatch.java
│   ├── ValidDateRange.java
│   └── ValidEmail.java
└── validators
    ├── PasswordMatchValidator.java
    ├── DateRangeValidator.java
    └── EmailValidator.java
```

### 2.2 Компоненты
1. **PasswordMatch** - аннотация для проверки совпадения двух паролей
2. **ValidDateRange** - аннотация для проверки корректности диапазона дат
3. **ValidEmail** - аннотация для проверки формата email

## 3. Алгоритм выполнения

### 3.1 Создание пакетов
Создайте два пакета:
- `ru.covenant.code.landing.validation.constraints` - для аннотаций
- `ru.covenant.code.landing.validation.validators` - для валидаторов

### 3.2 Создание аннотации PasswordMatch

#### 3.2.1 Аннотации аннотации:
- `@Documented`
- `@Constraint(validatedBy = PasswordMatchValidator.class)`
- `@Target({ElementType.TYPE})` - применяется к классам
- `@Retention(RetentionPolicy.RUNTIME)`

#### 3.2.2 Методы аннотации:
- `message()` - сообщение по умолчанию: "Пароли не совпадают"
- `passwordField()` - имя поля с паролем (по умолчанию: "newPassword")
- `confirmField()` - имя поля с подтверждением (по умолчанию: "confirmPassword")
- `groups()` - пустой массив Class
- `payload()` - пустой массив Class

### 3.3 Создание валидатора PasswordMatchValidator

#### 3.3.1 Класс:
- Реализует `ConstraintValidator<PasswordMatch, Object>`
- Использует `BeanWrapperImpl` для доступа к свойствам объекта

#### 3.3.2 Методы:
1. `initialize()` - получает значения полей из аннотации
2. `isValid()` - проверяет совпадение паролей:
   - Если объект null → true
   - Если оба пароля null → true
   - Возвращает true, если пароли не null и равны

### 3.4 Создание аннотации ValidDateRange

#### 3.4.1 Аннотации аннотации:
- Аналогично PasswordMatch, но `validatedBy = DateRangeValidator.class`

#### 3.4.2 Методы аннотации:
- `message()` - сообщение: "Конечная дата должна быть после начальной"
- `startDateField()` - имя поля с начальной датой (без значения по умолчанию)
- `endDateField()` - имя поля с конечной датой (без значения по умолчанию)
- `groups()` и `payload()` - как у PasswordMatch

### 3.5 Создание валидатора DateRangeValidator

#### 3.5.1 Класс:
- Реализует `ConstraintValidator<ValidDateRange, Object>`

#### 3.5.2 Методы:
1. `initialize()` - получает имена полей дат
2. `isValid()` - проверяет диапазон дат:
   - Если объект null → true
   - Если любая дата null → true (другие валидаторы проверят обязательность)
   - Возвращает true, если endDate не раньше startDate

### 3.6 Создание аннотации ValidEmail

#### 3.6.1 Аннотации аннотации:
- `@Target({ElementType.FIELD, ElementType.PARAMETER})` - для полей и параметров
- Остальные аннотации аналогично

#### 3.6.2 Методы аннотации:
- `message()` - сообщение: "Некорректный формат email"

### 3.7 Создание валидатора EmailValidator

#### 3.7.1 Класс:
- Реализует `ConstraintValidator<ValidEmail, String>`
- Использует regex паттерн для проверки email

#### 3.7.2 Константа:
```java
private static final Pattern EMAIL_PATTERN = Pattern.compile(
    "^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$"
);
```

#### 3.7.3 Метод `isValid()`:
- Если email пустой → true (обязательность проверяется другими аннотациями)
- Проверяет соответствие regex паттерну

## 4. Контракт и проверка

### 4.1 Тестирование PasswordMatch
Создайте тестовый DTO:
```java
@PasswordMatch
public class ChangePasswordDto {
    private String newPassword;
    private String confirmPassword;
    
    // геттеры и сеттеры
}
```

Протестируйте:
- При разных паролях → ошибка валидации
- При одинаковых паролях → успех
- При null в обоих полях → успех

### 4.2 Тестирование ValidDateRange
Создайте тестовый DTO:
```java
@ValidDateRange(startDateField = "startDate", endDateField = "endDate")
public class DateRangeDto {
    private LocalDate startDate;
    private LocalDate endDate;
    
    // геттеры и сеттеры
}
```

Протестируйте:
- startDate = 2024-01-01, endDate = 2024-01-02 → успех
- startDate = 2024-01-02, endDate = 2024-01-01 → ошибка
- startDate = null, endDate = 2024-01-01 → успех (проверка обязательности в других местах)

### 4.3 Тестирование ValidEmail
Создайте тестовый DTO:
```java
public class UserDto {
    @ValidEmail
    private String email;
    
    // геттер и сеттер
}
```

Протестируйте:
- "test@example.com" → успех
- "invalid-email" → ошибка
- "" или null → успех (для обязательности используйте @NotBlank)

### 4.4 Проверка интеграции
1. Убедитесь, что аннотации работают с Spring Validation
2. Проверьте сообщения об ошибках на русском языке
3. Убедитесь, что валидаторы корректно интегрируются с Bean Validation

## 5. Критерии успеха

1. ✅ Созданы оба пакета: constraints и validators
2. ✅ Создана аннотация PasswordMatch с правильными атрибутами
3. ✅ Создан PasswordMatchValidator с корректной логикой сравнения
4. ✅ Создана аннотация ValidDateRange с обязательными параметрами полей
5. ✅ Создан DateRangeValidator с проверкой LocalDate
6. ✅ Создана аннотация ValidEmail для полей и параметров
7. ✅ Создан EmailValidator с regex паттерном
8. ✅ Все валидаторы корректно обрабатывают null значения
9. ✅ Аннотации имеют русские сообщения по умолчанию
10. ✅ Все классы компилируются без ошибок
11. ✅ Валидаторы интегрируются с Spring Validation
12. ✅ Тесты проходят для всех сценариев валидации

---

**Примечание**: Валидаторы настроены так, чтобы не дублировать функциональность. Например, EmailValidator не проверяет обязательность, оставляя это аннотации @NotBlank. Это позволяет гибко комбинировать валидации.