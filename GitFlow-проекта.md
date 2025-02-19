Самый распространенный и рекомендуемый вариант Git Flow:

# Основные ветки:

## main (или master)
* Стабильная версия продукта
* Защищена от прямых коммитов
* Точка релиза
* Всегда готова к деплою в production

## develop (или dev)
* Агрегирующая ветка для разработки
* Содержит код, прошедший проверку
* Источник для создания релизов

## Вспомогательные ветки:

### feature/*
* Новая функциональность
* Создается из: develop
* Мержится в: develop
* Имя: feature/название-функции

### release/*
* Подготовка релиза
* Создается из: develop
* Мержится в: develop и main
* Имя: release/версия

Назначение:
* Финальное тестирование
* Заморозка функционала
* Решения последних багов перед релизом

### hotfix/*
* Срочные исправления в production
* Создается из: main
* Мержится в: main и develop
* Имя: hotfix/номер-исправления

Назначение:
* Критические исправления
* Быстрый деплой изменений

### bugfix/*
(необязательно, зависит от команды)
* Исправление ошибок
* Создается из: develop
* Мержится в: develop


# Основной рабочий процесс:

## 1. Разработка новой функции:

* git checkout -b feature/myfeature develop
* `Кодирование `
* git checkout develop
* git merge --no-ff feature/myfeature

## 2. Создание релиза:

* git checkout -b release/1.0.0 develop
* `подготовка релиза`
* git checkout develop
* git merge --no-ff release/1.0.0
* git checkout main
* git merge --no-ff release/1.0.0

## 3. Срочное исправление:

* git checkout -b hotfix/1.0.1 main
* `исправление`
* git checkout main
* git merge --no-ff hotfix/1.0.1
* git checkout develop
* git merge --no-ff hotfix/1.0.1

# Рекомендации:

* Избегать прямых коммитов в main и develop
* Использовать protected branches для main и develop
* Применять code review для всех pull/merge request'ов
* Писать осмысленные commit messages
* При создании релиза не забыть обновить version number
* После завершения работы с ветками удалять их 
* Регулярно синхронизировать локальные копии веток с удаленными

![](https://i.pinimg.com/originals/fa/09/a1/fa09a11671a481a577ebeb0abba3e340.png)
![](https://avatars.dzeninfra.ru/get-zen_doc/271828/pub_6528f7e08365541c3910966a_6528f7ffc095b8411a88f219/scale_1200)