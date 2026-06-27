# SPEC — Hermes Home / `news-agent` (AI News Radar)

> **Status:** BACKLOG (spec prepared in advance — *спека заранее*).
> **Discipline:** rule «один орган в постройке» — build only **after** the current WIP
> (Shopping List I-2) and the queued mail-agent Step 2 / receipts / test suite.
> Lands next to the planned **NL/Tavily agent** (queue position ~5–6).
>
> **Repo note:** this document lives in the `hermes-home-legal` repo (legal/static
> pages only). The actual module described below targets the Hermes Home
> **application monorepo** (`modules/news-agent/`, shared Postgres, Docker stack) —
> a different repository. This file is the planning artifact / backlog spec, not the
> build site.

Адаптация исходного задания `ai_news_radar` под текущую архитектуру Hermes.

---

## 0. Размещение и ключевые решения

- **Куда:** модуль **Hermes Home** (`modules/news-agent/`), не отдельный проект.
  Данные публичные (новости) → отправка `title/summary` в облачный Claude **не нарушает**
  privacy-инвариант (в отличие от finance, где в LLM уходят только `merchant_norm`).
  Но секреты и БД — по общим правилам Home.
- **Не на Hermes Work** (Work — только профессиональный мониторинг), **не на Edge 2440**
  (контрольная зона, без интернет-нагрузок — эта изоляция не трогается).
- **Очередь / дисциплина:** правило «один орган в постройке» — сейчас в работе Shopping List (I-2).
  Этот модуль ложится рядом с уже запланированным **NL/Tavily-агентом** (позиция ~5–6 очереди:
  после mail-agent Step 2, receipts, test suite). Заводим как новый backlog-пункт
  (`docs/BACKLOG.md`, лейбл по вашей нумерации) и строим **после** текущего WIP. Спека — заранее.

### Дельты против исходного задания (что и почему меняется)

| # | Было (исходник) | Стало (Hermes) | Причина |
|---|---|---|---|
| 1 | Python | **Node 22, ESM** | весь стек на Node (Telegraf, pg, zod, pino…) |
| 2 | Отдельный проект | **Модуль в монорепо** + общий Postgres + Docker stack | архитектура Home, переиспользование |
| 3 | `claude-sonnet-4-6` | **`claude-haiku-4-5`** | конвенция «Haiku для облачных батчей» (стоимость) |
| 4 | `config.yaml` с ключами | секреты → **`.env` (chmod 600)**, не-секреты → `config/sources.json` | security-инвариант |
| 5 | HN «тег AI» | **Algolia HN Search API** + фильтр по points | у HN нет тегов — это фикс корректности |
| 6 | Дедуп только внутри прогона | + **cross-day дедуп через Postgres** | не слать одну новость повторно по дням |
| 7 | LLM отдаёт готовый текст | LLM отдаёт **JSON**, формат для Telegram собирает код | надёжность, обход экранирования MarkdownV2 |
| 8 | Markdown | **HTML `parse_mode`** в Telegraf | экранирование проще, меньше багов |
| 9 | PRAW (Reddit) | **OAuth2 (script app) через `got`** | snoowrap полузаброшен; OAuth обязателен для чтения |

---

## 1. Стек (Node 22, не Python)

| Назначение | Python (исходник) | Node (Hermes) |
|---|---|---|
| RSS/Atom | feedparser | `rss-parser` |
| HTTP | requests | `got` (уже в стеке) |
| Hacker News | requests + tag | `got` → Algolia HN API |
| Reddit | PRAW | `got` + OAuth2 (или `snoowrap`) |
| arXiv | requests | `got` / `rss-parser` (Atom) |
| TF-IDF | sklearn | `natural` (`TfIdf`) |
| LLM | anthropic (py) | `@anthropic-ai/sdk` |
| Telegram | python-telegram-bot | **`telegraf`** |
| Валидация | — | `zod` |
| Логи | — | `pino` |
| Время/окна | — | `luxon` (Europe/Stockholm) |
| Rate-limit | — | `p-queue` |
| Миграции | — | `umzug` |
| Тесты | — | `vitest` |

---

## 2. Схема данных (Postgres 16, общая БД Hermes)

Таблица `news_items` (новой БД/схемы не плодить):

```
id            BIGSERIAL PK
source        TEXT         -- 'rss:techcrunch' | 'hn' | 'reddit:LocalLLaMA' | 'arxiv' ...
source_id     TEXT         -- стабильный id из источника (для дедупа)
title         TEXT
url           TEXT
summary       TEXT
published_at  TIMESTAMPTZ
fetched_at    TIMESTAMPTZ DEFAULT now()
title_hash    TEXT         -- sha1(normalize(title)) для cross-day дедупа
dedup_group   INT          -- группа внутри прогона (NULL до обработки)
score         INT          -- ранг LLM 1..10 (NULL = не вошёл в топ)
sent_at       TIMESTAMPTZ  -- когда улетело в Telegram
UNIQUE (source, source_id)
INDEX (published_at), INDEX (title_hash), INDEX (sent_at)
```

