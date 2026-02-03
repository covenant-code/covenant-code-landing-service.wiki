# Техническое задание: Создание сущности AdminUser

## Оглавление
1. [Общее описание задачи](#1-общее-описание-задачи)
2. [Требования к окружению](#2-требования-к-окружению)
3. [Структура сущности](#3-структура-сущности)
   - [3.1 Enum классы](#31-enum-классы)
   - [3.2 Таблица полей сущности AdminUser](#32-таблица-полей-сущности-adminuser)
4. [Алгоритм реализации](#4-алгоритм-реализации)
   - [4.1 Этап 1: Создание Enum классов](#41-этап-1-создание-enum-классов)
   - [4.2 Этап 2: Создание сущности AdminUser](#42-этап-2-создание-сущности-adminuser)
5. [Контракт и проверка](#5-контракт-и-проверка)
6. [Критерии успеха](#6-критерии-успеха)

## 1. Общее описание задачи

**Цель**: Создать сущность `AdminUser` для управления администраторами системы. Сущность должна храниться в таблице `admin_users_db` и обеспечивать аутентификацию, авторизацию и учет административных пользователей.

**Контекст**: Система требует разграничения прав доступа для разных типов администраторов. Каждый администратор имеет роль, определяющую его уровень доступа к функциям системы.

## 2. Требования к окружению

- Настроенный проект Spring Boot с JPA и PostgreSQL
- Пакеты: `ru.covenant.code.landing.entity` и `ru.covenant.code.landing.entity.enumerated`
- Доступная БД PostgreSQL
- Lombok

## 3. Структура сущности

### 3.1 Enum классы

#### AdminRole
| Значение | Описание |
|----------|----------|
| SUPER_ADMIN | Полный доступ ко всем функциям системы |
| ADMIN | Основной доступ (управление клиентами, настройки) |
| MODERATOR | Ограниченный доступ (только просмотр и модерация клиентов) |
| SUPPORT | Техподдержка (ограниченный доступ к данным) |

#### AdminPermission
| Значение | Description | Категория |
|----------|-------------|-----------|
| CLIENT_VIEW | "Просмотр клиентов" | Управление клиентами |
| CLIENT_EDIT | "Редактирование клиентов" | Управление клиентами |
| CLIENT_DELETE | "Удаление клиентов" | Управление клиентами |
| ADMIN_VIEW | "Просмотр администраторов" | Управление администраторами |
| ADMIN_CREATE | "Создание администраторов" | Управление администраторами |
| ADMIN_EDIT | "Редактирование администраторов" | Управление администраторами |
| ADMIN_DELETE | "Удаление администраторов" | Управление администраторами |
| ANALYTICS_VIEW | "Просмотр аналитики" | Аналитика |
| SETTINGS_EDIT | "Редактирование настроек" | Настройки |

### 3.2 Таблица полей сущности AdminUser

| Поле | Тип | Аннотации | Nullable | Default | Описание |
|------|-----|-----------|----------|---------|----------|
| **id** | UUID | @Id<br>@GeneratedValue(strategy = GenerationType.UUID) | false | - | Первичный ключ |
| **email** | String | @Column(nullable = false, unique = true) | false | - | Email (уникальный) |
| **password** | String | @Column(nullable = false) | false | - | Хэшированный пароль |
| **firstName** | String | @Column(nullable = false) | false | - | Имя |
| **lastName** | String | @Column(nullable = false) | false | - | Фамилия |
| **role** | AdminRole | @Enumerated(EnumType.STRING)<br>@Column(nullable = false) | false | AdminRole.ADMIN | Роль администратора |
| **active** | boolean | @Column(nullable = false) | false | true | Активен ли пользователь |
| **phone** | String | @Column | true | - | Телефон |
| **department** | String | @Column | true | - | Отдел/департамент |
| **lastLoginAt** | LocalDateTime | @Column(name = "last_login_at") | true | - | Время последнего входа |
| **createdAt** | LocalDateTime | @CreationTimestamp<br>@Column(name = "created_at", nullable = false, updatable = false) | false | - | Время создания |
| **updatedAt** | LocalDateTime | @UpdateTimestamp<br>@Column(name = "updated_at") | true | - | Время обновления |

**Аннотации класса**:
- `@Entity`
- `@Table(name = "admin_users_db")`
- `@Data` (заменяет @Getter, @Setter, @ToString, @EqualsAndHashCode)
- `@Builder`
- `@NoArgsConstructor`
- `@AllArgsConstructor`

## 4. Алгоритм реализации

### 4.1 Этап 1: Создание Enum классов

1. **AdminRole.java**:
   - Создайте простой Enum без полей
   - Значения: SUPER_ADMIN, ADMIN, MODERATOR, SUPPORT
   - Комментарии к каждому значению (описание уровня доступа)

2. **AdminPermission.java**:
   - Используйте аннотацию `@Getter`
   - Добавьте поле `description` типа String
   - Создайте конструктор с параметром
   - Перечислите все значения с описаниями из таблицы
   - Сгруппируйте значения по категориям в комментариях

### 4.2 Этап 2: Создание сущности AdminUser

1. **Создайте класс** в пакете `ru.covenant.code.landing.entity`

2. **Добавьте аннотации класса**:
   ```java
   @Entity
   @Table(name = "admin_users_db")
   @Data
   @Builder
   @NoArgsConstructor
   @AllArgsConstructor
   ```

3. **Объявите и аннотируйте поля** в соответствии с таблицей полей:
   - Для `id`: используйте GenerationType.UUID
   - Для `email`: сделайте уникальным (unique = true)
   - Для `role`: используйте @Enumerated(EnumType.STRING)
   - Для полей с дефолтными значениями: добавьте @Builder.Default
   - Для временных меток: используйте соответствующие аннотации Hibernate

4. **Инициализируйте поля со значениями по умолчанию**:
   - `role = AdminRole.ADMIN`
   - `active = true`

5. **Используйте правильные типы данных**:
   - Для временных меток: `LocalDateTime`
   - Для идентификатора: `UUID`

## 5. Контракт и проверка

### 5.1 SQL проверка таблицы
```sql
-- Проверка создания таблицы
\dt admin_users_db;

-- Проверка структуры
\d+ admin_users_db;

-- Проверка уникальности email
INSERT INTO admin_users_db (id, email, password, first_name, last_name) 
VALUES (gen_random_uuid(), 'admin@covenantcode.ru', 'hash123', 'Admin', 'User');

-- Попытка вставить дубликат email должна вызвать ошибку
INSERT INTO admin_users_db (id, email, password, first_name, last_name) 
VALUES (gen_random_uuid(), 'admin@covenantcode.ru', 'hash456', 'Another', 'User');
```

### 5.2 Проверка значений по умолчанию
```java
// Создание администратора без указания некоторых полей
AdminUser admin = AdminUser.builder()
    .email("test@test.com")
    .password("hashedPassword")
    .firstName("John")
    .lastName("Doe")
    .build();

// Проверка дефолтных значений
assert admin.getRole() == AdminRole.ADMIN;
assert admin.isActive() == true;
assert admin.getCreatedAt() != null;
```

### 5.3 Проверка Enum
```java
// Должно работать корректно
admin.setRole(AdminRole.SUPER_ADMIN);
admin.setActive(false);

// Проверка разрешений (будут использоваться позже)
AdminPermission permission = AdminPermission.CLIENT_VIEW;
assert "Просмотр клиентов".equals(permission.getDescription());
```

## 6. Критерии успеха

1. ✅ Enum AdminRole создан с 4 значениями
2. ✅ Enum AdminPermission создан с описаниями для каждого значения
3. ✅ Сущность AdminUser создана с правильными аннотациями
4. ✅ Все поля соответствуют таблице полей
5. ✅ Email помечен как уникальное поле
6. ✅ Значения по умолчанию настроены (@Builder.Default)
7. ✅ Используется GenerationType.UUID для ID
8. ✅ Временные метки используют Hibernate аннотации
9. ✅ Проект компилируется без ошибок
10. ✅ Таблица `admin_users_db` создается в БД при запуске
11. ✅ Уникальность email работает на уровне БД
12. ✅ Данные сохраняются и извлекаются корректно

---