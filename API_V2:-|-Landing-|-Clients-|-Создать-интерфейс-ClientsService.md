# Задача: Создать интерфейс ClientsService

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Методы интерфейса](#s4)
- [5. Контракт (вход/выход) по методам](#s5)
- [6. Частые ошибки](#s6)
- [7. Критерии приемки (Definition of Done)](#s7)

<a id="s1"></a>
## 1. Описание
Нужен единый сервисный контракт для работы с заявками (Clients). Контроллеры будут вызывать методы сервиса, а реализация сервиса (ClientsServiceImpl) появится в следующей задаче.

На этом этапе мы создаем только интерфейс, чтобы:
- зафиксировать API сервиса
- упростить дальнейшую реализацию и тестирование
- стандартизировать сигнатуры методов для контроллеров

<a id="s2"></a>
## 2. Что нужно сделать
Создать файл:
- ClientsService.java

В нем объявить интерфейс `ClientsService` и добавить методы (см. ниже).

<a id="s3"></a>
## 3. Требования
- Пакет: ru.covenant.code.landing.service.client
- Имя файла: ClientsService.java
- Это интерфейс (public interface), не класс
- Методы должны совпадать по названиям, параметрам и возвращаемым типам с заданием
- Никаких реализаций внутри (только сигнатуры)

<a id="s4"></a>
## 4. Методы интерфейса

| Метод | Возвращает | Параметры | Назначение |
|---|---|---|---|
| create | ClientsCreateRsDto | ClientsRqDto dto | Создание новой заявки |
| getAllClients | List<ClientsAdminRsDto> | ClientsFilterRqDto filter | Получение списка заявок с учетом фильтра |
| getClientById | ClientsAdminRsDto | UUID id | Получение заявки по id |
| updateStatus | ClientsAdminRsDto | UUID id, ClientsStatusRqDto dto | Обновление статуса заявки |
| delete | void | UUID id | Удаление заявки |
| getClientsByStatus | List<ClientsAdminRsDto> | String status | Получение заявок по статусу |
| getStats | ClientsStatsRsDto | - | Статистика по заявкам |
| updateClient | ClientsAdminRsDto | UUID id, ClientsUpdateRqDto dto | Обновление данных заявки (частично/по DTO) |

Примечание:
- На этом этапе фильтры/статистика/админские DTO могут быть еще не реализованы полностью. В интерфейсе мы фиксируем контракт заранее.

<a id="s5"></a>
## 5. Контракт (вход/выход) по методам
- create(dto):
  - Вход: данные для создания
  - Выход: DTO результата создания (id, status, createdAt и т.д.)

- getAllClients(filter):
  - Вход: объект фильтра (может быть пустым)
  - Выход: список админских DTO

- getClientById(id):
  - Вход: UUID заявки
  - Выход: админский DTO одной заявки

- updateStatus(id, dto):
  - Вход: UUID + новый статус
  - Выход: обновленный админский DTO

- delete(id):
  - Вход: UUID
  - Выход: ничего (void)

- getClientsByStatus(status):
  - Вход: статус строкой (например "NEW")
  - Выход: список заявок с таким статусом

- getStats():
  - Вход: нет
  - Выход: DTO со статистикой

- updateClient(id, dto):
  - Вход: UUID + DTO обновления полей
  - Выход: обновленный админский DTO

<a id="s6"></a>
## 6. Частые ошибки
- Перепутали пакеты (service/client vs service/clients)
- Использовали неправильные DTO-имена (ClientsRqDto вместо ClientsCreateRqDto и т.п.)
- Забыли импорт List или UUID
- Сделали class вместо interface

<a id="s7"></a>
## 7. Критерии приемки (Definition of Done)
- Создан файл ru.covenant.code.landing.service.client/ClientsService.java
- Внутри объявлен public interface ClientsService
- В интерфейсе есть все методы из задания с корректными сигнатурами
- Проект компилируется без ошибок

