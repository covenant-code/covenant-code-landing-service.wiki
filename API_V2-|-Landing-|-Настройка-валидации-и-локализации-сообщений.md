# Техническое задание: Настройка валидации и локализации сообщений

## Оглавление
1. [Общее описание задачи](#1-общее-описание-задачи)
2. [Требования к окружению](#2-требования-к-окружению)
3. [Архитектура валидации](#3-архитектура-валидации)
4. [Алгоритм реализации](#4-алгоритм-реализации)
   - [4.1 Этап 1: Создание конфигурационного класса](#41-этап-1-создание-конфигурационного-класса)
   - [4.2 Этап 2: Настройка источника сообщений](#42-этап-2-настройка-источника-сообщений)
   - [4.3 Этап 3: Настройка валидатора](#43-этап-3-настройка-валидатора)
5. [Дополнительная задача: Создание файла сообщений](#5-дополнительная-задача-создание-файла-сообщений)
6. [Контракт и проверка](#6-контракт-и-проверка)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Общее описание задачи

**Цель**: Настроить систему валидации с поддержкой кастомных сообщений на русском языке. Создать централизованное хранилище сообщений об ошибках валидации.

**Контекст**: Приложение использует Bean Validation для проверки входных данных. Необходимо локализовать сообщения об ошибках и вынести их в отдельный файл для удобства поддержки.

## 2. Требования к окружению

- Spring Boot с зависимостью spring-boot-starter-validation
- Spring Context для поддержки MessageSource
- Java Bean Validation API

## 3. Архитектура валидации

### 3.1 Компоненты
1. **MessageSource** - источник сообщений из файла properties
2. **LocalValidatorFactoryBean** - фабрика валидаторов с поддержкой кастомных сообщений
3. **messages.properties** - файл с сообщениями об ошибках

### 3.2 Поток валидации
```
Запрос → Контроллер → DTO
                      │
                      ▼
                 Валидация
                      │
                      ├── Если ошибка: берёт сообщение из messages.properties
                      │
                      ▼
                Ответ с ошибкой
```

## 4. Алгоритм реализации

### 4.1 Этап 1: Создание конфигурационного класса

**Класс**: `ValidationConfig`
**Пакет**: `ru.covenant.code.landing.config`

1. **Аннотации класса**:
   - `@Configuration` - помечает класс как конфигурационный Spring

2. **Расположение**:
   - Создайте в пакете `ru.covenant.code.landing.config`

### 4.2 Этап 2: Настройка источника сообщений

**Метод**: `messageSource()`

1. **Тип возвращаемого значения**: `MessageSource`

2. **Создание объекта**:
   ```java
   ReloadableResourceBundleMessageSource messageSource = 
       new ReloadableResourceBundleMessageSource();
   ```

3. **Настройка источника**:
   - `setBasename("classpath:messages")` - указывает базовое имя файла (без расширения)
   - `setDefaultEncoding("UTF-8")` - устанавливает кодировку UTF-8 для корректного отображения русских символов

4. **Аннотация метода**:
   - `@Bean` - регистрирует объект как бин Spring

### 4.3 Этап 3: Настройка валидатора

**Метод**: `validator()`

1. **Тип возвращаемого значения**: `LocalValidatorFactoryBean`

2. **Создание объекта**:
   ```java
   LocalValidatorFactoryBean bean = new LocalValidatorFactoryBean();
   ```

3. **Настройка валидатора**:
   - `setValidationMessageSource(messageSource())` - устанавливает настроенный источник сообщений

4. **Аннотация метода**:
   - `@Bean` - регистрирует валидатор как бин Spring

## 5. Дополнительная задача: Создание файла сообщений

**Файл**: `src/main/resources/messages.properties`

1. **Создайте файл** в папке ресурсов
2. **Добавьте базовые сообщения**:
   ```properties
   # Общие сообщения
   NotBlank=Поле не может быть пустым
   NotNull=Поле обязательно для заполнения
   Size=Размер должен быть между {min} и {max}
   Email=Некорректный email адрес
   Pattern=Некорректный формат
   
   # Кастомные сообщения для нашего приложения
   client.name.notblank=Имя клиента обязательно для заполнения
   client.email.invalid=Некорректный формат email адреса
   client.phone.pattern=Телефон должен содержать только цифры, пробелы и скобки
   
   admin.email.unique=Пользователь с таким email уже существует
   admin.role.invalid=Некорректная роль администратора
   ```

3. **Кодировка файла**: Убедитесь, что файл сохранен в UTF-8

## 6. Контракт и проверка

### 6.1 Проверка создания бинов
```java
// Тест через Spring Context
@SpringBootTest
class ValidationConfigTest {
    
    @Autowired
    private MessageSource messageSource;
    
    @Autowired
    private Validator validator;
    
    @Test
    void messageSourceBeanExists() {
        assertNotNull(messageSource);
    }
    
    @Test
    void validatorBeanExists() {
        assertNotNull(validator);
    }
}
```

### 6.2 Проверка загрузки сообщений
```java
@Test
void testMessageSource() {
    String message = messageSource.getMessage(
        "NotBlank", 
        null, 
        Locale.getDefault()
    );
    assertEquals("Поле не может быть пустым", message);
}
```

### 6.3 Проверка валидации с кастомными сообщениями
Создайте тестовый DTO:
```java
public class TestDTO {
    @NotBlank(message = "{client.name.notblank}")
    private String name;
    
    @Email(message = "{Email}")
    private String email;
}
```

Протестируйте валидацию:
```java
@Test
void testValidationWithCustomMessages() {
    TestDTO dto = new TestDTO();
    dto.setName("");  // Пустое имя
    dto.setEmail("invalid-email");  // Некорректный email
    
    Set<ConstraintViolation<TestDTO>> violations = validator.validate(dto);
    
    // Проверяем, что сообщения берутся из properties файла
    for (ConstraintViolation<TestDTO> violation : violations) {
        System.out.println(violation.getMessage());
        // Должно вывести русские сообщения
    }
}
```

### 6.4 Проверка в контроллере
Создайте тестовый endpoint:
```java
@PostMapping("/test-validation")
public ResponseEntity<?> testValidation(@Valid @RequestBody TestDTO dto) {
    // Если валидация пройдена, сюда попадём
    return ResponseEntity.ok("OK");
}
```

Отправьте запрос с невалидными данными:
```bash
curl -X POST http://localhost:8080/test-validation \
  -H "Content-Type: application/json" \
  -d '{"name":"", "email":"invalid"}'
```
Должен вернуться ответ с ошибками валидации на русском языке.

## 7. Критерии успеха

1. ✅ Создан класс `ValidationConfig` в пакете `ru.covenant.code.landing.config`
2. ✅ Класс помечен аннотацией `@Configuration`
3. ✅ Реализован метод `messageSource()` с аннотацией `@Bean`
4. ✅ Используется `ReloadableResourceBundleMessageSource`
5. ✅ Установлено базовое имя файла: `classpath:messages`
6. ✅ Установлена кодировка: `UTF-8`
7. ✅ Реализован метод `validator()` с аннотацией `@Bean`
8. ✅ Используется `LocalValidatorFactoryBean`
9. ✅ Валидатор настроен с кастомным `MessageSource`
10. ✅ Создан файл `messages.properties` в папке `src/main/resources/`
11. ✅ Файл содержит русские сообщения об ошибках
12. ✅ Сообщения валидации отображаются на русском языке

---

**Примечание**: 
- `ReloadableResourceBundleMessageSource` позволяет перезагружать файл сообщений без перезапуска приложения.
- UTF-8 кодировка критически важна для корректного отображения русских символов.
- Сообщения можно разделить по языкам: `messages_ru.properties`, `messages_en.properties`.
- Для production можно кэшировать сообщения для повышения производительности.