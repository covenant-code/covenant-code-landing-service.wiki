# Техническое задание: Создание общего ResponseWrapper

## Оглавление
1. [Общее описание задачи](#1-общее-описание-задачи)
2. [Требования к окружению](#2-требования-к-окружению)
3. [Архитектура ResponseWrapper](#3-архитектура-responsewrapper)
4. [Алгоритм реализации](#4-алгоритм-реализации)
   - [4.1 Этап 1: Создание структуры пакетов](#41-этап-1-создание-структуры-пакетов)
   - [4.2 Этап 2: Создание модели ErrorResponse](#42-этап-2-создание-модели-errorresponse)
   - [4.3 Этап 3: Создание обертки ResponseWrapper](#43-этап-3-создание-обертки-responsewrapper)
5. [Контракт и проверка](#5-контракт-и-проверка)
6. [Критерии успеха](#6-критерии-успеха)

## 1. Общее описание задачи

**Цель**: Создать унифицированную обертку для всех ответов API (`ResponseWrapper`) и стандартизированную модель ошибок (`ErrorResponse`). Обеспечить единый формат ответов для успешных операций и ошибок.

**Контекст**: Для обеспечения согласованности API необходимо, чтобы все endpoints возвращали данные в едином формате. Это упрощает клиентскую разработку, обработку ошибок и документирование API.

## 2. Требования к окружению

- Spring Boot с зависимостью spring-boot-starter-web
- Lombok
- Jackson для JSON сериализации
- SpringDoc OpenAPI для документации

## 3. Архитектура ResponseWrapper

### 3.1 Структура ответа
```
ResponseWrapper<T>
├── success: boolean          // Флаг успешности операции
├── result: T                 // Данные ответа (при успехе)
└── error: ErrorResponse      // Информация об ошибке (при неудаче)

ErrorResponse
├── code: string             // Код ошибки (например, VALIDATION_ERROR)
├── description: string      // Описание ошибки
├── message: string         // Подробное сообщение
└── details: object         // Дополнительные детали
```

### 3.2 Примеры ответов

**Успешный ответ с данными:**
```json
{
  "success": true,
  "result": {
    "id": 1,
    "name": "John Doe"
  }
}
```

**Успешный ответ без данных:**
```json
{
  "success": true
}
```

**Ответ с ошибкой:**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "description": "Ошибка валидации",
    "message": "Имя обязательно для заполнения"
  }
}
```

## 4. Алгоритм реализации

### 4.1 Этап 1: Создание структуры пакетов

Создайте пакет для моделей ошибок и оберток ответов:
```
src/main/java/ru/covenant/code/landing/error/
```

### 4.2 Этап 2: Создание модели ErrorResponse

**Класс**: `ErrorResponse`
**Пакет**: `ru.covenant.code.landing.error`

#### 4.2.1 Аннотации класса
- `@Data` - генерирует геттеры, сеттеры, toString, equals, hashCode
- `@Builder` - реализует паттерн Builder
- `@NoArgsConstructor` - конструктор без параметров
- `@AllArgsConstructor` - конструктор со всеми параметрами
- `@JsonInclude(JsonInclude.Include.NON_NULL)` - исключает null поля из JSON
- `@Schema(description = "Модель ошибки API")` - документация для OpenAPI

#### 4.2.2 Поля класса

| Поле | Тип | Аннотация @Schema | Описание |
|------|-----|-------------------|----------|
| `code` | `String` | `description = "Код ошибки"`, `example = "VALIDATION_ERROR"` | Уникальный код ошибки |
| `description` | `String` | `description = "Описание ошибки"`, `example = "Ошибка валидации входных данных"` | Человекочитаемое описание |
| `message` | `String` | `description = "Подробное сообщение об ошибке"`, `example = "Имя должно содержать только буквы"` | Детальное сообщение |
| `details` | `Object` | `description = "Детальная информация об ошибке"` | Дополнительные данные |

#### 4.2.3 Статические фабричные методы
1. **`of(String code, String description, String message)`**:
   - Создает ErrorResponse с кодом, описанием и сообщением

2. **`of(String code, String description, String message, Object details)`**:
   - Создает ErrorResponse с дополнительными деталями

3. **`of(String code, String description)`**:
   - Создает ErrorResponse только с кодом и описанием

### 4.3 Этап 3: Создание обертки ResponseWrapper

**Класс**: `ResponseWrapper<T>`
**Пакет**: `ru.covenant.code.landing.error`

#### 4.3.1 Аннотации класса
- `@Data`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor`
- `@JsonInclude(JsonInclude.Include.NON_NULL)` - исключает null поля
- `@Schema(description = "Обертка для всех ответов API")` - документация OpenAPI

#### 4.3.2 Поля класса

| Поле | Тип | Аннотация @Schema | Описание |
|------|-----|-------------------|----------|
| `success` | `boolean` | `description = "Флаг успешности выполнения запроса"`, `example = "true"` | Индикатор успеха операции |
| `result` | `T` | `description = "Данные ответа"` | Полезные данные при успехе |
| `error` | `ErrorResponse` | `description = "Информация об ошибке (если success = false)"` | Информация об ошибке |

#### 4.3.3 Статические фабричные методы
1. **`success(T result)`**:
   - Создает успешный ответ с данными
   - Устанавливает `success = true`
   - Заполняет поле `result`

2. **`success()`**:
   - Создает успешный ответ без данных
   - Устанавливает `success = true`
   - Использует `Void` как тип для `result`

3. **`error(ErrorResponse error)`**:
   - Создает ответ с ошибкой
   - Устанавливает `success = false`
   - Заполняет поле `error`

4. **`error(String code, String description, String message)`**:
   - Создает ответ с ошибкой, создавая ErrorResponse автоматически
   - Полезно для быстрого создания стандартных ошибок

5. **`error(String code, String description)`**:
   - Создает ответ с ошибкой без детального сообщения

## 5. Контракт и проверка

### 5.1 Проверка сериализации в JSON
```java
@Test
void testSuccessResponseSerialization() throws JsonProcessingException {
    ObjectMapper mapper = new ObjectMapper();
    
    // Успешный ответ с данными
    ResponseWrapper<String> response = ResponseWrapper.success("Hello");
    String json = mapper.writeValueAsString(response);
    
    // Ожидаемый JSON
    assertTrue(json.contains("\"success\":true"));
    assertTrue(json.contains("\"result\":\"Hello\""));
    assertFalse(json.contains("error")); // Поле error должно отсутствовать
}

@Test
void testErrorResponseSerialization() throws JsonProcessingException {
    ObjectMapper mapper = new ObjectMapper();
    
    // Ответ с ошибкой
    ErrorResponse error = ErrorResponse.of(
        "VALIDATION_ERROR", 
        "Ошибка валидации", 
        "Имя обязательно"
    );
    ResponseWrapper<String> response = ResponseWrapper.error(error);
    String json = mapper.writeValueAsString(response);
    
    // Ожидаемый JSON
    assertTrue(json.contains("\"success\":false"));
    assertTrue(json.contains("\"code\":\"VALIDATION_ERROR\""));
    assertTrue(json.contains("\"description\":\"Ошибка валидации\""));
}
```

### 5.2 Проверка фабричных методов
```java
@Test
void testFactoryMethods() {
    // Проверка успешного ответа с данными
    ResponseWrapper<String> successWithData = ResponseWrapper.success("test");
    assertTrue(successWithData.isSuccess());
    assertEquals("test", successWithData.getResult());
    assertNull(successWithData.getError());
    
    // Проверка успешного ответа без данных
    ResponseWrapper<Void> successWithoutData = ResponseWrapper.success();
    assertTrue(successWithoutData.isSuccess());
    assertNull(successWithoutData.getResult());
    assertNull(successWithoutData.getError());
    
    // Проверка ответа с ошибкой
    ResponseWrapper<String> error = ResponseWrapper.error("NOT_FOUND", "Ресурс не найден");
    assertFalse(error.isSuccess());
    assertNotNull(error.getError());
    assertEquals("NOT_FOUND", error.getError().getCode());
}
```

### 5.3 Проверка в контроллере
Создайте тестовый контроллер для проверки:
```java
@RestController
@RequestMapping("/api/test")
public class TestController {
    
    @GetMapping("/success")
    public ResponseWrapper<String> success() {
        return ResponseWrapper.success("Operation completed");
    }
    
    @GetMapping("/error")
    public ResponseWrapper<Void> error() {
        return ResponseWrapper.error("TEST_ERROR", "Тестовая ошибка");
    }
}
```

Протестируйте через curl:
```bash
# Успешный запрос
curl http://localhost:8080/api/test/success
# Ответ: {"success":true,"result":"Operation completed"}

# Ошибочный запрос
curl http://localhost:8080/api/test/error
# Ответ: {"success":false,"error":{"code":"TEST_ERROR","description":"Тестовая ошибка"}}
```

### 5.4 Проверка OpenAPI документации
1. Запустите приложение
2. Откройте Swagger UI: `http://localhost:8080/swagger-ui.html`
3. Найдите схемы `ResponseWrapper` и `ErrorResponse`
4. Убедитесь, что описания полей отображаются корректно

## 6. Критерии успеха

1. ✅ Создан пакет `ru.covenant.code.landing.error`
2. ✅ Создан класс `ErrorResponse` со всеми аннотациями
3. ✅ Поля `ErrorResponse` имеют аннотации `@Schema` для документации
4. ✅ Реализованы статические фабричные методы `of()` в `ErrorResponse`
5. ✅ Создан generic класс `ResponseWrapper<T>` со всеми аннотациями
6. ✅ Поля `ResponseWrapper` имеют аннотации `@Schema` для документации
7. ✅ Реализованы статические фабричные методы:
   - `success(T result)`
   - `success()`
   - `error(ErrorResponse error)`
   - `error(String code, String description, String message)`
   - `error(String code, String description)`
8. ✅ Используется `@JsonInclude(JsonInclude.Include.NON_NULL)`
9. ✅ Классы компилируются без ошибок
10. ✅ Объекты корректно сериализуются в JSON
11. ✅ Null поля исключаются из JSON ответа
12. ✅ Swagger UI отображает схемы корректно

---

**Примечание**:
- `ResponseWrapper` является generic классом для поддержки разных типов данных
- Использование `@JsonInclude(JsonInclude.Include.NON_NULL)` уменьшает размер ответов
- Фабричные методы упрощают создание стандартных ответов
- Аннотации `@Schema` улучшают документацию OpenAPI
- В дальнейшем можно добавить поддержку пагинации в `ResponseWrapper`