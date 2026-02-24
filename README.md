# testtino

Практическая схема для сервера + БД + Telegram-бота, который забирает отчёты из iiko Cloud API.

## 1) Что строим

Минимально рабочая архитектура:

- **Collector API (backend)** — сервис, который:
  - получает токен iiko Cloud,
  - по расписанию запрашивает отчёты/срезы,
  - пишет нормализованные данные в БД,
  - отдаёт агрегаты для Telegram-бота.
- **PostgreSQL** — хранилище:
  - сырые ответы (`raw_*`) для аудита,
  - нормализованные таблицы фактов,
  - витрины/материализованные представления для быстрых отчётов.
- **Telegram Bot** — интерфейс к данным:
  - команды (`/revenue_today`, `/avg_check_week`, `/delivery_sla`),
  - фильтры по точке/периоду,
  - выгрузка CSV/XLSX.
- **Scheduler/Queue**:
  - `cron`/Celery/Sidekiq/Temporal для фоновой загрузки,
  - ретраи при ошибках API,
  - дедупликация.

## 2) Технологии (рекомендуемый стек)

- **Backend:** Python + FastAPI (или Node.js/NestJS).
- **ETL:** Celery + Redis (или APScheduler для старта).
- **База:** PostgreSQL 15+.
- **Бот:** `aiogram` (Python) или `telegraf` (Node).
- **Инфраструктура:** Docker Compose (позже Kubernetes).
- **Наблюдаемость:** Prometheus + Grafana + Sentry.

## 3) Контур безопасности

- Храните `apiLogin`, `apiKey`, токен Telegram только в `ENV`/Vault.
- Для бота введите RBAC:
  - `owner`, `finance`, `manager`, `operator`.
- Логируйте каждую выгрузку (кто, когда, какой отчёт).
- Ограничьте доступ к БД по IP/VPN.

## 4) Модель данных в БД

Нужны три слоя:

1. **raw** — «как пришло из iiko» (`jsonb`, `loaded_at`, `source`),
2. **core** — нормализованные факты и справочники,
3. **dm** — агрегаты для Telegram.

### Базовые справочники

- `dim_organization`
- `dim_terminal_group` (точки/рестораны)
- `dim_product`
- `dim_category`
- `dim_employee`
- `dim_courier`
- `dim_date`, `dim_hour`

### Фактовые таблицы

- `fact_sales`
  - выручка, количество чеков, средний чек, скидки, налоги,
  - продажи по блюдам/категориям/сотрудникам/точкам,
  - срезы по часам/дням/месяцам.
- `fact_delivery`
  - количество доставок, среднее время,
  - SLA/опоздания,
  - выручка доставки,
  - география (зоны/районы/координаты).
- `fact_inventory_movements`
  - приходы, списания, перемещения,
  - движения по складу,
  - себестоимость в разрезе движений,
  - закупки, корректировки.
- `fact_cash_operations`
  - кассовые операции (внесения/изъятия/инкассации и т.п.).

## 5) Инкрементальная загрузка (очень важно)

Для каждого типа данных храните **watermark**:

- `last_success_from`
- `last_success_to`
- `last_entity_version` (если endpoint поддерживает)

Правило цикла:

1. Берём окно `[from, to]` (например, 15 минут).
2. Запрашиваем iiko API.
3. Пишем raw + core в транзакции.
4. Обновляем watermark.
5. При падении — retry (exponential backoff).

Чтобы не терять данные:

- Ежечасно делайте «доварку» последних 24 часов.
- Раз в сутки — reconcile за 7 дней.

## 6) Карта метрик → таблицы

- **Выручка:** `sum(net_amount)` из `fact_sales`.
- **Кол-во чеков:** `count(distinct order_id)`.
- **Средний чек:** `sum(net_amount)/count(distinct order_id)`.
- **Скидки:** `sum(discount_amount)`.
- **Налоги:** `sum(tax_amount)`.
- **Продажи по блюдам:** `group by product_id`.
- **По категориям:** `group by category_id`.
- **По сотрудникам:** `group by employee_id`.
- **По точкам:** `group by terminal_group_id`.
- **По времени:** `group by business_date/hour`.
- **Приходы/списания/перемещения:** `fact_inventory_movements` с `movement_type`.
- **Себестоимость:** `sum(cost_amount)` по движениям/продажам.
- **Доставки/SLA:** `fact_delivery` (`delivered_at - created_at`, SLA флаг).
- **География:** агрегаты по `delivery_zone`/`lat_lon_hash`.