**Роли БД** (паттерн как в finance/mail):
- `news_ingest` — `INSERT/UPDATE/SELECT` (сбор и обработка пишут под ней)
- `news_agent` — `SELECT` only (под будущий дашборд/аналитику)

---

## 3. `.env` (секреты) + `config/sources.json` (не секреты)

`.env` (общий, `chmod 600`):
```bash
ANTHROPIC_API_KEY=          # вероятно уже есть в общем .env
NEWS_BOT_TOKEN=             # ОТДЕЛЬНЫЙ Telegram-бот (как у finance/mail — свой токен)
HERMES_CHAT_ID=-5388547724  # общая семейная группа
REDDIT_CLIENT_ID=
REDDIT_CLIENT_SECRET=
REDDIT_USER_AGENT=hermes-news-agent/1.0 by u/<username>
# RSS / Hacker News / arXiv — ключи не нужны
```

`config/sources.json` (в гит, без секретов): список RSS-фидов, сабреддиты, пороги
(points HN, max_results arXiv, similarity threshold, окно в часах). Все URL-фидов
помечаем «проверить при первом запуске» — они периодически меняются.

---

## 4. Задачи для Claude Code (по одной)

> Кидай по одному блоку в Claude Code на сервере. Каждый блок написан так, чтобы
> код получился консистентным с остальными модулями Hermes.

### Задача 1 — Скелет модуля
```
Создай модуль news-agent в монорепозитории Hermes Home (Node 22, ESM).
Размещение: modules/news-agent/
Структура:
- package.json (type: module; deps: rss-parser, got, natural, @anthropic-ai/sdk,
  telegraf, zod, pino, luxon, p-queue, pg; devDeps: vitest)
- src/main.mjs        (пайплайн: collect → dedup → rank → send)
- src/collectors/     (rss.mjs, hn.mjs, reddit.mjs, arxiv.mjs)
- src/processor.mjs   (cross-day + TF-IDF дедуп, LLM-ранжирование)
- src/bot.mjs         (Telegraf отправка)
- src/db.mjs          (pg pool под ролью news_ingest, читает общий .env)
- config/sources.json (НЕ секреты: RSS-фиды, сабреддиты, пороги, окно в часах)
- migrations/         (umzug, как в остальных модулях)
- .env.example        (без реальных значений)

Требования:
- Секреты только в общем .env (chmod 600), НЕ в config.yaml.
- Подключайся к существующему postgres:16 из Docker Compose stack;
  новой БД/схемы не плодить — таблица news_items в основной БД Hermes.
- Логирование через pino, время через luxon с зоной Europe/Stockholm.
```

### Задача 2 — Коллекторы новостей
```
Напиши коллекторы в src/collectors/ (Node 22, got + rss-parser). Окно «за 24ч»
считай через luxon в зоне Europe/Stockholm, cutoff = now - 24h.

- rss.mjs — rss-parser по списку фидов из config/sources.json
  (TechCrunch AI, VentureBeat AI, The Batch — URL проверить).
- hn.mjs — Algolia HN Search API (у HN нет тегов!):
  https://hn.algolia.com/api/v1/search_by_date?query=AI&tags=story
  &numericFilters=created_at_i>{ts_24h_ago},points>20
- reddit.mjs — OAuth2 (script app, grant=client_credentials):
  токен с https://www.reddit.com/api/v1/access_token,
  затем https://oauth.reddit.com/r/LocalLLaMA/top?t=day&limit=25
  и то же для r/MachineLearning. Слать заголовок Authorization: bearer + User-Agent.
- arxiv.mjs — http://export.arxiv.org/api/query?search_query=cat:cs.AI
  &sortBy=submittedDate&sortOrder=descending&max_results=50
  (Atom XML → rss-parser). Соблюдать лимит arXiv ~1 запрос / 3с (p-queue concurrency=1).

Каждый коллектор возвращает массив объектов, валидированных zod-схемой:
{ title, url, source, source_id, published_at, summary }
Коллекторы только fetch+normalize, в БД НЕ пишут (это делает processor).
```

