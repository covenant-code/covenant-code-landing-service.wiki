# Техническое задание: Настройка Spring Security и CORS

## Оглавление
1. [Общее описание задачи](#1-общее-описание-задачи)
2. [Требования к окружению](#2-требования-к-окружению)
3. [Алгоритм реализации](#3-алгоритм-реализации)
   - [3.1 Этап 1: Создание структуры пакетов](#31-этап-1-создание-структуры-пакетов)
   - [3.2 Этап 2: Конфигурация CORS](#32-этап-2-конфигурация-cors)
   - [3.3 Этап 3: Конфигурация Spring Security](#33-этап-3-конфигурация-spring-security)
4. [Контракт и проверка](#4-контракт-и-проверка)
5. [Критерии успеха](#5-критерии-успеха)

## 1. Общее описание задачи

**Цель**: Настроить базовую конфигурацию Spring Security и CORS для веб-приложения. Создать правила доступа к endpoints, настроить аутентификацию через форму и защиту от CSRF атак.

**Контекст**: Приложение требует разделения доступа на публичные и защищенные endpoints, а также поддержку кросс-доменных запросов для взаимодействия с фронтендом.

## 2. Требования к окружению

- Spring Boot с зависимостью spring-boot-starter-security
- Lombok
- Созданные пакеты: `ru.covenant.code.landing.security.config`

## 3. Алгоритм реализации

### 3.1 Этап 1: Создание структуры пакетов

Создайте пакет для конфигурации безопасности:
```
src/main/java/ru/covenant/code/landing/security/config/
```

### 3.2 Этап 2: Конфигурация CORS

**Класс**: `CorsConfig`
**Пакет**: `ru.covenant.code.landing.security.config`

1. **Создайте класс** с аннотацией `@Configuration`
2. **Создайте бин** `WebMvcConfigurer`:
   ```java
   @Bean
   public WebMvcConfigurer corsConfigurer() {
       return new WebMvcConfigurer() {
           @Override
           public void addCorsMappings(CorsRegistry registry) {
               // Настройки CORS
           }
       };
   }
   ```
3. **Настройте CORS для пути `/api/**`**:
   - Разрешенные origin: `http://localhost:8080`, `http://localhost:3000`
   - Разрешенные HTTP методы: GET, POST, PUT, DELETE, OPTIONS
   - Разрешенные заголовки: все (`*`)
   - Разрешить отправку credentials (куки, заголовки авторизации): `true`

### 3.3 Этап 3: Конфигурация Spring Security

**Класс**: `SecurityConfig`
**Пакет**: `ru.covenant.code.landing.security.config`

#### 3.3.1 Базовые аннотации класса
- `@Configuration` - класс содержит конфигурацию бинов
- `@EnableWebSecurity` - включает настройку Spring Security
- `@EnableMethodSecurity` - включает аннотации безопасности на уровне методов
- `@RequiredArgsConstructor` - генерирует конструктор для final полей

#### 3.3.2 Поля класса
- `private final UserDetailsService userDetailsService` - сервис для загрузки пользователей

#### 3.3.3 Основные бины

1. **PasswordEncoder**:
   ```java
   @Bean
   public PasswordEncoder passwordEncoder() {
       return new BCryptPasswordEncoder();
   }
   ```

2. **AuthenticationManager**:
   ```java
   @Bean
   public AuthenticationManager authenticationManager(AuthenticationConfiguration authConfig) throws Exception {
       return authConfig.getAuthenticationManager();
   }
   ```

3. **SecurityFilterChain** (основная конфигурация):

#### 3.3.4 Конфигурация SecurityFilterChain

1. **Настройка авторизации (`authorizeHttpRequests`)**:

   **Группы публичных endpoints**:
   | Группа | Endpoints | Назначение |
   |--------|-----------|------------|
   | Главная и логин | `/`, `/index`, `/login`, `/login.html` | Страницы входа и главная |
   | Статика | `/css/**`, `/js/**`, `/images/**`, `/logo.svg`, `/favicon.ico` | CSS, JS, изображения |
   | Swagger | `/swagger-ui.html`, `/swagger-ui/**`, `/api-docs/**` | Документация API |
   | Публичные API | `/api/admin/login`, `/api/v1/clients`, `/api/v1/clients/courses` | API для клиентов |
   | WebSocket | `/ws/**`, `/topic/**`, `/app/**` | WebSocket подключения |
   | Тестовые | `/api/test/**`, `/api/log/**` | Тестовые endpoints |

   **Группы защищенных endpoints**:
   | Группа | Endpoints | Требования |
   |--------|-----------|------------|
   | Административные API | `/api/admin/**`, `/api/v1/admin/**` | Аутентификация |
   | Управление пользователями | `/api/v1/admin/users/**` | Роли: ADMIN или SUPER_ADMIN |
   | Управление клиентами | `/api/v1/admin/clients/**`, `/admin/clients/**` | Любая роль |
   | Админ панель | `/admin`, `/admin/**`, `/admin.html` | Аутентификация |

2. **Настройка формы логина (`formLogin`)**:
   - Страница логина: `/login`
   - URL обработки формы: `/api/admin/login`
   - URL после успешного входа: `/admin` (с редиректом)
   - URL при ошибке: `/login?error=true`

3. **Настройка логаута (`logout`)**:
   - URL: `/logout`
   - URL после выхода: `/login?logout=true`
   - Очистка сессии и аутентификации
   - Удаление куки `JSESSIONID`

4. **Настройка заголовков (`headers`)**:
   - Политика frame options: sameOrigin

5. **Настройка CSRF защиты (`csrf`)**:
   - Использовать сессионное хранилище токенов
   - Игнорировать CSRF для:
     - Swagger endpoints
     - Публичные API endpoints
     - WebSocket endpoints
     - Тестовые endpoints

6. **Настройка управления сессиями**:
   - Максимум 1 активная сессия на пользователя
   - Разрешить новый логин при превышении лимита (старая сессия будет закрыта)

## 4. Контракт и проверка

### 4.1 Проверка CORS
После запуска приложения:
```bash
curl -H "Origin: http://localhost:3000" \
     -H "Access-Control-Request-Method: POST" \
     -H "Access-Control-Request-Headers: Content-Type" \
     -X OPTIONS -v http://localhost:8080/api/admin/login
```
Должны быть заголовки:
- `Access-Control-Allow-Origin: http://localhost:3000`
- `Access-Control-Allow-Methods: GET,POST,PUT,DELETE,OPTIONS`
- `Access-Control-Allow-Credentials: true`

### 4.2 Проверка публичных endpoints
```bash
# Должны возвращать 200 OK без аутентификации
curl -v http://localhost:8080/
curl -v http://localhost:8080/swagger-ui.html
curl -v http://localhost:8080/api/v1/clients
```

### 4.3 Проверка защищенных endpoints
```bash
# Без аутентификации - должен вернуть 302 (редирект на /login)
curl -v http://localhost:8080/admin
curl -v http://localhost:8080/api/admin/dashboard
```

### 4.4 Проверка формы логина
```bash
# POST запрос на форму логина
curl -X POST http://localhost:8080/api/admin/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test&password=test"
# Должен установить cookie JSESSIONID
```

### 4.5 Проверка CSRF
```bash
# Для защищенных endpoints должен возвращаться CSRF токен
curl -v http://localhost:8080/login
# В ответе должен быть заголовок X-CSRF-TOKEN или скрытое поле в форме
```

## 5. Критерии успеха

1. ✅ Создан класс `CorsConfig` с правильной настройкой CORS
2. ✅ Создан класс `SecurityConfig` с аннотациями `@Configuration`, `@EnableWebSecurity`, `@EnableMethodSecurity`
3. ✅ Реализован бин `PasswordEncoder` с BCrypt
4. ✅ Реализован бин `AuthenticationManager`
5. ✅ Настроены правила авторизации для всех типов endpoints
6. ✅ Настроена форма логина с правильными URL
7. ✅ Настроен логаут с очисткой сессии и куки
8. ✅ Настроена CSRF защита с исключениями для публичных endpoints
9. ✅ Настроено ограничение на 1 активную сессию
10. ✅ Все классы компилируются без ошибок

---

**Примечание**: Данная конфигурация предназначена для разработки. В production среде:
- Настройте HTTPS
- Ограничьте CORS только доверенными доменами
- Установите более строгие политики безопасности заголовков
- Настройте защиту от брутфорс атак