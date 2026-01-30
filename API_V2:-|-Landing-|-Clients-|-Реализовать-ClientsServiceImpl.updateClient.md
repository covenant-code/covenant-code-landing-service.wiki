# Задача: Реализовать ClientsServiceImpl.updateClient (без сокетов и без кастомных исключений)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Контракт запроса (ClientsUpdateRqDto)](#s4)
- [5. Контракт ответа (ClientsAdminRsDto)](#s5)
- [6. Контракт метода updateClient (вход/выход)](#s6)
- [7. Алгоритм работы updateClient](#s7)
- [8. Валидация перед обновлением (validateClientUpdate)](#s8)
- [9. Логирование](#s9)
- [10. Пример ожидаемого поведения](#s10)
- [11. Частые ошибки](#s11)
- [12. Критерии приемки (Definition of Done)](#s12)

<a id="s1"></a>
## 1. Описание
Нужно реализовать метод обновления заявки по id. Метод должен:
- найти сущность Clients в БД
- выполнить базовую валидацию входных данных (без кастомных исключений)
- обновить сущность через MapStruct (updateEntity)
- сохранить изменения
- вернуть `ClientsAdminRsDto`

Ограничения этапа:
- webSocketPublisher не используем
- ExceptionFactory / BusinessException / PersistenceException не используем

<a id="s2"></a>
## 2. Что нужно сделать
В `ClientsServiceImpl` реализовать метод:
- `ClientsAdminRsDto updateClient(UUID id, ClientsUpdateRqDto dto)`

Логика:
1) Найти сущность по id
2) Провести validateClientUpdate(dto)
3) Применить обновление через clientsMapper.updateEntity(client, dto)
4) Сохранить clientsRepository.save(client)
5) Логировать обновление
6) Вернуть clientsMapper.toAdminResponse(updatedClient)

<a id="s3"></a>
## 3. Требования
- Аннотации:
  - @Override
  - @Transactional

- Поиск сущности:
  - clientsRepository.findById(id).orElseThrow(...)
  - если не найдено: стандартное исключение (например NoSuchElementException) с понятным сообщением

- Обновление:
  - обновление полей должно выполняться через clientsMapper.updateEntity(client, dto)

- Сохранение:
  - Clients updatedClient = clientsRepository.save(client);

- Возврат:
  - return clientsMapper.toAdminResponse(updatedClient);

- Исключения:
  - без кастомных исключений
  - try/catch можно не делать
  - если делаете try/catch: только стандартные исключения (IllegalStateException и т.п.)

- Сокеты:
  - никакого webSocketPublisher

<a id="s4"></a>
## 4. Контракт запроса (ClientsUpdateRqDto)
Назначение:
- DTO для обновления данных заявки из админки

Поля (которые могут приходить в JSON):
- name (обязательное)
- email (обязательное)
- phone (опционально)
- message (опционально)
- courseType (опционально, строкой)
- status (опционально, строкой)
- priority (опционально, строкой)
- source (опционально)
- processedBy (опционально)

Техническая особенность DTO:
- DTO содержит методы:
  - getCourseTypeEnum()
  - getStatusEnum()
  - getPriorityEnum()
Они возвращают enum или null (если строка некорректна или поле null).
Это важно для validateClientUpdate и для MapStruct update-маппинга.

Важно для этого спринта:
- в реальной реализации задания (в проекте) НЕ используем Swagger-аннотации и НЕ используем кастомные валидаторы
- в контракте выше DTO приведен как пример структуры; студент должен ориентироваться на актуальную версию DTO в проекте (которая уже переделана на jakarta.validation.constraints)

<a id="s5"></a>
## 5. Контракт ответа (ClientsAdminRsDto)
Назначение:
- DTO, который возвращается в админку после обновления

Содержит:
- основные поля заявки (id, name, email, phone, message)
- enum-поля (courseType, status, priority)
- служебные поля для UI:
  - statusLabel, priorityLabel
  - createdAt/updatedAt/processedAt (строки)
  - processedBy
  - formattedCreatedAt/formattedUpdatedAt/formattedProcessedAt

Важно для этого спринта:
- Swagger-аннотации в проекте пока не используем (если DTO в примере со Swagger, не добавлять их при реализации)

<a id="s6"></a>
## 6. Контракт метода updateClient (вход/выход)
Вход:
- id: UUID (идентификатор заявки)
- dto: ClientsUpdateRqDto (данные для обновления)

Выход:
- ClientsAdminRsDto (обновленная заявка в формате для админки)

Поведение:
- если заявка не найдена: выбросить стандартное исключение
- если dto содержит некорректные enum-значения (courseType/status/priority): выбросить IllegalArgumentException
- если обновление прошло успешно: вернуть DTO результата

<a id="s7"></a>
## 7. Алгоритм работы updateClient
1) Получить сущность:
- Clients client = clientsRepository.findById(id) ...

2) Валидация:
- validateClientUpdate(dto)