### Задача 3 — Дедупликация
```
В src/processor.mjs реализуй дедупликацию в два уровня:

1) Cross-day (через Postgres): для каждой статьи считай title_hash = sha1(normalize(title)).
   Пропускай статьи, у которых в news_items за последние 7 дней есть запись
   с тем же title_hash ИЛИ тем же url и sent_at IS NOT NULL. Новые — upsert по
   UNIQUE(source, source_id).

2) Внутри прогона (TF-IDF): natural.TfIdf по заголовкам, попарная косинусная близость.
   При similarity >= 0.85 считать дублями (один dedup_group), оставлять статью из
   более авторитетного источника. Порядок авторитетности задать в config/sources.json,
   например: arxiv > 'The Batch' > techcrunch ≈ venturebeat > hn > reddit (можно тюнить).

Порог 0.85 и список приоритетов брать из config, не хардкодить.
```

### Задача 4 — LLM суммаризация и ранжирование
```
В src/processor.mjs добавь summarizeAndRank(items):
- вход: дедуплицированный массив статей.
- модель: claude-haiku-4-5 через @anthropic-ai/sdk (Messages API). НЕ Sonnet.
  (Если позже редакторское качество не устроит — поднять ТОЛЬКО этот шаг до Sonnet,
   сбор оставить дешёвым.)
- статьи передавать компактным JSON (title, source, url, summary).
- system-промпт: выбрать топ-10 самых важных AI-новостей, приоритет —
  релизы моделей, бенчмарки, крупные сделки.
- ВАЖНО: попросить модель вернуть СТРОГО JSON-массив (без преамбулы, без ```):
  [{ "rank": n, "title": "...", "why": "...", "summary": "2 предложения", "url": "..." }]
  Парсить ответ, валидировать zod. Форматирование для Telegram делать в коде
  (не просить модель форматировать MarkdownV2 — это избегает багов экранирования).
- проставить score = rank в news_items для вошедших.
- вернуть массив топ-10 (структурированный, не текст).
```

### Задача 5 — Telegram-бот
```
В src/bot.mjs реализуй отправку через telegraf:
- читать NEWS_BOT_TOKEN и HERMES_CHAT_ID из .env (общий семейный chat_id).
- собрать сводку из топ-10 (вход — структурированный массив из processor).
- parse_mode: HTML (проще экранировать, чем MarkdownV2). Экранировать <, >, & в тексте.
- если сообщение > 4096 символов — резать на части ПО ГРАНИЦЕ статьи (не посреди),
  отправлять последовательно с небольшой паузой (p-queue / await).
- после успешной отправки проставить sent_at = now() для отправленных статей.
```

### Задача 6 — Запуск и cron
```
В src/main.mjs собери пайплайн: collect → deduplicate → summarizeAndRank → send.
- коллекторы запускать через Promise.allSettled (падение одного источника
  не валит весь прогон; залогировать pino-warn по упавшим).
- корректные exit codes (0 — успех, !=0 — ошибка) для мониторинга из cron.

README — добавь раздел «Запуск»:
- host-cron, зона Europe/Stockholm, 08:00 ежедневно (07:00 занято finance-дайджестом):
  0 8 * * * cd /opt/hermes && /usr/bin/node modules/news-agent/src/main.mjs \
    >> /var/log/hermes/news.log 2>&1
  (путь подгони под реальный layout репо.)

Дополнительно:
- .env.example без реальных значений (с комментариями к каждому ключу).
- проверь, что .env уже в .gitignore репозитория (если нет — добавь);
  config/sources.json — наоборот, в гит.
```

---

## 5. Открытые вопросы перед стартом (решить при заводе в backlog)

> Предлагаемые ответы/дефолты ниже — финализировать при подъёме пункта в активную постройку.

1. **Лейбл и позиция** в `docs/BACKLOG.md` (рядом с NL/Tavily-агентом?).
   → Предложение: лейбл `I-?` (по вашей нумерации), позиция ~5–6 очереди, сразу
   рядом с NL/Tavily-агентом. Финальный номер — за владельцем backlog.
2. **Слияние с NL/Tavily-агентом** или отдельный модуль? Сбор у них разный
   (тут прямые источники, там Tavily on-demand), но Telegram/БД/Haiku — общие.
   → Предложение: **отдельный модуль**, но общий слой `bot.mjs`/`db.mjs`/LLM-обёртки
   вынести в shared, чтобы оба агента переиспользовали. Решение — при старте.
3. **Reddit app**: завести script-app в Reddit prefs, получить client_id/secret.
   → Действие до старта: создать script-app, положить ключи в общий `.env`.
4. **Проверка RSS-фидов**: The Batch / VentureBeat URL могли измениться.
   → Действие при первом запуске: проверить все URL из `config/sources.json`.
5. **Объём в LLM**: при ~100 статьях вход Haiku ~10–30k токенов/день → стоимость
   копеечная, но окно контекста проверить, при росте источников — батчить.
   → Мониторить токены; при росте источников добавить батч-режим в Задаче 4.
