# Техническое задание: Реализация эндпоинта для получения статистики по клиентам

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура получения статистики](#3-архитектура-получения-статистики)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Цель задачи

Создать защищенный REST API эндпоинт для получения агрегированной статистики по клиентам. Эндпоинт должен выполнять несколько запросов к базе данных для сбора различных метрик, агрегировать их в единый DTO и возвращать клиенту. Статистика должна включать общие счетчики, распределение по статусам, курсам, приоритетам и активность за текущий день.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `GET`
- **URL**: `/api/v1/admin/clients/stats`
- **Тип содержимого**: Не требуется (нет тела запроса)
- **Тип ответа**: `application/json`
- **Аутентификация**: требуется (bearer token)
- **Роли**: ADMIN, MODERATOR, SUPPORT

### 2.2 Параметры запроса
**Параметры пути:** Отсутствуют

**Параметры query:** Отсутствуют

**Тело запроса:** Отсутствует

### 2.3 Выходные данные (Response) - ClientsStatsRsDto
| Поле | Тип | Описание | Пример |
|------|-----|----------|--------|
| `total` | long | Общее количество заявок | `1250` |
| `newCount` | long | Количество новых заявок (статус NEW) | `15` |
| `processedCount` | long | Количество заявок в обработке (статус PROCESSED) | `25` |
| `doneCount` | long | Количество обработанных заявок (статус DONE) | `1200` |
| `todayCount` | long | Количество заявок, созданных сегодня | `15` |
| `fullstackCount` | long | Количество заявок на Fullstack курс | `500` |
| `frontendCount` | long | Количество заявок на Frontend курс | `350` |
| `backendCount` | long | Количество заявок на Backend курс | `400` |
| `highPriorityCount` | long | Количество заявок с высоким приоритетом | `100` |
| `mediumPriorityCount` | long | Количество заявок со средним приоритетом | `800` |
| `lowPriorityCount` | long | Количество заявок с низким приоритетом | `350` |

**Успешный ответ (HTTP 200):**
```json
{
  "success": true,
  "result": {
    "total": 1250,
    "newCount": 15,
    "processedCount": 25,
    "doneCount": 1200,
    "todayCount": 15,
    "fullstackCount": 500,
    "frontendCount": 350,
    "backendCount": 400,
    "highPriorityCount": 100,
    "mediumPriorityCount": 800,
    "lowPriorityCount": 350
  }
}
```

**Ошибочные ответы:**
| HTTP | Код ошибки | Причина |
|------|------------|---------|
| 401 | UNAUTHORIZED | Отсутствует или неверный токен аутентификации |
| 403 | FORBIDDEN | Недостаточно прав |
| 500 | INTERNAL_ERROR | Внутренняя ошибка сервера (только в крайнем случае) |

*Примечание: В текущей реализации при ошибках БД возвращается статистика с нулевыми значениями вместо исключения.*

### 2.4 Особенности авторизации
| Роль | Доступ к статистике | Комментарий |
|------|---------------------|-------------|
| ADMIN | ✅ Полный доступ | Все метрики |
| MODERATOR | ✅ Полный доступ | Все метрики |
| SUPPORT | ✅ Полный доступ | Все метрики |
| USER | ❌ Нет доступа | Не имеет доступа к административной панели |

## 3. Архитектура получения статистики

### 3.1 Компоненты
1. **AdminClientsController** - REST контроллер для обработки HTTP GET запросов
2. **ClientsServiceImpl** - сервисный слой с бизнес-логикой сбора статистики
3. **ClientsRepository** - Spring Data JPA репозиторий с кастомными методами подсчета
4. **ClientsMapper** - MapStruct маппер для создания DTO статистики
5. **Logger** - компонент для логирования ошибок

### 3.2 Типы статистических метрик
1. **Общие счетчики**:
   - Всего заявок (`count()`)
   
2. **Распределение по статусам**:
   - Новые (`Status.NEW`)
   - В обработке (`Status.PROCESSED`)
   - Завершенные (`Status.DONE`)

3. **Временная статистика**:
   - Заявки за сегодня (созданные после начала текущего дня)

4. **Распределение по курсам**:
   - Fullstack (`CourseType.FULLSTACK`)
   - Frontend (`CourseType.FRONTEND`)
   - Backend (`CourseType.BACKEND`)

5. **Распределение по приоритетам**:
   - Высокий (`Priority.HIGH`)
   - Средний (`Priority.MEDIUM`)
   - Низкий (`Priority.LOW`)

### 3.3 Поток данных
```
GET /stats → AdminClientsController.getStats()
                     │
                     ▼
           ClientsService.getStats()
                     │
                     ├── Вычисление начала текущего дня
                     │    │
                     │    └── OffsetDateTime.now().withHour(0)...
                     │
                     ├── Параллельные/последовательные запросы к БД:
                     │    │
                     │    ├── Общее количество: count()
                     │    ├── По статусам: countByStatus(Status.NEW/PROCESSED/DONE)
                     │    ├── За сегодня: countByCreatedAtAfter(startOfDay)
                     │    ├── По курсам: countByCourseType(FULLSTACK/FRONTEND/BACKEND)
                     │    └── По приоритетам: countByPriority(HIGH/MEDIUM/LOW)
                     │
                     ├── Агрегация результатов через маппер
                     │    │
                     │    └── clientsMapper.createStatsDto(...)
                     │
                     ├── При ошибке → логирование и возврат нулевой статистики
                     │
                     ▼
           ClientsStatsRsDto
```

### 3.4 Особенности реализации
1. **Транзакция только для чтения**: `@Transactional(readOnly = true)` оптимизирует работу с БД
2. **Устойчивость к ошибкам**: При ошибках БД возвращается нулевая статистика вместо исключения
3. **Эффективность**: Все счетчики получаются за один вызов сервиса
4. **Точность времени**: Используется `OffsetDateTime` для корректной работы с часовыми поясами

## 4. Алгоритм выполнения

### 4.1 Добавление метода в контроллер
1. **Расположение**: Метод уже существует в классе `AdminClientsController`
2. **Имя метода**: `getStats()`
3. **Аннотации**:
   - `@GetMapping("/stats")` - указывает на HTTP GET метод
   - `@Operation` - документация для Swagger/OpenAPI:
     - `summary`: "Получить статистику по клиентам"
     - `description`: "Возвращает общую статистику по клиентам"
   - `@ApiResponses` - документирование возможных ответов

### 4.2 Реализация метода контроллера
1. **Параметры**: Нет параметров
2. **Логика контроллера**:
   - Вызвать `clientsService.getStats()`
   - Вернуть `ResponseEntity.ok(ResponseWrapper.success(stats))`
   - Spring автоматически сериализует DTO в JSON

### 4.3 Расширение репозитория (`ClientsRepository`)
Необходимо добавить следующие методы в репозиторий (интерфейс, расширяющий `JpaRepository`):

```java
public interface ClientsRepository extends JpaRepository<Clients, UUID> {
    
    // Подсчет по статусам
    long countByStatus(Status status);
    
    // Подсчет по дате создания (после указанной даты)
    long countByCreatedAtAfter(OffsetDateTime date);
    
    // Подсчет по типу курса
    long countByCourseType(CourseType courseType);
    
    // Подсчет по приоритету
    long countByPriority(Priority priority);
}
```

*Spring Data JPA автоматически сгенерирует реализации этих методов на основе именования.*

### 4.4 Реализация сервиса (`ClientsServiceImpl.getStats()`)
1. **Вычисление начала текущего дня**:
   - `OffsetDateTime.now().withHour(0).withMinute(0).withSecond(0).withNano(0)`
   - Сохранить в переменную `startOfDayOffset`

2. **Вызов методов репозитория**:
   - Общее количество: `clientsRepository.count()`
   - По статусам: `countByStatus(Status.NEW)`, `countByStatus(Status.PROCESSED)`, `countByStatus(Status.DONE)`
   - За сегодня: `countByCreatedAtAfter(startOfDayOffset)`
   - По курсам: `countByCourseType(CourseType.FULLSTACK)`, `countByCourseType(CourseType.FRONTEND)`, `countByCourseType(CourseType.BACKEND)`
   - По приоритетам: `countByPriority(Priority.HIGH)`, `countByPriority(Priority.MEDIUM)`, `countByPriority(Priority.LOW)`

3. **Создание DTO через маппер**:
   - Вызвать `clientsMapper.createStatsDto()` со всеми подсчитанными значениями
   - Порядок параметров соответствует сигнатуре метода маппера

4. **Обработка исключений**:
   - Обернуть всю логику в try-catch
   - При любом исключении:
     - Записать ошибку в лог: `log.error("Error getting statistics", e)`
     - Вернуть нулевую статистику: `clientsMapper.createStatsDto(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)`

5. **Оптимизация**:
   - Аннотация `@Transactional(readOnly = true)` для режима только чтения
   - Можно рассмотреть оптимизацию через один запрос с GROUP BY, если производительность станет проблемой

### 4.5 Реализация метода маппера (`ClientsMapper`)
1. **Сигнатура метода**:
   ```java
   @Named("createStatsDto")
   default ClientsStatsRsDto createStatsDto(
           long total, long newCount, long processedCount, long doneCount,
           long todayCount, long fullstackCount, long frontendCount,
           long backendCount, long highPriorityCount, long mediumPriorityCount,
           long lowPriorityCount)
   ```

2. **Логика метода**:
   - Создать новый экземпляр `ClientsStatsRsDto`
   - Установить все поля с помощью сеттеров
   - Вернуть заполненный DTO

3. **Аннотация `@Named`**:
   - Позволяет использовать метод в других маппингах по имени
   - В данном случае используется напрямую, но может быть полезен для будущих расширений

### 4.6 Особенности обработки ошибок
1. **Философия**: Лучше вернуть нулевую статистику, чем упасть с ошибкой
2. **Логирование**: Все ошибки детально логируются для последующего анализа
3. **Пользовательский опыт**: Фронтенд получает данные (пусть и нулевые) и может корректно отобразить интерфейс
4. **Мониторинг**: Логи ошибок помогут выявить проблемы с БД на раннем этапе

## 5. Примеры запросов и ответов

### 5.1 Успешный запрос статистики
**Request:**
```http
GET /api/v1/admin/clients/stats
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "total": 1250,
    "newCount": 15,
    "processedCount": 25,
    "doneCount": 1200,
    "todayCount": 15,
    "fullstackCount": 500,
    "frontendCount": 350,
    "backendCount": 400,
    "highPriorityCount": 100,
    "mediumPriorityCount": 800,
    "lowPriorityCount": 350
  }
}
```

**Интерпретация статистики:**
- Всего 1250 заявок
- Из них 15 новых, 25 в обработке, 1200 завершено
- Сегодня поступило 15 заявок
- По курсам: 500 Fullstack, 350 Frontend, 400 Backend
- По приоритетам: 100 высоких, 800 средних, 350 низких

### 5.2 Статистика с нулевыми данными (пустая база)
**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "total": 0,
    "newCount": 0,
    "processedCount": 0,
    "doneCount": 0,
    "todayCount": 0,
    "fullstackCount": 0,
    "frontendCount": 0,
    "backendCount": 0,
    "highPriorityCount": 0,
    "mediumPriorityCount": 0,
    "lowPriorityCount": 0
  }
}
```

### 5.3 Статистика при ошибке БД (возврат нулевых значений)
*(При возникновении исключения в репозитории)*

**Response (200 OK):**
```json
{
  "success": true,
  "result": {
    "total": 0,
    "newCount": 0,
    "processedCount": 0,
    "doneCount": 0,
    "todayCount": 0,
    "fullstackCount": 0,
    "frontendCount": 0,
    "backendCount": 0,
    "highPriorityCount": 0,
    "mediumPriorityCount": 0,
    "lowPriorityCount": 0
  }
}
```

*В логах сервера будет запись: `Error getting statistics` с трассировкой стека*

### 5.4 Неавторизованный запрос
**Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "description": "Требуется авторизация",
    "message": "Неверный или отсутствующий токен аутентификации",
    "details": null
  }
}
```

