# Лабораторная работа №10: Управление секретами в контейнерах

Artiom Rojcov I-2402

---

## Цель

Познакомиться с методами управления секретами в контейнерах.

## Задание

Создать многосервисное приложение, в котором секреты (пароли, логины) передаются через Docker Secrets, а не хранятся в открытом виде.

---

## Выполнение

Скопировал содержимое `containers08` в `containers10` и доработал проект.

### Переход с SQLite на MySQL

Обновил класс `Database` — теперь конструктор принимает DSN, логин и пароль:
```php
public function __construct(string $dsn, string $username, string $password)
```

В `config.php` добавил чтение параметров из переменных окружения:
```php
$config['db']['host'] = getenv('MYSQL_HOST');
$config['db']['database'] = getenv('MYSQL_DATABASE');
$config['db']['username'] = getenv('MYSQL_USER');
$config['db']['password'] = getenv('MYSQL_PASSWORD');
```

В `Dockerfile` заменил `pdo_sqlite` на `pdo_mysql`.

Запустил приложение через `docker-compose up -d` и проверил работу сайта на `http://localhost`.

### Добавление секретов

Создал папку `secrets/` с тремя файлами:
- `root_secret` — пароль root для MariaDB
- `user` — имя пользователя БД
- `secret` — пароль пользователя БД

В `docker-compose.yaml` добавил секцию `secrets` и подключил файлы. Для сервиса `database` заменил переменные окружения на `_FILE`-варианты:
```yaml
environment:
  MYSQL_ROOT_PASSWORD_FILE: /run/secrets/root_secret
  MYSQL_USER_FILE: /run/secrets/user
  MYSQL_PASSWORD_FILE: /run/secrets/secret
```

В `config.php` обновил чтение логина и пароля — теперь они читаются из файлов секретов:
```php
$config['db']['username'] = file_get_contents('/run/secrets/user');
$config['db']['password'] = file_get_contents('/run/secrets/secret');
```

### Проверка безопасности

```bash
docker scout quickview containers10-backend
```

Команда показывает уязвимости в образе и даёт рекомендации по их устранению.

---

## Ответы на вопросы

**Почему плохо передавать секреты в образ при сборке?**  
Образ можно скачать, и все секреты окажутся в открытом доступе. Даже если удалить их в следующем слое — они всё равно остаются в истории слоёв.

**Как безопасно управлять секретами в контейнерах?**  
Через Docker Secrets (файлы монтируются в `/run/secrets/` только внутри контейнера), переменные окружения из внешних хранилищ (Vault, AWS Secrets Manager), или `_FILE`-переменные для официальных образов.

**Как использовать Docker Secrets?**  
Создать файл с секретом, прописать его в секции `secrets` в `docker-compose.yaml`, подключить к нужному сервису через `secrets:` — и Docker смонтирует его в `/run/secrets/<имя>` внутри контейнера. Приложение читает файл, а не переменную окружения.

---

## Выводы

Научился передавать чувствительные данные в контейнеры через Docker Secrets вместо переменных окружения.

---

## Источники

1. Документация Docker Secrets — https://docs.docker.com/engine/swarm/secrets/
2. Docker Scout — https://docs.docker.com/scout/
3. MariaDB Docker образ — https://hub.docker.com/_/mariadb
