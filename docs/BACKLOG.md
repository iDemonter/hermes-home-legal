# Hermes Home — Backlog

> Дисциплина: **«один орган в постройке»** — в активной работе одновременно держим
> один модуль. Остальное живёт здесь как спека/планирование и поднимается в постройку
> по очереди.

## В работе (WIP)

- **I-2 — Shopping List** — текущий активный модуль.

## Очередь (планируется, в порядке приоритета)

1. mail-agent Step 2
2. receipts
3. test suite
4. **NL/Tavily-агент** (on-demand поиск через Tavily)
5. **news-agent (AI News Radar)** — `modules/news-agent/`, ложится рядом с NL/Tavily-агентом.
   Спека готова заранее: [`docs/specs/news-agent.md`](./specs/news-agent.md).
   Строится **после** текущего WIP.

## Backlog-карточка — news-agent (AI News Radar)

- **Лейбл:** _финализировать при подъёме в постройку_ (предложение: рядом с NL/Tavily, поз. ~5–6).
- **Размещение:** модуль Hermes Home → `modules/news-agent/` (монорепо приложения,
  **не** этот `hermes-home-legal` репо). Общий Postgres 16, Docker stack.
- **Стек:** Node 22 ESM — rss-parser, got, natural (TF-IDF), @anthropic-ai/sdk
  (`claude-haiku-4-5`), telegraf, zod, pino, luxon (Europe/Stockholm), p-queue, umzug, vitest.
- **Источники:** RSS (TechCrunch/VentureBeat/The Batch), Algolia HN Search API,
  Reddit OAuth2 (r/LocalLLaMA, r/MachineLearning), arXiv `cs.AI`.
- **Данные:** таблица `news_items` в основной БД (cross-day дедуп через `title_hash`/`url`,
  in-run TF-IDF дедуп ≥0.85). Роли БД: `news_ingest` (RW), `news_agent` (RO).
- **Privacy:** новости публичны → отправка `title/summary` в облачный Claude инвариант
  не нарушает; секреты только в общем `.env` (chmod 600), не-секреты в `config/sources.json`.
- **Доставка:** Telegram (telegraf, `parse_mode: HTML`), отдельный `NEWS_BOT_TOKEN`,
  общий семейный `HERMES_CHAT_ID`. Cron host, Europe/Stockholm, 08:00 ежедневно.
- **Полная спека и задачи 1–6:** [`docs/specs/news-agent.md`](./specs/news-agent.md).

### Открытые вопросы (решить при заводе в постройку)

1. Финальный лейбл и позиция в очереди (рядом с NL/Tavily-агентом).
2. Слияние с NL/Tavily-агентом или отдельный модуль с общим `bot/db/LLM` слоем.
3. Reddit script-app: завести, получить `client_id`/`secret` в общий `.env`.
4. Проверить актуальность RSS-URL (The Batch / VentureBeat меняются).
5. Объём входа в LLM (~10–30k токенов/день на Haiku) — мониторить, при росте источников батчить.
