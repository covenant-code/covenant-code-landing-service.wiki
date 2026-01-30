# Задача: Реализовать ClientsServiceImpl.create (без WebSocket и без кастомных исключений)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Алгоритм работы метода create](#s4)
- [5. Логирование](#s5)
- [6. Пример ожидаемого поведения](#s6)
- [7. Частые ошибки](#s7)
- [8. Критерии приемки (Definition of Done)](#s8)

<a id="s1"></a>
## 1. Описание
Нужно реализовать метод create в сервисе ClientsServiceImpl. Он принимает DTO создания заявки, преобразует его в сущность Clients через MapStruct, сохраняет в БД через ClientsRepository и возвращает ClientsCreateRsDto.

Важно ограничения для этого этапа:
- webSocketPublisher еще не подключен, его не используем
- кастомные исключения (BusinessException, ExceptionFactory, PersistenceException) еще не используем
- обработку ошибок делаем простым способом: выбрасываем стандартные RuntimeException или IllegalStateException

<a id="s2"></a>
## 2. Что нужно сделать
1) Создать класс `ClientsServiceImpl`, который реализует `ClientsService`
2) Добавить зависимости:
- ClientsRepository
- ClientsMapper
3) Реализовать метод `create(...)` по логике ниже:
- опционально проверить дубликат по email через existsByEmail
- сконвертировать dto -> entity (toNewEntity)
- сохранить entity
- залогировать создание
- вернуть dto ответа (toCreateResponse)

<a id="s3"></a>
## 3. Требования
- Пакет: ru.covenant.code.landing.service.client.impl (если у вас уже принят другой пакет impl — используйте единообразно, но лучше так)
- Класс: ClientsServiceImpl
- Аннотации:
  - @Service
  - @RequiredArgsConstructor
  - @Slf4j
- Метод create:
  - помечен @Transactional
  - сигнатура соответствует интерфейсу ClientsService
- webSocketPublisher не используется
- кастомные исключения не используются

Что точно должно быть в логике:
- existsByEmail(dto.getEmail()) проверяется до сохранения (опционально, но по заданию делаем)
- сохраняем через clientsRepository.save(...)
- логируем создание: id и courseType
- возвращаем clientsMapper.toCreateResponse(savedClient)

<a id="s4"></a>
## 4. Алгоритм работы метода create
1) Проверить, существует ли заявка с таким email:
- если да: выбросить RuntimeException (или IllegalStateException) с понятным сообщением

2) Сконвертировать DTO в новую сущность:
- Clients client = clientsMapper.toNewEntity(dto);

3) Сохранить в базу:
- Clients savedClient = clientsRepository.save(client);

4) Залогировать:
- "Created new application: {} for course: {}"

5) Сконвертировать сохраненную сущность в DTO ответа:
- ClientsCreateRsDto response = clientsMapper.toCreateResponse(savedClient);

6) Вернуть response

<a id="s5"></a>
## 5. Логирование
Требование по смыслу:
- лог должен содержать id сохраненной заявки и выбранный курс (courseType)

Пример строки:
- Created new application: 123e4567-e89b-12d3-a456-426614174000 for course: BACKEND

<a id="s6"></a>
## 6. Пример ожидаемого поведения
Если email новый:
- заявка сохраняется
- возвращается ClientsCreateRsDto с заполненными id/status/createdAt

Если email уже существует:
- метод должен завершиться ошибкой (исключение)
- никакого сохранения в БД происходить не должно

<a id="s7"></a>
## 7. Частые ошибки
- Не добавили @Transactional: при усложнении логики дальше может быть неконсистентность
- Забыли проверить existsByEmail: появляются дубликаты
- Возвращают entity вместо DTO
- Логируют dto вместо savedClient (там еще нет id)
- Пытаются использовать webSocketPublisher или кастомные исключения (в этом спринте нельзя)

<a id="s8"></a>
## 8. Критерии приемки (Definition of Done)
- Создан ClientsServiceImpl, реализует ClientsService
- Внедрены ClientsRepository и ClientsMapper через constructor injection (@RequiredArgsConstructor)
- Метод create помечен @Transactional и реализует:
  - проверку дубликата по email
  - сохранение сущности через repository
  - логирование id и courseType
  - возврат ClientsCreateRsDto через mapper
- webSocketPublisher не используется
- кастомные исключения не используются
- Проект компилируется без ошибок и метод можно вызвать из контроллера