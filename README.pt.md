# MCP for TradingView

### A sua própria conta TradingView dentro do Claude, ChatGPT e agentes de IA

> ⚠️ Conector independente da MCP.AI, sem afiliação, patrocínio nem endosso da TradingView. TradingView é marca da TradingView, Inc., citada só para identificar a plataforma.

Conecte a sua própria conta TradingView ao Claude, ChatGPT, Cursor ou ao seu agente e peça em português: cotações e candles históricos, screeners, rating técnico, notícias, documentos e transcrições de resultados, calendário econômico, watchlists, alertas de preço e Pine Script (validar, rodar e fazer backtest). Você entra na tela da própria TradingView; exige plano pago da TradingView e segue os termos de uso pessoal dela. Apagar pede a sua confirmação. Hospedado: uma URL, nada para instalar, grátis na MCP.AI. Beta.

- 📈 **Dados de mercado**: cotações, candles históricos (OHLCV), indicadores econômicos
- 🔎 **Screener**: rodar screeners, dados de vários símbolos, rating técnico
- 📰 **Notícias e documentos**: notícias, documentos de empresas e transcrições de resultados
- 🗓️ **Calendário econômico**
- ⭐ **Watchlists**: listar, criar, editar, apagar (com confirmação)
- 🔔 **Alertas de preço**: criar, pausar, retomar, apagar (com confirmação), histórico de disparos
- 🧪 **Pine Script**: buscar, validar, criar, rodar indicadores e fazer backtest de estratégias
- 🌐 **API REST espelhada** para o seu backend, além do MCP

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP for TradingView` e **URL** `https://api.mcp.ai/p_tradingview`.

### Cursor

[➕ Instalar MCP for TradingView no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=tradingview&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF90cmFkaW5ndmlldyJ9)

### VS Code (Copilot Chat)

[➕ Instalar MCP for TradingView no VS Code](vscode:mcp/install?name=tradingview&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_tradingview%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_tradingview
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Como está a PETR4 hoje e qual o rating técnico no diário?
Roda um screener de ações americanas com RSI abaixo de 30 e volume relativo acima de 1,5
Cria um alerta quando o BTCUSDT da Binance cruzar 100 mil
Faz o backtest de um cruzamento de médias de 9 e 21 no diário da VALE3 no último ano
```

---

## 38 ferramentas disponíveis

| Tool | Descrição |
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

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Grátis.

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**É um produto da TradingView?**
Não. É um conector independente da MCP.AI que usa o MCP oficial da TradingView com o login da sua própria conta. Sem afiliação, patrocínio nem endosso da TradingView.

**Preciso de plano pago da TradingView?**
Sim, Essential ou superior. A TradingView limita as chamadas por dia conforme o plano: 10 no Essential, 20 no Plus, 50 no Premium e 500 no Ultimate.

**Posso usar numa equipe ou num bot?**
Não. Os termos da TradingView permitem só uso pessoal: cada pessoa conecta a própria conta e usa para si. Não compartilhe um toolkit com a sua conta conectada nem ligue ele a um bot que outras pessoas usam.

**Ele opera na corretora?**
Não. Ele não envia ordens para corretora. Lê dados de mercado (que podem vir com atraso) e mexe só nas suas watchlists, alertas de preço e scripts Pine.

**Quanto custa?**
Grátis na MCP.AI. Você só precisa do seu plano pago da TradingView, cobrado pela própria TradingView.

**O servidor é open source?**
O servidor é proprietário (hospedado). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [tradingview@mcp.ai](mailto:tradingview@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-tradingview/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_tradingview` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
