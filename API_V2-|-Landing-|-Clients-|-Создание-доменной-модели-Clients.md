# Техническое задание: Создание доменной модели Clients

## Оглавление
1. [Общее описание задачи](#1-общее-описание-задачи)
2. [Требования к окружению](#2-требования-к-окружению)
3. [Структура сущности](#3-структура-сущности)
   - [3.1 Enum классы](#31-enum-классы)
   - [3.2 Таблица полей сущности Clients](#32-таблица-полей-сущности-clients)
4. [Алгоритм реализации](#4-алгоритм-реализации)
   - [4.1 Этап 1: Создание/обновление Enum классов](#41-этап-1-созданиеобновление-enum-классов)
   - [4.2 Этап 2: Создание сущности Clients](#42-этап-2-создание-сущности-clients)
5. [Контракт и проверка](#5-контракт-и-проверка)
6. [Критерии успеха](#6-критерии-успеха)

## 1. Общее описание задачи

**Цель**: Создать сущность `Clients` для хранения заявок клиентов с лендинга. Сущность должна быть отображена в таблицу базы данных `clients_db` с использованием JPA/Hibernate.

**Контекст**: Приложение обрабатывает заявки на курсы программирования. Каждая заявка содержит информацию о клиенте, выбранном курсе и статусе обработки.

## 2. Требования к окружению

- Настроенный проект Spring Boot с JPA и PostgreSQL
- Пакеты: `ru.covenant.code.landing.entity` и `ru.covenant.code.landing.entity.enumerated`
- Доступная БД PostgreSQL
- Lombok

## 3. Структура сущности

### 3.1 Enum классы

| Enum | Значения | Display Name | Описание |
|------|----------|--------------|----------|
| **CourseType** | FULLSTACK | Fullstack разработка | Тип курса |
| | FRONTEND | Frontend разработка | |
| | BACKEND | Backend разработка | |
| **Status** | NEW | Новые | Статус заявки |
| | PROCESSED | В обработке | |
| | DONE | Обработано | |
| **Priority** | HIGH | Высокий | Приоритет заявки |
| | MEDIUM | Средний | |
| | LOW | Низкий | |

### 3.2 Таблица полей сущности Clients

| Поле | Тип | Аннотации | Nullable | Default | Описание |
|------|-----|-----------|----------|---------|----------|
| **id** | UUID | @Id<br>@GeneratedValue(strategy = GenerationType.SEQUENCE) | false | - | Первичный ключ |
| **name** | String | @Column(nullable = false) | false | - | Имя клиента |
| **email** | String | @Column(nullable = false) | false | - | Email клиента |
| **phone** | String | @Column | true | - | Телефон клиента |
| **message** | String | @Column(columnDefinition = "TEXT") | true | - | Сообщение клиента |
| **courseType** | CourseType | @Enumerated(EnumType.STRING)<br>@Column(nullable = false) | false | - | Тип курса |
| **status** | Status | @Enumerated(EnumType.STRING)<br>@Column(nullable = false, columnDefinition = "VARCHAR(20) DEFAULT 'NEW'") | false | Status.NEW | Статус заявки |
| **priority** | Priority | @Enumerated(EnumType.STRING)<br>@Column(nullable = false, columnDefinition = "VARCHAR(20) DEFAULT 'MEDIUM'") | false | Priority.MEDIUM | Приоритет заявки |
| **source** | String | @Column | true | "Лендинг" | Источник заявки |
| **createdAt** | OffsetDateTime | @CreationTimestamp<br>@Column(name = "created_at", updatable = false, nullable = false) | false | - | Время создания |
| **updatedAt** | OffsetDateTime | @UpdateTimestamp<br>@Column(name = "updated_at", nullable = false) | false | - | Время обновления |
| **processedBy** | String | @Column(name = "processed_by") | true | - | Кто обработал заявку |
| **processedAt** | OffsetDateTime | @Column(name = "processed_at") | true | - | Когда обработана заявка |

**Аннотации класса**:
- `@Entity`
- `@Getter @Setter`
- `@Table(name = "clients_db")`
- `@Builder @NoArgsConstructor @AllArgsConstructor`

## 4. Алгоритм реализации

### 4.1 Этап 1: Создание/обновление Enum классов

1. **CourseType.java**:
   - Добавьте поле `displayName` типа String
   - Создайте конструктор с параметром
   - Добавьте геттер `getDisplayName()`
   - Перечислите значения с русскими названиями

2. **Status.java** и **Priority.java**:
   - Аналогичная структура
   - Соответствующие значения и display names из таблицы выше

### 4.2 Этап 2: Создание сущности Clients

1. **Создайте класс** в пакете `ru.covenant.code.landing.entity`
2. **Добавьте аннотации класса** из таблицы
3. **Объявите поля** в соответствии с таблицей полей
4. **Аннотируйте каждое поле** соответствующими аннотациями
5. **Инициализируйте поля со значениями по умолчанию**:
   - `status = Status.NEW`
   - `priority = Priority.MEDIUM`
   - `source = "Лендинг"`

## 5. Контракт и проверка

### 5.1 SQL проверка таблицы
```sql
-- После запуска приложения проверьте
\dt clients_db;

-- Структура таблицы
\d+ clients_db;

-- Проверка вставки данных
INSERT INTO clients_db (id, name, email, course_type) 
VALUES (gen_random_uuid(), 'Тест', 'test@test.com', 'BACKEND');
```

### 5.2 Проверка значений по умолчанию
1. При сохранении сущности без указания:
   - `status` должен быть `NEW`
   - `priority` должен быть `MEDIUM`
   - `source` должен быть `"Лендинг"`
   - `createdAt` и `updatedAt` должны заполниться автоматически

### 5.3 Проверка Enum
```java
// Должно работать корректно
client.setCourseType(CourseType.FULLSTACK);
client.setStatus(Status.PROCESSED);
client.setPriority(Priority.HIGH);
```

## 6. Критерии успеха

1. ✅ Enum классы созданы с полем `displayName`
2. ✅ Сущность `Clients` создана с правильными аннотациями
3. ✅ Все поля соответствуют таблице полей
4. ✅ Значения по умолчанию настроены корректно
5. ✅ Проект компилируется без ошибок
6. ✅ Таблица `clients_db` создается в БД при запуске
7. ✅ Данные сохраняются и извлекаются корректно
8. ✅ Enum значения сохраняются как строки в БД
9. ✅ Автоматические временные метки работают
10. ✅ Lombok аннотации генерируют корректный код

---

**Примечание**: Эта сущность является основой для всех операций с заявками. При необходимости добавления новых полей учитывайте обратную совместимость с существующими данными.