3) Применить update-маппинг:
- clientsMapper.updateEntity(client, dto)

4) Сохранить:
- Clients updatedClient = clientsRepository.save(client)

5) Лог:
- log.info("Updated application {} by {}", id, dto.getProcessedBy());

6) Вернуть DTO:
- return clientsMapper.toAdminResponse(updatedClient);

<a id="s8"></a>
## 8. Валидация перед обновлением (validateClientUpdate)
Сделать private-метод в ClientsServiceImpl.

Рекомендуемый минимум:
- если dto == null -> IllegalArgumentException("Update request is null")
- если dto.getName() == null или пустой -> IllegalArgumentException("Name is required")
- если dto.getEmail() == null или пустой -> IllegalArgumentException("Email is required")

Проверки enum-строк:
- если dto.getCourseType() != null и dto.getCourseTypeEnum() == null -> IllegalArgumentException("Invalid courseType: " + dto.getCourseType())
- если dto.getStatus() != null и dto.getStatusEnum() == null -> IllegalArgumentException("Invalid status: " + dto.getStatus())
- если dto.getPriority() != null и dto.getPriorityEnum() == null -> IllegalArgumentException("Invalid priority: " + dto.getPriority())

Почему это нужно:
- MapStruct updateEntity настроен так, что null не затирает поле (IGNORE)
- но если пользователь прислал НЕВЕРНОЕ значение, DTO вернет null, и без этой проверки ошибка “тихо проглотится”
- поэтому неправильные значения надо ловить до маппинга

<a id="s9"></a>
## 9. Логирование
Логируем после успешного сохранения:
- id заявки
- processedBy (может быть null)

Пример:
- Updated application 123e4567-e89b-12d3-a456-426614174000 by admin@covenantcode.ru

<a id="s10"></a>
## 10. Пример ожидаемого поведения
Случай 1: обновляем статус и processedBy
- dto.status = "PROCESSED"
- dto.processedBy = "admin@..."
Ожидаемо:
- статус обновился
- processedBy/processedAt выставились (через @AfterMapping в mapper)
- updatedAt обновился

Случай 2: передали status = "WRONG"
- dto.status != null, но dto.getStatusEnum() == null
Ожидаемо:
- validateClientUpdate выбрасывает IllegalArgumentException
- save не вызывается

<a id="s11"></a>
## 11. Частые ошибки
- Использовали кастомные исключения — нельзя
- Использовали webSocketPublisher — нельзя
- Не вызвали validateClientUpdate(dto) и “проглотили” неверные enum-значения
- Обновляют сущность вручную вместо clientsMapper.updateEntity
- Логируют до save (лучше после сохранения)

<a id="s12"></a>
## 12. Критерии приемки (Definition of Done)
- Метод updateClient(UUID id, ClientsUpdateRqDto dto) реализован в ClientsServiceImpl
- Метод помечен @Transactional
- Сущность загружается через repository.findById + orElseThrow со стандартным исключением
- Реализован private validateClientUpdate(dto) и он вызывается
- Обновление выполняется через clientsMapper.updateEntity(client, dto)
- Сохранение выполняется через clientsRepository.save(client)
- Возвращается clientsMapper.toAdminResponse(updatedClient)
- Нет сокетов и нет кастомных исключений
- Проект компилируется без ошибок