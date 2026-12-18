---
name: tradingview-mcp
description: The user's own TradingView account through TradingView's official MCP (OAuth sign-in, paid plan, daily call quota by plan, personal use only): symbols (tradingview_search_symbols), quotes and candles (tradingview_get_symbol_data, tradingview_get_ohlcv), screener (tradingview_run_screener, tradingview_get_technicals_rating), news (tradingview_get_news), watchlists (tradingview_list_watchlists, tradingview_add_to_watchlist), price alerts (tradingview_create_alert, tradingview_list_alerts), Pine Script (tradingview_validate_pine_script, tradingview_run_pine_backtest). No broker orders. Always confirm before deleting a watchlist or alert. Remote server at https://api.mcp.ai/p_tradingview.
---

# MCP for TradingView — REST API skill

Você tem acesso à **MCP for TradingView** REST API na MCP.AI.

> Conecte a sua própria conta TradingView ao Claude, ChatGPT, Cursor ou ao seu agente e peça em português: cotações e candles históricos, screeners, rating técnico, notícias, documentos e transcrições de resultados, calendário econômico, watchlists, alertas de preço e Pine Script (validar, rodar e fazer backtest). Você entra na tela da própria TradingView; exige plano pago da TradingView e segue os termos de uso pessoal dela. Apagar pede a sua confirmação. Hospedado: uma URL, nada para instalar, grátis na MCP.AI. Beta.

## Base URL

