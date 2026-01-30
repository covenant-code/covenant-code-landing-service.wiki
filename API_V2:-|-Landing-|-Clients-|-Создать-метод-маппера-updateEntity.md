# Задача: Добавить метод маппера updateEntity (MapStruct update)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Контракт входных и выходных данных](#s4)
- [5. Логика обновления (правила)](#s5)
- [6. Пример использования](#s6)
- [7. Частые ошибки](#s7)
- [8. Критерии приемки (Definition of Done)](#s8)

<a id="s1"></a>
## 1. Описание
При обновлении заявки мы не создаем новую сущность, а изменяем существующую. Для этого MapStruct поддерживает update-маппинг через `@MappingTarget`.

Главная идея:
- если в DTO поле не передано (null), то мы НЕ должны затирать текущее значение в сущности
- некоторые поля запрещено менять маппером (id, createdAt и т.д.)
- updatedAt нужно обновить на текущее время
- если пришел processedBy, то нужно дополнительно выставить processedAt (в @AfterMapping)

<a id="s2"></a>
## 2. Что нужно сделать
В интерфейсе `ClientsMapper` добавить метод:
- `Clients updateEntity(@MappingTarget Clients client, ClientsUpdateRqDto dto);`

И настроить маппинг так, чтобы:
- обновлялись только те поля, которые пришли не null
- enum-поля (courseType/status/priority) брались из методов-конвертеров DTO (courseTypeEnum/statusEnum/priorityEnum)
- updatedAt всегда обновлялся на OffsetDateTime.now()
- processedBy/processedAt выставлялись в @AfterMapping при наличии processedBy в DTO

<a id="s3"></a>
## 3. Требования
1) Где добавляем
- Файл: ru.covenant.code.landing.mapper.ClientsMapper

2) Сигнатура метода
- Clients updateEntity(@MappingTarget Clients client, ClientsUpdateRqDto dto);

3) Mapping-настройки (обязательные)
- id игнорировать
- createdAt игнорировать

- courseType:
  - source: dto.courseTypeEnum
  - nullValuePropertyMappingStrategy: IGNORE

- status:
  - source: dto.statusEnum
  - nullValuePropertyMappingStrategy: IGNORE

- priority:
  - source: dto.priorityEnum
  - nullValuePropertyMappingStrategy: IGNORE

- source:
  - source: dto.source
  - nullValuePropertyMappingStrategy: IGNORE

- updatedAt:
  - expression: java(java.time.OffsetDateTime.now())

- processedBy: ignore
- processedAt: ignore

4) AfterMapping логика (обязательная)
Добавить метод:
- @AfterMapping
- если dto.getProcessedBy() не null и не пустой:
  - client.setProcessedBy(dto.getProcessedBy())
  - client.setProcessedAt(OffsetDateTime.now())

Важно:
- processedBy/processedAt мы игнорируем в основных @Mapping, чтобы управлять ими централизованно в @AfterMapping

5) Импорты
Понадобятся импорты MapStruct:
- @Mapping
- @MappingTarget
- @AfterMapping
- NullValuePropertyMappingStrategy

И java time:
- java.time.OffsetDateTime

<a id="s4"></a>
## 4. Контракт входных и выходных данных
Вход:
- client: существующая сущность Clients из БД
- dto: ClientsUpdateRqDto (может содержать только часть полей)

Выход:
- обновленная сущность Clients (тот же объект client), который возвращает MapStruct

Ожидаемое поведение:
- dto.courseType == null -> client.courseType не меняется
- dto.status == null -> client.status не меняется
- dto.source == null -> client.source не меняется
- updatedAt всегда обновляется на текущее время
- processedAt выставляется только если пришел processedBy

<a id="s5"></a>
## 5. Логика обновления (правила)
1) Нельзя менять:
- id
- createdAt

2) Enum-поля обновляем только если DTO содержит корректное значение
- т.к. мы маппим из dto.courseTypeEnum и т.п., то при некорректной строке DTO вернет null
- а из-за IGNORE null не затрет старое значение

3) processedBy/processedAt
- если админ указал processedBy:
  - processedBy ставим из DTO
  - processedAt ставим текущим временем
- если processedBy не указан:
  - processedBy и processedAt не трогаем

<a id="s6"></a>
## 6. Пример использования
Сценарий в сервисе (по смыслу):
1) Clients client = clientsRepository.findById(id)...
2) clientsMapper.updateEntity(client, dto);
3) clientsRepository.save(client);

Пример: обновляем только статус и приоритет
- dto.status = "DONE"
- dto.priority = "HIGH"
- остальные поля null
Ожидаемо:
- поменялись только status и priority
- updatedAt обновился
- остальные поля остались прежними

<a id="s7"></a>
## 7. Частые ошибки
- Забыли @MappingTarget
  - Симптом: MapStruct создает новый объект вместо обновления существующего
- Не поставили NullValuePropertyMappingStrategy.IGNORE
  - Симптом: null из DTO затирает поля в сущности
- Маппят enum-поля из dto.courseType (String), а не из dto.courseTypeEnum
  - Симптом: ошибки маппинга или некорректное поведение
- Пытаются маппить processedBy напрямую и одновременно задавать processedAt
  - Симптом: дублирование логики, непредсказуемые результаты
- В @AfterMapping не проверяют пустую строку
  - Симптом: processedBy становится пустым, а processedAt все равно ставится

<a id="s8"></a>
## 8. Критерии приемки (Definition of Done)
- В ClientsMapper есть метод updateEntity(@MappingTarget Clients client, ClientsUpdateRqDto dto)
- Настроены @Mapping правила:
  - id ignore
  - createdAt ignore
  - courseType/status/priority/source маппятся с IGNORE при null
  - updatedAt задается через OffsetDateTime.now()
  - processedBy/processedAt ignore
- Добавлен @AfterMapping метод setProcessed, который:
  - при наличии processedBy выставляет processedBy и processedAt = OffsetDateTime.now()
- Проект компилируется: mvn clean package без ошибок

