# Матрица доступности и цен LLM и CLI-агентов в РФ без VPN

[Скачать матрицу в CSV и JSON и собрать локальную команду](https://github.com/zorizavod/ru-ai-agents-index/releases/tag/v1.0.0)

> **Проверено 17.12.2026 · ориентиры цен**
> Открытый MIT-датасет для разработчиков, соло-фаундеров и ИТ-команд в РФ (`1–15` человек).
> Интерактивная версия с фильтрами: [otdano.ru/tools/llm-rf-matrix](https://otdano.ru/tools/llm-rf-matrix?utm_source=github&utm_medium=ru_ai_agents_index)

---

## Сводная таблица (декабрь 2026)

Цены приведены **ориентировочными диапазонами в рублях без копеек** (курс-ориентир USD/RUB `82–85 ₽`), чтобы матрица оставалась полезной при колебаниях курса. Каждая строка в [`data/ru-ai-agents-matrix.json`](data/ru-ai-agents-matrix.json) содержит дату фактической проверки `verified_at`.

| Инструмент / модель | Без VPN из РФ | Оплата из РФ | MCP | `AGENTS.md` | Типовая задача (₽) | За 1M токенов (₽) | Подписка / вход |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Otdano** | да | СБП | да | да | `0 ₽` (свои CLI) · `10–120 ₽` (облако) | `0 ₽` (свои CLI) · по подписке или балансу СБП | `0 ₽` (свои CLI) · `1 500` / `5 000 ₽` за 30 дн., пробные `100 ₽` без карты, пополнение от `300 ₽` |
| **Claude Code** (Anthropic) | нет | зарубежная карта | да | да | `15–120 ₽` | `80–420 ₽` вход / `400–2 100 ₽` выход | `~1 700–17 000 ₽` (Pro $20 / Max $100 / Ultra $200) |
| **OpenAI Codex CLI** | нет | зарубежная карта | да | да | `10–150 ₽` | `20–850 ₽` вход / `80–3 400 ₽` выход | `~1 700–17 000 ₽` (Plus $20 / Pro $100–$200) |
| **Gemini CLI** (Google) | нет | зарубежная карта | да | да | `0 ₽` (Free) · `5–60 ₽` (API) | `15–210 ₽` вход / `50–1 260 ₽` выход | `0 ₽` (квота Free) · от `~1 700 ₽` или pay-as-you-go |
| **DeepSeek** | через шлюз | зарубежная карта | через клиент | через клиент | `2–20 ₽` | `15–110 ₽` вход / `50–340 ₽` выход | pay-as-you-go (через РФ-шлюзы — карты РФ / СБП) |
| **Qwen** (Alibaba Cloud) | через шлюз | зарубежная карта | да | да | `2–25 ₽` | `15–170 ₽` вход / `40–510 ₽` выход | pay-as-you-go (стартовая квота 1M токенов; открытые веса — `0 ₽`) |
| **GigaChat** (Сбер / Cloud.ru) | да | карты РФ | через клиент | через клиент | `0 ₽` (Freemium) · `5–110 ₽` (API) | `65–650 ₽` (базовый API) · `95–325 ₽` (Cloud.ru) | `0 ₽` (Freemium физлицам) · от `600 ₽/мес` мин. платеж юрлицам |
| **YandexGPT** (Yandex AI Studio) | да | карты РФ | через клиент | через клиент | `10–135 ₽` | `200–800 ₽` (Lite / Pro 5.1) · `500–1 200 ₽` (Alice AI) | pay-as-you-go в рублях с НДС |

### Как выбрать способ старта без лишних барьеров оплаты

- **Уже есть свой CLI-агент (`Claude Code`, `Codex CLI` или `Gemini CLI`) на компьютере:** подключите его к рабочей области Otdano за `0 ₽` за платформу — без лимита задач, агентов и участников; саму языковую модель вы продолжаете оплачивать своему провайдеру напрямую. [Войти по почте и подключить своего агента →](https://otdano.ru/login?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=otda5348_choice&utm_content=own_agent)
- **Нет зарубежной карты или нужен запуск в РФ без VPN и настройки компьютера:** запускайте облачных агентов на серверах Otdano — для нового аккаунта доступны пробные `100 ₽` на баланс без карты, далее пополнение от `300 ₽` через СБП по фактическому расходу (остаток не сгорает) или подписка на 30 дней (`1 500` / `5 000 ₽` через СБП без автосписаний). [Выбрать облачный тариф или старт с пробных 100 ₽ →](https://otdano.ru/pricing?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=otda5348_choice&utm_content=cloud_rf)

### Как читать диапазоны
- **Типовая задача:** один цикл разработки (багфикс, небольшая фича или рефакторинг) объемом `50K–150K` входных токенов с учетом кеширования контекста и `5K–15K` выходных токенов.
- **Без VPN из РФ:** `да` — стабильная прямая работа из РФ; `через шлюз` — прямой доступ или биллинг нестабильны, в продакшене обычно используют локальный шлюз/облако РФ; `нет` — прямой доступ из РФ ограничен провайдером.
- **Оплата из РФ:** указан основной способ прямой оплаты провайдеру (`СБП`, `карты РФ`, `зарубежная карта`). В JSON дополнительно указан массив `payment_methods_rf` и пояснение по российским шлюзам.

---

## Полезные инструменты и документация Otdano

- [Матрица доступности и цен LLM и CLI-агентов в РФ (`/tools/llm-rf-matrix`)](https://otdano.ru/tools/llm-rf-matrix?utm_source=github&utm_medium=ru_ai_agents_index) — интерактивная таблица с фильтрами без регистрации.
- [Документация Otdano CLI](https://otdano.ru/docs/cli?utm_source=github&utm_medium=ru_ai_agents_index) — как установить Otdano и подключить компьютер к рабочей области команды.
- [Генератор `AGENTS.md` и `SKILL.md` (`/tools/agents-md-generator`)](https://otdano.ru/tools/agents-md-generator?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=tools5237&utm_content=readme_ru_agents_md) — конструктор инструкций для команды ИИ-агентов без регистрации.
- [Калькулятор стоимости команды ИИ-агентов в РФ (`/tools/ai-agents-cost-calculator`)](https://otdano.ru/tools/ai-agents-cost-calculator?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=tools5237&utm_content=readme_ru_cost_calc) — сравнение локальных агентов, облака по СБП и зарубежных подписок.
- [Каталог шаблонов команд ИИ-агентов (`/templates`)](https://otdano.ru/templates?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=tools5237&utm_content=readme_ru_templates) — роли, правила приемки и автопилоты (пример: [ревью кода и QA](https://otdano.ru/templates/code-review-qa?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=tools5237&utm_content=readme_ru_code_review_qa)).

---

## Структура репозитория

- [`data/ru-ai-agents-matrix.json`](data/ru-ai-agents-matrix.json) — основной машиночитаемый датасет (JSON).
- [`SCHEMA.md`](SCHEMA.md) — описание всех полей, допустимых категорий и пример подключения на Astro-странице.
- [`LICENSE`](LICENSE) — лицензия MIT (свободное использование с указанием источника).

---

## English Summary

**RU AI Agents Index** is an open MIT-licensed dataset tracking availability, payment methods from Russia, `MCP` and `AGENTS.md` support, and approximate RUB price ranges for major LLM APIs and CLI coding agents (`Claude Code`, `OpenAI Codex CLI`, `Gemini CLI`, `DeepSeek`, `Qwen`, `GigaChat`, `YandexGPT`, and `Otdano`).

- **Verified:** `2026-12-17` (every JSON entry carries its own `verified_at` ISO date).
- **Format:** [`data/ru-ai-agents-matrix.json`](data/ru-ai-agents-matrix.json) — structured categories and price ranges designed to stay resilient to FX fluctuations.
- **Interactive web table & tools:** [otdano.ru/tools/llm-rf-matrix](https://otdano.ru/tools/llm-rf-matrix?utm_source=github&utm_medium=ru_ai_agents_index) · [CLI docs](https://otdano.ru/docs/cli?utm_source=github&utm_medium=ru_ai_agents_index) · [AGENTS.md generator](https://otdano.ru/tools/agents-md-generator?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=tools5237&utm_content=readme_en_agents_md) · [Cost calculator](https://otdano.ru/tools/ai-agents-cost-calculator?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=tools5237&utm_content=readme_en_cost_calc) · [Templates](https://otdano.ru/templates?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=tools5237&utm_content=readme_en_templates) · [Code review example](https://otdano.ru/templates/code-review-qa?utm_source=github&utm_medium=ru_ai_agents_index&utm_campaign=tools5237&utm_content=readme_en_code_review_qa).
- **License:** MIT.
