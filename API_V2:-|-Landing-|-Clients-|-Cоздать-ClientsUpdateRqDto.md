# Задача: Создать ClientsUpdateRqDto (DTO запроса на обновление заявки)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Поля DTO](#s4)
- [5. Валидация полей](#s5)
- [6. Алгоритм работы (логика DTO)](#s6)
- [7. Контракт входных данных (HTTP)](#s7)
- [8. Примеры](#s8)
- [9. Частые ошибки](#s9)
- [10. Критерии приемки (Definition of Done)](#s10)

<a id="s1"></a>
## 1. Описание
Для админской части (и для будущих сценариев редактирования) нам нужен DTO, который описывает, какие поля заявки можно обновлять.

ClientsUpdateRqDto используется как тело запроса при обновлении заявки по id. DTO должен:
- содержать обновляемые поля (см. таблицу)
- иметь базовую валидацию через jakarta.validation.constraints
- уметь безопасно преобразовывать строки courseType/status/priority в соответствующие enum (методы *get...Enum()*)

Важно:
- Swagger в этом спринте еще не подключен, поэтому Swagger-аннотации запрещены
- кастомные валидаторы запрещены (ValidName/ValidEmail/ValidPhone/ValidEnum не используем)
- для enum-значений проверку “допустимости” пока делаем через методы get...Enum(), которые возвращают null при неверном значении (обработка ошибки будет в сервисе/контроллере)

<a id="s2"></a>
## 2. Что нужно сделать
Создать файл:
- ClientsUpdateRqDto.java

Внутри должны быть:
- поля DTO (см. таблицу "Поля DTO")
- валидация (см. таблицу "Валидация полей")
- методы:
  - getCourseTypeEnum()
  - getStatusEnum()
  - getPriorityEnum()
  Эти методы не должны бросать исключения наружу и должны возвращать enum или null.

<a id="s3"></a>
## 3. Требования
- Пакет: ru.covenant.code.landing.dto.client.request
- Имя файла: ClientsUpdateRqDto.java
- Lombok: @Getter и @Setter
- Использовать только jakarta.validation.constraints (никаких кастомных аннотаций)
- Swagger-аннотации: не использовать

Требования к enum-конвертерам:
- getCourseTypeEnum():
  - если courseType == null -> вернуть null
  - иначе попытаться CourseType.valueOf(courseType.toUpperCase())
  - при ошибке вернуть null
- getStatusEnum(): аналогично для Status
- getPriorityEnum(): аналогично для Priority

<a id="s4"></a>
## 4. Поля DTO

| Поле | Тип | Обязательное | Значение по умолчанию | Комментарий |
|---|---|---|---|---|
| name | String | Да | - | Имя клиента |
| email | String | Да | - | Email клиента |
| phone | String | Нет | - | Телефон клиента |
| message | String | Нет | - | Сообщение/комментарий клиента |
| courseType | String | Нет | - | Тип курса строкой (пример: BACKEND) |
| status | String | Нет | - | Статус заявки строкой (пример: PROCESSED) |
| priority | String | Нет | - | Приоритет заявки строкой (пример: MEDIUM) |
| source | String | Нет | - | Источник заявки |
| processedBy | String | Нет | - | Администратор, обработавший заявку (пример: admin@covenantcode.ru) |

Примечание по обязательности:
- name и email обязательны всегда (обновление предполагает, что эти поля в запросе присутствуют)
- остальные поля опциональные: можно обновлять частично

<a id="s5"></a>
## 5. Валидация полей

| Поле | Аннотации | Правило/ограничение |
|---|---|---|
| name | @NotBlank, @Size(min=2, max=50) | Не пустое, длина 2..50 |
| email | @NotBlank, @Email | Не пустое, формат email |
| phone | @Pattern(regexp="^\\+?[1-9]\\d{1,14}$") | Если заполнено, соответствует формату E.164 |
| message | @Size(max=1000) | Максимум 1000 символов |
| courseType | (без аннотаций) | Проверка допустимых значений через getCourseTypeEnum() |
| status | (без аннотаций) | Проверка допустимых значений через getStatusEnum() |
| priority | (без аннотаций) | Проверка допустимых значений через getPriorityEnum() |
| source | (без аннотаций) | Опционально |
| processedBy | (без аннотаций) | Опционально |

<a id="s6"></a>
## 6. Алгоритм работы (логика DTO)
1) Клиент (админка) отправляет JSON на обновление заявки
2) DTO принимает строки courseType/status/priority как есть
3) В сервисе вызываются методы:
   - dto.getCourseTypeEnum()
   - dto.getStatusEnum()
   - dto.getPriorityEnum()
4) Если значение было некорректным, соответствующий метод вернет null
5) Дальше сервис/контроллер решает, что делать:
   - либо игнорировать поле
   - либо вернуть 400 Bad Request (это будет частью отдельной задачи по обработке ошибок)

<a id="s7"></a>
## 7. Контракт входных данных (HTTP)
DTO используется как тело запроса для эндпоинта обновления (админский):
- HTTP Method: PUT
- URL: /api/v1/admin/clients/{id}
- Content-Type: application/json

Пример входного JSON (обновить несколько полей):
```json
    {
      "name": "Иван",
      "email": "ivan@example.com",
      "phone": "+79161234567",
      "message": "Обновленный комментарий",
      "courseType": "BACKEND",
      "status": "PROCESSED",
      "priority": "MEDIUM",
      "source": "Лендинг",
      "processedBy": "admin@covenantcode.ru"
    }
````

Пример входного JSON (обновить только обязательные поля):
```json
    {
      "name": "Иван",
      "email": "ivan@example.com"
    }
```

<a id="s8"></a>
## 8. Примеры
Пример 1. Корректный статус
- Дано: status = "done"
- Результат: getStatusEnum() возвращает Status.DONE

Пример 2. Некорректный приоритет
- Дано: priority = "URGENT"
- Результат: getPriorityEnum() возвращает null

<a id="s9"></a>
## 9. Частые ошибки
- Добавили Swagger-аннотации (в этом спринте нельзя)
- Добавили кастомные аннотации (ValidName/ValidEnum и т.п.) — запрещено
- Сделали courseType/status/priority типами enum вместо String (по заданию нужно String + методы-конвертеры)
- Методы get...Enum() бросают исключение вместо возврата null
- Забыли, что name и email обязательны: убрали @NotBlank или @Email

<a id="s10"></a>
## 10. Критерии приемки (Definition of Done)
- Файл ClientsUpdateRqDto.java создан в пакете ru.covenant.code.landing.dto.client.request
- В классе есть поля: name, email, phone, message, courseType, status, priority, source, processedBy
- На name и email стоят @NotBlank; на name стоит @Size(min=2, max=50); на email стоит @Email
- На phone стоит @Pattern(regexp="^\\+?[1-9]\\d{1,14}$")
- На message стоит @Size(max=1000)
- Нет Swagger-аннотаций и нет кастомных валидаторов
- Реализованы методы getCourseTypeEnum(), getStatusEnum(), getPriorityEnum() (enum или null, без исключений наружу)
- Проект компилируется без ошибок

