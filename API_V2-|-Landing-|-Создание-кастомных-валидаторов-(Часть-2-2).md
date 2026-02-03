# Техническое задание: Создание кастомных валидаторов (Часть 2/2)

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Что должно получиться](#2-что-должно-получиться)
3. [Алгоритм выполнения](#3-алгоритм-выполнения)
4. [Контракт и проверка](#4-контракт-и-проверка)
5. [Критерии успеха](#5-критерии-успеха)

## 1. Цель задачи

Создать четыре дополнительные кастомные аннотации валидации и валидаторы для проверки:
1. Значений перечислений (Enum)
2. Имен (с поддержкой Unicode)
3. Сложности паролей
4. Формата телефонных номеров

## 2. Что должно получиться

### 2.1 Пакетная структура (добавление к существующей)
```
ru.covenant.code.landing.validation
├── constraints
│   ├── ValidEnum.java
│   ├── ValidName.java
│   ├── ValidPassword.java
│   └── ValidPhone.java
└── validators
    ├── EnumValidator.java
    ├── NameValidator.java
    ├── PasswordValidator.java
    └── PhoneValidator.java
```

### 2.2 Компоненты
1. **ValidEnum** - аннотация для проверки допустимых значений Enum
2. **ValidName** - аннотация для проверки формата имен
3. **ValidPassword** - аннотация для проверки сложности паролей
4. **ValidPhone** - аннотация для проверки формата телефонов

## 3. Алгоритм выполнения

### 3.1 Создание аннотации ValidEnum

#### 3.1.1 Аннотации аннотации:
- `@Target({ElementType.FIELD, ElementType.PARAMETER})`
- `@Constraint(validatedBy = EnumValidator.class)`
- `@Documented`, `@Retention(RetentionPolicy.RUNTIME)`

#### 3.1.2 Методы аннотации:
- `message()` - "Недопустимое значение"
- `enumClass()` - обязательный параметр, класс Enum для проверки
- `nullable()` - флаг разрешения null/пустых значений (по умолчанию false)

### 3.2 Создание валидатора EnumValidator

#### 3.2.1 Класс:
- Реализует `ConstraintValidator<ValidEnum, String>`

#### 3.2.2 Методы:
1. `initialize()` - получает enumClass и nullable из аннотации
2. `isValid()`:
   - Если значение null или пустое → возвращает nullable (true/false)
   - Преобразует значение к верхнему регистру
   - Пытается получить значение Enum через `Enum.valueOf()`
   - Возвращает false при `IllegalArgumentException`

### 3.3 Создание аннотации ValidName

#### 3.3.1 Аннотации аннотации:
- `@Target({ElementType.FIELD, ElementType.PARAMETER})`

#### 3.3.2 Методы аннотации:
- `message()` - "Имя должно содержать только буквы и пробелы"

### 3.4 Создание валидатора NameValidator

#### 3.4.1 Константа:
```java
private static final Pattern NAME_PATTERN = Pattern.compile(
    "^[\\p{L} .'-]+$", Pattern.UNICODE_CHARACTER_CLASS
);
```

#### 3.4.2 Метод `isValid()`:
- Если строка пустая → true (обязательность через @NotBlank)
- Проверяет соответствие Unicode паттерну
- Проверяет минимальную длину 2 символа

### 3.5 Создание аннотации ValidPassword

#### 3.5.1 Аннотации аннотации:
- `@Target({ElementType.FIELD, ElementType.PARAMETER})`

#### 3.5.2 Методы аннотации:
- `message()` - "Пароль должен содержать минимум 8 символов, включая цифры и буквы"
- `min()` - минимальная длина (по умолчанию 8)
- `max()` - максимальная длина (по умолчанию 100)

### 3.6 Создание валидатора PasswordValidator

#### 3.6.1 Класс:
- Реализует `ConstraintValidator<ValidPassword, String>`

#### 3.6.2 Константы:
```java
private static final Pattern HAS_DIGIT = Pattern.compile(".*\\d.*");
private static final Pattern HAS_LETTER = Pattern.compile(".*[a-zA-Z].*");
```

#### 3.6.3 Методы:
1. `initialize()` - получает min и max из аннотации
2. `isValid()`:
   - Если пароль null или пустой → true (обязательность через @NotBlank)
   - Проверяет длину пароля (min ≤ длина ≤ max)
   - Проверяет наличие хотя бы одной цифры (HAS_DIGIT)
   - Проверяет наличие хотя бы одной буквы (HAS_LETTER)
   - Возвращает true только если все проверки пройдены

### 3.7 Создание аннотации ValidPhone

#### 3.7.1 Аннотации аннотации:
- `@Target({ElementType.FIELD, ElementType.PARAMETER})`

#### 3.7.2 Методы аннотации:
- `message()` - "Неверный формат телефона"

### 3.8 Создание валидатора PhoneValidator

#### 3.8.1 Константа:
```java
private static final Pattern PHONE_PATTERN = Pattern.compile(
    "^\\+?[1-9]\\d{1,14}$"
);
```

#### 3.8.2 Метод `isValid()`:
- Если строка пустая → true (обязательность через @NotBlank)
- Проверяет соответствие паттерну E.164

## 4. Контракт и проверка

### 4.1 Тестирование ValidEnum
```java
public class TestDto {
    @ValidEnum(enumClass = CourseType.class)
    private String courseType;
}
```
Протестируйте:
- "BACKEND" → успех
- "backend" → успех (преобразуется к верхнему регистру)
- "INVALID" → ошибка
- null с nullable=true → успех
- null с nullable=false → ошибка

### 4.2 Тестирование ValidName
```java
public class TestDto {
    @ValidName
    private String name;
}
```
Протестируйте:
- "Иван" → успех
- "John Doe" → успех
- "А" → ошибка (меньше 2 символов)
- "123" → ошибка (цифры не допускаются)

### 4.3 Тестирование ValidPassword
```java
public class TestDto {
    @ValidPassword(min = 8, max = 20)
    private String password;
}
```
Протестируйте:
- "Password123" → успех
- "pass" → ошибка (меньше 8)
- "password" → ошибка (нет цифр)
- "12345678" → ошибка (нет букв)

### 4.4 Тестирование ValidPhone
```java
public class TestDto {
    @ValidPhone
    private String phone;
}
```
Протестируйте:
- "+79161234567" → успех
- "89161234567" → успех
- "+123456789012345" → успех (до 15 цифр)
- "abc" → ошибка
- "0123456789" → ошибка (не начинается с 1-9)

### 4.5 Проверка сообщений об ошибках
Убедитесь, что все сообщения на русском языке и понятны пользователям.

## 5. Критерии успеха

1. ✅ Создана аннотация ValidEnum с параметрами enumClass и nullable
2. ✅ Создан EnumValidator с поддержкой регистронезависимой проверки
3. ✅ Создана аннотация ValidName с Unicode поддержкой
4. ✅ Создан NameValidator с проверкой длины и Unicode символов
5. ✅ Создана аннотация ValidPassword с параметрами min и max
6. ✅ Создан PasswordValidator с проверкой длины, цифр и букв
7. ✅ PasswordValidator использует паттерны HAS_DIGIT и HAS_LETTER
8. ✅ Создана аннотация ValidPhone с E.164 форматом
9. ✅ Создан PhoneValidator с паттерном для международных номеров
10. ✅ Все валидаторы корректно обрабатывают null/пустые значения
11. ✅ Аннотации имеют понятные русские сообщения
12. ✅ Все классы компилируются без ошибок
13. ✅ Тесты проходят для всех сценариев