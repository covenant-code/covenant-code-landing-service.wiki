# Задача: Реализовать ClientsServiceImpl.getClientById (без кастомных исключений)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Алгоритм работы](#s4)
- [5. Пример ожидаемого поведения](#s5)
- [6. Частые ошибки](#s6)
- [7. Критерии приемки (Definition of Done)](#s7)

<a id="s1"></a>
## 1. Описание
Нужно реализовать метод получения заявки по id в сервисе. Метод должен:
- читать Clients из БД по UUID
- если заявка не найдена, выбрасывать стандартное исключение (без ExceptionFactory и без кастомных классов)
- возвращать админский DTO через маппер

<a id="s2"></a>
## 2. Что нужно сделать
В `ClientsServiceImpl` реализовать метод:
- `ClientsAdminRsDto getClientById(UUID id)`

Логика:
- `clientsRepository.findById(id)`
- если нет записи: `orElseThrow(...)` со стандартным исключением
- если есть: `clientsMapper.toAdminResponse(client)`

<a id="s3"></a>
## 3. Требования
- Метод должен быть помечен:
  - @Override
  - @Transactional(readOnly = true)
- Использовать `clientsRepository.findById(id)`
- Ошибка при отсутствии записи:
  - использовать стандартное исключение, например `NoSuchElementException` или `IllegalArgumentException` (на ваш выбор)
  - сообщение должно быть понятным, например: "Client not found: <id>"
- Возвращаемое значение:
  - `clientsMapper.toAdminResponse(client)`

Примечание:
- Метод `toAdminResponse` должен существовать в ClientsMapper (если его еще нет, это будет отдельная задача)

<a id="s4"></a>
## 4. Алгоритм работы
1) Получить Clients по id:
- Clients client = clientsRepository.findById(id) ...

2) Если не найден:
- выбросить стандартное RuntimeException с понятным сообщением

3) Если найден:
- вернуть clientsMapper.toAdminResponse(client)

<a id="s5"></a>
## 5. Пример ожидаемого поведения
Случай 1: id существует
- возвращается ClientsAdminRsDto с данными заявки

Случай 2: id не существует
- выбрасывается исключение (например NoSuchElementException)
- сохранений/изменений в БД не происходит

<a id="s6"></a>
## 6. Частые ошибки
- Забыли @Transactional(readOnly = true)
- Используют кастомные исключения (в этом спринте нельзя)
- Возвращают entity Clients вместо DTO
- Пытаются вызвать mapper до проверки orElseThrow (получают NullPointerException)

<a id="s7"></a>
## 7. Критерии приемки (Definition of Done)
- Метод getClientById(UUID id) реализован в ClientsServiceImpl
- Метод помечен @Transactional(readOnly = true)
- Используется findById + orElseThrow со стандартным исключением
- Возвращается clientsMapper.toAdminResponse(client)
- Проект компилируется без ошибок