```
https://api.mcp.ai/api/tradingview
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/tradingview/add/to/watchlist \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"watchlist_id":"...","symbols":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/tradingview/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (38)

#### `tradingview_add_to_watchlist`

Add symbols to a watchlist. A symbol already present is moved to the end. _(POST /api/tradingview/add/to/watchlist)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `watchlist_id` | string | Sim | Numeric id of the watchlist |
| `symbols` | string[] | Sim | Symbols in EXCHANGE:TICKER format |

#### `tradingview_create_alert`

Create a TradingView price alert (cross, cross_up, cross_down, greater, less). _(POST /api/tradingview/create/alert)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `symbol` | string | Sim | Symbol in EXCHANGE:TICKER format, e.g. NASDAQ:AAPL (use search_symbols to resolve a name) |
| `price` | number | Não | Price threshold |
| `condition` | string | Não | Default cross (cross, cross_up, cross_down, greater, less) |
| `conditions` | object[] | Não | Raw condition payload, overrides price and condition (single price condition only) |
| `message` | string | Não | Message shown when the alert fires, max 4000 chars |
| `name` | string | Não | Alert name, max 300 chars |
| `resolution` | string | Não | Chart resolution the alert is evaluated on: 1, 60, 1D... Default 1 |
| `expiration` | string | Não | ISO expiration time. Default now + 30 days |
| `auto_deactivate` | boolean | Não | Deactivate after the first fire. Default false |
| `email` | boolean | Não | Send email on fire. Default false |
| `mobile_push` | boolean | Não | Send mobile push on fire. Default true |
| `popup` | boolean | Não | Show popup on fire. Default true |

#### `tradingview_create_pine_script`

Save code as a new private script in the user's TradingView account (nothing is published). _(POST /api/tradingview/create/pine/script)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `code` | string | Sim | Full Pine Script source of the new script |
| `name` | string | Não | Script name, max 128 chars. Default the title from indicator()/strategy()/library() |

#### `tradingview_create_watchlist`

Create a new watchlist, optionally with initial symbols. _(POST /api/tradingview/create/watchlist)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `name` | string | Não | Name of the new watchlist, max 500 chars |
| `symbols` | string[] | Não | Initial symbols in EXCHANGE:TICKER format |

#### `tradingview_delete_alert`

Delete alerts by ids; their fire history is deleted too. _(POST /api/tradingview/delete/alert)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `alert_ids` | integer[] | Sim | Alert ids |

#### `tradingview_delete_watchlist`

Delete a watchlist. _(POST /api/tradingview/delete/watchlist)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `watchlist_id` | string | Sim | Numeric id of the watchlist |

#### `tradingview_get_active_watchlist`

Get the active watchlist with its symbols. _(POST /api/tradingview/get/active/watchlist)_

#### `tradingview_get_alerts`

Full payload of specific alerts by id, including raw conditions (message and webhook URL are filtered out). _(POST /api/tradingview/get/alerts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `alert_ids` | integer[] | Sim | Alert ids |

#### `tradingview_get_alerts_log`

Alert fire history: when each alert fired, with symbol, message and webhook delivery status. _(POST /api/tradingview/get/alerts/log)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `days` | integer | Não | Look-back window in days. Default 7 |
| `symbol` | string | Não | Filter by symbol |
| `limit` | integer | Não | Max events, default 100, cap 2000 |

#### `tradingview_get_document_view`

Text of a document view (summary or transcript) by views[].id from get_documents. _(POST /api/tradingview/get/document/view)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `view_id` | string | Sim | View id from get_documents, verbatim |

#### `tradingview_get_documents`

Filings and transcripts (10-K, 10-Q, 8-K, earnings calls) for a symbol, with view ids for get_document_view. _(POST /api/tradingview/get/documents)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `symbol` | string | Sim | Symbol in EXCHANGE:TICKER format, e.g. NASDAQ:AAPL (use search_symbols to resolve a name) |
| `category` | string | Não | all, annual_reports, quarterly_reports, interim_reports, company_events, insider_transactions, transcripts, presentations, press_releases, other; also 10-K, 10-Q, 8-K |
| `event` | string | Não |  (earning, corporate_event) |
| `start_date` | string | Não | RFC3339 start of the event-date window, inclusive |
| `end_date` | string | Não | RFC3339 end of the event-date window, inclusive |
| `limit` | integer | Não | Max documents. Default 20 |

#### `tradingview_get_economic_calendar`

Macro events (CPI, GDP, rates) filtered by countries, currencies, category and importance. _(POST /api/tradingview/get/economic/calendar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `countries` | string | Não | Comma-separated two-letter country codes plus regions like EU. Default US |
| `currencies` | string | Não | Comma-separated ISO currency codes, e.g. USD,BRL,EUR |
| `category` | string | Não | gdp, bonds, business, consumer, goverment, health, housing, labor, money, prices, trade, taxes. Default all |
| `date_from` | string | Não | UTC. Default today 00:00 |
| `date_to` | string | Não | UTC. Default today 23:59 |
| `min_importance` | integer | Não | -1 all, 0 medium and high, 1 high only. Default -1 |

#### `tradingview_get_economic_data`

Time series for an economic indicator, e.g. _(POST /api/tradingview/get/economic/data)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `symbol` | string | Sim | ECONOMICS:<COUNTRY><INDICATOR>, e.g. ECONOMICS:USIRYY |
| `date_from` | string | Não | Start of the series window, inclusive (YYYY-MM-DD or RFC3339) |
| `date_to` | string | Não | End of the series window, inclusive (YYYY-MM-DD or RFC3339) |

#### `tradingview_get_economic_symbols`

Catalog of economic tickers accepted by get_economic_data. _(POST /api/tradingview/get/economic/symbols)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `country` | string | Não | Two-letter country or region code, e.g. US, DE, EU, BR |
| `category` | string | Não | gdp, lbr, prce, hlth, mny, trd, gov, bsnss, cnsm, hse, txs, enrg, clmt |
| `search` | string | Não | Substring of the indicator code or name, e.g. inflation |

#### `tradingview_get_news`

Latest news headlines for a symbol (id, title, published, provider, link...). _(POST /api/tradingview/get/news)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `symbol` | string | Sim | Symbol in EXCHANGE:TICKER format, e.g. NASDAQ:AAPL (use search_symbols to resolve a name) |
| `lang` | string | Não | en, pt, es, de, fr, it, ja, zh-Hans... Default en |
| `limit` | integer | Não | Headlines per call, default 25, cap 200 |
| `offset` | integer | Não | Skip this many newest headlines |

#### `tradingview_get_news_story`

Full text of a news story by its id from get_news. _(POST /api/tradingview/get/news/story)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | Story id from get_news |
| `lang` | string | Não | ISO 639-1 language code. Default en |
| `user_prostatus` | string | Não | Default non_pro (pro, non_pro) |
| `user_country` | string | Não | ISO country code |

#### `tradingview_get_ohlcv`

Historical OHLCV bars for a symbol at an interval. _(POST /api/tradingview/get/ohlcv)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `symbol` | string | Sim | Symbol in EXCHANGE:TICKER format, e.g. NASDAQ:AAPL (use search_symbols to resolve a name) |
| `interval` | string | Não | 1m, 5m, 15m, 30m, 1h, 4h, 1D, 1W, M. Default 1D |
| `count` | integer | Não | Max bars in this response, default 300; capped to 5000 (rows) / 8000 (columns) |
| `date_from` | string | Não | Inclusive start of the window (YYYY-MM-DD or RFC3339) |
| `date_to` | string | Não | Inclusive end of the window; pass next_date_to from the previous response to page back (YYYY-MM-DD or RFC3339) |
| `format` | string | Não | rows (default) or columns (~40% smaller) (rows, columns) |
| `summary` | boolean | Não | Omit raw bars and return aggregate statistics only |

#### `tradingview_get_pine_script_info`

Compact script description: kind, title, overlay, inputs (ids in_0, in_1... _(POST /api/tradingview/get/pine/script/info)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `code` | string | Não | Pine Script source to compile without saving (or use script_id) |
| `script_id` | string | Não | USER;..., PUB;... or STD;... id from search_pine_scripts or create_pine_script |
| `version` | string | Não | Version, e.g. 1.0, only with script_id. Default the latest |

#### `tradingview_get_pine_script_source`

Source code of a saved or open-source published script (protected/invite-only and other users' saved scripts return access_denied). _(POST /api/tradingview/get/pine/script/source)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `script_id` | string | Sim | USER;..., PUB;... or STD;... id from search_pine_scripts or create_pine_script |
| `version` | string | Não | Version, e.g. 1.0. Default the latest |

#### `tradingview_get_screener_columns`

Catalog of screener column names accepted by get_symbol_data, get_symbol_data_batch and run_screener. _(POST /api/tradingview/get/screener/columns)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `market` | string | Não | stock, etf, crypto, bond, all. Default all |
| `group` | string | Não | One group with full details, e.g. technicals, price, performance |
| `search` | string | Não | Substring of the column name or description |

#### `tradingview_get_symbol_data`

Arbitrary TradingView screener columns for one symbol (stocks, ETFs, crypto, forex, futures, indices, bonds). _(POST /api/tradingview/get/symbol/data)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `symbol` | string | Sim | Symbol in EXCHANGE:TICKER format, e.g. NASDAQ:AAPL (use search_symbols to resolve a name) |
| `columns` | string[] | Não | Screener columns (see get_screener_columns). Default: name description close change change_abs volume |

#### `tradingview_get_symbol_data_batch`

Quotes or screener columns for up to 50 symbols in one call. _(POST /api/tradingview/get/symbol/data/batch)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `symbols` | string[] | Sim | Up to 50 symbols in EXCHANGE:TICKER format |
| `columns` | string[] | Não | Screener columns (see get_screener_columns). Default: name description close change change_abs volume |

#### `tradingview_get_technicals_rating`

Single-timeframe indicator snapshot: RSI, Stoch, CCI, ADX, MACD, Momentum, AO, EMA/SMA 10-200, VWMA, HullMA, plus Recommend aggregates (summary, MA, other). _(POST /api/tradingview/get/technicals/rating)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `symbol` | string | Sim | Symbol in EXCHANGE:TICKER format, e.g. NASDAQ:AAPL (use search_symbols to resolve a name) |
| `interval` | string | Não | 1m, 5m, 15m, 30m, 1h, 2h, 4h, 1D, 1W, 1M. Default 1D |

#### `tradingview_get_watchlist`

Get a watchlist with its symbols by id. _(POST /api/tradingview/get/watchlist)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `watchlist_id` | string | Sim | Numeric id of the watchlist; the id from a shared link /watchlists/{id}/ is valid |

#### `tradingview_list_alerts`

All user alerts, active and inactive: alert_id, name, symbol, active, condition_type, threshold, resolution, timestamps. _(POST /api/tradingview/list/alerts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `symbol` | string | Não | Filter by symbol |
| `active` | boolean | Não | Filter by active state |

#### `tradingview_list_watchlists`

List the user's TradingView watchlists. _(POST /api/tradingview/list/watchlists)_

#### `tradingview_remove_from_watchlist`

Remove symbols from a watchlist. _(POST /api/tradingview/remove/from/watchlist)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `watchlist_id` | string | Sim | Numeric id of the watchlist |
| `symbols` | string[] | Sim | Symbols in EXCHANGE:TICKER format |

#### `tradingview_restart_alerts`

Resume paused alerts without recreating them. _(POST /api/tradingview/restart/alerts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `alert_ids` | integer[] | Sim | Alert ids |

#### `tradingview_run_pine_backtest`

Backtest a Pine strategy on a symbol and timeframe and return a compact Strategy Tester report (net profit, drawdown, win rate, Sharpe, latest trades). _(POST /api/tradingview/run/pine/backtest)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `code` | string | Não | Pine strategy source to backtest without saving (or use script_id) |
| `script_id` | string | Não | USER;..., PUB;... or STD;... id from search_pine_scripts or create_pine_script |
| `version` | string | Não | Version, e.g. 1.0, only with script_id. Default the latest |
| `inputs` | object | Não | Input values by id from metainfo.inputs, e.g. {"in_0": 21}; omitted inputs keep their defaults |
| `symbol` | string | Sim | Symbol in EXCHANGE:TICKER format, e.g. NASDAQ:AAPL (use search_symbols to resolve a name) |
| `timeframe` | string | Não | 1m, 5m, 15m, 30m, 1h, 4h, 1D, 1W, 1M. Default 1D |
| `date_from` | string | Não | Start of the backtest period; enables Deep Backtesting (plan permitting) |
| `date_to` | string | Não | Inclusive end of the period, default now; requires date_from |
| `include_trades` | integer | Não | Latest closed trades to return, default 20, max 200 |
| `include_raw` | boolean | Não | Also return raw_performance as the server sent it |

#### `tradingview_run_pine_indicator`

Calculate a Pine script on a symbol and timeframe on TradingView's servers and return the plot values of the latest bars. _(POST /api/tradingview/run/pine/indicator)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `code` | string | Não | Pine Script source to compile and run without saving (or use script_id) |
| `script_id` | string | Não | USER;..., PUB;... or STD;... id from search_pine_scripts or create_pine_script |
| `version` | string | Não | Version, e.g. 1.0, only with script_id. Default the latest |
| `inputs` | object | Não | Input values by id from metainfo.inputs, e.g. {"in_0": 21}; omitted inputs keep their defaults |
| `symbol` | string | Sim | Symbol in EXCHANGE:TICKER format, e.g. NASDAQ:AAPL (use search_symbols to resolve a name) |
| `timeframe` | string | Não | 1m, 5m, 15m, 30m, 1h, 4h, 1D, 1W, 1M. Default 1D |
| `calc_bars_count` | integer | Não | Bars of history to calculate on, default 300 |
| `return_bars` | integer | Não | Latest bars of values to return, default 50, max 1000 |
| `format` | string | Não | Default rows (rows, columns) |

#### `tradingview_run_screener`

Run the TradingView screener with filters, sorting, presets and column selection. _(POST /api/tradingview/run/screener)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `market` | string | Não | america, brazil, crypto, forex, futures, bonds, cfd, uk, germany, india, japan... Default america |
| `filters` | object | Não | {field: [min, max]} (null side is unbounded) plus keys index and analyst_rating |
| `sort_by` | string | Não | Column to sort by. Default volume |
| `sort_order` | string | Não | Default desc (asc, desc) |
| `limit` | integer | Não | Max rows, default 100, cap 1000 |
| `columns` | string[] | Não | Screener columns (see get_screener_columns). Default: name description close change change_abs volume |
| `symbol_types` | string[] | Não | Instrument types, e.g. ["stock"] |
| `filter_preset` | string | Não | pullback_with_reversal, breakout_with_volume, oversold_healthy, relative_strength, new_highs |
| `symbolset` | string[] | Não | Explicit symbol universe, e.g. ["SYML:SP;SPX"] |

#### `tradingview_search_pine_scripts`

Find Pine indicators and strategies in the user's own scripts, TradingView built-ins and community publications. _(POST /api/tradingview/search/pine/scripts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `query` | string | Sim | Script name, title or short title |
| `scope` | string | Não | Default all (all, mine, standard, public) |
| `kind` | string | Não | Default all (all, indicator, strategy) |
| `limit` | integer | Não | Max scripts, default 20, max 50 |

#### `tradingview_search_symbols`

Resolve a ticker or company name into EXCHANGE:TICKER symbols via fuzzy search. _(POST /api/tradingview/search/symbols)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `query` | string | Sim | Ticker, company name or description |
| `type_filter` | string | Não | stock, etf, bond, forex, index, futures, crypto. Default all |

#### `tradingview_stop_alerts`

Pause alerts without deleting them (id, history and settings are kept). _(POST /api/tradingview/stop/alerts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `alert_ids` | integer[] | Sim | Alert ids |

#### `tradingview_update_alert`

Update settings of an existing alert (message, name, expiration, notifications) and restart it. _(POST /api/tradingview/update/alert)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `alert_id` | integer | Sim | Alert id from create_alert or list_alerts |
| `message` | string | Não |  |
| `name` | string | Não |  |
| `expiration` | string | Não | New ISO expiration; empty string removes expiration (premium) |
| `auto_deactivate` | boolean | Não |  |
| `email` | boolean | Não |  |
| `mobile_push` | boolean | Não |  |
| `popup` | boolean | Não |  |

#### `tradingview_update_pine_script`

Save new code as the next version of the user's own saved script (USER;...). _(POST /api/tradingview/update/pine/script)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `script_id` | string | Sim | Id of the user's own saved script (USER;...) |
| `code` | string | Sim | The full new source, not a diff |

#### `tradingview_update_watchlist`

Change the name and/or description of an existing watchlist. _(POST /api/tradingview/update/watchlist)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `watchlist_id` | string | Sim | Numeric id of the watchlist |
| `name` | string | Não | New name, max 500 chars |
| `description` | string | Não | New description text |

#### `tradingview_validate_pine_script`

Check Pine Script code without saving: returns valid plus compiler errors[] and warnings[] with line/column. _(POST /api/tradingview/validate/pine/script)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `code` | string | Sim | Full Pine Script source |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_tradingview` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
