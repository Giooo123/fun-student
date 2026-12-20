# Fun Student

Веб-приложение для управления студентами и пользователями. Стек — Java 21, Spring Boot 4, PostgreSQL, Spring Security и JWT.

## Запуск через Docker

Из папки с compose.yaml выполните команду

```bash
docker compose up --build
```

Откройте [приложение](http://localhost:8080) или [Swagger UI](http://localhost:8080/swagger-ui/index.html).
PostgreSQL запускается в отдельном контейнере. Данные хранятся в томе student_data и сохраняются после `docker compose down`.

| Логин | Пароль | Доступ |
| --- | --- | --- |
| admin@example.com | admin | Просмотр и изменение студентов |
| teacher@example.com | teacher | Просмотр студентов |
| superadmin@example.com | superAdmin | Управление пользователями |

Демоаккаунты и стандартный JWT_SECRET предназначены для локального запуска. Настройки можно изменить в файле .env по образцу .env.example. В Docker адрес базы задан в compose.yaml. Отключение DEMO_DATA_ENABLED не удаляет уже созданные записи.

## Проверка API в Swagger

1. Откройте POST /api/v1/auth/login и нажмите **Try it out**.
2. Вставьте JSON и нажмите **Execute**.

```json
{"email":"admin@example.com","password":"admin"}
```

3. Скопируйте значение поля token без кавычек, нажмите **Authorize** и вставьте токен без префикса Bearer.
4. Выполните GET /api/v1/student. В ответе появится список студентов.

## Тесты

При установленном JDK 21 выполните `./mvnw test` (в Windows — `mvnw.cmd test`).
JUnit и Mockito проверяют сервисы. Интеграционные тесты запускают приложение с H2 в памяти, применяют миграцию и проверяют Swagger, вход по JWT и права доступа. Рабочая база не используется.

## Логи

`docker compose logs -f app` показывает запуск, миграции и операции со студентами и пользователями. При локальном запуске сообщения SLF4J выводятся в терминал.

## Запуск без Docker

Нужны JDK 21 и запущенный PostgreSQL на localhost:5432 с утилитами psql, pg_isready и createdb. По умолчанию логин и пароль — postgres. При необходимости задайте переменные окружения DB_USER и DB_PASSWORD. Выполните `./run-local.sh`. Скрипт создаст students_db, если базы ещё нет.

## Миграции

Flyway при первом запуске на пустой базе выполняет `src/main/resources/db/migration/V1__init.sql`. Hibernate проверяет схему. Для следующих изменений добавляйте файлы V2__описание.sql, V3__описание.sql и далее. Уже выполненные миграции оставляйте без изменений.

Если в старой students_db таблицы создал Hibernate и истории Flyway ещё нет, сначала сделайте резервную копию и сравните схему с V1, включая последовательность students_seq с шагом 50. Если схема соответствует V1, один раз выполните

```bash
SPRING_FLYWAY_BASELINE_ON_MIGRATE=true ./run-local.sh
```

Flyway отметит версию 1 как исходную и пропустит V1. При расхождениях сначала приведите схему в соответствие или используйте отдельную базу Docker.
