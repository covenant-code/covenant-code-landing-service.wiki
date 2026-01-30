# Задача: Добавить метод маппера toCreateResponse (MapStruct)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Контракт входных и выходных данных](#s4)
- [5. Алгоритм работы](#s5)
- [6. Примеры](#s6)
- [7. Частые ошибки](#s7)
- [8. Критерии приемки (Definition of Done)](#s8)

<a id="s1"></a>
## 1. Описание
После сохранения заявки в БД мы возвращаем клиенту DTO-ответ (ClientsCreateRsDto). Этот DTO содержит часть полей из сущности Clients, но поле `courseType` в DTO должно быть строкой, а в сущности оно хранится как enum CourseType.

Чтобы корректно преобразовать CourseType -> String, мы используем MapStruct и отдельный конвертер-метод, помеченный `@Named`.

Задача студента: добавить метод `toCreateResponse` в ClientsMapper и настроить маппинг поля courseType через `qualifiedByName`.

Важно:
- Swagger в этом спринте не используем (в DTO никаких Swagger-аннотаций не добавляем)
- здесь мы делаем маппинг Entity -> Response DTO

<a id="s2"></a>
## 2. Что нужно сделать
1) В интерфейсе ClientsMapper добавить метод:
- `ClientsCreateRsDto toCreateResponse(Clients client);`

2) Настроить маппинг поля `courseType`:
- target = "courseType"
- source = "courseType"
- qualifiedByName = "courseTypeToString"

3) Добавить в этот же маппер метод-конвертер `courseTypeToString`:
- должен принимать CourseType
- должен возвращать String
- должен быть помечен `@Named("courseTypeToString")`

<a id="s3"></a>
## 3. Требования
1) Где добавляем
- Файл: ru.covenant.code.landing.mapper.ClientsMapper
- Это тот же маппер, где уже есть метод toNewEntity

2) Сигнатуры
- `ClientsCreateRsDto toCreateResponse(Clients client);`
- `String courseTypeToString(CourseType courseType);` (имя может совпадать, главное чтобы @Named было правильным)

3) MapStruct аннотации
- На методе toCreateResponse должна быть аннотация:
  - `@Mapping(target = "courseType", source = "courseType", qualifiedByName = "courseTypeToString")`

4) Поведение конвертера courseTypeToString
- Если courseType == null -> вернуть null
- Иначе вернуть строковое представление enum (обычно courseType.name())

5) Остальные поля маппятся автоматически
- id -> id
- name -> name
- email -> email
- status -> status
- createdAt -> createdAt
- message -> message (в большинстве случаев в DTO останется дефолт, но если вы установите message вручную в сервисе — он тоже должен маппиться)

<a id="s4"></a>
## 4. Контракт входных и выходных данных
Вход:
- Clients client (entity)

Выход:
- ClientsCreateRsDto
  - courseType: строка (например "BACKEND")
  - status: Status (например NEW)
  - createdAt: OffsetDateTime

<a id="s5"></a>
## 5. Алгоритм работы
1) Сервис создает сущность из DTO (toNewEntity) и сохраняет в БД
2) После сохранения у сущности появляются:
   - id
   - createdAt
   - updatedAt (не обязательно для ответа)
3) Сервис вызывает:
   - clientsMapper.toCreateResponse(savedClient)
4) MapStruct формирует ClientsCreateRsDto:
   - поле courseType формируется через @Named-конвертер courseTypeToString

<a id="s6"></a>
## 6. Примеры
Пример 1. Корректный courseType
- Дано: client.getCourseType() == CourseType.FRONTEND
- Ожидаем: response.getCourseType() == "FRONTEND"

Пример 2. courseType отсутствует (теоретический случай)
- Дано: client.getCourseType() == null
- Ожидаем: response.getCourseType() == null

<a id="s7"></a>
## 7. Частые ошибки
- Забыли добавить метод-конвертер и @Named
  - Симптом: MapStruct ругается, что не может найти qualifiedByName
- Ошибка в имени qualifiedByName ("courseTypeToString" не совпадает)
  - Симптом: ошибка компиляции маппера
- Пытаются маппить courseType напрямую без конвертера
  - Симптом: иногда компилируется, но требования задачи не выполняются (мы хотим явную практику qualifiedByName)
- Перепутали пакеты DTO (request/response)

<a id="s8"></a>
## 8. Критерии приемки (Definition of Done)
- В ClientsMapper добавлен метод `toCreateResponse(Clients client)`
- На методе стоит:
  - @Mapping(target = "courseType", source = "courseType", qualifiedByName = "courseTypeToString")
- В ClientsMapper есть метод-конвертер с @Named("courseTypeToString"), который возвращает String
- Проект компилируется: mvn clean package без ошибок

