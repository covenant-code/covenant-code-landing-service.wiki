# Задача: Реализовать POST /api/v1/clients (создание заявки, публичный API)

<a id="toc"></a>
## Оглавление
- [1. Цель](#s1)
- [2. Что нужно сделать](#s2)
- [3. Контракт эндпоинта](#s3)
- [4. DTO запроса и ответа](#s4)
- [5. Контроллер: требования и поведение](#s5)
- [6. Сервис: требования и поведение](#s6)
- [7. Что должно сохраниться в БД](#s7)
- [8. Примеры запросов/ответов](#s8)
- [9. Частые ошибки](#s9)
- [10. Критерии приемки (Definition of Done)](#s10)

<a id="s1"></a>
## 1. Цель
Сделать публичный эндпоинт создания заявки с лендинга:
- POST /api/v1/clients
- принимает ClientsRqDto (или ClientsCreateRqDto, если у вас так называется входной DTO)
- валидирует входные данные через @Valid и jakarta.validation
- сохраняет новую заявку в базу данных
- возвращает ClientsCreateRsDto
- без Swagger-аннотаций
- без ResponseWrapper
- без WebSocketPublisher
- без кастомных исключений

<a id="s2"></a>
## 2. Что нужно сделать
1) Создать контроллер `ClientsController` для публичного API
2) Добавить эндпоинт `POST /api/v1/clients`
3) Внутри эндпоинта:
   - принять тело запроса `@Valid @RequestBody ClientsRqDto`
   - вызвать `clientsService.create(dto)`
   - вернуть HTTP 201 CREATED и тело ответа ClientsCreateRsDto

4) Убедиться, что при вызове эндпоинта запись создается в базе данных (H2 или PostgreSQL — зависит от профиля)

<a id="s3"></a>
## 3. Контракт эндпоинта
- HTTP Method: POST
- URL: /api/v1/clients
- Content-Type: application/json
- Request body: ClientsRqDto
- Response body: ClientsCreateRsDto
- Успех: HTTP 201 (Created)
- Ошибки валидации: HTTP 400 (Bad Request) от Spring Validation

Важно:
- возвращаем "чистый" DTO, без оберток ResponseWrapper

<a id="s4"></a>
## 4. DTO запроса и ответа
Входной DTO (который уже делали ранее):
- ClientsRqDto (в вашем спринте это DTO создания)
Поля (ожидаемо):
- name (обязательное)
- email (обязательное)
- courseType (обязательное, строкой)
- phone (опционально)
- message (опционально)
- source (опционально, дефолт "Лендинг")
Также должен быть метод:
- getCourseTypeEnum() -> CourseType или null

Выходной DTO:
- ClientsCreateRsDto
Поля (ожидаемо):
- id (UUID)
- name (String)
- email (String)
- courseType (String)
- status (Status)
- createdAt (OffsetDateTime)
- message (String, дефолтный текст)

<a id="s5"></a>
## 5. Контроллер: требования и поведение
Требования:
- Пакет (рекомендуемый): ru.covenant.code.landing.controller (или ваш стандартный package)
- Класс: ClientsController
- Аннотации:
  - @RestController
  - @RequestMapping("/api/v1/clients")
  - @RequiredArgsConstructor

Метод:
- @PostMapping
- принимает `@Valid @RequestBody ClientsRqDto clientsRqDto`
- вызывает сервис: `clientsService.create(clientsRqDto)`
- возвращает ResponseEntity с HTTP 201

Важно:
- никаких Swagger-аннотаций (@Tag, @Operation, @ApiResponses и т.п.) на этом этапе
- никаких ResponseWrapper

Ожидаемая сигнатура и поведение (пример):
- public ResponseEntity<ClientsCreateRsDto> createApplication(@Valid @RequestBody ClientsRqDto dto)

Возврат:
- ResponseEntity.status(HttpStatus.CREATED).body(response)

<a id="s6"></a>
## 6. Сервис: требования и поведение
Интерфейс:
- ClientsService.create(ClientsRqDto dto) -> ClientsCreateRsDto

Реализация create (упрощенная версия для этого этапа):
1) (Опционально) проверить дубликат по email:
   - если existsByEmail(email) == true -> выбросить стандартное исключение (например IllegalStateException)
2) client = clientsMapper.toNewEntity(dto)
3) savedClient = clientsRepository.save(client)
4) log.info(...) про создание
5) response = clientsMapper.toCreateResponse(savedClient)
6) вернуть response

Важно:
- не используем WebSocketPublisher
- не используем кастомные исключения (ExceptionFactory/BusinessException/PersistenceException)
- try/catch можно не делать. Если делаете — выбрасывайте стандартное исключение.

<a id="s7"></a>
## 7. Что должно сохраниться в БД
После успешного POST:
- в таблице clients появляется новая запись
- id генерируется БД
- status должен быть NEW (задается в mapper.toNewEntity)
- priority должен быть MEDIUM (задается в mapper.toNewEntity)
- createdAt выставляется автоматически (если у вас @CreationTimestamp или аналог)
- updatedAt также может выставиться автоматически (если настроено)
- processedBy и processedAt должны остаться null

<a id="s8"></a>
## 8. Примеры запросов/ответов
Пример запроса (минимальный):
    POST /api/v1/clients
    Content-Type: application/json
```json

    {
      "name": "Иван Иванов",
      "email": "ivan@example.com",
      "courseType": "BACKEND"
    }
```

Пример запроса (полный):
```json
    {
      "name": "Иван Иванов",
      "email": "ivan@example.com",
      "phone": "+79161234567",
      "message": "Хотел бы узнать подробнее о курсе",
      "courseType": "FRONTEND",
      "source": "Лендинг"
    }
```

Пример успешного ответа (201):
```json
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "name": "Иван Иванов",
      "email": "ivan@example.com",
      "courseType": "FRONTEND",
      "status": "NEW",
      "createdAt": "2024-01-15T14:30:00+03:00",
      "message": "Заявка успешно создана. Мы свяжемся с вами в ближайшее время!"
    }
```

Пример ошибки валидации (400):
- если не передали name/email/courseType или email невалидный
- тело ошибки сформирует Spring (стандартный ответ зависит от настроек)

<a id="s9"></a>
## 9. Частые ошибки
- Вернули HTTP 200 вместо 201
- Не поставили @Valid на параметр контроллера
- Не добавили spring-boot-starter-validation в зависимости (тогда @Valid не будет работать)
- Пытаются использовать Swagger и ResponseWrapper (запрещено в этом этапе)
- Не добавили MapStruct processor (маппер не генерируется)
- Не проверяют дубликат по email (если это требование у вас включено)
- Mapper маппит courseType неправильно (нужно брать из courseTypeEnum)

<a id="s10"></a>
## 10. Критерии приемки (Definition of Done)
- Есть контроллер с POST /api/v1/clients
- Метод принимает @Valid @RequestBody ClientsRqDto
- Метод возвращает ResponseEntity<ClientsCreateRsDto> со статусом 201
- Вызов clientsService.create(...) приводит к сохранению записи в БД
- Возвращаемый ответ содержит id, status, createdAt (после сохранения)
- Нет Swagger-аннотаций
- Нет ResponseWrapper
- Нет WebSocketPublisher
- Нет кастомных исключений
- Проект собирается и эндпоинт работает