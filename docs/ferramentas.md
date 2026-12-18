# Ferramentas

MCP for TradingView expõe 38 ferramentas.

### 1. `tradingview_list_watchlists`
**Input**: nenhum input

List the user's TradingView watchlists.

### 2. `tradingview_get_watchlist`
**Input**: `watchlist_id`, `watchlist_ids` (opcional)

Get a watchlist with its symbols by id.

### 3. `tradingview_get_active_watchlist`
**Input**: nenhum input

Get the active watchlist with its symbols.

### 4. `tradingview_create_watchlist`
**Input**: `name` (opcional), `symbols` (opcional)

Create a new watchlist, optionally with initial symbols.

### 5. `tradingview_delete_watchlist`
**Input**: `watchlist_id`, `watchlist_ids` (opcional)

Delete a watchlist.

### 6. `tradingview_add_to_watchlist`
**Input**: `watchlist_id`, `symbols`, `watchlist_ids` (opcional)

Add symbols to a watchlist. A symbol already present is moved to the end.

### 7. `tradingview_remove_from_watchlist`
**Input**: `watchlist_id`, `symbols`, `watchlist_ids` (opcional)

Remove symbols from a watchlist.

### 8. `tradingview_update_watchlist`
**Input**: `watchlist_id`, `name` (opcional), `description` (opcional), `watchlist_ids` (opcional)

Change the name and/or description of an existing watchlist.

### 9. `tradingview_get_ohlcv`
**Input**: `symbol`, `interval` (opcional), `count` (opcional), `date_from` (opcional), `date_to` (opcional), `format` (opcional), `summary` (opcional)

Historical OHLCV bars for a symbol at an interval.

### 10. `tradingview_get_economic_data`
**Input**: `symbol`, `date_from` (opcional), `date_to` (opcional)

Time series for an economic indicator, e.g.

### 11. `tradingview_get_economic_symbols`
**Input**: `country` (opcional), `category` (opcional), `search` (opcional)

Catalog of economic tickers accepted by get_economic_data.

### 12. `tradingview_search_symbols`
**Input**: `query`, `type_filter` (opcional)

Resolve a ticker or company name into EXCHANGE:TICKER symbols via fuzzy search.

### 13. `tradingview_get_symbol_data`
**Input**: `symbol`, `columns` (opcional)

Arbitrary TradingView screener columns for one symbol (stocks, ETFs, crypto, forex, futures, indices, bonds).

### 14. `tradingview_run_screener`
**Input**: `market` (opcional), `filters` (opcional), `sort_by` (opcional), `sort_order` (opcional), `limit` (opcional), `columns` (opcional), `symbol_types` (opcional), `filter_preset` (opcional), `symbolset` (opcional)

Run the TradingView screener with filters, sorting, presets and column selection.

### 15. `tradingview_get_symbol_data_batch`
**Input**: `symbols`, `columns` (opcional)

Quotes or screener columns for up to 50 symbols in one call.

### 16. `tradingview_get_screener_columns`
**Input**: `market` (opcional), `group` (opcional), `search` (opcional)

Catalog of screener column names accepted by get_symbol_data, get_symbol_data_batch and run_screener.

### 17. `tradingview_get_technicals_rating`
**Input**: `symbol`, `interval` (opcional)

Single-timeframe indicator snapshot: RSI, Stoch, CCI, ADX, MACD, Momentum, AO, EMA/SMA 10-200, VWMA, HullMA, plus Recommend aggregates (summary, MA, other).

### 18. `tradingview_get_news`
**Input**: `symbol`, `lang` (opcional), `limit` (opcional), `offset` (opcional)

Latest news headlines for a symbol (id, title, published, provider, link...).

### 19. `tradingview_get_news_story`
**Input**: `id`, `lang` (opcional), `user_prostatus` (opcional), `user_country` (opcional), `ids` (opcional)

Full text of a news story by its id from get_news.

### 20. `tradingview_get_documents`
**Input**: `symbol`, `category` (opcional), `event` (opcional), `start_date` (opcional), `end_date` (opcional), `limit` (opcional)

Filings and transcripts (10-K, 10-Q, 8-K, earnings calls) for a symbol, with view ids for get_document_view.

### 21. `tradingview_get_document_view`
**Input**: `view_id`, `view_ids` (opcional)

Text of a document view (summary or transcript) by views[].id from get_documents.

