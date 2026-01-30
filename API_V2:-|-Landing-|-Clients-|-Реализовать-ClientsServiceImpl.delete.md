# Задача: Реализовать ClientsServiceImpl.delete (без WebSocket и без кастомных исключений)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Алгоритм работы delete](#s4)
- [5. Логирование](#s5)
- [6. Пример ожидаемого поведения](#s6)
- [7. Частые ошибки](#s7)
- [8. Критерии приемки (Definition of Done)](#s8)

<a id="s1"></a>
## 1. Описание
Нужно реализовать удаление заявки по id. Метод должен:
- проверить, что запись существует
- если не существует — выбросить стандартное исключение (без ExceptionFactory/BusinessException)
- если существует — удалить по id
- залогировать факт удаления

Ограничения этапа:
- webSocketPublisher не используем
- кастомные исключения не используем

<a id="s2"></a>
## 2. Что нужно сделать
В `ClientsServiceImpl` реализовать метод:
- `void delete(UUID id)`

Логика:
1) Проверить existsById(id)
2) Если нет записи — or throw стандартное исключение
3) Удалить deleteById(id)
4) log.info про удаление

<a id="s3"></a>
## 3. Требования
- Метод должен быть помечен:
  - @Override
  - @Transactional

- Проверка существования:
  - использовать `clientsRepository.existsById(id)`
  - если false: выбросить стандартное исключение, например:
    - new NoSuchElementException("Client not found: " + id)

- Удаление:
  - `clientsRepository.deleteById(id)`

- Логирование:
  - `log.info("Deleted application: {}", id);`

- Запрещено:
  - webSocketPublisher
  - ExceptionFactory/BusinessException/PersistenceException

<a id="s4"></a>
## 4. Алгоритм работы delete
1) if (!clientsRepository.existsById(id)) -> throw ...
2) clientsRepository.deleteById(id)
3) log.info("Deleted application: {}", id)

<a id="s5"></a>
## 5. Логирование
Логируем после успешного удаления:
- Deleted application: <id>

<a id="s6"></a>
## 6. Пример ожидаемого поведения
Случай 1: запись существует
- удаляется из БД
- метод завершается без ошибок

Случай 2: запись не существует
- выбрасывается NoSuchElementException (или другой стандартный RuntimeException)
- deleteById не вызывается

<a id="s7"></a>
## 7. Частые ошибки
- Удаляют без проверки existsById (deleteById не всегда сообщает, что записи не было)
- Используют кастомные исключения (нельзя)
- Пытаются отправлять события через WebSocket (нельзя)
- Забыли @Transactional

<a id="s8"></a>
## 8. Критерии приемки (Definition of Done)
- Метод delete(UUID id) реализован в ClientsServiceImpl
- Метод помечен @Transactional
- Используется existsById(id) перед удалением
- При отсутствии записи выбрасывается стандартное исключение с понятным сообщением
- Удаление выполняется через deleteById(id)
- Есть log.info("Deleted application: {}", id)
- Нет WebSocket и нет кастомных исключений
- Проект компилируется без ошибок