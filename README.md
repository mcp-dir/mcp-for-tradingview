# MCP for TradingView (your own account, beta)

### Your own TradingView account inside Claude, ChatGPT and AI agents

> ⚠️ Independent connector by MCP.AI, not affiliated with, sponsored or endorsed by TradingView. TradingView is a trademark of TradingView, Inc., named only to identify the platform.

Connect your own TradingView account to Claude, ChatGPT, Cursor or your own agent and ask in plain language: quotes and historical candles, screeners, technical ratings, news, filings and earnings transcripts, the economic calendar, watchlists, price alerts and Pine Script (validate, run and backtest). You sign in on TradingView's own screen; it needs a paid TradingView plan and follows TradingView's personal-use terms. Deleting asks for your confirmation. Hosted: one URL, nothing to install, free on MCP.AI. Beta.

- 📈 **Market data**: quotes, historical candles (OHLCV), economic indicators
- 🔎 **Screener**: run screens, symbol data in batch, technical rating
- 📰 **News and documents**: news stories, filings and earnings call transcripts
- 🗓️ **Economic calendar**
- ⭐ **Watchlists**: list, create, edit, delete (with confirmation)
- 🔔 **Price alerts**: create, pause, resume, delete (with confirmation), fire history
- 🧪 **Pine Script**: search, validate, create, run indicators and backtest strategies
- 🌐 **Mirrored REST API** for your backend, on top of MCP

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for TradingView` and **URL** `https://api.mcp.ai/p_tradingview`.

### Cursor

[➕ Install MCP for TradingView in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=tradingview&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF90cmFkaW5ndmlldyJ9)

### VS Code (Copilot Chat)

[➕ Install MCP for TradingView in VS Code](vscode:mcp/install?name=tradingview&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_tradingview%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_tradingview
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How is AAPL doing today and what is its daily technical rating?
Screen US stocks with RSI below 30 and relative volume above 1.5
Create an alert when Binance BTCUSDT crosses 100k
Backtest a 9/21 moving average crossover on the AAPL daily chart over the last year
```

---

## 38 tools available

| Tool | Description |
|---|---|
| `tradingview_list_watchlists` | List the user's TradingView watchlists. |
| `tradingview_get_watchlist` | Get a watchlist with its symbols by id. |
| `tradingview_get_active_watchlist` | Get the active watchlist with its symbols. |
| `tradingview_create_watchlist` | Create a new watchlist, optionally with initial symbols. |
| `tradingview_delete_watchlist` | Delete a watchlist. |
| `tradingview_add_to_watchlist` | Add symbols to a watchlist. A symbol already present is moved to the end. |
| `tradingview_remove_from_watchlist` | Remove symbols from a watchlist. |
| `tradingview_update_watchlist` | Change the name and/or description of an existing watchlist. |
| `tradingview_get_ohlcv` | Historical OHLCV bars for a symbol at an interval. |
| `tradingview_get_economic_data` | Time series for an economic indicator, e.g. |
| `tradingview_get_economic_symbols` | Catalog of economic tickers accepted by get_economic_data. |
| `tradingview_search_symbols` | Resolve a ticker or company name into EXCHANGE:TICKER symbols via fuzzy search. |
| `tradingview_get_symbol_data` | Arbitrary TradingView screener columns for one symbol (stocks, ETFs, crypto, forex, futures, indices, bonds). |
| `tradingview_run_screener` | Run the TradingView screener with filters, sorting, presets and column selection. |
| `tradingview_get_symbol_data_batch` | Quotes or screener columns for up to 50 symbols in one call. |
| `tradingview_get_screener_columns` | Catalog of screener column names accepted by get_symbol_data, get_symbol_data_batch and run_screener. |
| `tradingview_get_technicals_rating` | Single-timeframe indicator snapshot: RSI, Stoch, CCI, ADX, MACD, Momentum, AO, EMA/SMA 10-200, VWMA, HullMA, plus Recommend aggregates (summary, MA, other). |
| `tradingview_get_news` | Latest news headlines for a symbol (id, title, published, provider, link...). |
| `tradingview_get_news_story` | Full text of a news story by its id from get_news. |
| `tradingview_get_documents` | Filings and transcripts (10-K, 10-Q, 8-K, earnings calls) for a symbol, with view ids for get_document_view. |
| `tradingview_get_document_view` | Text of a document view (summary or transcript) by views[].id from get_documents. |
| `tradingview_get_economic_calendar` | Macro events (CPI, GDP, rates) filtered by countries, currencies, category and importance. |
| `tradingview_create_alert` | Create a TradingView price alert (cross, cross_up, cross_down, greater, less). |
| `tradingview_update_alert` | Update settings of an existing alert (message, name, expiration, notifications) and restart it. |
| `tradingview_delete_alert` | Delete alerts by ids; their fire history is deleted too. |
| `tradingview_stop_alerts` | Pause alerts without deleting them (id, history and settings are kept). |
| `tradingview_restart_alerts` | Resume paused alerts without recreating them. |
| `tradingview_list_alerts` | All user alerts, active and inactive: alert_id, name, symbol, active, condition_type, threshold, resolution, timestamps. |
| `tradingview_get_alerts` | Full payload of specific alerts by id, including raw conditions (message and webhook URL are filtered out). |
| `tradingview_get_alerts_log` | Alert fire history: when each alert fired, with symbol, message and webhook delivery status. |
| `tradingview_search_pine_scripts` | Find Pine indicators and strategies in the user's own scripts, TradingView built-ins and community publications. |
| `tradingview_get_pine_script_info` | Compact script description: kind, title, overlay, inputs (ids in_0, in_1... |
| `tradingview_get_pine_script_source` | Source code of a saved or open-source published script (protected/invite-only and other users' saved scripts return access_denied). |
| `tradingview_validate_pine_script` | Check Pine Script code without saving: returns valid plus compiler errors[] and warnings[] with line/column. |
| `tradingview_create_pine_script` | Save code as a new private script in the user's TradingView account (nothing is published). |
| `tradingview_update_pine_script` | Save new code as the next version of the user's own saved script (USER;...). |
| `tradingview_run_pine_indicator` | Calculate a Pine script on a symbol and timeframe on TradingView's servers and return the plot values of the latest bars. |
| `tradingview_run_pine_backtest` | Backtest a Pine strategy on a symbol and timeframe and return a compact Strategy Tester report (net profit, drawdown, win rate, Sharpe, latest trades). |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Free.

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this a TradingView product?**
No. It's an independent MCP.AI connector that uses TradingView's official MCP with your own account's sign-in. No affiliation, sponsorship or endorsement by TradingView.

**Do I need a paid TradingView plan?**
Yes, Essential or higher. TradingView caps calls per day by plan: 10 on Essential, 20 on Plus, 50 on Premium and 500 on Ultimate.

**Can I use it for a team or a bot?**
No. TradingView's terms allow personal use only: each person connects their own account and uses it for themselves. Don't share a toolkit with your account connected or plug it into a bot other people use.

**Does it place trades?**
No. It does not send orders to a broker. It reads market data (which may be delayed) and only changes your watchlists, price alerts and Pine scripts.

**How much does it cost?**
Free on MCP.AI. You only need your paid TradingView plan, billed by TradingView.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [tradingview@mcp.ai](mailto:tradingview@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-tradingview/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_tradingview` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
