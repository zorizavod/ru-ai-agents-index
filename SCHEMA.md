# Схема данных `data/ru-ai-agents-matrix.json`

Документ описывает структуру JSON-датасета для статической Astro-страницы `/tools/llm-rf-matrix` и сторонних интеграций.

## Правила данных

1. **Плашка свежести:** верхнеуровневое поле `badge` (`Проверено ДД.ММ.ГГГГ · ориентиры цен`) выводится в шапке страницы.
2. **Защита от протухания:** каждая запись в `entries[]` обязана иметь `verified_at` в формате `YYYY-MM-DD`.
3. **Категории вместо хрупких чисел:** фильтры работают по фиксированным строковым категориям (`works_without_vpn`, `payment_from_rf`, `mcp_support`, `agents_md_support`), а цены заданы диапазонами в рублях без копеек.
4. **Текстовый стандарт:** все русские строки написаны строго без седьмой буквы алфавита с точками (везде обычная `е`), чтобы JSON подключался в `web/` без правок и проходил `npm run check:wording`.

---

## Верхний уровень объекта

| Поле | Тип | Описание |
| :--- | :--- | :--- |
| `schema_version` | `string` | Версия схемы (`SemVer`, текущая `1.0.0`). |
| `badge` | `string` | Готовая русская плашка свежести: `Проверено ДД.ММ.ГГГГ · ориентиры цен`. |
| `badge_en` | `string` | Английский вариант плашки свежести. |
| `verified_at` | `string` | Общая дата последнего среза (`YYYY-MM-DD`). |
| `currency` | `"RUB"` | Базовая валюта ценовых ориентиров. |
| `fx_reference` | `object` | Ориентир курса `USD/RUB` (`pair`, `band_rub`, `source`, `note`). |
| `methodology` | `object` | Описание типовой задачи, допустимые значения категорий (`enums`) и регламент обновления (`update_cadence`). |
| `links` | `object` | Глубокие ссылки на страницы `otdano.ru` с UTM-метками (`matrix_page`, `cli_docs`, `agents_md_generator`, `cost_calculator`, `templates`). |
| `entries` | `MatrixEntry[]` | Массив записей матрицы. |

---

## Структура записи `MatrixEntry`

| Поле | Тип | Допустимые значения / формат | Использование на `/tools/llm-rf-matrix` |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Уникальный slug (`otdano`, `claude-code`, ...) | Идентификатор строки и якорь `#<id>` |
| `name` | `string` | Отображаемое название | Заголовок строки |
| `vendor` | `string` | Провайдер / компания | Подпись под названием |
| `kind` | `"platform" \| "cli_agent" \| "llm_api" \| "llm_api_and_cli"` | Тип инструмента | Бейдж / группировка |
| `kind_label_ru` | `string` | Читаемая подпись типа на русском | Подпись в карточке |
| `works_without_vpn` | `"да" \| "нет" \| "через шлюз"` | Категория работы без VPN из РФ | Быстрый фильтр «Без VPN» |
| `payment_from_rf` | `"СБП" \| "карты РФ" \| "зарубежная карта"` | Основной способ оплаты из РФ | Быстрый фильтр «Оплата из РФ» |
| `payment_methods_rf` | `Array<"СБП" \| "карты РФ" \| "зарубежная карта">` | Все доступные прямые способы оплаты из РФ | Мультифильтр оплаты |
| `mcp_support` | `"да" \| "нет" \| "через клиент"` | Поддержка Model Context Protocol | Быстрый фильтр «MCP» |
| `agents_md_support` | `"да" \| "нет" \| "через клиент"` | Поддержка `AGENTS.md` | Быстрый фильтр «AGENTS.md» |
| `cost_per_typical_task_rub` | `string` | Диапазон стоимости типовой задачи в рублях | Ячейка таблицы |
| `cost_per_typical_task_rub_range` | `{ min: number; max: number }` | Числовые границы для сортировки | Сортировка по цене задачи |
| `cost_per_1m_tokens_rub` | `string` | Диапазон стоимости за 1M токенов в рублях | Ячейка таблицы |
| `cost_per_1m_tokens_rub_range` | `{ input_min: number \| null; input_max: number \| null; output_min: number \| null; output_max: number \| null }` | Числовые границы за 1M токенов (`null` для модели подписки/баланса) | Сортировка / подсказки |
| `subscription_rub_month` | `string` | Ориентир подписки или модель оплаты | Раскрытие строки / тултип |
| `free_tier` | `boolean` | Наличие бесплатного входа / квоты | Бейдж или фильтр |
| `free_tier_note` | `string` | Условия бесплатного старта | Раскрытие строки |
| `highlights_ru` | `string` | Короткий вывод на русском (1–2 предложения) | Описание строки |
| `highlights_en` | `string` | Короткий вывод на английском | EN-блок / JSON-LD |
| `notes_ru` | `string` | Технические уточнения (кеш, режимы, НДС) | Сноска в раскрытии строки |
| `official_url` | `string` | Ссылка на официальную документацию | Внешняя ссылка |
| `verified_at` | `string` | Дата фактической проверки (`YYYY-MM-DD`) | Маркер свежести строки |

---

## TypeScript-интерфейс для Astro

```ts
export type VpnStatus = 'да' | 'нет' | 'через шлюз';
export type RfPayment = 'СБП' | 'карты РФ' | 'зарубежная карта';
export type FeatureSupport = 'да' | 'нет' | 'через клиент';

export interface MatrixEntry {
  id: string;
  name: string;
  vendor: string;
  kind: 'platform' | 'cli_agent' | 'llm_api' | 'llm_api_and_cli';
  kind_label_ru: string;
  works_without_vpn: VpnStatus;
  payment_from_rf: RfPayment;
  payment_methods_rf: RfPayment[];
  mcp_support: FeatureSupport;
  agents_md_support: FeatureSupport;
  cost_per_typical_task_rub: string;
  cost_per_typical_task_rub_range: { min: number; max: number };
  cost_per_1m_tokens_rub: string;
  cost_per_1m_tokens_rub_range: {
    input_min: number | null;
    input_max: number | null;
    output_min: number | null;
    output_max: number | null;
  };
  subscription_rub_month: string;
  free_tier: boolean;
  free_tier_note: string;
  highlights_ru: string;
  highlights_en: string;
  notes_ru: string;
  official_url: string;
  verified_at: string;
}

export interface RuAiAgentsMatrix {
  schema_version: string;
  badge: string;
  badge_en: string;
  verified_at: string;
  currency: 'RUB';
  links: {
    matrix_page: string;
    cli_docs: string;
    agents_md_generator: string;
    cost_calculator: string;
    templates: string;
  };
  entries: MatrixEntry[];
}
```
