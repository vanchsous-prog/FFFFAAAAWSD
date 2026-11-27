# MasedHelper

Исходники клиентского Fabric-мода MasedHelper для Minecraft **1.21.11**.

## Структура проекта

```text
MasedHelper/
├── src/main/java/ru/masedhelper/
│   ├── Config.java
│   ├── Detector.java
│   ├── Llm7.java
│   ├── MasedHelper.java
│   ├── Punisher.java
│   └── RadialScreen.java
├── src/main/resources/
│   ├── fabric.mod.json
│   └── assets/masedhelper/lang/
│       ├── en_us.json
│       └── ru_ru.json
├── README.md
└── .gitignore
```

## Возможности, присутствующие в этих исходниках

- Режимы OFF / SUGGEST / AUTO и анализ чата по настраиваемым правилам.
- Команды модерации, очередь авто-действий и журнал.
- Выбор цели и история последних целей.
- Команды `/mh status`, `/mh queue`, `/mh rules`, `/mh lists`, `/mh history`, `/mh quick`, `/mh stats`, `/mh backup`.
- Поиск в журнале, настройка дедупликации, управление LLM7.
- Файла HUD и HUD-настроек в этом комплекте исходников нет.

## Важно о сборке

Файлы разложены по стандартным каталогам `src/main/java` и `src/main/resources`, поэтому GitHub будет показывать их как обычный исходный проект.

В исходном предоставленном архиве **не было** `build.gradle`, `settings.gradle`, Gradle Wrapper и точных версий зависимостей. Добавлена базовая структура Gradle и GitHub Actions для соответствия требуемой раскладке. Конфигурация сборки является шаблоном: перед сборкой нужно проверить совместимые версии Loom/Fabric API и добавить соответствующую зависимость Fabric API. Полного Gradle Wrapper (скриптов и JAR) в архиве нет. GitHub сможет хранить и отображать файлы, но для сборки `.jar` потребуется восстановить исходную конфигурацию Fabric Loom/Gradle и проверить компиляцию.

Исходники используют intermediary-имена Minecraft (`class_...`, `method_...`, `field_...`). При переносе в обычный проект с Yarn/Mojang mappings может потребоваться настройка маппингов или миграция имён.

## Загрузка на GitHub

1. Создай пустой репозиторий на GitHub.
2. Распакуй ZIP.
3. Открой папку `github_repo`.
4. Загрузи **содержимое** этой папки в корень репозитория (не сам ZIP и не папку-обёртку).
5. Нажми **Commit changes**.