### 5.5 SQL для тестирования и понимания
```sql
-- Примеры запросов, которые генерирует Spring Data JPA:

-- Общее количество
SELECT COUNT(*) FROM clients;

-- Количество по статусу
SELECT COUNT(*) FROM clients WHERE status = 'NEW';
SELECT COUNT(*) FROM clients WHERE status = 'PROCESSED';
SELECT COUNT(*) FROM clients WHERE status = 'DONE';

-- Количество за сегодня
SELECT COUNT(*) FROM clients WHERE created_at >= '2024-01-16 00:00:00';

-- Количество по курсу
SELECT COUNT(*) FROM clients WHERE course_type = 'FULLSTACK';
SELECT COUNT(*) FROM clients WHERE course_type = 'FRONTEND';
SELECT COUNT(*) FROM clients WHERE course_type = 'BACKEND';

-- Количество по приоритету
SELECT COUNT(*) FROM clients WHERE priority = 'HIGH';
SELECT COUNT(*) FROM clients WHERE priority = 'MEDIUM';
SELECT COUNT(*) FROM clients WHERE priority = 'LOW';

-- Данные для тестирования
INSERT INTO clients (id, name, email, status, course_type, priority, created_at) VALUES
(gen_random_uuid(), 'Клиент 1', 'client1@test.com', 'NEW', 'BACKEND', 'HIGH', NOW()),
(gen_random_uuid(), 'Клиент 2', 'client2@test.com', 'PROCESSED', 'FRONTEND', 'MEDIUM', NOW()),
(gen_random_uuid(), 'Клиент 3', 'client3@test.com', 'DONE', 'FULLSTACK', 'LOW', NOW() - INTERVAL '2 days'),
(gen_random_uuid(), 'Клиент 4', 'client4@test.com', 'NEW', 'BACKEND', 'MEDIUM', NOW() - INTERVAL '1 hour'),
(gen_random_uuid(), 'Клиент 5', 'client5@test.com', 'PROCESSED', 'FRONTEND', 'HIGH', NOW());

-- После выполнения этих запросов статистика будет:
-- total: 5
-- newCount: 2 (клиенты 1 и 4)
-- processedCount: 2 (клиенты 2 и 5)
-- doneCount: 1 (клиент 3)
-- todayCount: 4 (все кроме клиента 3, созданного 2 дня назад)
-- backendCount: 2, frontendCount: 2, fullstackCount: 1
-- highPriorityCount: 2, mediumPriorityCount: 2, lowPriorityCount: 1
```

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`AdminClientsControllerTest`)
1. **Тест успешного получения статистики**
   - Мок сервиса с возвратом заполненного DTO
   - Проверка HTTP 200
   - Проверка структуры ResponseWrapper
   - Проверка всех полей статистики в ответе

