# **Docker окружение для Битрикс24 и БУС.**

Состоит из контейнеров:

- Nginx
- Php-Apache
- Mysql
- Push&Pull
- Redis
- Mailhog (для локальной разработки)

Для Буса нужно убрать Redis и Push&Pull в docker-compose.yaml.

Схема работы для поднятия локально:
- На своей машине hosts прописать 127.0.0.1 bitrixdocker.local
- Скопировать .env.example в .env.
- Установить переменные
- Создать папку src и загрузить туда bitrixsetup.php
- Выполнить docker compose -f docker-compose.dev.yaml up -d
- Перейти по https://bitrixdocker.local
- Установить Битрикс используя указанную бд в env
- В настройках push&pull выбрать последнюю версию и изменить "Путь для публикации команд" на "http://nginx:8895/bitrix/pub/"