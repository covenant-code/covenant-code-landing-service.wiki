# Задача: Создать ClientsMapper и метод toNewEntity (MapStruct)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Контракт входных и выходных данных](#s4)
- [5. Алгоритм работы](#s5)
- [6. Пример использования](#s6)
- [7. Частые ошибки](#s7)
- [8. Критерии приемки (Definition of Done)](#s8)

<a id="s1"></a>
## 1. Описание
Нам нужно преобразовывать входной DTO создания заявки в JPA-сущность Clients. Делать это вручную долго и неудобно, поэтому используем MapStruct.

Задача студента: создать MapStruct-маппер ClientsMapper и реализовать метод `toNewEntity`, который:
- создает новую сущность Clients из ClientsCreateRqDto
- выставляет дефолтные значения (status = NEW, priority = MEDIUM)
- игнорирует поля, которые должны выставляться на стороне БД/приложения (id, createdAt, updatedAt и т.д.)
- берет courseType из метода `getCourseTypeEnum()` DTO (через source = "courseTypeEnum")

Важно:
- Swagger не используем
- В этом задании достаточно только метода create-маппинга

<a id="s2"></a>
## 2. Что нужно сделать
1) Создать интерфейс `ClientsMapper`
2) Пометить его MapStruct-аннотацией `@Mapper(componentModel = "spring")`
3) Добавить метод:
- `Clients toNewEntity(ClientsCreateRqDto dto);`
4) Настроить маппинг через @Mapping как в требованиях ниже

<a id="s3"></a>
## 3. Требования
1) Расположение файла
- Пакет: ru.covenant.code.landing.mapper
- Имя файла: ClientsMapper.java

2) Сигнатура
- `Clients toNewEntity(ClientsCreateRqDto dto);`

3) Требования к маппингу (обязательные правила)
- id: игнорировать (генерируется БД)
- status: всегда NEW
- priority: всегда MEDIUM
- courseType: брать из `dto.getCourseTypeEnum()` через `source = "courseTypeEnum"`
- createdAt: игнорировать (ставится через @CreationTimestamp)
- updatedAt: игнорировать (ставится через @UpdateTimestamp)
- processedBy: игнорировать
- processedAt: игнорировать

4) По остальным полям (name, email, phone, message, source)
- маппятся автоматически по совпадению названий полей

<a id="s4"></a>
## 4. Контракт входных и выходных данных
Вход:
- dto: ClientsCreateRqDto
  - содержит поля name, email, phone, message, courseType (String), source

Выход:
- сущность Clients, готовая к сохранению в базу:
  - id = null
  - status = NEW
  - priority = MEDIUM
  - courseType = dto.getCourseTypeEnum() (тип CourseType)
  - createdAt/updatedAt = null (заполнятся Hibernate)
  - processedBy/processedAt = null

<a id="s5"></a>
## 5. Алгоритм работы
1) Контроллер получает JSON и превращает его в ClientsCreateRqDto
2) В сервисе вызывается:
   - clientsMapper.toNewEntity(dto)
3) MapStruct создает Clients и заполняет поля по правилам @Mapping
4) Сервис сохраняет сущность через репозиторий

<a id="s6"></a>
## 6. Пример использования
Пример вызова в сервисе (по смыслу):
- Clients entity = clientsMapper.toNewEntity(dto);
- clientsRepository.save(entity);

Ожидаемая логика результата:
- entity.getStatus() == Status.NEW
- entity.getPriority() == Priority.MEDIUM
- entity.getCourseType() == dto.getCourseTypeEnum()

<a id="s7"></a>
## 7. Частые ошибки
- Ошибка: забыли `@Mapper(componentModel = "spring")`
  - Симптом: Spring не поднимает бин, автосвязывание не работает
- Ошибка: courseType маппят из dto.getCourseType() (String) напрямую в CourseType
  - Симптом: ошибка компиляции/маппинга, либо не то поведение
  - Нужно маппить из `courseTypeEnum`
- Ошибка: не игнорировали createdAt/updatedAt/id
  - Симптом: можно случайно затереть значения или нарушить логику автозаполнения
- Ошибка: не выставили status/priority явно
  - Симптом: остаются null, что ломает сохранение (nullable=false)

<a id="s8"></a>
## 8. Критерии приемки (Definition of Done)
- Создан файл ClientsMapper.java в пакете ru.covenant.code.landing.mapper
- Интерфейс помечен @Mapper(componentModel = "spring")
- Есть метод `Clients toNewEntity(ClientsCreateRqDto dto)`
- Настроены @Mapping правила:
  - id ignore
  - status = NEW
  - priority = MEDIUM
  - courseType source = "courseTypeEnum"
  - createdAt/updatedAt ignore
  - processedBy/processedAt ignore
- Проект компилируется: mvn clean package без ошибок


Если хочешь, следующей задачей можем добавить маленький юнит-тест, который проверит, что toNewEntity() действительно выставляет NEW и MEDIUM и не заполняет id/createdAt.
