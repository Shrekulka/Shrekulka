# Roman (Shrekulka): Python Developer

**English** · [Русский](README_RUS.md) · [Українська](README_UKR.md)

Python developer from Dnipro, Ukraine, working remotely. I build backend services, Telegram bots, data pipelines, automation and LLM-based tools. About two years of freelance projects plus eight months at dZENcode (2024–2025).

**Contacts:** [@Rurikovich_q](https://t.me/Rurikovich_q) · [LinkedIn](https://www.linkedin.com/in/roman-shtefanesa-83874440b/)

## Contents

- [Where to start](#where-to-start)
- [Featured projects](#featured-projects)
- [Tech stack](#tech-stack)
- [Applied projects](#applied-projects)
- [Learning projects](#learning-projects)
- [Repositories](#repositories)
- [Repository structure](#repository-structure)

## Where to start

| If you are hiring for | Start here | Also see |
| --- | --- | --- |
| Python backend / Python engineer | [order-management-service](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service), [task_manager](https://github.com/Shrekulka/tasks/tree/HEAD/task_manager) | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) |
| Telegram bots | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot), [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | [auto_ria_tracker](https://github.com/Shrekulka/tasks/tree/HEAD/auto_ria_tracker) |
| AI / LLM engineer | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) (RAG), [llm_langchain_portfolio](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/ai/llm_langchain_portfolio) | [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) |
| Data analyst / data scientist | [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) (statistics, validation) | [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) |
| RPA / automation | [SamsungPriceAutomation](https://github.com/Shrekulka/tasks/tree/HEAD/rpa/SamsungPriceAutomation) | [teremok_parser_task](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/teremok_parser_task) |
| DevOps / system administration (junior) | [order-management-service](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/docker-compose.yml), [task_manager](https://github.com/Shrekulka/tasks/blob/HEAD/task_manager/docker-compose.prod.yml): Docker Compose for dev and prod | [dns_proxy_blacklist](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/dns_proxy_blacklist), [net_port_scanner](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/net_port_scanner) |
| QA automation / test engineer | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) (unit and integration tests, fakes for Telegram and the LLM) | [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) (offline test suite) |
| Data engineer / ETL | [teremok_parser_task](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/teremok_parser_task) (dedup, validation gate, export), [email_sorter_pro](https://github.com/Shrekulka/tasks/tree/HEAD/email_sorter_pro) | [forest_advice_bot](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) (document ingestion) |
| Junior full-stack | [task_manager](https://github.com/Shrekulka/tasks/tree/HEAD/task_manager) (Django + HTMX) | [order-management-service](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service) (TypeScript form) |
| C / C++ and systems programming | [C projects](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c): kernel modules, sockets, reverse proxy | [C++ projects](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B) |

## Featured projects

| Project | What it does | Stack | Evidence |
| --- | --- | --- | --- |
| [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) | Test assignment: detecting coordinated activity in social media posts. Configurable pipeline with statistical null models, graph analysis, and LLM classification. | pandas, NetworkX, scikit-learn, OpenRouter LLM | 72 pytest tests, null-model checks, jackknife, annotator validation, PDF report |
| [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) | Catalog, dashboard and side-by-side comparison of AI sites built on the freeserp.ai API | Django, OpenRouter (optional) | 90 offline tests, site plan, AI workflow write-up |
| [Figma Style Transfer](https://github.com/Shrekulka/tasks/tree/HEAD/python_style_extractor) | Moves the visual language of one Figma design onto the layout of another and renders HTML/CSS | Python, Figma API, Playwright | 32 regression tests, `qa_report.json` release gate |
| [Lisovi porady](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) | Telegram RAG bot that answers from uploaded documents (pdf, docx, txt) | aiogram 3, PostgreSQL + pgvector, OpenRouter, Docker | unit and integration tests, retrieval evaluation script, E2E screenshots |
| [SamsungPriceAutomation](https://github.com/Shrekulka/tasks/tree/HEAD/rpa/SamsungPriceAutomation) | UiPath solution that scrapes Samsung prices from three shops and compares them | UiPath Studio, Python (verification) | test protocol, run log, expected-result checker |
| [Order management](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service) | Orders module for the K2 ERP: REST API for clients, products and orders | Django REST Framework, TypeScript, Docker | Swagger/ReDoc, pytest |
| [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | Telegram wallet bot for Solana (Devnet/Testnet) | aiogram, Solana RPC, Docker | demo GIFs in the repository |

Short on time? Open [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) and [Lisovi porady](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot): both have screenshots, tests and setup instructions.

## Tech stack

| Area | Tools |
| --- | --- |
| Backend | Python, FastAPI, Django / DRF, aiogram 3 |
| Data storage | PostgreSQL (pgvector), SQLite, Redis, SQLAlchemy 2.0 + Alembic |
| Scraping and automation | Requests + BeautifulSoup, Selenium, Playwright, Scrapy, UiPath |
| AI and LLM | OpenRouter, OpenAI API, LangChain / LangGraph, RAG |
| Data analysis | pandas, NumPy, SciPy, scikit-learn, NetworkX |
| Infrastructure and testing | Docker / Compose, Nginx, pytest, Git, Linux |
| Systems programming | C, C++, sockets, Linux kernel modules |

## Applied projects

Client work, paid test assignments and personal tools. All of them live in the [tasks](https://github.com/Shrekulka/tasks) repository.

### Data Science & Analytics

<details>
<summary>1 project: statistical analysis, graph clustering, LLM validation</summary>

| Project | What it does |
| --- | --- |
| [CIB analysis](https://github.com/Shrekulka/tasks/tree/HEAD/trementum_cib_analysis) | Config-driven pipeline: detectors, similarity graph, null model, LLM labels, validation |

</details>

### AI and LLM

<details>
<summary>4 projects: RAG, LLM classification, design transfer, profile analysis</summary>

| Project | What it does |
| --- | --- |
| [AI Radar](https://github.com/Shrekulka/tasks/tree/HEAD/airadar) | Django app on the freeserp.ai API: catalog with filters, dashboard, comparison of 2–3 sites, optional AI verdict |
| [Lisovi porady](https://github.com/Shrekulka/tasks/tree/HEAD/forest_advice_bot) | Telegram RAG bot on PostgreSQL + pgvector with free OpenRouter models |
| [Figma Style Transfer](https://github.com/Shrekulka/tasks/tree/HEAD/python_style_extractor) | Extracts two Figma files, transfers palette, type and shadows, renders a responsive page, checks the result on three viewports |
| [date_assistant](https://github.com/Shrekulka/tasks/tree/HEAD/date_assistant) | Instagram profile → interests → series recommendation → availability check on Watchmode; OpenRouter free models by default, Claude, OpenAI and DeepSeek optional; mock modes and offline tests |

</details>

### Web backend

<details>
<summary>2 projects: DRF API for an ERP module, Django + HTMX task board</summary>

| Project | What it does |
| --- | --- |
| [order-management-service](https://github.com/Shrekulka/tasks/tree/HEAD/order-management-service) | Clients, products and orders for the K2 ERP: DRF serializers, Swagger/ReDoc, pytest, Docker |
| [task_manager](https://github.com/Shrekulka/tasks/tree/HEAD/task_manager) | Django + HTMX task board with development and production configs (Nginx, PostgreSQL) |

</details>

### Telegram bots

<details>
<summary>2 projects, plus the aiogram collection in the learning repository</summary>

| Project | What it does |
| --- | --- |
| [auto_ria_tracker](https://github.com/Shrekulka/tasks/tree/HEAD/auto_ria_tracker) | Checks AUTO.RIA listings on a schedule, compares them with a local SQLite database and sends alerts through aiogram 3 |
| [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | Separate repository: wallet bot for Solana |

More bots: [aiogram 2 and 3 examples](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/bots).

</details>

### Scraping and data

<details>
<summary>4 projects: scrapers with validation, export to CSV / JSON / Excel</summary>

| Project | What it does |
| --- | --- |
| [teremok_parser_task](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/teremok_parser_task) | Paid test assignment: 200 latest listings in 5 categories, two selection strategies, two-level deduplication, validation gate before export |
| [braincomua_project](https://github.com/Shrekulka/tasks/tree/HEAD/braincomua_project) | One product catalog scraped three ways (Requests, Selenium, Playwright) and stored through Django models |
| [artikul_price_tracker](https://github.com/Shrekulka/tasks/tree/HEAD/scraper/artikul_price_tracker) | Selenium price tracker for Foxtrot and Rozetka (Wildberries optional): article numbers or URLs in, Excel report and CSV history out |
| [email_sorter_pro](https://github.com/Shrekulka/tasks/tree/HEAD/email_sorter_pro) | Sorts large e-mail lists by country of the domain; streaming design for files up to 200 GB |

</details>

### Automation

<details>
<summary>2 projects: RPA, bulk mailing</summary>

| Project | What it does |
| --- | --- |
| [SamsungPriceAutomation](https://github.com/Shrekulka/tasks/tree/HEAD/rpa/SamsungPriceAutomation) | UiPath: scraping of three shops, price comparison, results in Excel, test protocol |
| [email_blast](https://github.com/Shrekulka/tasks/tree/HEAD/email_blast) | Sends personalized newsletters from CSV files and logs every delivery |

</details>

### DevOps and systems

<details>
<summary>Docker setups, networking tools, Linux internals</summary>

| Area | Evidence |
| --- | --- |
| Containers, dev and prod | [order-management-service](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/docker-compose.yml) (Compose base + [override](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/docker-compose.override.yml), [prod entrypoint](https://github.com/Shrekulka/tasks/blob/HEAD/order-management-service/entrypoint.prod.sh)), [task_manager](https://github.com/Shrekulka/tasks/blob/HEAD/task_manager/docker-compose.prod.yml) ([dev](https://github.com/Shrekulka/tasks/blob/HEAD/task_manager/docker-compose.dev.yml)), [forest_advice_bot](https://github.com/Shrekulka/tasks/blob/HEAD/forest_advice_bot/docker-compose.yml) (startup and health check in a [screenshot](https://github.com/Shrekulka/tasks/blob/HEAD/forest_advice_bot/docs/screenshots/03-docker-startup-and-health.png)), [email_sorter_pro](https://github.com/Shrekulka/tasks/blob/HEAD/email_sorter_pro/Dockerfile), [solana-webwallet](https://github.com/Shrekulka/solana-webwallet/blob/HEAD/compose/docker-compose.yml) |
| Application server | [Gunicorn config](https://github.com/Shrekulka/tasks/blob/HEAD/airadar/gunicorn.conf.py) in AI Radar |
| Networking | [DNS proxy with blacklists](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/dns_proxy_blacklist), [asynchronous TCP port scanner](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web/net_port_scanner), [netcat clone, scanner, TCP proxy](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/black_hat_python), [reverse SOCKS5 proxy in C](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/network_programming/reverse_socks5_proxy) |
| Linux internals | [kernel modules](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/Linux_kernel_modules), [FAT32 disk emulator](https://github.com/Shrekulka/tasks/tree/HEAD/fat32_disk_emulation) |

</details>

## Learning projects

Exercises and study projects live in [educationalProjects](https://github.com/Shrekulka/educationalProjects). Each folder below links to a section with its own projects.

### Small utilities

<details>
<summary>3 small command-line programs</summary>

| Project | What it does |
| --- | --- |
| [numeric_data_file_analyzer](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/console_utilities/numeric_data_file_analyzer) | Min, max, median and mean of large integer files, longest ascending and descending runs |
| [guess_the_card_game](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/console_utilities/guess_the_card_game) | Console card-guessing game |
| [human_body_mass_index](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/console_utilities/human_body_mass_index) | BMI calculator with WHO categories |

</details>

### C: systems and network programming

<details>
<summary>Kernel modules, UNIX system calls, sockets, K&R exercises</summary>

| Folder | Contents |
| --- | --- |
| [Linux_kernel_modules](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/Linux_kernel_modules) | Loadable modules: parameters, character devices, ioctl, /proc, sysfs |
| [UNIX system programming](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/UNIX_Professionalnoe_programmirovanie_3-e_izd_2018) | Exercises from the APUE book, including a custom `ls` on `opendir()` / `readdir()` |
| [network_programming](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/network_programming) | `getaddrinfo` (IPv4/IPv6), reverse SOCKS5 proxy, TCP time server and clients from the UNP book |
| [K&R exercises](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c/solutions_to_C_book_Exercises_Kernighan_Ritchie_3rd_Edition) | Chapter 1 solutions |

</details>

### C++: algorithms and object-oriented programming

<details>
<summary>TCP client and server, sorting, containers, design patterns, dynamic programming</summary>

| Folder | Contents |
| --- | --- |
| [TCPCommunication](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/TCPCommunication) | Client and server on BSD sockets |
| [algorithms](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/algorithms) | Bubble, insertion and quick sort, STL iterators |
| [class](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/class) | Linked list, string, matrix, stack, Rule of Three, Decorator and Strategy patterns |
| [dynamic_programming](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/dynamic_programming) | Path counting in DAGs, maximum path in a number triangle |
| [lafore_task](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B/lafore_task) | Exercises from R. Lafore's book: operator overloading, virtual functions |
| [arrays, struct, tasks](https://github.com/Shrekulka/educationalProjects/tree/HEAD/c%2B%2B) | Dynamic arrays, queues, small algorithmic tasks |

</details>

### Python: by topic

<details>
<summary>AI, APIs, bots, web frameworks, scraping, security, data processing</summary>

| Topic | Folders |
| --- | --- |
| AI and LLM | [ai](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/ai) (includes llm_langchain_portfolio) |
| APIs and integrations | [api](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/api), [ip](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/ip) |
| Telegram bots | [bots](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/bots): aiogram 2 and 3, FSM, middlewares, inline keyboards, SQLite |
| Web frameworks | [django](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/django), [fast_api](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/fast_api), [flask](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/flask), [grpc](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/grpc) |
| Scraping | [scraper](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/scraper): Requests, Selenium, Scrapy, Instaloader |
| Data and files | [BD](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/BD) (SQLite), [spreadsheets](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/spreadsheets), [CSV_JSON_text_file_formats](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/CSV_JSON_text_file_formats), [text](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/text) |
| Security and networking | [black_hat_python](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/black_hat_python), [encrypt_and_decrypt](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/encrypt_and_decrypt), [web](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/web) (DNS proxy, port scanner) |
| Media | [audio_and_text](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/audio_and_text), [photo](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/photo), [video_generation](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/video_generation), [pyplot_graphics](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/pyplot_graphics) |
| Crypto | [crypto_world](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/crypto_world): arbitrage bot, YoBit trader |
| Language basics | [class](https://github.com/Shrekulka/educationalProjects/tree/HEAD/python/class) |

</details>

Some learning folders still have no README of their own; the list is tracked in an [issue](https://github.com/Shrekulka/educationalProjects/issues/1).

## Repositories

| Repository | Contents |
| --- | --- |
| [tasks](https://github.com/Shrekulka/tasks) | client projects, test assignments, personal tools |
| [solana-webwallet](https://github.com/Shrekulka/solana-webwallet) | Solana wallet bot |
| [educationalProjects](https://github.com/Shrekulka/educationalProjects) | learning projects in C, C++ and Python |

## Repository structure

<details>
<summary>Show the top-level folders of each repository</summary>

```bash
📁 tasks/                           # Client, test and applied projects
│
├── 📁 airadar/                     # Django catalog of AI sites (freeserp.ai API)
├── 📁 auto_ria_tracker/            # Telegram alerts for AUTO.RIA listings
├── 📁 braincomua_project/          # Catalog scraping: Requests, Selenium, Playwright
├── 📁 date_assistant/              # Instagram profile → series recommendation
├── 📁 email_blast/                 # Personalized newsletters from CSV
├── 📁 email_sorter_pro/            # Sorting e-mail lists by domain country
├── 📁 fat32_disk_emulation/        # FAT32 disk image emulator
├── 📁 forest_advice_bot/           # Telegram RAG bot (PostgreSQL + pgvector)
├── 📁 order-management-service/    # DRF API for clients, products and orders
├── 📁 python_style_extractor/      # Figma design style transfer
├── 📁 rpa/SamsungPriceAutomation/  # UiPath: price comparison in three shops
├── 📁 scraper/                     # Scrapers and price trackers
├── 📁 task_manager/                # Django + HTMX task board
└── 📁 trementum_cib_analysis/      # Social media posts analysis (CIB)

📁 educationalProjects/             # Learning projects
│
├── 📁 c/                           # Systems and network programming
├── 📁 c++/                         # Algorithms and OOP
└── 📁 python/                      # Python by topic
    ├── 📁 ai/                      # AI and APIs
    ├── 📁 bots/                    # Telegram bots
    ├── 📁 console_utilities/       # Small console programs
    └── ...                        # Other topics

📁 solana-webwallet/                # Solana wallet bot
```

</details>
