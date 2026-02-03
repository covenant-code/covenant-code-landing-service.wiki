# Техническое задание: Настройка WebSocket в Spring Boot

## Оглавление
1. [Общее описание задачи](#1-общее-описание-задачи)
2. [Требования к окружению](#2-требования-к-окружению)
3. [Архитектура WebSocket](#3-архитектура-websocket)
4. [Алгоритм реализации](#4-алгоритм-реализации)
   - [4.1 Этап 1: Создание структуры пакетов](#41-этап-1-создание-структуры-пакетов)
   - [4.2 Этап 2: Создание конфигурационного класса](#42-этап-2-создание-конфигурационного-класса)
   - [4.3 Этап 3: Настройка WebSocket endpoints](#43-этап-3-настройка-websocket-endpoints)
   - [4.4 Этап 4: Настройка брокера сообщений](#44-этап-4-настройка-брокера-сообщений)
5. [Контракт и проверка](#5-контракт-и-проверка)
6. [Критерии успеха](#6-критерии-успеха)

## 1. Общее описание задачи

**Цель**: Настроить WebSocket соединение в Spring Boot приложении для поддержки двусторонней коммуникации в реальном времени между клиентом и сервером.

**Контекст**: Приложению необходима возможность отправлять уведомления и обновления клиентам в реальном времени, например, для отображения новых заявок или изменения статусов без перезагрузки страницы.

## 2. Требования к окружению

- Spring Boot с зависимостью spring-boot-starter-websocket
- Браузер или инструмент для тестирования WebSocket соединений
- SockJS клиентская библиотека (для фронтенда)

## 3. Архитектура WebSocket

### 3.1 Компоненты
1. **STOMP Endpoint** (`/ws`) - точка подключения WebSocket
2. **Message Broker** (`/topic`) - для рассылки сообщений подписчикам
3. **Application Destination Prefix** (`/app`) - для обработки сообщений от клиентов

### 3.2 Поток данных
```
Клиент (браузер) 
    │
    ├── Подключение к ws://localhost:8080/ws
    │
    ├── Подписка на /topic/updates
    │
    └── Отправка сообщений на /app/message
            │
            ▼
        Контроллер
            │
            ▼
        Сервис → Брокер → Все подписчики
```

## 4. Алгоритм реализации

### 4.1 Этап 1: Создание структуры пакетов

Создайте пакет для конфигурации WebSocket:
```
src/main/java/ru/covenant/code/landing/ws/config/
```

### 4.2 Этап 2: Создание конфигурационного класса

**Класс**: `WebSocketConfig`
**Пакет**: `ru.covenant.code.landing.ws.config`

1. **Аннотации класса**:
   - `@Configuration` - помечает класс как конфигурационный
   - `@EnableWebSocketMessageBroker` - включает поддержку WebSocket с брокером сообщений

2. **Реализация интерфейса**:
   ```java
   public class WebSocketConfig implements WebSocketMessageBrokerConfigurer
   ```
   Интерфейс предоставляет методы для настройки WebSocket.

### 4.3 Этап 3: Настройка WebSocket endpoints

**Метод**: `registerStompEndpoints(StompEndpointRegistry registry)`

1. **Добавление endpoint**:
   ```java
   registry.addEndpoint("/ws")
   ```
   Создает WebSocket endpoint по пути `/ws`.

2. **Настройка CORS**:
   ```java
   .setAllowedOriginPatterns("*")
   ```
   Разрешает подключения с любых доменов (для разработки).

3. **Поддержка SockJS**:
   ```java
   .withSockJS();
   ```
   Включает fallback поддержку для браузеров, не поддерживающих WebSocket.

### 4.4 Этап 4: Настройка брокера сообщений

**Метод**: `configureMessageBroker(MessageBrokerRegistry registry)`

1. **Включение простого брокера**:
   ```java
   registry.enableSimpleBroker("/topic");
   ```
   Создает в памяти брокер для маршрутов, начинающихся с `/topic`.

2. **Префикс для сообщений от клиента**:
   ```java
   registry.setApplicationDestinationPrefixes("/app");
   ```
   Сообщения, отправленные клиентом на пути, начинающиеся с `/app`, будут направлены в контроллеры.

## 5. Контракт и проверка

### 5.1 Проверка доступности WebSocket endpoint
```bash
# Проверка HTTP заголовков
curl -v http://localhost:8080/ws/info
```
Должен вернуть информацию о SockJS соединении.

### 5.2 Проверка WebSocket соединения через JavaScript
Создайте тестовый HTML файл:
```html
<!DOCTYPE html>
<html>
<head>
    <script src="https://cdn.jsdelivr.net/npm/sockjs-client@1/dist/sockjs.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/stomp.js/2.3.3/stomp.min.js"></script>
</head>
<body>
    <script>
        const socket = new SockJS('http://localhost:8080/ws');
        const stompClient = Stomp.over(socket);
        
        stompClient.connect({}, function(frame) {
            console.log('Connected: ' + frame);
            
            // Подписка на топик
            stompClient.subscribe('/topic/updates', function(message) {
                console.log('Received: ' + message.body);
            });
            
            // Отправка сообщения
            stompClient.send("/app/test", {}, JSON.stringify({text: 'Hello'}));
        });
    </script>
</body>
</html>
```

### 5.3 Проверка через инструменты разработчика
1. Откройте браузер Chrome/Firefox
2. Откройте Developer Tools → Network → WS
3. Подключитесь к WebSocket
4. Убедитесь, что соединение установлено

### 5.4 Проверка логирования
В логах приложения должны появиться сообщения:
```
... Mapped "{[/ws],methods=[GET]}"
... Mapped "{[/ws/**],methods=[GET]}"
```

## 6. Критерии успеха

1. ✅ Создан пакет `ru.covenant.code.landing.ws.config`
2. ✅ Создан класс `WebSocketConfig` с аннотациями `@Configuration` и `@EnableWebSocketMessageBroker`
3. ✅ Класс реализует интерфейс `WebSocketMessageBrokerConfigurer`
4. ✅ Реализован метод `registerStompEndpoints` с endpoint `/ws`
5. ✅ Настроены разрешенные origin patterns (`*`)
6. ✅ Включена поддержка SockJS
7. ✅ Реализован метод `configureMessageBroker`
8. ✅ Включен простой брокер для `/topic`
9. ✅ Установлен префикс `/app` для сообщений от клиентов
10. ✅ WebSocket endpoint доступен по адресу `http://localhost:8080/ws`

---

**Примечание**: 
- Конфигурация `setAllowedOriginPatterns("*")` разрешает подключения с любых доменов и должна быть ограничена в production окружении.
- Простой in-memory брокер подходит для разработки, но для production рекомендуется использовать внешний брокер (RabbitMQ, ActiveMQ).
- SockJS обеспечивает совместимость с браузерами, не поддерживающими WebSocket, через HTTP long-polling.