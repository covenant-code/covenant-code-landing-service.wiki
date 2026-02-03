# Создать AdminClientsController и DTO для управления клиентами

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Структура DTO](#s4)
- [5. Эндпоинты контроллера](#s5)
- [6. Контракты запросов и ответов](#s6)
- [7. Алгоритм реализации](#s7)
- [8. Частые ошибки](#s8)
- [9. Критерии приемки](#s9)

<a id="s1"></a>
## 1. Описание
Создаем контроллер для управления клиентами в административной панели. Контроллер работает с DTO (Data Transfer Objects), которые мы создадим в этой же задаче. На данном этапе реализуем только "голый" функционал без Swagger, кастомных исключений и ResponseWrapper.

**Важные ограничения текущего спринта:**
- ✅ Без Swagger-аннотаций (будут добавлены позже)
- ✅ Без ResponseWrapper (будут добавлены позже)
- ✅ Без безопасности (аннотации `@PreAuthorize` пока не добавляем)
- ✅ Без WebSocket и кастомных исключений

**Взаимодействие между слоями:**
```
HTTP Request → Controller → Service (заглушка) → Controller → HTTP Response
       ↓           ↓            ↓            ↓          ↓
    DTO в     Принимает     Будет в       Возвращает  DTO в
    теле      DTO, валидирует задаче 2    DTO         ответе
```

<a id="s2"></a>
## 2. Что нужно сделать

### 2.1 Создать DTO (Data Transfer Objects)
1. **ClientsAdminRsDto** - DTO для ответа с данными клиента (админка)
2. **ClientsStatsRsDto** - DTO для ответа со статистикой по клиентам

### 2.2 Создать контроллер
**AdminClientsController** с 7 REST-методами (CRUD + доп. методы):

| № | Метод | Путь | Назначение |
|---|-------|------|------------|
| 1 | GET | `/api/v1/admin/clients` | Получить всех клиентов |
| 2 | GET | `/api/v1/admin/clients/{id}` | Получить клиента по ID |
| 3 | GET | `/api/v1/admin/clients/status/{status}` | Получить клиентов по статусу |
| 4 | PUT | `/api/v1/admin/clients/{id}/status` | Обновить статус клиента |
| 5 | PUT | `/api/v1/admin/clients/{id}` | Обновить данные клиента |
| 6 | DELETE | `/api/v1/admin/clients/{id}` | Удалить клиента |
| 7 | GET | `/api/v1/admin/clients/stats` | Получить статистику |

<a id="s3"></a>
## 3. Требования

### 3.1 Требования к DTO
- ✅ Использовать только стандартные типы Java (String, UUID, long и т.д.)
- ✅ Lombok аннотации: `@Getter` и `@Setter` (другие не нужны)
- ✅ Только поля, никакой бизнес-логики
- ❌ Без Swagger-аннотаций (`@Schema`, `@Parameter`, etc.)
- ❌ Без кастомных валидаторов (только стандартные jakarta.validation)

### 3.2 Требования к контроллеру
- ✅ Пакет: `ru.covenant.code.landing.controller`
- ✅ Аннотации класса:
  - `@RestController`
  - `@RequestMapping("/api/v1/admin/clients")`
  - `@RequiredArgsConstructor` (Lombok)
  - `@Validated` (Spring для валидации параметров)
- ✅ Зависимость: `ClientsServiceImpl clientsService` (через конструктор)
- ✅ Возвращаемые типы: `ResponseEntity<DTO>` (без ResponseWrapper)
- ❌ Без Swagger-аннотаций на методах
- ❌ Без аннотаций безопасности (`@PreAuthorize`, `@SecurityRequirement`)

<a id="s4"></a>
## 4. Структура DTO

### 4.1 ClientsAdminRsDto (ответ с данными клиента)
**Назначение:** Используется во всех GET и PUT методах для возврата данных клиента.

| Поле | Тип | Обязательное | Описание | Пример значения |
|------|-----|--------------|----------|-----------------|
| id | UUID | Да | Уникальный идентификатор клиента | `123e4567-e89b-12d3-a456-426614174000` |
| name | String | Да | Имя клиента | `"Иван"` |
| email | String | Да | Email клиента | `"ivan@example.com"` |
| phone | String | Нет | Телефон клиента | `"+79161234567"` |
| message | String | Нет | Сообщение/комментарий клиента | `"Хотел бы узнать подробнее о курсе"` |
| courseType | String | Нет | Тип выбранного курса | `"BACKEND"`, `"FRONTEND"`, `"FULLSTACK"` |
| status | String | Нет | Статус заявки | `"NEW"`, `"PROCESSED"`, `"DONE"` |
| priority | String | Нет | Приоритет заявки | `"HIGH"`, `"MEDIUM"`, `"LOW"` |
| statusLabel | String | Нет | Название статуса на русском | `"Новые"`, `"В обработке"`, `"Завершено"` |
| priorityLabel | String | Нет | Название приоритета на русском | `"Высокий"`, `"Средний"`, `"Низкий"` |
| source | String | Нет | Источник заявки | `"Лендинг"` |
| createdAt | String | Нет | Дата создания (ISO формат) | `"2024-01-15T14:30:00"` |
| updatedAt | String | Нет | Дата обновления (ISO формат) | `"2024-01-16T10:15:00"` |
| processedAt | String | Нет | Дата обработки (ISO формат) | `"2024-01-16T10:15:00"` |
| processedBy | String | Нет | Администратор, обработавший заявку | `"admin@covenantcode.ru"` |
| formattedCreatedAt | String | Нет | Дата создания для отображения | `"15.01.2024 14:30"` |
| formattedUpdatedAt | String | Нет | Дата обновления для отображения | `"16.01.2024 10:15"` |
| formattedProcessedAt | String | Нет | Дата обработки для отображения | `"16.01.2024 10:15"` |

### 4.2 ClientsStatsRsDto (ответ со статистикой)
**Назначение:** Используется в GET /stats для возврата статистических данных.

| Поле | Тип | Обязательное | Описание | Пример значения |
|------|-----|--------------|----------|-----------------|
| total | long | Да | Общее количество заявок | `1250` |
| newCount | long | Да | Количество новых заявок | `15` |
| processedCount | long | Да | Количество заявок в обработке | `25` |
| doneCount | long | Да | Количество обработанных заявок | `1200` |
| todayCount | long | Да | Количество заявок за сегодня | `15` |
| fullstackCount | long | Да | Заявки на Fullstack курс | `500` |
| frontendCount | long | Да | Заявки на Frontend курс | `350` |
| backendCount | long | Да | Заявки на Backend курс | `400` |
| highPriorityCount | long | Да | Заявки с высоким приоритетом | `100` |
| mediumPriorityCount | long | Да | Заявки со средним приоритетом | `800` |
| lowPriorityCount | long | Да | Заявки с низким приоритетом | `350` |

<a id="s5"></a>
## 5. Эндпоинты контроллера

### 5.1 Полный список эндпоинтов

| № | HTTP Метод | Путь | Параметры | Возвращает | Описание |
|---|------------|------|-----------|------------|----------|
| 1 | GET | `/api/v1/admin/clients` | Нет | `List<ClientsAdminRsDto>` | Получить всех клиентов |
| 2 | GET | `/api/v1/admin/clients/{id}` | `id` (UUID) | `ClientsAdminRsDto` | Получить клиента по ID |
| 3 | GET | `/api/v1/admin/clients/status/{status}` | `status` (String) | `List<ClientsAdminRsDto>` | Клиенты по статусу |
| 4 | PUT | `/api/v1/admin/clients/{id}/status` | `id` (UUID), `statusDto` (тело) | `ClientsAdminRsDto` | Обновить статус |
| 5 | PUT | `/api/v1/admin/clients/{id}` | `id` (UUID), `updateDto` (тело) | `ClientsAdminRsDto` | Обновить данные |
| 6 | DELETE | `/api/v1/admin/clients/{id}` | `id` (UUID) | `Void` | Удалить клиента |
| 7 | GET | `/api/v1/admin/clients/stats` | Нет | `ClientsStatsRsDto` | Получить статистику |

### 5.2 Используемые DTO (уже созданы в предыдущих задачах)

| Метод | Входной DTO (тело запроса) | Выходной DTO (ответ) |
|-------|----------------------------|----------------------|
| PUT /{id}/status | `ClientsStatusRqDto` | `ClientsAdminRsDto` |
| PUT /{id} | `ClientsUpdateRqDto` | `ClientsAdminRsDto` |
| Все GET | Нет (или параметры пути) | `ClientsAdminRsDto` или `List<ClientsAdminRsDto>` |
| GET /stats | Нет | `ClientsStatsRsDto` |

<a id="s6"></a>
## 6. Контракты запросов и ответов

### 6.1 Примеры HTTP запросов

#### Пример 1: Обновление статуса
```http
PUT /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000/status
Content-Type: application/json
Accept: application/json

{
  "status": "PROCESSED",
  "processedBy": "admin@covenantcode.ru"
}
```

#### Пример 2: Обновление данных клиента
```http
PUT /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000
Content-Type: application/json
Accept: application/json

{
  "name": "Иван",
  "email": "ivan@example.com",
  "phone": "+79161234567",
  "message": "Обновленный комментарий",
  "courseType": "BACKEND",
  "status": "PROCESSED",
  "priority": "MEDIUM",
  "source": "Лендинг",
  "processedBy": "admin@covenantcode.ru"
}
```

#### Пример 3: Удаление клиента
```http
DELETE /api/v1/admin/clients/123e4567-e89b-12d3-a456-426614174000
Accept: application/json
```

### 6.2 Структура JSON ответов

#### Структура ClientsAdminRsDto (для одного клиента):
```json
{
  "id": "UUID строкой",
  "name": "Строка",
  "email": "Строка",
  "phone": "Строка или null",
  "message": "Строка или null",
  "courseType": "Строка или null",
  "status": "Строка или null",
  "priority": "Строка или null",
  "statusLabel": "Строка или null",
  "priorityLabel": "Строка или null",
  "source": "Строка или null",
  "createdAt": "Строка в ISO формате или null",
  "updatedAt": "Строка в ISO формате или null",
  "processedAt": "Строка в ISO формате или null",
  "processedBy": "Строка или null",
  "formattedCreatedAt": "Строка или null",
  "formattedUpdatedAt": "Строка или null",
  "formattedProcessedAt": "Строка или null"
}
```

#### Структура ClientsStatsRsDto:
```json
{
  "total": 0,
  "newCount": 0,
  "processedCount": 0,
  "doneCount": 0,
  "todayCount": 0,
  "fullstackCount": 0,
  "frontendCount": 0,
  "backendCount": 0,
  "highPriorityCount": 0,
  "mediumPriorityCount": 0,
  "lowPriorityCount": 0
}
```

### 6.3 Коды ответов HTTP
| Код | Когда возвращается |
|-----|-------------------|
| 200 OK | Успешное выполнение запроса |
| 400 Bad Request | Невалидные данные в теле запроса |
| 404 Not Found | Клиент с указанным ID не найден |
| 500 Internal Server Error | Ошибка на сервере |

<a id="s7"></a>
## 7. Алгоритм реализации

### Шаг 1: Создание DTO
1. В пакете `ru.covenant.code.landing.dto.client.response` создать:
   - `ClientsAdminRsDto.java`
   - `ClientsStatsRsDto.java`
2. Для каждого DTO:
   - Добавить аннотации Lombok: `@Getter`, `@Setter`
   - Объявить поля согласно таблицам выше
   - Не добавлять конструкторы, методы или аннотации кроме Lombok

### Шаг 2: Создание контроллера
1. В пакете `ru.covenant.code.landing.controller` создать `AdminClientsController.java`
2. Добавить аннотации класса:
   ```java
   @RestController
   @RequestMapping("/api/v1/admin/clients")
   @RequiredArgsConstructor
   @Validated
   ```
3. Объявить зависимость:
   ```java
   private final ClientsServiceImpl clientsService;
   ```
4. Реализовать 7 методов:
   - Для GET методов: `ResponseEntity<...>`
   - Для PUT методов: `ResponseEntity<ClientsAdminRsDto>` с `@Valid @RequestBody`
   - Для DELETE: `ResponseEntity<Void>`
   - Все параметры ID: `@PathVariable UUID id`
5. В каждом методе:
   - Вызвать соответствующий метод сервиса
   - Вернуть результат в `ResponseEntity.ok()`

### Шаг 3: Проверка аннотаций
Убедиться, что:
- На DTO в теле запроса стоит `@Valid`
- На параметрах пути стоит `@PathVariable`
- Нет `@RequestParam`, `@RequestHeader` и других аннотаций
- Возвращаемый тип всегда `ResponseEntity<>`

<a id="s8"></a>
## 8. Частые ошибки

### Ошибка 1: Неправильные пакеты
```
✅ Правильно:
- Контроллер: ru.covenant.code.landing.controller
- DTO ответов: ru.covenant.code.landing.dto.client.response

❌ Неправильно:
- Контроллер: ru.covenant.code.landing.dto.controller
- DTO: ru.covenant.code.landing.controller.dto
```

### Ошибка 2: Отсутствие валидации
```
✅ Правильно:
@PutMapping("/{id}")
public ResponseEntity<ClientsAdminRsDto> updateClient(
        @PathVariable UUID id,
        @Valid @RequestBody ClientsUpdateRqDto updateDto)

❌ Неправильно (без @Valid):
@PutMapping("/{id}")
public ResponseEntity<ClientsAdminRsDto> updateClient(
        @PathVariable UUID id,
        @RequestBody ClientsUpdateRqDto updateDto)
```

### Ошибка 3: Неправильный тип для ID
```
✅ Правильно: @PathVariable UUID id
❌ Неправильно: @PathVariable String id
❌ Неправильно: @PathVariable Long id
```

### Ошибка 4: Лишние аннотации
Что НЕ должно быть:
- ❌ Swagger: `@Operation`, `@ApiResponse`, `@Tag`, `@Schema`
- ❌ Безопасность: `@PreAuthorize`, `@SecurityRequirement`
- ❌ ResponseWrapper (возвращаем напрямую DTO)
- ❌ Кастомные аннотации на DTO

### Ошибка 5: Неправильные возвращаемые типы
```
✅ Правильно для GET /{id}:
ResponseEntity<ClientsAdminRsDto>

❌ Неправильно:
ClientsAdminRsDto (без ResponseEntity)
ResponseEntity<ResponseWrapper<ClientsAdminRsDto>>
```

### Ошибка 6: Забыли Lombok в DTO
```
✅ Правильно:
@Getter
@Setter
public class ClientsAdminRsDto {
    private UUID id;
    // ... остальные поля
}

❌ Неправильно (не скомпилируется):
public class ClientsAdminRsDto {
    private UUID id;
    // геттеры/сеттеры не сгенерированы
}
```

<a id="s9"></a>
## 9. Критерии приемки (Definition of Done)

### Часть A: DTO созданы правильно
- [ ] **ClientsAdminRsDto.java** существует в пакете `ru.covenant.code.landing.dto.client.response`
- [ ] Содержит ровно 18 полей (проверить по таблице 4.1)
- [ ] Все поля имеют правильные типы (UUID, String, etc.)
- [ ] Есть аннотации Lombok: `@Getter` и `@Setter`
- [ ] **ClientsStatsRsDto.java** существует в том же пакете
- [ ] Содержит ровно 11 полей типа `long` (проверить по таблице 4.2)
- [ ] Есть аннотации Lombok: `@Getter` и `@Setter`
- [ ] В DTO нет: конструкторов, методов, Swagger-аннотаций

### Часть B: Контроллер создан правильно
- [ ] **AdminClientsController.java** существует в пакете `ru.covenant.code.landing.controller`
- [ ] Класс имеет 4 аннотации: `@RestController`, `@RequestMapping`, `@RequiredArgsConstructor`, `@Validated`
- [ ] Объявлена зависимость: `private final ClientsServiceImpl clientsService`
- [ ] Реализованы все 7 методов из таблицы 5.1
- [ ] Каждый метод имеет правильную сигнатуру (параметры и возвращаемый тип)

### Часть C: Методы контроллера корректны
- [ ] **Метод 1 (GET /):** Возвращает `ResponseEntity<List<ClientsAdminRsDto>>`
- [ ] **Метод 2 (GET /{id}):** Принимает `@PathVariable UUID id`, возвращает `ResponseEntity<ClientsAdminRsDto>`
- [ ] **Метод 3 (GET /status/{status}):** Принимает `@PathVariable String status`, возвращает `ResponseEntity<List<ClientsAdminRsDto>>`
- [ ] **Метод 4 (PUT /{id}/status):** Принимает `@PathVariable UUID id` и `@Valid @RequestBody ClientsStatusRqDto`, возвращает `ResponseEntity<ClientsAdminRsDto>`
- [ ] **Метод 5 (PUT /{id}):** Принимает `@PathVariable UUID id` и `@Valid @RequestBody ClientsUpdateRqDto`, возвращает `ResponseEntity<ClientsAdminRsDto>`
- [ ] **Метод 6 (DELETE /{id}):** Принимает `@PathVariable UUID id`, возвращает `ResponseEntity<Void>`
- [ ] **Метод 7 (GET /stats):** Возвращает `ResponseEntity<ClientsStatsRsDto>`

### Часть D: Качество кода
- [ ] Нет Swagger-аннотаций ни в контроллере, ни в DTO
- [ ] Нет ResponseWrapper (возвращаем напрямую DTO в ResponseEntity)
- [ ] Нет аннотаций безопасности (`@PreAuthorize`, etc.)
- [ ] Проект компилируется без ошибок
- [ ] Можно создать экземпляр контроллера (внедрение зависимости работает)

### Часть E: Интеграционные проверки
- [ ] Все эндпоинты доступны по правильным путям
- [ ] Типы DTO соответствуют ожиданиям сервисного слоя (задача 2)
- [ ] Контроллер может быть использован в тестах

---
[Вернуться к оглавлению](#toc)