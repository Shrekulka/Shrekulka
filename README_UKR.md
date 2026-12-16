# Роман (Shrekulka): Python-розробник

[English](README.md) · [Русский](README_RUS.md) · **Українська**

Python-розробник з Дніпра, Україна, працюю віддалено. Створюю бекенд-сервіси, Telegram-боти, data pipelines, автоматизацію та інструменти на базі LLM. Близько двох років фриланс-проєктів та вісім місяців у dZENcode (2024–2025).

**Контакти:** [@Rurikovich_q](https://t.me/Rurikovich_q) · [LinkedIn](https://www.linkedin.com/in/roman-shtefanesa-83874440b/)

## Зміст

- [З чого почати](#з-чого-почати)
- [Ключові проєкти](#ключові-проєкти)
- [Стек технологій](#стек-технологій)
- [Прикладні проєкти](#прикладні-проєкти)
- [Навчальні проєкти](#навчальні-проєкти)
- [Репозиторії](#репозиторії)
- [Структура репозиторію](#структура-репозиторію)

## З чого почати

| Якщо ви шукаєте | Почніть тут | Також дивіться |
| --- | --- | --- |
| Python backend / Python engineer | [order-management-service](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service), [task_manager](https://github.com/Shrekulka/tasks/tree/HEAD/task_manager) | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) |
| Telegram-боти | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot), [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | [auto_ria_tracker](https://github.com/Shrekulka/tasks/tree/HEAD/auto_ria_tracker) |
| AI / LLM інженер | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) (RAG), [llm_langchain_portfolio](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/ai/llm_langchain_portfolio) | [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) |
| Data analyst / data scientist | [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) (статистика, валідація) | [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) |
| RPA / автоматизація | [SamsungPriceAutomation](https://github.com/Shrekulka/tasks/tree/HEAD/rpa/SamsungPriceAutomation) | [teremok_parser_task](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/teremok_parser_task) |
| DevOps / системне адміністрування (junior) | [order-management-service](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/docker-compose.yml), [task_manager](https://github.com/Shrekulka/tasks/blob/HEAD/task_manager/docker-compose.prod.yml): Docker Compose для dev і prod | [dns_proxy_blacklist](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/dns_proxy_blacklist), [net_port_scanner](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/net_port_scanner) |
| QA automation / test engineer | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) (юніт та інтеграційні тести, заглушки для Telegram та LLM) | [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) (офлайн-набір тестів) |
| Data engineer / ETL | [teremok_parser_task](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/teremok_parser_task) (дедуплікація, валідація, експорт), [email_sorter_pro](https://github.com/Shrekulka/tasks/tree/HEAD/email_sorter_pro) | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) (інгестія документів) |
| Junior full-stack | [task_manager](https://github.com/Shrekulka/tasks/tree/HEAD/task_manager) (Django + HTMX) | [order-management-service](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service) (TypeScript-форма) |
| C / C++ та системне програмування | [Проєкти на C](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c): модулі ядра, сокети, зворотний проксі | [Проєкти на C++](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B) |

## Ключові проєкти

| Проєкт | Що робить | Стек | Підтвердження |
| --- | --- | --- | --- |
| [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) | Тестове завдання: пошук скоординованої активності в соцмережах. Конфігурований пайплайн зі статистичними нульовими моделями, графовим аналізом та LLM-класифікацією. | pandas, NetworkX, scikit-learn, OpenRouter LLM | 72 тести pytest, перевірки нульової моделі, jackknife, валідація розмітки, PDF-звіт |
| [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) | Каталог, дашборд та порівняння AI-сайтів на базі API freeserp.ai | Django, OpenRouter (опціонально) | 90 офлайн-тестів, план сайту, опис AI-пайплайну |
| [Figma Style Transfer](https://github.com/Shrekulka/tasks/tree/HEAD/python_style_extractor) | Переносить візуальну мову одного макета Figma на верстку іншого та рендерить HTML/CSS | Python, Figma API, Playwright | 32 регресійні тести, `qa_report.json` як release gate |
| [Lisovi porady](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) | Telegram RAG-бот, що відповідає за завантаженими документами (pdf, docx, txt) | aiogram 3, PostgreSQL + pgvector, OpenRouter, Docker | юніт та інтеграційні тести, скрипт оцінки пошуку, E2E скріншоти |
| [SamsungPriceAutomation](https://github.com/Shrekulka/tasks/tree/HEAD/rpa/SamsungPriceAutomation) | UiPath-рішення, що збирає ціни на Samsung з трьох магазинів та порівнює їх | UiPath Studio, Python (верифікація) | протокол тестування, лог запуску, чекер очікуваних результатів |
| [Order management](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service) | Модуль замовлень для ERP K2: REST API для клієнтів, товарів та замовлень | Django REST Framework, TypeScript, Docker | Swagger/ReDoc, pytest |
| [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | Telegram-бот-гаманець для Solana (Devnet/Testnet) | aiogram, Solana RPC, Docker | демо-GIF у репозиторії |

Мало часу? Відкрийте [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) та [Lisovi porady](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot): в обох є скріншоти, тести та інструкції з налаштування.

## Стек технологій

| Галузь | Інструменти |
| --- | --- |
| Backend | Python, FastAPI, Django / DRF, aiogram 3 |
| Зберігання даних | PostgreSQL (pgvector), SQLite, Redis, SQLAlchemy 2.0 + Alembic |
| Парсинг та автоматизація | Requests + BeautifulSoup, Selenium, Playwright, Scrapy, UiPath |
| AI та LLM | OpenRouter, OpenAI API, LangChain / LangGraph, RAG |
| Аналіз даних | pandas, NumPy, SciPy, scikit-learn, NetworkX |
| Інфраструктура та тестування | Docker / Compose, Nginx, pytest, Git, Linux |
| Системне програмування | C, C++, сокети, модулі ядра Linux |

## Прикладні проєкти

Клієнтська робота, оплачувані тестові завдання та особисті інструменти. Усі вони знаходяться в репозиторії [tasks](https://github.com/Shrekulka/tasks).

### Data Science та аналітика

<details>
<summary>1 проєкт: статистичний аналіз, графова кластеризація, валідація LLM</summary>

| Проєкт | Що робить |
| --- | --- |
| [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) | Конфігурований пайплайн: детектори, граф схожості, нульова модель, мітки LLM, валідація |

</details>

### AI та LLM

<details>
<summary>4 проєкти: RAG, перенесення дизайну, аналіз профілів</summary>

| Проєкт | Що робить |
| --- | --- |
| [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) | Django-додаток на API freeserp.ai: каталог з фільтрами, дашборд, порівняння 2–3 сайтів, опціональний AI-вердикт |
| [Lisovi porady](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) | Telegram RAG-бот на PostgreSQL + pgvector з безкоштовними моделями OpenRouter |
| [Figma Style Transfer](https://github.com/Shrekulka/tasks/tree/HEAD/python_style_extractor) | Витягує два файли Figma, переносить палітру, типографіку та тіні, рендерить адаптивну сторінку, перевіряє результат на трьох в'юпортах |
| [date_assistant](https://github.com/Shrekulka/tasks/tree/HEAD/date_assistant) | Профіль Instagram → інтереси → рекомендація серіалу → перевірка доступності у Watchmode; за замовчуванням безкоштовні моделі OpenRouter, опційно Claude, OpenAI та DeepSeek; mock-режими й офлайн-тести |

</details>

### Веб-бекенд

<details>
<summary>2 проєкти: DRF API для модуля ERP, таск-борд на Django + HTMX</summary>

| Проєкт | Що робить |
| --- | --- |
| [order-management-service](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service) | Клієнти, товари та замовлення для ERP K2: DRF серіалізатори, Swagger/ReDoc, pytest, Docker |
| [task_manager](https://github.com/Shrekulka/tasks/tree/HEAD/task_manager) | Таск-борд на Django + HTMX з конфігураціями для розробки та продакшену (Nginx, PostgreSQL) |

</details>

### Telegram-боти

<details>
<summary>2 проєкти, плюс колекція на aiogram у навчальному репозиторії</summary>

| Проєкт | Що робить |
| --- | --- |
| [auto_ria_tracker](https://github.com/Shrekulka/tasks/tree/HEAD/auto_ria_tracker) | Перевіряє оголошення AUTO.RIA за розкладом, порівнює з локальною базою SQLite та надсилає оповіщення через aiogram 3 |
| [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | Окремий репозиторій: бот-гаманець для Solana |

Більше ботів: [приклади на aiogram 2 та 3](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/bots).

</details>

### Парсинг та дані

<details>
<summary>4 проєкти: парсери з валідацією, експорт у CSV / JSON / Excel</summary>

| Проєкт | Що робить |
| --- | --- |
| [teremok_parser_task](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/teremok_parser_task) | Оплачуване тестове завдання: 200 останніх оголошень у 5 категоріях, дві стратегії відбору, дворівнева дедуплікація, валідація перед експортом |
| [braincomua_project](https://github.com/Shrekulka/tasks/tree/HEAD/braincomua_project) | Один каталог товарів, спарсений трьома способами (Requests, Selenium, Playwright) та збережений через моделі Django |
| [artikul_price_tracker](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/artikul_price_tracker) | Selenium-трекер цін для Foxtrot і Rozetka (Wildberries опційно): на вході артикули або посилання, на виході звіт Excel та історія в CSV |
| [email_sorter_pro](https://github.com/Shrekulka/tasks/tree/HEAD/email_sorter_pro) | Сортує великі списки email за країною домену; потоковий дизайн для файлів до 200 ГБ |

</details>

### Автоматизація

<details>
<summary>2 проєкти: RPA, масова розсилка</summary>

| Проєкт | Що робить |
| --- | --- |
| [SamsungPriceAutomation](https://github.com/Shrekulka/tasks/tree/HEAD/rpa/SamsungPriceAutomation) | UiPath: парсинг трьох магазинів, порівняння цін, результати в Excel, протокол тестування |
| [email_blast](https://github.com/Shrekulka/tasks/tree/HEAD/email_blast) | Надсилає персоналізовані розсилки з CSV-файлів та логує кожну доставку |

</details>

### DevOps та системні завдання

<details>
<summary>Docker-середовища, мережеві інструменти, внутрішня будова Linux</summary>

| Галузь | Підтвердження |
| --- | --- |
| Контейнери, dev і prod | [order-management-service](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/docker-compose.yml) (Compose base + [override](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/docker-compose.override.yml), [prod entrypoint](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/entrypoint.prod.sh)), [task_manager](https://github.com/Shrekulka/tasks/blob/HEAD/task_manager/docker-compose.prod.yml) ([dev](https://github.com/Shrekulka/tasks/blob/HEAD/task_manager/docker-compose.dev.yml)), [forest_advice_bot](https://github.com/Shrekulka/tasks/blob/HEAD/forest_advice_bot/docker-compose.yml) (запуск і health check на [скриншоті](https://github.com/Shrekulka/tasks/blob/HEAD/forest_advice_bot/docs/screenshots/03-docker-startup-and-health.png)), [email_sorter_pro](https://github.com/Shrekulka/tasks/blob/HEAD/email_sorter_pro/Dockerfile), [solana-webwallet](https://github.com/Shrekulka/solana-webwallet/blob/HEAD/compose/docker-compose.yml) |
| Сервер застосунків | [Конфігурація Gunicorn](https://github.com/Shrekulka/tasks/blob/HEAD/airadar/gunicorn.conf.py) в AI Radar |
| Мережа | [DNS-проксі з blacklist](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/dns_proxy_blacklist), [асинхронний TCP-сканер портів](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/net_port_scanner), [клон netcat, сканер, TCP-проксі](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/black_hat_python), [зворотний SOCKS5-проксі на C](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/network_programming/reverse_socks5_proxy) |
| Внутрішня будова Linux | [модулі ядра](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/Linux_kernel_modules), [емулятор диска FAT32](https://github.com/Shrekulka/tasks/tree/HEAD/fat32_disk_emulation) |

</details>

## Навчальні проєкти

Вправи та навчальні проєкти знаходяться в репозиторії [educationalProjects](https://github.com/Shrekulka/educationalProjects). Кожна папка нижче веде на розділ з власними проєктами.

### Дрібні утиліти

<details>
<summary>3 невеликі консольні програми</summary>

| Проєкт | Що робить |
| --- | --- |
| [numeric_data_file_analyzer](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/console_utilities/numeric_data_file_analyzer) | Min, max, медіана та середнє для великих файлів з цілими числами, найдовші зростаючі та спадні послідовності |
| [guess_the_card_game](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/console_utilities/guess_the_card_game) | Консольна гра з вгадування карт |
| [human_body_mass_index](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/console_utilities/human_body_mass_index) | Калькулятор ІМТ з категоріями ВООЗ |

</details>

### C: системне та мережеве програмування

<details>
<summary>Модулі ядра, системні виклики UNIX, сокети, вправи K&R</summary>

| Папка | Вміст |
| --- | --- |
| [Linux_kernel_modules](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/Linux_kernel_modules) | Завантажувані модулі: параметри, символьні пристрої, ioctl, /proc, sysfs |
| [UNIX system programming](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/UNIX_Professionalnoe_programmirovanie_3-e_izd_2018) | Вправи з книги APUE, включаючи кастомний `ls` на `opendir()` / `readdir()` |
| [network_programming](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/network_programming) | `getaddrinfo` (IPv4/IPv6), зворотний SOCKS5 проксі, TCP сервер часу та клієнти з книги UNP |
| [K&R exercises](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/solutions_to_C_book_Exercises_Kernighan_Ritchie_3rd_Edition) | Рішення для розділу 1 |

</details>

### C++: алгоритми та об'єктно-орієнтоване програмування

<details>
<summary>TCP клієнт та сервер, сортування, контейнери, патерни проєктування, динамічне програмування</summary>

| Папка | Вміст |
| --- | --- |
| [TCPCommunication](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/TCPCommunication) | Клієнт та сервер на BSD сокетах |
| [algorithms](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/algorithms) | Бульбашкове, вставкове та швидке сортування, ітератори STL |
| [class](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/class) | Зв'язаний список, рядок, матриця, стек, правило трьох, патерни Decorator та Strategy |
| [dynamic_programming](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/dynamic_programming) | Підрахунок шляхів у DAG, максимальний шлях у трикутнику чисел |
| [lafore_task](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/lafore_task) | Вправи з книги Р. Лафоре: перевантаження операторів, віртуальні функції |
| [arrays, struct, tasks](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B) | Динамічні масиви, черги, невеликі алгоритмічні задачі |

</details>

### Python: за темами

<details>
<summary>AI, API, боти, веб-фреймворки, парсинг, безпека, обробка даних</summary>

| Тема | Папки |
| --- | --- |
| AI та LLM | [ai](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/ai) (включає llm_langchain_portfolio) |
| API та інтеграції | [api](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/api), [ip](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/ip) |
| Telegram-боти | [bots](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/bots): aiogram 2 та 3, FSM, middleware, inline-клавіатури, SQLite |
| Веб-фреймворки | [django](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/django), [fast_api](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/fast_api), [flask](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/flask), [grpc](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/grpc) |
| Парсинг | [scraper](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/scraper): Requests, Selenium, Scrapy, Instaloader |
| Дані та файли | [BD](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/BD) (SQLite), [spreadsheets](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/spreadsheets), [CSV_JSON_text_file_formats](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/CSV_JSON_text_file_formats), [text](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/text) |
| Безпека та мережі | [black_hat_python](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/black_hat_python), [encrypt_and_decrypt](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/encrypt_and_decrypt), [web](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web) (DNS проксі, сканер портів) |
| Медіа | [audio_and_text](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/audio_and_text), [photo](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/photo), [video_generation](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/video_generation), [pyplot_graphics](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/pyplot_graphics) |
| Криптовалюти | [crypto_world](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/crypto_world): арбітражний бот, трейдер YoBit |
| Основи мови | [class](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/class) |

</details>

У деяких навчальних папках досі немає власних README; список відстежується в [issue](https://github.com/Shrekulka/educationalProjects/issues/1).

## Репозиторії

| Репозиторій | Вміст |
| --- | --- |
| [tasks](https://github.com/Shrekulka/tasks) | клієнтські проєкти, тестові завдання, особисті інструменти |
| [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | бот-гаманець для Solana |
| [educationalProjects](https://github.com/Shrekulka/educationalProjects) | навчальні проєкти на C, C++ та Python |

## Структура репозиторію

<details>
<summary>Показати верхньорівневі папки кожного репозиторію</summary>

```bash
📁 tasks/                           # Клієнтські, тестові та прикладні проєкти
│
├── 📁 airadar/                     # Django-каталог AI-сайтів (API freeserp.ai)
├── 📁 auto_ria_tracker/            # Telegram-сповіщення за оголошеннями AUTO.RIA
├── 📁 braincomua_project/          # Парсинг каталогу: Requests, Selenium, Playwright
├── 📁 date_assistant/              # Профіль Instagram → рекомендація серіалу
├── 📁 email_blast/                 # Персоналізовані розсилки з CSV
├── 📁 email_sorter_pro/            # Сортування списків e-mail за країною домену
├── 📁 fat32_disk_emulation/        # Емулятор образу диска FAT32
├── 📁 forest_advice_bot/           # Telegram RAG-бот (PostgreSQL + pgvector)
├── 📁 order-management-service/    # DRF API клієнтів, товарів і замовлень
├── 📁 python_style_extractor/      # Перенесення стилю між макетами Figma
├── 📁 rpa/SamsungPriceAutomation/  # UiPath: порівняння цін трьох магазинів
├── 📁 scraper/                     # Парсери та трекери цін
├── 📁 task_manager/                # Таск-борд на Django + HTMX
└── 📁 trementum_cib_analysis/      # Аналіз постів у соцмережах (CIB)

📁 educationalProjects/             # Навчальні проєкти
│
├── 📁 c/                           # Системне та мережеве програмування
├── 📁 c++/                         # Алгоритми та ООП
└── 📁 python/                      # Python за темами
    ├── 📁 ai/                      # AI та API
    ├── 📁 bots/                    # Telegram-боти
    ├── 📁 console_utilities/       # Невеликі консольні програми
    └── ...                        # Інші теми

📁 solana-webwallet/                # Бот-гаманець Solana