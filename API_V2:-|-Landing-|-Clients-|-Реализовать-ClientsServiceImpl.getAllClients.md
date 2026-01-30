# Задача: Реализовать ClientsServiceImpl.getAllClients (без сортировки и без кастомных исключений)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Контракт ответа (ClientsAdminRsDto)](#s4)
- [5. Контракт метода getAllClients (вход/выход)](#s5)
- [6. Алгоритм работы](#s6)
- [7. Пример ожидаемого поведения](#s7)
- [8. Частые ошибки](#s8)
- [9. Критерии приемки (Definition of Done)](#s9)

<a id="s1"></a>
## 1. Описание
Нужно реализовать метод получения списка заявок для административной панели. Метод принимает фильтр (ClientsFilterRqDto), формирует спецификацию, получает список сущностей из репозитория и возвращает список DTO `ClientsAdminRsDto`.

Ограничения для этого этапа:
- сортировку пока не настраиваем (Sort будет отдельной задачей)
- кастомные исключения (ExceptionFactory и т.п.) не используем
- при ошибках используем стандартные исключения (RuntimeException/IllegalStateException)

<a id="s2"></a>
## 2. Что нужно сделать
В `ClientsServiceImpl` реализовать метод:
- `List<ClientsAdminRsDto> getAllClients(ClientsFilterRqDto filter)`

Логика:
1) Получить Specification через `ClientsSpecification.withFilter(filter)`
2) Выполнить запрос в БД:
   - `clientsRepository.findAll(spec)`
3) Сконвертировать список сущностей в список DTO:
   - `clientsMapper.toAdminResponseList(clients)`

<a id="s3"></a>
## 3. Требования
- Метод должен быть помечен:
  - @Override
  - @Transactional(readOnly = true)

- Сортировку не использовать:
  - нельзя вызывать findAll(spec, Sort...)
  - используем только findAll(spec)

- Исключения:
  - не использовать ExceptionFactory и другие кастомные исключения
  - если делаете try/catch, то выбрасывайте стандартное исключение, например:
    - new IllegalStateException("Ошибка при получении списка клиентов", e)

<a id="s4"></a>
## 4. Контракт ответа (ClientsAdminRsDto)
Метод `getAllClients(...)` возвращает список объектов `ClientsAdminRsDto`.

Состав DTO (поле -> смысл):
- id (UUID): идентификатор заявки
- name (String): имя клиента
- email (String): email
- phone (String): телефон
- message (String): комментарий
- courseType (CourseType): тип курса (enum)
- status (Status): статус (enum)
- priority (Priority): приоритет (enum)
- statusLabel (String): человекочитаемое название статуса (рус)
- priorityLabel (String): человекочитаемое название приоритета (рус)
- source (String): источник заявки
- createdAt (String): дата создания строкой
- updatedAt (String): дата обновления строкой
- processedAt (String): дата обработки строкой
- processedBy (String): кто обработал
- formattedCreatedAt (String): дата создания в формате для UI
- formattedUpdatedAt (String): дата обновления в формате для UI
- formattedProcessedAt (String): дата обработки в формате для UI

Важно:
- Swagger-аннотации в этом спринте не используем. Если DTO уже содержит Swagger-аннотации в примере, при реализации в проекте их добавлять не нужно.

<a id="s5"></a>
## 5. Контракт метода getAllClients (вход/выход)
Вход:
- filter: ClientsFilterRqDto (объект фильтра; может быть пустым)

Выход:
- List<ClientsAdminRsDto>:
  - каждый элемент списка представляет одну заявку в формате для админки

Поведение:
- метод только читает из БД (readOnly)
- возвращает список DTO, порядок пока не гарантируем (сортировка будет позже отдельной задачей)

<a id="s6"></a>
## 6. Алгоритм работы
1) Specification<Clients> spec = ClientsSpecification.withFilter(filter);
2) List<Clients> clients = clientsRepository.findAll(spec);
3) return clientsMapper.toAdminResponseList(clients);

Опционально:
- обернуть в try/catch и поднять IllegalStateException с причиной

<a id="s7"></a>
## 7. Пример ожидаемого поведения
Если filter пустой:
- возвращается список всех заявок, которые вернет спецификация (обычно все)

Если filter задан:
- возвращается только то, что соответствует условиям фильтра

Каждый элемент ответа содержит:
- enum поля (courseType/status/priority)
- “label” поля и “formatted” поля (если маппер их заполняет; это отдельная задача маппинга/форматирования)

<a id="s8"></a>
## 8. Частые ошибки
- Добавили сортировку раньше времени
- Использовали кастомные исключения (в этом спринте нельзя)
- Вернули List<Clients> вместо List<ClientsAdminRsDto>
- Забыли @Transactional(readOnly = true)
- Репозиторий не поддерживает findAll(spec), если нет JpaSpecificationExecutor
  Примечание: если вы ранее убрали JpaSpecificationExecutor из ClientsRepository, этот метод не соберется. Тогда:
  - либо временно делать findAll() без фильтра
  - либо вернуть JpaSpecificationExecutor в задаче по фильтрам (как планировалось)

<a id="s9"></a>
## 9. Критерии приемки (Definition of Done)
- Метод getAllClients реализован в ClientsServiceImpl
- Метод помечен @Transactional(readOnly = true)
- Используется ClientsSpecification.withFilter(filter) и clientsRepository.findAll(spec) без сортировки
- Возврат идет через clientsMapper.toAdminResponseList(clients)
- Нет кастомных исключений
- Проект компилируется (или зафиксирован план включить спецификации в задаче по фильтрам)