2. **Тест нулевой статистики**
   - Мок сервиса с возвратом DTO с нулевыми значениями
   - Проверка HTTP 200
   - Проверка, что все поля равны 0

3. **Тест авторизации**
   - Проверка доступности для ADMIN, MODERATOR, SUPPORT
   - Проверка HTTP 403 для USER

### 6.2 Тесты сервиса (`ClientsServiceImplTest`)
1. **Тест успешного получения полной статистики**
   - Мок репозитория с различными значениями count
   - Проверка вызова всех методов count репозитория
   - Проверка вычисления начала дня
   - Проверка вызова маппера с правильными параметрами

2. **Тест статистики с пустой БД**
   - Мок репозитория с нулевыми значениями
   - Проверка корректной обработки нулевых значений

3. **Тест обработки исключений**
   - Мок репозитория, выбрасывающего исключение при count()
   - Проверка, что ошибка логируется
   - Проверка возврата нулевой статистики
   - Проверка вызова маппера с нулевыми параметрами

4. **Тест транзакции только для чтения**
   - Проверка аннотации `@Transactional(readOnly = true)`

### 6.3 Тесты репозитория (`ClientsRepositoryTest`)
1. **Интеграционные тесты методов count**
   - Сохранение тестовых данных в H2
   - Проверка `countByStatus` для каждого статуса
   - Проверка `countByCreatedAtAfter` с разными датами
   - Проверка `countByCourseType` для каждого курса
   - Проверка `countByPriority` для каждого приоритета

