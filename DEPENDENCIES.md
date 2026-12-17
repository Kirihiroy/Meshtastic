# Зависимости Android-клиента

Состав приложения задают [конфигурация модуля](app/build.gradle.kts) и [каталог версий](gradle/libs.versions.toml). Подключённые библиотеки и их назначение перечислены ниже.

| Компонент | Назначение |
| --- | --- |
| AndroidX, Material Components, ConstraintLayout | Экраны приложения, навигация между фрагментами и элементы интерфейса |
| Lifecycle, LiveData | Обновление интерфейса при изменении состояния подключения, узлов и сообщений |
| RecyclerView | Списки узлов и сообщений |
| Protobuf Gradle Plugin 0.9.4, protoc и protobuf-javalite 3.25.1 | Генерация Java-классов и обработка пакетов Meshtastic |
| JUnit, AndroidX Test, Espresso | Локальные и инструментальные тесты |

## Протокол

Описание пакетов находится в [app/src/main/proto/meshtastic](app/src/main/proto/meshtastic). Gradle запускает protoc с параметром `lite` для Java. Сгенерированные файлы не требуют ручного редактирования.

## Карта, координаты и хранение данных

- Для карты подключён MapLibre 10.2.0. Состояние экрана описано в [списке функций](docs/FEATURES.md).
- Для координат [LocationHelper](app/src/main/java/com/example/meshtastic/util/LocationHelper.java) использует Android LocationManager. В сборке также есть Google Play Services Location 21.0.1.
- В сборку включены Room 2.6.1 и процессор аннотаций. Хранилище сообщений на Room пока не реализовано.

## Разрешения

[Манифест приложения](app/src/main/AndroidManifest.xml) содержит разрешения для Bluetooth, геолокации и доступа к сети. Для сканирования BLE указан флаг `neverForLocation`.
