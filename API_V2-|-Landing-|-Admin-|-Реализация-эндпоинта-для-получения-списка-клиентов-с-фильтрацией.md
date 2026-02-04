# Техническое задание: Реализация эндпоинта для получения списка клиентов с фильтрацией

## Оглавление
1. [Цель задачи](#1-цель-задачи)
2. [Контракт API](#2-контракт-api)
3. [Архитектура фильтрации](#3-архитектура-фильтрации)
4. [Алгоритм выполнения](#4-алгоритм-выполнения)
5. [Примеры запросов и ответов](#5-примеры-запросов-и-ответов)
6. [Требования к тестам](#6-требования-к-тестам)
7. [Критерии успеха](#7-критерии-успеха)

## 1. Цель задачи

Создать защищенный REST API эндпоинт для получения списка клиентов с поддержкой расширенной фильтрации. Эндпоинт должен быть доступен только администраторам, модераторам и сотрудникам поддержки, и предоставлять возможности фильтрации по датам, статусам, приоритетам, типам курсов и текстовому поиску.

## 2. Контракт API

### 2.1 Эндпоинт
- **Метод**: `GET`
- **URL**: `/api/v1/admin/clients`
- **Тип содержимого**: `application/json`
- **Аутентификация**: требуется
- **Роли**: ADMIN, MODERATOR, SUPPORT
- **Параметры**: передаются как query parameters

### 2.2 Параметры фильтрации (Query Parameters)
| Параметр | Тип | Формат | Описание |
|----------|-----|--------|----------|
| `startDate` | LocalDate | `yyyy-MM-dd` | Начальная дата для фильтрации |
| `endDate` | LocalDate | `yyyy-MM-dd` | Конечная дата для фильтрации |
| `statuses` | List<Status> | `NEW,PROCESSED` | Список статусов через запятую |
| `priorities` | List<Priority> | `HIGH,MEDIUM` | Список приоритетов через запятую |
| `courseTypes` | List<CourseType> | `BACKEND,FRONTEND` | Список типов курсов через запятую |
| `searchQuery` | String | любой текст | Поиск по имени, email, телефону |

### 2.3 Выходные данные (Response)
**Успешный ответ (HTTP 200):**
| Поле | Тип | Описание |
|------|-----|----------|
| `success` | boolean | true |
| `result` | List<ClientsAdminRsDto> | Список клиентов с полной информацией |

**Структура ClientsAdminRsDto:**
- Основные данные: `id`, `name`, `email`, `phone`, `message`
- Классификация: `courseType`, `status`, `priority`
- Метки: `statusLabel`, `priorityLabel` (русские названия)
- Источник: `source`
- Даты: `createdAt`, `updatedAt`, `processedAt` (строки)
- Отформатированные даты: `formattedCreatedAt`, `formattedUpdatedAt`, `formattedProcessedAt`
- Обработчик: `processedBy`

## 3. Архитектура фильтрации

### 3.1 Компоненты
1. **AdminClientsController** - защищенный REST контроллер
2. **ClientsService** - сервисный слой с бизнес-логикой
3. **ClientsSpecification** - спецификация JPA для динамических запросов
4. **ClientsRepository** - репозиторий с поддержкой спецификаций
5. **ClientsMapper** - маппер Entity ↔ DTO

### 3.2 Поток данных
```
HTTP GET запрос → AdminClientsController
                    │
                    ▼
           ClientsFilterRqDto (автоматическое маппинг)
                    │
                    ▼
           ClientsService.getAllClients()
                    │
                    ▼
          ClientsSpecification.withFilter()
                    │
                    ▼
         Repository.findAll(specification)
                    │
                    ▼
          ClientsMapper.toAdminResponseList()
                    │
                    ▼
      ResponseWrapper<List<ClientsAdminRsDto>>
```

## 4. Алгоритм выполнения

### 4.1 Создание контроллера (`AdminClientsController`)
1. **Аннотации**:
   - `@RestController`, `@RequestMapping("/api/v1/admin/clients")`
   - `@PreAuthorize("hasRole('ADMIN') or hasRole('MODERATOR') or hasRole('SUPPORT')")`
   - `@Tag`, `@SecurityRequirement`

2. **Метод `getAllClients`**:
   - `@GetMapping` - обработка GET запросов
   - `@Parameter` - описание параметров для Swagger
   - Параметр: `ClientsFilterRqDto filter` (автоматическое маппинг query params)
   - Вызов: `clientsService.getAllClients(filter)`
   - Возврат: `ResponseWrapper<List<ClientsAdminRsDto>>`

### 4.2 DTO фильтрации (`ClientsFilterRqDto`)
1. **Поля**:
   - `startDate`, `endDate` - `LocalDate` для фильтрации по дате
   - `statuses` - `List<Status>` для фильтрации по статусам
   - `priorities` - `List<Priority>` для фильтрации по приоритетам
   - `courseTypes` - `List<CourseType>` для фильтрации по курсам
   - `searchQuery` - `String` для текстового поиска

2. **Аннотации Swagger**: описание каждого поля с примерами

### 4.3 DTO ответа (`ClientsAdminRsDto`)
1. **Полные данные клиента** для админки
2. **Русские метки**: `statusLabel`, `priorityLabel` (через маппер)
3. **Даты в двух форматах**: ISO строки и отформатированные для отображения

### 4.4 Сервис (`ClientsServiceImpl`)
1. **Метод `getAllClients`**:
   - Аннотация: `@Transactional(readOnly = true)`
   - Создание спецификации: `ClientsSpecification.withFilter(filter)`
   - Получение данных: `clientsRepository.findAll(spec, Sort.by("createdAt").descending())`
   - Маппинг: `clientsMapper.toAdminResponseList(clients)`
   - Обработка исключений: оборачивание в `ExceptionFactory.internalError`

### 4.5 Спецификация (`ClientsSpecification`)
1. **Метод `withFilter`**:
   - Фильтрация по дате: `createdAt` между `startDate` и `endDate`
   - Фильтрация по спискам: `status in (statuses)`, `priority in (priorities)`, `courseType in (courseTypes)`
   - Текстовый поиск: по `name`, `email`, `phone` (регистронезависимый, LIKE %...%)

2. **Особенности**:
   - Пустые фильтры игнорируются
   - Поиск преобразует запрос в нижний регистр
   - Даты конвертируются в `OffsetDateTime` с учетом UTC

### 4.6 Маппер (`ClientsMapper`)
1. **Метод `toAdminResponseList`**:
   - Преобразование `List<Clients>` → `List<ClientsAdminRsDto>`
   - Использование квалифицированных методов для форматирования дат
   - Генерация русских меток для статусов и приоритетов

### 4.7 Репозиторий
1. **Наследование**: `JpaRepository<Clients, UUID>`, `JpaSpecificationExecutor<Clients>`
2. **Поддержка спецификаций**: позволяет использовать `Specification<Clients>`

## 5. Примеры запросов и ответов

### 5.1 Получение всех клиентов
**Request:**
```
GET /api/v1/admin/clients
```

**Response (200 OK):**
```json
{
  "success": true,
  "result": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "name": "Иван Петров",
      "email": "ivan@example.com",
      "phone": "+79161234567",
      "message": "Интересуюсь курсом",
      "courseType": "BACKEND",
      "status": "NEW",
      "priority": "MEDIUM",
      "statusLabel": "Новые",
      "priorityLabel": "Средний",
      "source": "Лендинг",
      "createdAt": "2024-01-15T14:30:00Z",
      "updatedAt": "2024-01-15T14:30:00Z",
      "processedAt": null,
      "processedBy": null,
      "formattedCreatedAt": "15.01.2024 14:30",
      "formattedUpdatedAt": "15.01.2024 14:30",
      "formattedProcessedAt": null
    }
  ]
}
```

### 5.2 Фильтрация по дате и статусу
**Request:**
```
GET /api/v1/admin/clients?startDate=2024-01-01&endDate=2024-01-31&statuses=NEW,PROCESSED
```

**Response:** Только клиенты созданные в январе 2024 со статусами NEW или PROCESSED

### 5.3 Поиск по тексту
**Request:**
```
GET /api/v1/admin/clients?searchQuery=Иван
```

**Response:** Клиенты с именем, email или телефоном содержащим "Иван"

### 5.4 Комплексная фильтрация
**Request:**
```
GET /api/v1/admin/clients?courseTypes=BACKEND,FRONTEND&priorities=HIGH&searchQuery=курс
```

**Response:** Backend и Frontend курсы с высоким приоритетом и текстом "курс" в сообщении

## 6. Требования к тестам

### 6.1 Модульные тесты для контроллера (`AdminClientsControllerTest`)
1. **Тест успешного получения списка**
   - Мок сервиса с возвратом списка DTO
   - Проверка HTTP 200, структуры ResponseWrapper
   - Проверка вызова сервиса с правильными параметрами

2. **Тест без прав доступа**
   - Проверка аннотации `@PreAuthorize`
   - Моделирование пользователей с разными ролями

### 6.2 Тесты сервиса (`ClientsServiceImplTest`)
1. **Тест `getAllClients` с фильтрами**
   - Мок репозитория и маппера
   - Проверка создания спецификации
   - Проверка сортировки по дате создания (DESC)

2. **Тест обработки исключений**
   - Мок репозитория с исключением
   - Проверка оборачивания в `ExceptionFactory.internalError`

### 6.3 Тесты спецификации (`ClientsSpecificationTest`)
1. **Тест фильтра по дате**
   - Проверка преобразования LocalDate → OffsetDateTime
   - Проверка условий startDate и endDate

2. **Тест фильтра по спискам**
   - Проверка условий IN для statuses, priorities, courseTypes
   - Проверка пустых списков (должны игнорироваться)

3. **Тест текстового поиска**
   - Проверка регистронезависимости
   - Проверка LIKE с %...%
   - Проверка поиска по нескольким полям

### 6.4 Интеграционные тесты (`AdminClientsControllerIntegrationTest`)
1. **Успешный GET запрос с аутентификацией**
   - Создание тестовых данных в БД
   - Аутентификация пользователя с ролью ADMIN
   - Проверка фильтрации по разным критериям

2. **Запрос без аутентификации**
   - Проверка HTTP 401 или редиректа

3. **Запрос с недостаточными правами**
   - Аутентификация пользователя с ролью USER
   - Проверка HTTP 403

### 6.5 Тесты маппера (`ClientsMapperTest`)
1. **Тест `toAdminResponseList`**
   - Проверка преобразования всех полей
   - Проверка форматирования дат
   - Проверка русских меток для статусов и приоритетов

## 7. Критерии успеха

1. ✅ Создан контроллер `AdminClientsController` с защитой по ролям
2. ✅ Реализован метод `getAllClients` с параметрами фильтрации
3. ✅ Создан DTO `ClientsFilterRqDto` для всех параметров фильтрации
4. ✅ Создан DTO `ClientsAdminRsDto` с полными данными для админки
5. ✅ Реализован метод `getAllClients` в сервисе с поддержкой спецификаций
6. ✅ Создана спецификация `ClientsSpecification` со всеми фильтрами
7. ✅ Реализован маппер `toAdminResponseList` с форматированием дат
8. ✅ Репозиторий поддерживает `JpaSpecificationExecutor`
9. ✅ Сортировка по дате создания (от новых к старым)
10. ✅ Обработка исключений через `ExceptionFactory`
11. ✅ Все поля документированы в Swagger
12. ✅ Endpoint доступен только для ADMIN, MODERATOR, SUPPORT
13. ✅ Созданы модульные тесты для всех компонентов
14. ✅ Созданы интеграционные тесты
15. ✅ Все тесты проходят успешно
16. ✅ Swagger UI отображает endpoint с параметрами
17. ✅ Поддержка всех типов фильтрации: даты, списки, текстовый поиск
18. ✅ Даты корректно конвертируются с учетом UTC
19. ✅ Русские метки для статусов и приоритетов
20. ✅ Отформатированные даты для отображения в интерфейсе

---

**Примечание**: Для production можно добавить пагинацию, кэширование результатов и ограничение на количество возвращаемых записей. Текстовый поиск можно расширить для поддержки полнотекстового поиска в БД.