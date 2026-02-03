# Техническое задание: Настройка проекта Spring Boot

## Оглавление
1. [Общее описание задачи](#1-общее-описание-задачи)
2. [Требования к окружению](#2-требования-к-окружению)
3. [Алгоритм создания pom.xml](#3-алгоритм-создания-pomxml)
   - [3.1 Этап 1: Базовая структура](#31-этап-1-базовая-структура)
   - [3.2 Этап 2: Метаинформация проекта](#32-этап-2-метаинформация-проекта)
   - [3.3 Этап 3: Настройка свойств](#33-этап-3-настройка-свойств)
   - [3.4 Этап 4: Добавление зависимостей](#34-этап-4-добавление-зависимостей)
   - [3.5 Этап 5: Конфигурация сборки](#35-этап-5-конфигурация-сборки)
4. [Контракт и проверка](#4-контракт-и-проверка)
5. [Критерии успеха](#5-критерии-успеха)

## 1. Общее описание задачи

**Цель**: Создать базовую структуру Maven-проекта Spring Boot для сервиса лендингов (landing-service) с правильными зависимостями и настройками.

**Контекст**: Вы начинаете новый Spring Boot проект с нуля. Необходимо подготовить файл `pom.xml` — основной файл конфигурации Maven, который определяет структуру проекта, зависимости и плагины.

## 2. Требования к окружению

- **Java 21** (убедитесь, что установлена JDK 21)
- **Maven 3.6+** (система сборки)
- **Git** (для контроля версий)
- Любая IDE (IntelliJ IDEA, Eclipse, VS Code) с поддержкой Maven

## 3. Алгоритм создания pom.xml

### 3.1 Этап 1: Базовая структура
1. Создайте новый файл `pom.xml` в корне проекта
2. Добавьте обязательные XML-теги и пространства имен:
   - `project` с указанием xmlns и xsi
   - `modelVersion` 4.0.0
   - Родительский Spring Boot starter parent версии 4.0.0

### 3.2 Этап 2: Метаинформация проекта
1. Укажите идентификаторы проекта:
   - `groupId`: ru.covenant.code
   - `artifactId`: covenant-code-landing-service
   - `version`: 0.0.1-SNAPSHOT
   - `name` и `description`: covenant-code-landing-service

### 3.3 Этап 3: Настройка свойств
1. Установите версию Java: 21
2. Добавьте свойства для версий зависимостей (используйте указанные версии для безопасности):
   - assertj.version: 3.27.7
   - log4j2.version: 2.25.3
   - mapstruct.version: 1.5.5.Final
   - springdoc.version: 2.8.6
   - lombok.version: 1.18.42
3. Добавьте свойства для версий плагинов:
   - maven-surefire-plugin.version: 3.5.4
   - lombok-mapstruct-binding.version: 0.2.0

### 3.4 Этап 4: Добавление зависимостей

#### 3.4.1 Spring Boot Core
1. **spring-boot-starter-webmvc** - для веб-приложения
   - Добавьте исключения (exclusions) для logback-classic и log4j-to-slf4j
2. **spring-boot-starter-websocket** - для работы с WebSocket
3. **spring-boot-starter-thymeleaf** - для шаблонов HTML

#### 3.4.2 Security
1. **spring-boot-starter-security** - для аутентификации и авторизации

#### 3.4.3 Логирование (Log4j2)
1. **spring-boot-starter-log4j2** - стартер для Log4j2
2. **log4j-core** и **log4j-api** с указанием версии из свойств

#### 3.4.4 Маппинг объектов
1. **mapstruct** - для преобразования DTO в сущности и обратно

#### 3.4.5 Базы данных
1. **spring-boot-starter-data-jpa** - для работы с JPA
2. **postgresql** - драйвер для PostgreSQL (scope: runtime)

#### 3.4.6 Вспомогательные инструменты
1. **lombok** - для генерации boilerplate кода (optional: true)
2. **springdoc-openapi-starter-webmvc-ui** и **springdoc-openapi-starter-common** - для документации OpenAPI/Swagger

#### 3.4.7 Тестирование
1. **spring-boot-starter-security-test** и **spring-boot-starter-webmvc-test** (scope: test)
   - Добавьте исключение для assertj-core в обе зависимости
2. **assertj-core** с безопасной версией (scope: test)
3. **spring-boot-starter-validation** - для валидации данных
4. **h2database** - in-memory БД для тестов (scope: test)

### 3.5 Этап 5: Конфигурация сборки

#### 3.5.1 Плагин компиляции (maven-compiler-plugin)
1. Настройте source и target на Java 21
2. Добавьте пути процессоров аннотаций (annotationProcessorPaths):
   - lombok
   - mapstruct-processor
   - lombok-mapstruct-binding (для совместимости Lombok и MapStruct)

#### 3.5.2 Spring Boot плагин (spring-boot-maven-plugin)
1. Добавьте конфигурацию с исключением lombok

#### 3.5.3 Плагин для тестов (maven-surefire-plugin)
1. Укажите версию из свойств

#### 3.5.4 Финальное имя
1. Установите finalName: landing

## 4. Контракт и проверка

### Ожидаемый результат
После корректного создания `pom.xml` проект должен:
1. Компилироваться командой: `mvn clean compile`
2. Запускаться командой: `mvn spring-boot:run`
3. Проходить тесты: `mvn test`

### Проверка зависимостей
После создания файла выполните:
```bash
mvn dependency:tree
```
Убедитесь, что в дереве зависимостей присутствуют все указанные библиотеки.

## 5. Критерии успеха

1. ✅ Файл `pom.xml` находится в корне проекта
2. ✅ Все секции (dependencies, properties, build) заполнены корректно
3. ✅ Проект компилируется без ошибок
4. ✅ Зависимости разрешаются корректно
5. ✅ Плагины настроены правильно

---