2. **Тест граничных условий**
   - Подсчет при отсутствии данных
   - Подсчет с большим количеством данных
   - Проверка работы с временными зонами для `countByCreatedAtAfter`

### 6.4 Тесты маппера (`ClientsMapperTest`)
1. **Тест `createStatsDto`**
   - Проверка создания DTO с различными значениями
   - Проверка установки всех полей
   - Проверка порядка параметров

2. **Тест с нулевыми значениями**
   - Проверка создания DTO с нулевыми параметрами
   - Проверка, что все поля равны 0

### 6.5 Интеграционные тесты (`AdminClientsControllerIntegrationTest`)
1. **Успешный GET запрос статистики**
   - Создание тестовых клиентов с разными параметрами в тестовой БД
   - Аутентификация пользователя с ролью ADMIN
   - Отправка GET запроса на `/stats`
   - Проверка HTTP 200
   - Проверка корректности всех значений в ответе

2. **Запрос с пустой БД**
   - Проверка, что возвращается нулевая статистика
   - Проверка HTTP 200

3. **Тест авторизации для разных ролей**
   - Проверка доступа для ADMIN, MODERATOR, SUPPORT
   - Проверка HTTP 403 для USER

4. **Тест без аутентификации**
   - Проверка HTTP 401

### 6.6 Тесты производительности (опционально)
1. **Тест времени выполнения**
   - Замер времени при большом количестве записей
   - Проверка, что статистика считается за приемлемое время

