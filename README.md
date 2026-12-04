# Домашнее задание к занятию 11 «TeamCity»

## Выполненные этапы

1. **Подготовка инфраструктуры:**
   * Развёрнуты `teamcity-server`, `teamcity-agent` и репозиторий артефактов `Sonatype Nexus 3`.
   * Агент авторизован в TeamCity и подключён к серверу.
   * В Nexus настроены Maven-репозитории (`maven-releases`, `maven-snapshots`, `maven-central`).

2. **Настройка проекта и условной сборки:**
   * Создан проект на основе форка репозитория [example-teamcity](https://github.com/kotoss333-png/example-teamcity).
   * В раздел **Maven Settings** проекта загружен `settings.xml` с учётными данными для подключения к Nexus.
   * В `pom.xml` обновлён адрес репозитория в `<distributionManagement>` на инстанс Nexus.
   * Настроены условные шаги сборки:
     * Для ветки `master` выполняется `mvn clean deploy` (с публикацией артефакта в Nexus).
     * Для остальных веток выполняется `mvn clean test`.

3. **Миграция конфигурации и разработка новой функциональности:**
   * Конфигурация сборки мигрирована в репозиторий в папку `.teamcity`.
   * Создана ветка `feature/add_reply`, в класс `Welcomer` добавлен метод `sayHunterReply()`, возвращающий реплику со словом `hunter`, и дополнен юнит-тест `welcomerSaysHunter()`.
   * Изменения проверены автоматической сборкой в TeamCity и влиты в `master` через Merge.
   * В конфигурацию добавлено сохранение артефактов сборки (`target/*.jar`), проведена повторная сборка `master` — артефакт `plaindoll-0.0.2.jar` успешно собран и доступен в TeamCity и Nexus.

## Скриншоты выполнения

### 1. Авторизованный агент и успешные сборки (`feature/add_reply` и `master`)
![Успешные сборки в TeamCity](./1.png)

### 2. Собранный артефакт `plaindoll-0.0.2.jar` во вкладке Artifacts в TeamCity
![Артефакты сборки в TeamCity](./2.png)

### 3. Опубликованный артефакт в репозитории `maven-releases` в Nexus
![Артефакт в Nexus](./3.png)