### 22. `tradingview_get_economic_calendar`
**Input**: `countries` (opcional), `currencies` (opcional), `category` (opcional), `date_from` (opcional), `date_to` (opcional), `min_importance` (opcional)

Macro events (CPI, GDP, rates) filtered by countries, currencies, category and importance.

### 23. `tradingview_create_alert`
**Input**: `symbol`, `price` (opcional), `condition` (opcional), `conditions` (opcional), `message` (opcional), `name` (opcional), `resolution` (opcional), `expiration` (opcional), `auto_deactivate` (opcional), `email` (opcional), `mobile_push` (opcional), `popup` (opcional)

Create a TradingView price alert (cross, cross_up, cross_down, greater, less).

### 24. `tradingview_update_alert`
**Input**: `alert_id`, `message` (opcional), `name` (opcional), `expiration` (opcional), `auto_deactivate` (opcional), `email` (opcional), `mobile_push` (opcional), `popup` (opcional), `alert_ids` (opcional)

Update settings of an existing alert (message, name, expiration, notifications) and restart it.

### 25. `tradingview_delete_alert`
**Input**: `alert_ids`

Delete alerts by ids; their fire history is deleted too.

### 26. `tradingview_stop_alerts`
**Input**: `alert_ids`

Pause alerts without deleting them (id, history and settings are kept).

### 27. `tradingview_restart_alerts`
**Input**: `alert_ids`

Resume paused alerts without recreating them.

### 28. `tradingview_list_alerts`
**Input**: `symbol` (opcional), `active` (opcional)

All user alerts, active and inactive: alert_id, name, symbol, active, condition_type, threshold, resolution, timestamps.

### 29. `tradingview_get_alerts`
**Input**: `alert_ids`

Full payload of specific alerts by id, including raw conditions (message and webhook URL are filtered out).

### 30. `tradingview_get_alerts_log`
**Input**: `days` (opcional), `symbol` (opcional), `limit` (opcional)

Alert fire history: when each alert fired, with symbol, message and webhook delivery status.

### 31. `tradingview_search_pine_scripts`
**Input**: `query`, `scope` (opcional), `kind` (opcional), `limit` (opcional)

Find Pine indicators and strategies in the user's own scripts, TradingView built-ins and community publications.

### 32. `tradingview_get_pine_script_info`
**Input**: `code` (opcional), `script_id` (opcional), `version` (opcional), `script_ids` (opcional)

Compact script description: kind, title, overlay, inputs (ids in_0, in_1...

### 33. `tradingview_get_pine_script_source`
**Input**: `script_id`, `version` (opcional), `script_ids` (opcional)

Source code of a saved or open-source published script (protected/invite-only and other users' saved scripts return access_denied).

### 34. `tradingview_validate_pine_script`
**Input**: `code`

Check Pine Script code without saving: returns valid plus compiler errors[] and warnings[] with line/column.

### 35. `tradingview_create_pine_script`
**Input**: `code`, `name` (opcional)

Save code as a new private script in the user's TradingView account (nothing is published).

### 36. `tradingview_update_pine_script`
**Input**: `script_id`, `code`, `script_ids` (opcional)

Save new code as the next version of the user's own saved script (USER;...).

### 37. `tradingview_run_pine_indicator`
**Input**: `code` (opcional), `script_id` (opcional), `version` (opcional), `inputs` (opcional), `symbol`, `timeframe` (opcional), `calc_bars_count` (opcional), `return_bars` (opcional), `format` (opcional), `script_ids` (opcional)

Calculate a Pine script on a symbol and timeframe on TradingView's servers and return the plot values of the latest bars.

### 38. `tradingview_run_pine_backtest`
**Input**: `code` (opcional), `script_id` (opcional), `version` (opcional), `inputs` (opcional), `symbol`, `timeframe` (opcional), `date_from` (opcional), `date_to` (opcional), `include_trades` (opcional), `include_raw` (opcional), `script_ids` (opcional)

Backtest a Pine strategy on a symbol and timeframe and return a compact Strategy Tester report (net profit, drawdown, win rate, Sharpe, latest trades).

## Prompts de exemplo

```
Como está a PETR4 hoje e qual o rating técnico no diário?
Roda um screener de ações americanas com RSI abaixo de 30 e volume relativo acima de 1,5
Cria um alerta quando o BTCUSDT da Binance cruzar 100 mil
Faz o backtest de um cruzamento de médias de 9 e 21 no diário da VALE3 no último ano
```
