# Михаил Ражин

**Data Engineer · AI-автоматизация**

📍 Москва

Разрабатываю AI-сервисы и Telegram-ботов. Автоматизирую сбор и обработку данных, строю витрины для аналитики. Пишу автотесты для проверки качества данных и результатов работы AI.

### Контакты

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mikhail-razhin)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/mikhailrazhin)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/RazhinMS)
[![CV](https://img.shields.io/badge/CV-PDF-red?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://github.com/onejetpilot/onejetpilot/blob/main/Mikhail-Razhin-AI-Automation.pdf)



### Стек

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat-square&logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)


## Проекты

### JobScout AI — поиск вакансий и анализ резюме
[Репозиторий проекта](https://github.com/onejetpilot/JobScout-AI)

> Локальное приложение для поиска работы. Собирает вакансии HeadHunter, сравнивает их с несколькими резюме и помогает отслеживать отклики.

- **Сбор данных.** Playwright загружает выдачу по заданным запросам. Приложение отсеивает дубли, отслеживает повторные публикации и сверяет количество собранных вакансий с выдачей HH.
- **Оценка резюме.** Для каждой вакансии система сопоставляет требования с навыками и опытом кандидата. Локальная модель через Ollama уточняет оценки по отдельным критериям.
- **Аналитика.** Веб-интерфейс показывает востребованные навыки и распределение зарплат по направлениям, динамику поступления вакансий и этапы откликов.
- **Стек** · Python · FastAPI · PostgreSQL · SQLAlchemy · Playwright · Ollama · Docker Compose

<details>
<summary>Посмотреть интерфейс JobScout AI</summary>

![Таблица вакансий с фильтрами и статусами](./jobscout.png)

*Все вакансии и компании на скриншоте вымышлены.*
</details>

### Cutora AI — автоматический монтаж разговорных видео
[Репозиторий проекта](https://github.com/onejetpilot/cutora-ai)

> Видео можно отправить Telegram-боту, продолжить монтаж в Mini App и экспортировать готовый ролик с субтитрами в MP4.

- **Монтаж.** Cutora локально распознаёт речь и сокращает паузы, оставляя запас времени по краям слов. После склеек пересчитывает таймкоды субтитров.
- **Ручная правка.** В сохранённом плане монтажа можно восстановить вырезанный фрагмент или исправить текст без повторного распознавания речи.
- **Стек** · Python · Faster-Whisper · FFmpeg · Telegram Bot · Telegram Mini App

### Infra — локальный стенд для инженерии данных
[Репозиторий проекта](https://github.com/onejetpilot/infra)

> Учебная среда для работы с распределёнными хранилищами, пакетной и потоковой обработкой данных. Сервисы запускаются в Docker Compose и доступны из JupyterLab.

- **Хранение и обработка.** Данные хранятся в HDFS. Hive даёт доступ к ним через SQL, а Spark распределяет вычисления между двумя рабочими узлами.
- **Потоковые задачи.** Airflow по расписанию запускает отправку и чтение сообщений в Kafka.
- **Развёртывание.** Скрипты PowerShell настраивают стенд, загружают учебные данные и проверяют работу сервисов.
- **Стек** · Docker Compose · Hadoop · Hive · Spark · Greenplum / Cloudberry · ClickHouse · Kafka · Airflow · PostgreSQL · JupyterLab

### Data Engineer Interview Bot с аналитическим event pipeline
https://github.com/onejetpilot/de-bot

> Telegram-бот для подготовки к DE-собеседованиям с отдельным аналитическим пайплайном событий

- **Пайплайн:** сбор событий бота, запись raw events в PostgreSQL, инкрементальная загрузка в ClickHouse через Airflow DAG
- **Архитектура:** Telegram/API → PostgreSQL → Airflow ETL → ClickHouse, batch processing с watermark-контролем и защитой от повторной обработки
- **Хранилища:** SQLite для состояния бота и истории интервью, PostgreSQL для raw event storage, ClickHouse для аналитического слоя
- **Инфраструктура:** Docker Compose, PostgreSQL, ClickHouse, Airflow Webserver/Scheduler, FastAPI-сервис
- **Аналитика:** raw/enriched таблицы событий, подготовка данных для анализа активности пользователей, тем, качества ответов и времени реакции
- **Стек:** Python · SQL · PostgreSQL · ClickHouse · Apache Airflow · Docker Compose · FastAPI · SQLite

### Airflow ETL-пайплайн построения Sales DWH в PostgreSQL
https://github.com/onejetpilot/airflow-sales-dwh

> ETL-проект для генерации, загрузки и трансформации данных о продажах в PostgreSQL с оркестрацией через Apache Airflow

- **Пайплайн:** генерация raw-данных в CSV/JSON/XML, загрузка в staging-таблицы PostgreSQL, построение core-слоя и аналитических marts
- **Архитектура:** layered DWH pipeline (raw → staging → core → marts), orchestration через Airflow DAG, последовательные task dependencies и контроль max_active_runs
- **Инфраструктура:** PostgreSQL и Apache Airflow в Docker Compose, Airflow UI, подключение к БД через Airflow Connection, volume mounts для DAGs, SQL, scripts и data
- **Аналитика:** витрины mart_daily_sales, mart_customer_ltv, mart_product_performance, проверки качества данных и SQL-запросы с агрегациями, CTE и оконными функциями
- **Стек:** Python · Pandas · Apache Airflow · PostgreSQL · SQLAlchemy · Docker Compose · SQL

### ETL-пайплайн загрузки валютных курсов из API в PostgreSQL  
https://github.com/onejetpilot/api-to-postgres-etl

> ETL-проект для загрузки исторических валютных курсов из публичного REST API в PostgreSQL

- **Пайплайн:** extraction JSON-данных из внешнего API, очистка и нормализация данных через Pandas, загрузка в staging/core таблицы PostgreSQL  
- **Архитектура:** modular ETL pipeline (extract → transform → load), дедупликация данных, upsert через `ON CONFLICT DO UPDATE`  
- **Инфраструктура:** PostgreSQL в Docker Compose, локальный orchestration через Python entrypoint, конфигурация через environment variables  
- **Аналитика:** аналитические SQL-запросы с CTE, оконными функциями (`LAG`), агрегациями и расчетом дневной динамики валютных курсов  
- **Стек:** Python · Pandas · PostgreSQL · SQLAlchemy · Docker · SQL · REST API
