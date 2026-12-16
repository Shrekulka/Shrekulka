# Роман (Shrekulka): Python-разработчик

[English](README.md) · **Русский** · [Українська](README_UKR.md)

Python-разработчик из Днепра, Украина, работаю удаленно. Создаю бэкенд-сервисы, Telegram-боты, data pipelines, автоматизацию и инструменты на базе LLM. Около двух лет фриланс-проектов и восемь месяцев в dZENcode (2024–2025).

**Контакты:** [@Rurikovich_q](https://t.me/Rurikovich_q) · [LinkedIn](https://www.linkedin.com/in/roman-shtefanesa-83874440b/)

## Содержание

- [С чего начать](#с-чего-начать)
- [Избранные проекты](#избранные-проекты)
- [Стек технологий](#стек-технологий)
- [Прикладные проекты](#прикладные-проекты)
- [Учебные проекты](#учебные-проекты)
- [Репозитории](#репозитории)
- [Структура репозитория](#структура-репозитория)

## С чего начать

| Если вы ищете | Начните здесь | Также смотрите |
| --- | --- | --- |
| Python backend / Python engineer | [order-management-service](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service), [task_manager](https://github.com/Shrekulka/tasks/tree/HEAD/task_manager) | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) |
| Telegram-боты | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot), [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | [auto_ria_tracker](https://github.com/Shrekulka/tasks/tree/HEAD/auto_ria_tracker) |
| AI / LLM инженер | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) (RAG), [llm_langchain_portfolio](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/ai/llm_langchain_portfolio) | [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) |
| Data analyst / data scientist | [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) (статистика, валидация) | [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) |
| RPA / автоматизация | [SamsungPriceAutomation](https://github.com/Shrekulka/tasks/tree/HEAD/rpa/SamsungPriceAutomation) | [teremok_parser_task](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/teremok_parser_task) |
| DevOps / системное администрирование (junior) | [order-management-service](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/docker-compose.yml), [task_manager](https://github.com/Shrekulka/tasks/blob/HEAD/task_manager/docker-compose.prod.yml): Docker Compose для dev и prod | [dns_proxy_blacklist](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/dns_proxy_blacklist), [net_port_scanner](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/net_port_scanner) |
| QA automation / test engineer | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) (юнит и интеграционные тесты, заглушки для Telegram и LLM) | [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) (офлайн-набор тестов) |
| Data engineer / ETL | [teremok_parser_task](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/teremok_parser_task) (дедупликация, валидация, экспорт), [email_sorter_pro](https://github.com/Shrekulka/tasks/tree/HEAD/email_sorter_pro) | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) (ингестия документов) |
| Junior full-stack | [task_manager](https://github.com/Shrekulka/tasks/tree/HEAD/task_manager) (Django + HTMX) | [order-management-service](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service) (TypeScript-форма) |
| C / C++ и системное программирование | [Проекты на C](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c): модули ядра, сокеты, обратный прокси | [Проекты на C++](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B) |

## Избранные проекты

| Проект | Что делает | Стек | Подтверждение |
| --- | --- | --- | --- |
| [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) | Тестовое задание: поиск скоординированной активности в соцсетях. Конфигурируемый пайплайн со статистическими нулевыми моделями, графовым анализом и LLM-классификацией. | pandas, NetworkX, scikit-learn, OpenRouter LLM | 72 теста pytest, проверки нулевой модели, jackknife, валидация разметки, PDF-отчет |
| [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) | Каталог, дашборд и сравнение AI-сайтов на базе API freeserp.ai | Django, OpenRouter (опционально) | 90 офлайн-тестов, план сайта, описание AI-пайплайна |
| [Figma Style Transfer](https://github.com/Shrekulka/tasks/tree/HEAD/python_style_extractor) | Переносит визуальный язык одного макета Figma на верстку другого и рендерит HTML/CSS | Python, Figma API, Playwright | 32 регрессионных теста, `qa_report.json` как release gate |
| [Lisovi porady](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) | Telegram RAG-бот, отвечающий по загруженным документам (pdf, docx, txt) | aiogram 3, PostgreSQL + pgvector, OpenRouter, Docker | юнит и интеграционные тесты, скрипт оценки поиска, E2E скриншоты |
| [SamsungPriceAutomation](https://github.com/Shrekulka/tasks/tree/HEAD/rpa/SamsungPriceAutomation) | UiPath-решение, собирающее цены на Samsung из трех магазинов и сравнивающее их | UiPath Studio, Python (верификация) | протокол тестирования, лог запуска, чекер ожидаемых результатов |
| [Order management](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service) | Модуль заказов для ERP K2: REST API для клиентов, товаров и заказов | Django REST Framework, TypeScript, Docker | Swagger/ReDoc, pytest |
| [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | Telegram-бот-кошелёк для Solana (Devnet/Testnet) | aiogram, Solana RPC, Docker | демо-GIF в репозитории |

Мало времени? Откройте [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) и [Lisovi porady](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot): у обоих есть скриншоты, тесты и инструкции по настройке.

## Стек технологий

| Область | Инструменты |
| --- | --- |
| Backend | Python, FastAPI, Django / DRF, aiogram 3 |
| Хранение данных | PostgreSQL (pgvector), SQLite, Redis, SQLAlchemy 2.0 + Alembic |
| Парсинг и автоматизация | Requests + BeautifulSoup, Selenium, Playwright, Scrapy, UiPath |
| AI и LLM | OpenRouter, OpenAI API, LangChain / LangGraph, RAG |
| Анализ данных | pandas, NumPy, SciPy, scikit-learn, NetworkX |
| Инфраструктура и тестирование | Docker / Compose, Nginx, pytest, Git, Linux |
| Системное программирование | C, C++, сокеты, модули ядра Linux |

## Прикладные проекты

Клиентская работа, оплачиваемые тестовые задания и личные инструменты. Все они находятся в репозитории [tasks](https://github.com/Shrekulka/tasks).

### Data Science и аналитика

<details>
<summary>1 проект: статистический анализ, графовая кластеризация, валидация LLM</summary>

| Проект | Что делает |
| --- | --- |
| [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) | Конфигурируемый пайплайн: детекторы, граф схожести, нулевая модель, метки LLM, валидация |

</details>

### AI и LLM

<details>
<summary>4 проекта: RAG, перенос дизайна, анализ профилей</summary>

| Проект | Что делает |
| --- | --- |
| [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) | Django-приложение на API freeserp.ai: каталог с фильтрами, дашборд, сравнение 2–3 сайтов, опциональный AI-вердикт |
| [Lisovi porady](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) | Telegram RAG-бот на PostgreSQL + pgvector с бесплатными моделями OpenRouter |
| [Figma Style Transfer](https://github.com/Shrekulka/tasks/tree/HEAD/python_style_extractor) | Извлекает два файла Figma, переносит палитру, типографику и тени, рендерит адаптивную страницу, проверяет результат на трех вьюпортах |
| [date_assistant](https://github.com/Shrekulka/tasks/tree/HEAD/date_assistant) | Профиль Instagram → интересы → рекомендация сериала → проверка доступности в Watchmode; по умолчанию бесплатные модели OpenRouter, опционально Claude, OpenAI и DeepSeek; mock-режимы и офлайн-тесты |

</details>

### Веб-бэкенд

<details>
<summary>2 проекта: DRF API для модуля ERP, таск-борд на Django + HTMX</summary>

| Проект | Что делает |
| --- | --- |
| [order-management-service](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service) | Клиенты, товары и заказы для ERP K2: DRF сериализаторы, Swagger/ReDoc, pytest, Docker |
| [task_manager](https://github.com/Shrekulka/tasks/tree/HEAD/task_manager) | Таск-борд на Django + HTMX с конфигурациями для разработки и продакшена (Nginx, PostgreSQL) |

</details>

### Telegram-боты

<details>
<summary>2 проекта, плюс коллекция на aiogram в учебном репозитории</summary>

| Проект | Что делает |
| --- | --- |
| [auto_ria_tracker](https://github.com/Shrekulka/tasks/tree/HEAD/auto_ria_tracker) | Проверяет объявления AUTO.RIA по расписанию, сравнивает с локальной базой SQLite и отправляет оповещения через aiogram 3 |
| [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | Отдельный репозиторий: бот-кошелёк для Solana |

Больше ботов: [примеры на aiogram 2 и 3](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/bots).

</details>

### Парсинг и данные

<details>
<summary>4 проекта: парсеры с валидацией, экспорт в CSV / JSON / Excel</summary>

| Проект | Что делает |
| --- | --- |
| [teremok_parser_task](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/teremok_parser_task) | Оплачиваемое тестовое задание: 200 последних объявлений в 5 категориях, две стратегии отбора, двухуровневая дедупликация, валидация перед экспортом |
| [braincomua_project](https://github.com/Shrekulka/tasks/tree/HEAD/braincomua_project) | Один каталог товаров, спарсенный тремя способами (Requests, Selenium, Playwright) и сохраненный через модели Django |
| [artikul_price_tracker](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/artikul_price_tracker) | Selenium-трекер цен для Foxtrot и Rozetka (Wildberries опционально): на входе артикулы или ссылки, на выходе отчёт Excel и история в CSV |
| [email_sorter_pro](https://github.com/Shrekulka/tasks/tree/HEAD/email_sorter_pro) | Сортирует большие списки email по стране домена; потоковый дизайн для файлов до 200 ГБ |

</details>

### Автоматизация

<details>
<summary>2 проекта: RPA, массовая рассылка</summary>

| Проект | Что делает |
| --- | --- |
| [SamsungPriceAutomation](https://github.com/Shrekulka/tasks/tree/HEAD/rpa/SamsungPriceAutomation) | UiPath: парсинг трех магазинов, сравнение цен, результаты в Excel, протокол тестирования |
| [email_blast](https://github.com/Shrekulka/tasks/tree/HEAD/email_blast) | Отправляет персонализированные рассылки из CSV-файлов и логирует каждую доставку |

</details>

### DevOps и системные задачи

<details>
<summary>Docker-окружения, сетевые инструменты, внутренности Linux</summary>

| Область | Подтверждение |
| --- | --- |
| Контейнеры, dev и prod | [order-management-service](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/docker-compose.yml) (Compose base + [override](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/docker-compose.override.yml), [prod entrypoint](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/entrypoint.prod.sh)), [task_manager](https://github.com/Shrekulka/tasks/blob/HEAD/task_manager/docker-compose.prod.yml) ([dev](https://github.com/Shrekulka/tasks/blob/HEAD/task_manager/docker-compose.dev.yml)), [forest_advice_bot](https://github.com/Shrekulka/tasks/blob/HEAD/forest_advice_bot/docker-compose.yml) (запуск и health check на [скриншоте](https://github.com/Shrekulka/tasks/blob/HEAD/forest_advice_bot/docs/screenshots/03-docker-startup-and-health.png)), [email_sorter_pro](https://github.com/Shrekulka/tasks/blob/HEAD/email_sorter_pro/Dockerfile), [solana-webwallet](https://github.com/Shrekulka/solana-webwallet/blob/HEAD/compose/docker-compose.yml) |
| Сервер приложений | [Конфигурация Gunicorn](https://github.com/Shrekulka/tasks/blob/HEAD/airadar/gunicorn.conf.py) в AI Radar |
| Сеть | [DNS-прокси с blacklist](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/dns_proxy_blacklist), [асинхронный TCP-сканер портов](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/net_port_scanner), [клон netcat, сканер, TCP-прокси](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/black_hat_python), [обратный SOCKS5-прокси на C](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/network_programming/reverse_socks5_proxy) |
| Внутренности Linux | [модули ядра](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/Linux_kernel_modules), [эмулятор диска FAT32](https://github.com/Shrekulka/tasks/tree/HEAD/fat32_disk_emulation) |

</details>

## Учебные проекты

Упражнения и учебные проекты находятся в репозитории [educationalProjects](https://github.com/Shrekulka/educationalProjects). Каждая папка ниже ведет на раздел с собственными проектами.

### Мелкие утилиты

<details>
<summary>3 небольшие консольные программы</summary>

| Проект | Что делает |
| --- | --- |
| [numeric_data_file_analyzer](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/console_utilities/numeric_data_file_analyzer) | Min, max, медиана и среднее для больших файлов с целыми числами, самые длинные возрастающие и убывающие последовательности |
| [guess_the_card_game](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/console_utilities/guess_the_card_game) | Консольная игра по угадыванию карт |
| [human_body_mass_index](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/console_utilities/human_body_mass_index) | Калькулятор ИМТ с категориями ВОЗ |

</details>

### C: системное и сетевое программирование

<details>
<summary>Модули ядра, системные вызовы UNIX, сокеты, упражнения K&R</summary>

| Папка | Содержимое |
| --- | --- |
| [Linux_kernel_modules](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/Linux_kernel_modules) | Загружаемые модули: параметры, символьные устройства, ioctl, /proc, sysfs |
| [UNIX system programming](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/UNIX_Professionalnoe_programmirovanie_3-e_izd_2018) | Упражнения из книги APUE, включая кастомный `ls` на `opendir()` / `readdir()` |
| [network_programming](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/network_programming) | `getaddrinfo` (IPv4/IPv6), обратный SOCKS5 прокси, TCP сервер времени и клиенты из книги UNP |
| [K&R exercises](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/solutions_to_C_book_Exercises_Kernighan_Ritchie_3rd_Edition) | Решения для главы 1 |

</details>

### C++: алгоритмы и объектно-ориентированное программирование

<details>
<summary>TCP клиент и сервер, сортировки, контейнеры, паттерны проектирования, динамическое программирование</summary>

| Папка | Содержимое |
| --- | --- |
| [TCPCommunication](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/TCPCommunication) | Клиент и сервер на BSD сокетах |
| [algorithms](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/algorithms) | Пузырьковая, вставочная и быстрая сортировки, итераторы STL |
| [class](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/class) | Связанный список, строка, матрица, стек, правило трех, паттерны Decorator и Strategy |
| [dynamic_programming](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/dynamic_programming) | Подсчет путей в DAG, максимальный путь в треугольнике чисел |
| [lafore_task](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/lafore_task) | Упражнения из книги Р. Лафоре: перегрузка операторов, виртуальные функции |
| [arrays, struct, tasks](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B) | Динамические массивы, очереди, небольшие алгоритмические задачи |

</details>

### Python: по темам

<details>
<summary>AI, API, боты, веб-фреймворки, парсинг, безопасность, обработка данных</summary>

| Тема | Папки |
| --- | --- |
| AI и LLM | [ai](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/ai) (включает llm_langchain_portfolio) |
| API и интеграции | [api](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/api), [ip](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/ip) |
| Telegram-боты | [bots](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/bots): aiogram 2 и 3, FSM, middleware, inline-клавиатуры, SQLite |
| Веб-фреймворки | [django](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/django), [fast_api](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/fast_api), [flask](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/flask), [grpc](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/grpc) |
| Парсинг | [scraper](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/scraper): Requests, Selenium, Scrapy, Instaloader |
| Данные и файлы | [BD](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/BD) (SQLite), [spreadsheets](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/spreadsheets), [CSV_JSON_text_file_formats](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/CSV_JSON_text_file_formats), [text](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/text) |
| Безопасность и сети | [black_hat_python](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/black_hat_python), [encrypt_and_decrypt](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/encrypt_and_decrypt), [web](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web) (DNS прокси, сканер портов) |
| Медиа | [audio_and_text](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/audio_and_text), [photo](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/photo), [video_generation](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/video_generation), [pyplot_graphics](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/pyplot_graphics) |
| Криптовалюты | [crypto_world](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/crypto_world): арбитражный бот, трейдер YoBit |
| Основы языка | [class](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/class) |

</details>

В некоторых учебных папках до сих пор нет своих README; список отслеживается в [issue](https://github.com/Shrekulka/educationalProjects/issues/1).

## Репозитории

| Репозиторий | Содержимое |
| --- | --- |
| [tasks](https://github.com/Shrekulka/tasks) | клиентские проекты, тестовые задания, личные инструменты |
| [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | бот-кошелек для Solana |
| [educationalProjects](https://github.com/Shrekulka/educationalProjects) | учебные проекты на C, C++ и Python |

## Структура репозитория

<details>
<summary>Показать верхнеуровневые папки каждого репозитория</summary>

```bash
📁 tasks/                           # Клиентские, тестовые и прикладные проекты
│
├── 📁 airadar/                     # Django-каталог AI-сайтов (API freeserp.ai)
├── 📁 auto_ria_tracker/            # Telegram-уведомления по объявлениям AUTO.RIA
├── 📁 braincomua_project/          # Парсинг каталога: Requests, Selenium, Playwright
├── 📁 date_assistant/              # Профиль Instagram → рекомендация сериала
├── 📁 email_blast/                 # Персонализированные рассылки из CSV
├── 📁 email_sorter_pro/            # Сортировка списков e-mail по стране домена
├── 📁 fat32_disk_emulation/        # Эмулятор образа диска FAT32
├── 📁 forest_advice_bot/           # Telegram RAG-бот (PostgreSQL + pgvector)
├── 📁 order-management-service/    # DRF API клиентов, товаров и заказов
├── 📁 python_style_extractor/      # Перенос стиля между макетами Figma
├── 📁 rpa/SamsungPriceAutomation/  # UiPath: сравнение цен трёх магазинов
├── 📁 scraper/                     # Парсеры и трекеры цен
├── 📁 task_manager/                # Таск-борд на Django + HTMX
└── 📁 trementum_cib_analysis/      # Анализ постов в соцсетях (CIB)

📁 educationalProjects/             # Учебные проекты
│
├── 📁 c/                           # Системное и сетевое программирование
├── 📁 c++/                         # Алгоритмы и ООП
└── 📁 python/                      # Python по темам
    ├── 📁 ai/                      # AI и API
    ├── 📁 bots/                    # Telegram-боты
    ├── 📁 console_utilities/       # Небольшие консольные программы
    └── ...                        # Другие темы

📁 solana-webwallet/                # Бот-кошелёк Solana