2. **Тест оптимизации запросов**
   - Проверка количества SQL запросов (должно быть 11 запросов)
   - Возможность оптимизации через один запрос с GROUP BY

## 7. Критерии успеха

1. ✅ Эндпоинт доступен по пути `/api/v1/admin/clients/stats`
2. ✅ Используется HTTP метод GET
3. ✅ Реализована аутентификация и авторизация (роли ADMIN, MODERATOR, SUPPORT)
4. ✅ Возвращается полная статистика в формате `ClientsStatsRsDto`
5. ✅ Реализованы все необходимые методы в репозитории:
   - `countByStatus(Status status)`
   - `countByCreatedAtAfter(OffsetDateTime date)`
   - `countByCourseType(CourseType courseType)`
   - `countByPriority(Priority priority)`
6. ✅ Корректно вычисляется начало текущего дня
7. ✅ Статистика агрегируется через маппер `createStatsDto`
8. ✅ Операция выполняется в транзакции только для чтения
9. ✅ Реализована устойчивость к ошибкам:
   - Логирование исключений
   - Возврат нулевой статистики при ошибках
10. ✅ Все 11 метрик статистики корректно вычисляются
11. ✅ При успешном выполнении возвращается HTTP 200
12. ✅ Формат ответа соответствует `ResponseWrapper<ClientsStatsRsDto>`
13. ✅ Созданы модульные тесты для контроллера
14. ✅ Созданы модульные тесты для сервиса
15. ✅ Созданы интеграционные тесты для репозитория
16. ✅ Созданы тесты маппера
17. ✅ Созданы интеграционные тесты для контроллера
18. ✅ Документация Swagger корректно описывает эндпоинт и структуру ответа
19. ✅ Все enum значения (Status, CourseType, Priority) корректно обрабатываются
20. ✅ Все тесты проходят успешно

---

**Дополнительные рекомендации для студентов:**

1. **Производительность**: 11 отдельных запросов COUNT могут быть неоптимальны при большом количестве данных. Рассмотрите вариант с одним запросом и GROUP BY, если производительность станет проблемой.

2. **Кэширование**: Статистика - хороший кандидат для кэширования, так как данные не должны меняться слишком часто. Рассмотрите добавление `@Cacheable` в будущем.

3. **Масштабируемость**: При очень больших объемах данных COUNT запросы могут быть медленными. В продакшене может потребоваться использование материализованных представлений или индексов.

4. **Точность времени**: Использование `OffsetDateTime` вместо `LocalDateTime` важно для корректной работы в распределенных системах с разными часовыми поясами.

5. **Расширяемость**: Структура `ClientsStatsRsDto` позволяет легко добавлять новые метрики без изменения API.

6. **Тестирование временных условий**: Особое внимание уделите тестированию `countByCreatedAtAfter` - убедитесь, что логика вычисления начала дня работает корректно в разных часовых поясах.

7. **Мониторинг**: Регулярно проверяйте логи на наличие ошибок при получении статистики - это может быть индикатором проблем с БД.

8. **Оптимизация транзакции**: `@Transactional(readOnly = true)` не только улучшает производительность, но и предотвращает случайные изменения данных.