## 7) Пример SQL-витрин для Telegram

```sql
-- dm_revenue_daily
create materialized view dm_revenue_daily as
select
  business_date,
  terminal_group_id,
  sum(net_amount) as revenue,
  count(distinct order_id) as checks,
  round(sum(net_amount)::numeric / nullif(count(distinct order_id), 0), 2) as avg_check,
  sum(discount_amount) as discounts,
  sum(tax_amount) as taxes
from fact_sales
group by 1,2;

create index on dm_revenue_daily (business_date, terminal_group_id);
```

```sql
-- dm_delivery_sla_daily
create materialized view dm_delivery_sla_daily as
select
  business_date,
  terminal_group_id,
  count(*) as deliveries,
  avg(delivery_minutes) as avg_delivery_minutes,
  sum(case when is_late then 1 else 0 end) as late_deliveries,
  round(100.0 * sum(case when is_late then 1 else 0 end) / nullif(count(*),0),2) as late_pct,
  sum(delivery_revenue) as delivery_revenue
from fact_delivery
group by 1,2;
```

Обновление витрин: после каждого батча или по расписанию (`REFRESH MATERIALIZED VIEW CONCURRENTLY`).

## 8) Telegram-бот: минимальный набор команд

- `/start` — регистрация и выдача роли.
- `/revenue today [point]`
- `/revenue period 2026-01-01 2026-01-31 [point]`
- `/checks today`
- `/avg_check week`
- `/discounts month`
- `/delivery_sla week`
- `/top_dishes today 10`
- `/inventory_moves day`
- `/export revenue month csv`

### Поток обработки команды

1. Бот валидирует пользователя и роль.
2. Парсит параметры периода/точки.
3. Дёргает backend endpoint (`/reports/revenue?...`).
4. Backend читает из `dm_*` (или `fact_*`, если нужен drill-down).
5. Бот отправляет таблицу/файл.

## 9) API-контракт между ботом и backend

Пример endpoint:

`GET /reports/revenue?from=2026-01-01&to=2026-01-31&point=all&group_by=day`

Ответ:

```json
{
  "period": {"from": "2026-01-01", "to": "2026-01-31"},
  "rows": [
    {"date": "2026-01-01", "revenue": 123456.78, "checks": 456, "avg_check": 270.74}
  ],
  "totals": {"revenue": 3456789.10, "checks": 12034, "avg_check": 287.25}
}
```

## 10) Порядок внедрения (roadmap)

1. Поднять Docker Compose: `api + postgres + redis + bot`.
2. Подключить auth к iiko Cloud API и тестовый endpoint загрузки продаж.
3. Сделать raw/core загрузку и watermark.
4. Добавить `dm_revenue_daily` и 3-5 команд Telegram.
5. Подключить доставку и складские движения.
6. Добавить экспорт CSV/XLSX.
7. Настроить мониторинг, алерты, backup/restore.

## 11) Типичные ошибки и как избежать

- **Нет идемпотентности** → дубли в фактах.
  - Решение: `unique` ключи + upsert.
- **Большие окна загрузки** → таймауты API.
  - Решение: дробить интервалы (например, по 15–60 минут).
- **Смешение бизнес-даты и UTC** → неверные отчёты по сменам.
  - Решение: хранить и `utc_ts`, и `local_business_date`.
- **Бот читает только raw** → медленно.
  - Решение: вынести в materialized views.

## 12) Минимальный DDL-скелет (старт)

```sql
create table if not exists etl_watermark (
  source_name text primary key,
  last_success_from timestamptz,
  last_success_to timestamptz,
  updated_at timestamptz not null default now()
);

create table if not exists raw_events (
  id bigserial primary key,
  source_name text not null,
  payload jsonb not null,
  loaded_at timestamptz not null default now()
);

create table if not exists fact_sales (
  order_id text not null,
  item_id text not null,
  organization_id text not null,
  terminal_group_id text,
  business_date date not null,
  business_hour smallint,
  employee_id text,
  product_id text,
  category_id text,
  qty numeric(14,3) not null default 0,
  net_amount numeric(14,2) not null default 0,
  discount_amount numeric(14,2) not null default 0,
  tax_amount numeric(14,2) not null default 0,
  cost_amount numeric(14,2) not null default 0,
  primary key (order_id, item_id)
);
```

---

Если хотите, следующий шаг — могу дать **готовый шаблон проекта** (Docker Compose + FastAPI + PostgreSQL + aiogram + пример ETL-задачи для одного отчёта iiko), чтобы вы сразу запустили PoC за 1 день.
