# Задача: Подключить MapStruct annotation processor (Maven)

<a id="toc"></a>
## Оглавление
- [1. Описание](#s1)
- [2. Что нужно сделать](#s2)
- [3. Требования](#s3)
- [4. Алгоритм выполнения](#s4)
- [5. Изменения в pom.xml (что должно появиться)](#s5)
- [6. Проверка результата (smoke test)](#s6)
- [7. Частые ошибки](#s7)
- [8. Критерии приемки (Definition of Done)](#s8)

<a id="s1"></a>
## 1. Описание
MapStruct — это библиотека, которая генерирует код мапперов (конвертеров) на этапе компиляции. Чтобы генерация работала, в проекте должен быть:
- dependency `org.mapstruct:mapstruct`
- annotation processor `org.mapstruct:mapstruct-processor`, подключенный в `maven-compiler-plugin`

Без annotation processor интерфейсы @Mapper будут компилироваться, но реализация (класс вида `...Impl`) не будет генерироваться.

<a id="s2"></a>
## 2. Что нужно сделать
Нужно обновить `pom.xml`, чтобы:
- был подключен MapStruct dependency
- был подключен MapStruct annotation processor в `maven-compiler-plugin` -> `annotationProcessorPaths`
- проект успешно собирался командой `mvn clean package`

<a id="s3"></a>
## 3. Требования
- В `pom.xml` есть dependency:
  - `org.mapstruct:mapstruct:1.5.5.Final`
- В `maven-compiler-plugin` в `annotationProcessorPaths` добавлен:
  - `org.mapstruct:mapstruct-processor:1.5.5.Final`
- Lombok processor не должен пропасть (он остается вместе с mapstruct-processor)
- Проект компилируется: `mvn clean package` проходит без ошибок

<a id="s4"></a>
## 4. Алгоритм выполнения
1) Откройте файл `pom.xml`
2) В блоке `<dependencies>` добавьте MapStruct dependency (или проверьте, что он уже есть)
3) В блоке `<build>` -> `<plugins>` найдите `maven-compiler-plugin`
4) Внутри `maven-compiler-plugin` добавьте `mapstruct-processor` в `annotationProcessorPaths`
5) Выполните сборку:
   - `mvn clean package`
6) Убедитесь, что сборка прошла успешно

<a id="s5"></a>
## 5. Изменения в pom.xml (что должно появиться)
Ниже приведены минимальные фрагменты, которые должны присутствовать в pom.xml (не обязательно рядом, главное чтобы были).

1) Dependency MapStruct (внутри `<dependencies>`):
```
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>1.5.5.Final</version>
    </dependency>
```

2) Annotation processor MapStruct (внутри `maven-compiler-plugin` -> `<annotationProcessorPaths>`):
```
    <path>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct-processor</artifactId>
        <version>1.5.5.Final</version>
    </path>
```

3) Lombok processor тоже должен быть в `annotationProcessorPaths` (рядом с MapStruct), например:
```
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.42</version>
    </path>
```

Важно:
- Версии должны совпадать с требованиями: MapStruct 1.5.5.Final
- `annotationProcessorPaths` — это именно часть `maven-compiler-plugin`, не `dependencies`

<a id="s6"></a>
## 6. Проверка результата (smoke test)
Минимальная проверка — сборка проекта:
- `mvn clean package`

Дополнительная (рекомендуемая) проверка:
1) Создать простой интерфейс маппера (позже будет отдельная задача, но как быстрый тест можно сделать временно):
   - `@Mapper(componentModel = "spring")`
2) После сборки проверить, что в `target/generated-sources/annotations` появился сгенерированный класс `...Impl`

Если не хотите создавать тестовый маппер — достаточно успешной сборки на этом этапе.

<a id="s7"></a>
## 7. Частые ошибки
- Добавили `mapstruct` dependency, но забыли `mapstruct-processor`
  - Симптом: реализации мапперов не генерируются
- Добавили `mapstruct-processor` не туда (в `dependencies`, а не в `annotationProcessorPaths`)
  - Симптом: генерации нет или работает нестабильно
- Удалили Lombok из `annotationProcessorPaths`
  - Симптом: ломается сборка (не генерируются getter/setter/constructor)
- Несовпадение версий `mapstruct` и `mapstruct-processor`
  - Симптом: странные ошибки компиляции

<a id="s8"></a>
## 8. Критерии приемки (Definition of Done)
- В `pom.xml` присутствует dependency `org.mapstruct:mapstruct:1.5.5.Final`
- В `maven-compiler-plugin` -> `annotationProcessorPaths` присутствует `org.mapstruct:mapstruct-processor:1.5.5.Final`
- Lombok processor также присутствует в `annotationProcessorPaths`
- `mvn clean package` выполняется без ошибок