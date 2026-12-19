# project-hibernateMax

Веб-приложение «RPG» с хранением игроков в базе данных через Hibernate — учебная задача JavaRush.

## Возможности

- панель игроков: `Player` с расой (`Race`) и профессией (`Profession`), CRUD с пагинацией и фильтрами
- два репозитория за интерфейсом `IPlayerRepository`:
  - `PlayerRepositoryMemory` — хранение в памяти;
  - `PlayerRepositoryDB` — MySQL через Hibernate;
- Spring Web MVC + Thymeleaf/JSP (`webapp`)
- инициализация схемы БД через `resources/init.sql`

## Стек

- Java, Maven (war)
- Spring (webmvc, orm), Hibernate, MySQL, Thymeleaf, Jackson

## Запуск

1. Настроить MySQL (схему создаёт `init.sql`).
2. `mvn package`, war развернуть в Tomcat (или запустить из IntelliJ IDEA с настроенным Tomcat).
