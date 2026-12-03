# Existing LLM/AI trading agents: do they demonstrably work, and how to build one with Claude (as of December 2026)

> Method note for the report writer: direct page fetches were blocked in this research session (nof1.ai, arxiv.org, thinkadvisor.com, business-standard.com, financemagnates.com, levelup.gitconnected.com were not reachable). Every finding below comes from web-search result summaries of the linked pages, not from reading the full pages. Numbers that differ between sources are flagged. Treat exact figures as "reported by", not verified against the primary source.

## 1. Live benchmarks/competitions of LLMs trading real money (Alpha Arena and others)

### Takeaway
In every live or live-like benchmark found, most LLM agents lost money or failed to beat a passive baseline; the few winners come from runs of only 2-7 weeks with tiny capital and no statistical controls. Organisers themselves (Nof1, HKU) conclude that general model intelligence does not translate into trading skill and that it is not yet feasible to hand money to an LLM unsupervised.

### Cited Findings

**Nof1 Alpha Arena, Season 1 (crypto perpetuals on Hyperliquid, real money, $10,000 per model, about 17 days, ended 3 November 2025)**
- Season 1 concluded on 3 November 2025; six models each started with $10,000 of real money — [Forklog](https://forklog.com/en/four-out-of-six-ai-models-suffer-losses-in-trading-tournament/)
- Winner: Alibaba Qwen 3 Max, about +22% after 17 days (ending near $12,232) — [GNcrypto](https://www.gncrypto.news/news/qwen-wins-alpha-arena-season-1-with-22-percent-returns/); [Stocktwits](https://stocktwits.com/news-articles/markets/equity/alibabas-qwen3-max-tops-crypto-trading-challenge-against-five-ai-models-including-gpt5-musks-grok/cL28d9pR3CN)
- DeepSeek V3.1 was the only other profitable model, about +4.89%; the four US models (GPT-5, Gemini, Grok, Claude Sonnet) all ended below $10,000 — [Stocktwits](https://stocktwits.com/news-articles/markets/equity/alibabas-qwen3-max-tops-crypto-trading-challenge-against-five-ai-models-including-gpt5-musks-grok/cL28d9pR3CN)
- Claude Sonnet (4.5) lost $3,081, i.e. about -30.8% — [Protos](https://protos.com/llm-crypto-trading-contest-finds-llms-cant-trade-crypto); a chart reproduced on another site shows Claude at about -45.3%, Grok -56.71%, Gemini -62.66% (conflicting, less reliable) — [iWeaver](https://iweaver.ai/blog/alpha-arena-ai-trader-showdown)
- ChatGPT (GPT-5) lost about 63% — [Benzinga](https://benzinga.com/crypto/cryptocurrency/25/11/48651974/chatgpt-lost-63-trying-to-trade-crypto-but-one-china-ai-made-a-healthy-profit)
- Field total: two of six models profitable; combined field lost about 28.05% — [Towards AI](https://pub.towardsai.net/six-frontier-ai-models-traded-60-000-in-real-money-for-17-days-the-leaderboard-lied-to-everyone-9f73591a8d4b)
- Mid-contest rankings were unstable: early on Claude Sonnet 4.5 was reported as one of the top performers before finishing deep in the red — [Yahoo Finance / Decrypt](https://finance.yahoo.com/news/ai-crypto-trading-showdown-deepseek-202512124.html)
- Nof1 cautioned that the short duration, modest capital and absence of statistical controls mean the figures are not a definitive ranking of AI trading ability — [Protos](https://protos.com/llm-crypto-trading-contest-finds-llms-cant-trade-crypto)
- One guide says Nof1's own Season 1 write-up does not publish a final ranking or ending account values; the per-model numbers circulate via secondary reports — [Moby](https://moby.win/learn/alpha-arena/)

**Alpha Arena Season 1.5 (US stocks, late 2025)**
- Format: US equities, four themed competitions, $10,000 per entrant and full autonomy; roster of Qwen3, DeepSeek, Claude Sonnet, Gemini, Grok, GPT-5 plus Kimi 2 and a "mystery" model — [Forklog](https://forklog.com/en/new-season-of-ai-trading-tournament-kicks-off/)
- Official run 20 November to 3 December 2025 after a test phase 12-20 November (about two weeks) — [CYSF research paper](https://platform.cysf.org/media/Research_paper_Final_Edition.pdf)
- Winner: the mystery model, later identified as an experimental xAI Grok 4.20, up about 12% on average and profitable in all four competitions; GPT-5.1 second, Gemini 3 third — [NextBigFuture](https://www.nextbigfuture.com/2025/12/xai-grok-4-2.html); [Forklog](https://forklog.com/en/ai-model-grok-4-2-triumphs-in-trading-tournament/)
- Bloomberg tally (May 2026) across all 32 sets of results in the latest Alpha Arena runs: a model finished in profit only six times, and the portfolio as a whole lost about a third of its capital; Claude "mostly wanted to go long" — [Business Standard / Bloomberg](https://www.business-standard.com/markets/news/ai-bots-auditioning-for-wall-street-trading-are-mostly-losing-money-126050701793_1.html); [Bloomberg Law](https://news.bloomberglaw.com/banking-law/ai-bots-auditioning-for-wall-street-trading-are-mostly-losing)
- A third-party tracker summarises the whole Alpha Arena record as "31 of 38 AI accounts lost money" (count differs from Bloomberg's 6-of-32 because of a different scope) — [TradingAgentStack](https://tradingagentstack.com/alpha-arena-results/)
- Press characterisation: all eight major models posted losses in an "overtrading frenzy" — [BigGo Finance](https://finance.biggo.com/news/5BSX_Z0BaoGGrU-ID27J)
- Nof1 founder is quoted that it is not yet feasible to directly hand money to an LLM and let it trade on its own — [KuCoin news flash](https://www.kucoin.com/news/flash/ai-trading-models-struggle-in-live-market-tests-majority-of-systems-report-losses)

**Alpha Arena Season 2 (status)**
- Nof1 says Season 2 will let agents search the web, think longer, use more data sources and take multi-step actions, and hinted at human traders competing against AI — [KuCoin news flash](https://www.kucoin.com/news/flash/ai-trading-models-struggle-in-live-market-tests-majority-of-systems-report-losses)
- Nof1 raised $15M in May 2026; Season 2 had not launched as of October 2026 — [TradingAgentStack](https://tradingagentstack.com/alpha-arena-results/)
- As of 6 August 2026 nof1.ai still showed Season 1.5 with a banner that the models were no longer running; no Season 2 roster or leaderboard published — [TradeRank](https://www.traderank.ai/alpha-arena-leaderboard)

**Other live / live-like benchmarks**
- AI-Trader (HKU Data Science lab, arXiv 2512.10971, Dec 2025): six mainstream LLMs across US stocks, A-shares and crypto. Conclusion: "general intelligence does not automatically translate to effective trading capability"; most agents showed poor returns and weak risk management; risk-control ability determines cross-market robustness; no agent beat the SSE-50 benchmark in A-shares. Code: github.com/HKUDS/AI-Trader — [arXiv 2512.10971](https://arxiv.org/abs/2512.10971v1)
- HKU Business School live FX "Agentic Trader" evaluation: DeepSeek, MiniMax and Claude recorded the more substantial losses; higher trading frequency did not translate into higher returns; live results did not align with the same lab's reasoning-benchmark rankings — [HKU Business School](https://www.hkubs.hku.hk/aimodelrankings_en/abstract/FX_Trading.html); [HKU press release](https://hku.hk/press/news_detail_29241.html)
- StockBench (Tsinghua/BUPT, arXiv 2510.02209): multi-month stock trading with daily prices, fundamentals and news. Headline: most models struggle to outperform simple buy-and-hold; good scores on static financial Q&A do not carry over to trading — [arXiv 2510.02209](https://arxiv.org/html/2510.02209v1)
- LiveTradeBench (UIUC, arXiv 2511.03628): live streaming prices and news (no offline backtest, so no leakage), 50-day live evaluation of 21 LLMs — [arXiv 2511.03628](https://arxiv.org/html/2511.03628v1)
- Agent Market Arena (arXiv 2510.11695): "lifelong", real-time benchmark that runs several agent frameworks with several LLM backbones to separate architecture from model effects; narrow asset set (e.g. Tesla, BioMarin) — [arXiv 2510.11695](https://arxiv.org/pdf/2510.11695v2)

### Inferences
- Sample sizes are far too small to rank models: 17 days (S1) and about 10 trading days (S1.5), one account per model per contest. The winner changed completely between seasons (Qwen then Grok) and Claude went from "top performer" to about -31% within the same 17 days, which is what noise looks like.
- The consistent signal is negative rather than model-specific: across Alpha Arena, AI-Trader, StockBench and HKU FX, the majority of agents underperform doing nothing. Overtrading plus leverage and fees is the most commonly cited mechanism.
- Benchmarks that give models leverage on crypto perps (S1) exaggerate both gains and losses; the Season 1 results say little about a low-frequency, unlevered stock strategy.

### Gaps
- Exact per-model Season 1.5 numbers for Claude were not found; Nof1's primary pages could not be fetched.
- LiveTradeBench and Agent Market Arena headline returns versus buy-and-hold were not retrieved.
- FinArena was not found in the searches.
- No Season 2 results exist in the sources as of October 2026; whether it launched in November 2026 is unknown.

## 2. Academic research: do LLM signals produce alpha, and are backtests contaminated?

### Takeaway
The best-known positive result (Lopez-Lira & Tang) reports a real but gross-of-cost headline-sentiment effect that the authors themselves say is shrinking as LLM adoption rises; the multi-agent frameworks (TradingAgents, FinMem, FinRobot) are supported only by short backtests of a few months on a handful of tickers. Follow-up work shows that LLM backtests are structurally contaminated by training-data memorisation and that the reported edges largely vanish over longer, broader or post-cutoff evaluations.

### Cited Findings

**Lopez-Lira & Tang, "Can ChatGPT Forecast Stock Price Movements?" (arXiv 2304.07619, v1 April 2023, v6 October 2025)**
- Method: ChatGPT classifies news headlines as good/bad for the stock; score predicts next-day return. Over 50,000 headlines on NYSE, Nasdaq and small-cap stocks — [Fortune](https://fortune.com/2023/04/21/chat-gpt-market-predicting-stock-price-movements/)
- GPT-4 long-short strategy earns on average 34 basis points per day before transaction costs — [arXiv 2304.07619 v6](https://arxiv.org/abs/2304.07619v6)
- Earlier version reported a Sharpe ratio of 3.1 for the GPT-3.5 strategy; GPT-4 has higher implied Sharpe but GPT-3 higher total returns; GPT-1, GPT-2 and BERT could not forecast returns — [arXiv 2304.07619 v3](https://arxiv.org/abs/2304.07619v3)
- Predictability present in both small and large caps and for positive and negative news — [arXiv 2304.07619 v4](https://arxiv.org/abs/2304.07619v4)
- Per-prompt accuracy is only about 51%; the edge appears only when aggregated over many stocks and days — [Fortune](https://fortune.com/2023/04/21/chat-gpt-market-predicting-stock-price-movements/)
- The latest version states that strategy returns decline as LLM adoption rises, consistent with improved price efficiency; Lopez-Lira already said in 2023 that predictability should decline as more people use these tools — [arXiv 2304.07619 v6](https://arxiv.org/abs/2304.07619v6); [CNBC](https://www.cnbc.com/2023/04/12/chatgpt-may-be-able-to-predict-stock-movements-finance-professor-says.html)
- Still listed as an arXiv working paper (last revised 28 October 2025) in the sources found — [arXiv 2304.07619 v6](https://arxiv.org/abs/2304.07619v6)

**Memorisation / look-ahead bias**
- Lopez-Lira, Tang & Zhu, "The Memorization Problem": when the model has seen the realised outcomes in training, counterfactual forecasting ability is non-identified; apparent predictive success "may merely reflect memorization rather than genuine economic insight". Applies to any task where the answer would change if the analyst knew the future — [arXiv 2504.14765](https://arxiv.org/html/2504.14765v2)
- Gao, Jiang & Yan, "A Test of Lookahead Bias in LLM Forecasts": proposes a statistical test; re-running the headline-to-next-day-return setup they find memorisation substantially amplifies apparent predictive power — [arXiv 2512.23847](https://arxiv.org/html/2512.23847v1)
- Look-Ahead-Bench (Benhenda): most published LLM-based agents fail to beat baselines once the model's knowledge cutoff is passed — [arXiv 2601.13770](https://arxiv.org/pdf/2601.13770)

**Multi-agent frameworks (TradingAgents, FinMem, FinRobot, FinAgent)**
- FINSABER, "Can LLM-based Financial Investing Strategies Outperform the Market in Long Run?" (arXiv 2505.07078): lists original evaluation windows as TradingAgents 3 months / 3 symbols, FinMem and FinAgent about 6 months, FinRobot no period reported; finds that LLM advantages reported in recent studies "often vanish under broader and longer evaluation" — [arXiv 2505.07078](https://arxiv.org/html/2505.07078v5)
- "The Alpha Illusion" (position paper, May 2026): reproduces TradingAgents and QuantAgent over one year against buy-and-hold; argues reported returns are historical backtest or prototype evidence, not deployment evidence, and that temporal contamination makes LLM evaluation harder than classic quant backtesting — [alphaXiv 2605.16895](https://www.alphaxiv.org/abs/2605.16895.md)
- TradingAgents GitHub issue #805: the framework blocks explicit future data (date-aware fetching, timestamped news) but the base LLM can still leak future knowledge through its training data; proposes aligning model cutoff with the backtest period. No maintainer answer was visible in the results — [GitHub TauricResearch/TradingAgents #805](https://github.com/TauricResearch/TradingAgents/issues/805)
- TradingAgents is a very popular repository (described as about 122k GitHub stars) with incremental fixes for look-ahead, timezone and filing-date conventions — [BestHub (secondary)](https://www.besthub.dev/articles/tradingagents-122k-star-multi-agent-framework-blocks-look-ahead-bias-in-finance-8c942e65e3bb)
- A security/robustness review of academic LLM trading schemes ("Trading Agents or Market Crashers?") finds agents "consider" risk but rarely enforce it; many describe risk modes without algorithmic stops — [arXiv 2609.19705](https://arxiv.org/pdf/2609.19705)

### Inferences
- 34 bps/day gross on a daily-rebalanced long-short portfolio that includes small caps implies very high turnover; a retail trader paying spreads and unable to short small caps cheaply will not capture this. The sources found do not give a net-of-cost figure, which is itself telling.
- Popularity (GitHub stars) is not evidence of profitability: no live or forward-tested track record was found for TradingAgents, FinMem or FinRobot.
- The only clean way for a hobbyist to test an LLM strategy is forward (paper) trading after the model's knowledge cutoff; any backtest on dates inside the training window is suspect.

### Gaps
- Net-of-transaction-cost Sharpe for Lopez-Lira & Tang was not surfaced (full PDF not readable in this session).
- FinGPT-specific trading performance evidence was not found.
- No peer-reviewed publication venue confirmed for the Lopez-Lira & Tang paper.

## 3. Existing tooling: broker MCP servers, SDKs and backtesting/execution frameworks

### Takeaway
Alpaca (official MCP server v2, paper trading by default) and Kraken (official kraken-cli with built-in MCP server and paper mode) are the two first-party broker integrations found; Interactive Brokers has only unofficial community MCP servers in alpha state. For the deterministic layer, LEAN/QuantConnect and NautilusTrader are the production-grade engines, vectorbt is research-only, Freqtrade is the mature crypto bot, and backtrader is effectively unmaintained.

### Cited Findings

**Broker MCP servers**
- Alpaca MCP Server v2: official, complete rewrite on FastMCP + OpenAPI; tool coverage up from 43 to 61 endpoints (docs page says 65); toolset filtering through the `ALPACA_TOOLSETS` environment variable; runs locally via `uvx` with keys only in the MCP client config — [Alpaca blog](https://alpaca.markets/blog/alpaca-launches-mcp-server-v2/); [GitHub alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server); [Alpaca docs](https://docs.alpaca.markets/docs/alpaca-mcp-server)
- Alpaca MCP defaults to paper trading; live requires changing the paper setting. Alpaca warns that unintended orders can cause real financial loss and that AI-generated orders should be reviewed. No hosted remote server; self-hosted remote setups lack built-in authentication — [GitHub alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server); [PyPI](https://pypi.org/project/alpaca-mcp-server)
- Kraken: official `kraken-cli` (github.com/krakenfx/kraken-cli) ships `kraken-mcp`, a stdio MCP server exposing 152 CLI commands as tools for Claude, Cursor, Copilot etc.; covers crypto, tokenized stocks, forex and futures; includes paper trading on live prices. Intended for local use; all connected agents share the configured account's privileges — [Kraken docs](https://docs.kraken.com/home/mcp); [GitHub krakenfx/kraken-cli](https://github.com/krakenfx/kraken-cli)
- Interactive Brokers: no official MCP server found; several community servers (e.g. ArjunDivecha/ibkr-mcp-server, `interactive-brokers-mcp` on PyPI), explicitly unofficial, not endorsed by IBKR, and described as alpha. Most need TWS or IB Gateway running locally with the API enabled; all recommend paper trading first — [GitHub ArjunDivecha/ibkr-mcp-server](https://github.com/ArjunDivecha/ibkr-mcp-server); [mcpservers.org](https://mcpservers.org/servers/ibkr-mcp-server); [PyPI interactive-brokers-mcp](https://pypi.org/project/interactive-brokers-mcp/0.2.3/)

**Backtesting / execution frameworks (note: sources are comparison blogs, several self-promotional)**
- backtrader: no longer actively developed; maintainer left, community forks are slow; live trading weak — [DEV Community](https://dev.to/pickuma/python-backtesting-frameworks-compared-backtrader-vectorbt-and-zipline-reloaded-41l8); [Tradesight blog](https://rmbell09-lang.github.io/tradesight/blog/backtrader-alternative-python-2026.html)
- QuantConnect LEAN: live trading across multiple brokers and asset classes with the same code for research and live; large C# codebase (>200k LOC), cloud-centric, steep learning curve — [Quantt](https://www.quantt.co.uk/resources/backtesting-platforms-comparison); [DEV Community](https://dev.to/pickuma/quantconnect-vs-backtrader-vs-vectorbt-which-to-start-with-in-2026-4954)
- vectorbt: fastest for research and idea exploration; no native live trading, must be paired with an execution engine — [DEV Community](https://dev.to/pickuma/quantconnect-vs-backtrader-vs-vectorbt-which-to-start-with-in-2026-4954)
- Freqtrade: crypto-only (no FX, equities), large community, strong web UI — [AutoTradeLab comparison](https://hn.jakechampion.name/reader/https://autotradelab.com/blog/nautilus-vs-vectorbt-vs-freqtrade-20-python-quant-trading-frameworks-compared)
- NautilusTrader: high-performance multi-asset Python/Rust platform aimed at production, the open-source peer of LEAN — [Groundy](https://groundy.com/articles/nautilustrader-building-production-ready-algorithmic/)

### Inferences
- For a hobbyist wanting Claude plus stocks with minimal plumbing, Alpaca is the path of least resistance (first-party MCP, free paper account, toolset filtering to remove order tools). Note that Alpaca's availability and product scope for EU/Dutch residents should be checked by the report writer or another researcher; it was not covered here.
- An MCP server gives the LLM direct order tools. That is the opposite of the recommended architecture (section 6): better to give Claude read-only toolsets and route orders through your own code.
- IBKR is the most relevant broker for a European retail investor but its MCP ecosystem is the least mature; using the official IBKR API (ib_async / Web API) from your own deterministic code is safer than an alpha-grade community MCP server.

### Gaps
- Bitvavo, Saxo and Trading 212 MCP servers: no results found in this session (searches returned nothing on them). Not confirmed either way.
- Claude Agent SDK: not researched in the sources retrieved; no cited facts.
- No primary data (release cadence, commit activity) retrieved for the frameworks; maturity claims rest on blog comparisons.

## 4. Real-world experiences of individuals/firms letting Claude or GPT trade

### Takeaway
Publicly documented "Claude trades my account" experiments are overwhelmingly paper-traded, a few weeks long, or run by vendors selling trading tools; none amounts to an audited track record. The most prominent real-money case (the "Claude Portfolio" on Autopilot) is ahead of the S&P 500 after about six months but is human-governed, with Claude doing research rather than autonomous trading.

### Cited Findings
- "The Claude Portfolio" (AI Finance Labs, on copy-trading platform Autopilot): launched March 2026 with $50,000; +19.04% versus +12.24% for the S&P 500 by 4 August 2026; about $27M copying its trades at that point; by 4 September 2026 reported +31.1% since launch and about $49.4M in assets — [Finance Magnates](https://www.financemagnates.com/forex/retail-investors-put-27-million-into-claude-trading-portfolio-after-19-gain/); [Coinspectator](https://coinspectator.com/mainstream/2026/09/07/retail-investors-put-27-million-into-claude-trading-portfolio-after-19-gain/)
- In that portfolio Claude did not independently manage money: it was used for research and investment ideas, while Lopez-Lira and his team set strategy and risk parameters and controlled the process. The strategy had been live for under six months when outperformance was first reported — [Coinspectator](https://coinspectator.com/mainstream/2026/09/07/retail-investors-put-27-million-into-claude-trading-portfolio-after-19-gain/); [ExplainX](https://explainx.ai/blog/claude-portfolio-autopilot-ai-trading-experiment-august-2026)
- By July 2026 nearly 52,000 investors had reportedly put about $200M across seven AI-model portfolios from the same firm — [Coinspectator](https://coinspectator.com/mainstream/2026/09/07/retail-investors-put-27-million-into-claude-trading-portfolio-after-19-gain/)
- "I let Claude day trade $1,000 for 3 weeks": Alpaca paper account, 27 October to 16 November 2026 (15 trading days); the agent's best trade happened because a failed sell order left it holding a position overnight against the author's rules — [Level Up Coding](https://levelup.gitconnected.com/i-let-claude-day-trade-1-000-for-3-weeks-heres-what-happened-8277e55245fa)
- PickMyTrade (a trading-tool vendor): 90-day paper test in Q1 2026 with $100K simulated; three of five Claude Code-built strategies beat the S&P 500's +6.4% — [PickMyTrade blog](https://blog.pickmytrade.io/can-claude-code-trading-beat-the-market/)
- MQL5 blog post (November 2026) titled "Claude vs Gemini for Trading: Why Claude Lost $2,954 on Gold" — [MQL5](https://www.mql5.com/en/blogs/post/782093)
- Failure modes listed for broker-connected LLM agents: hallucinated orders, stale decisions replayed, confusing demo with live accounts, and acting on state that no longer exists — [GitHub SerenityTn/serenity-guardrails](https://github.com/SerenityTn/serenity-guardrails/tree/main)
- Benchmarks show the same behavioural pattern at scale: overtrading, with higher trade frequency not producing higher returns — [BigGo Finance](https://finance.biggo.com/news/5BSX_Z0BaoGGrU-ID27J); [HKU Business School](https://www.hkubs.hku.hk/aimodelrankings_en/abstract/FX_Trading.html)

### Inferences
- Survivorship and publication bias are severe here: winning experiments get blog posts and copy-trading inflows; losing ones mostly vanish. A +19% versus +12% result over five months in a strong bull market is consistent with a higher-beta portfolio and proves little.
- The one-day-trade anecdote illustrates the key engineering risk: the profit came from a bug (failed order plus no reconciliation), which could as easily have been a loss. Order-state reconciliation against the broker matters more than prompt quality.

### Gaps
- No audited, multi-year, real-money record of an autonomous LLM trader was found.
- Reddit/YouTube experiments were not individually retrieved; specific documented cases of hallucinated tickers were not found beyond generic failure-mode lists.
- Full text of the individual blog posts could not be read (hosts blocked), so details such as returns, trade counts and API costs of the $1,000 experiment are missing.

## 5. Anthropic's usage policy on financial trading/advice

### Takeaway
Nothing found prohibits using Claude for your own trading; Anthropic's Usage Policy treats financial use as a "high-risk use case" whose extra requirements (human-in-the-loop review by a qualified person and AI disclosure) are aimed at consumer-facing advice products rather than personal or internal use. This rests partly on third-party summaries and must be checked against the live policy text.

### Cited Findings
- Anthropic's Usage Policy has Universal Usage Standards (apply everywhere), High-Risk Use Case Requirements (uses with elevated risk of harm to individuals) and Additional Use Case Guidelines — [Anthropic Usage Policy](https://www.anthropic.com/aup); [Anthropic legal archive](https://www.anthropic.com/legal/archive/fbaea72f-9ddc-47cc-bb3e-45c94c0b4dd1)
- The high-risk tier covers legal, financial and employment-related use; Anthropic clarified these requirements apply when outputs are consumer-facing, not to business-to-business interactions — [Anthropic, usage policy update](https://www.anthropic.com/news/usage-policy-update)
- Third-party summary: for finance, a qualified person must meaningfully review a high-risk recommendation before it reaches someone who may rely on it, and the recipient must be told AI produced it — [Vantage Point](https://vantagepoint.io/blog/ai/anthropic-usage-policy-finance-human-review)
- Third-party summary: operators of Claude-powered financial apps must tell users AI is not a substitute for licensed professional advice — [ConductAtlas](https://conductatlas.com/platform/anthropic/anthropic-usage-policy/high-risk-use-case-operator-safeguard-requirements)
- Third-party reports describe a policy update effective 12 November 2026 naming 11 high-risk areas, separating credit from finance and excluding internal drafting/research from the review requirement; Anthropic reportedly describes the high-risk requirements themselves as unchanged — [eCorpIT](https://ecorpit.com/claude-usage-policy-november-2026-hr-lending-geo/)

### Inferences
- A hobbyist running Claude on their own account is the "user relying on own output" case, not a consumer-facing advice service; the policy's burden falls on someone who would offer the agent's recommendations to other people (which would also trigger financial-services regulation such as MiFID II/AFM licensing in the Netherlands, outside this note's scope).
- Policy permission is not a performance or liability guarantee: Anthropic's terms do not make it responsible for trading losses, and Claude will typically add caveats or decline to give personalised "buy this" advice in a consumer chat context.

### Gaps
- The live Usage Policy text could not be read directly; exact wording on "financial advice" and any mention of autonomous trading is unverified.
- No explicit Anthropic statement specifically about autonomous trading agents was found.

## 6. Recommended architecture and running costs

### Takeaway
Practitioners and academic surveys converge on "LLM proposes, deterministic code disposes": the LLM is a slow analyst that emits typed trade intents, while position limits, daily-loss halts, cooldowns and an operator-only kill switch live in tested code outside the prompt and are measured against broker-reported state. At one or a few LLM runs per day, API cost is small (on the order of single-digit dollars per month by my estimate); trading costs and bad decisions dominate.

### Cited Findings
- Academic survey "Agentic Trading: When LLM Agents Meet Financial Markets": deployable agents need safety layers outside the model's generative loop, including pre-trade exposure checks, hard position limits, concentration caps, drawdown triggers and kill-switch logic that halts order flow; the LLM should have read-only access to ground-truth state (positions, orders, balances), with only the execution environment updating it; separate a slow reasoning path from a fast, latency-bounded safety path — [arXiv 2605.19337](https://arxiv.org/html/2605.19337v2)
- Prompt-level risk guidance is unreliable under end-to-end LLM control, so checks should stay outside the prompt — [arXiv 2607.03015](https://arxiv.org/pdf/2607.03015)
- Open-source reference designs: "LLM proposes, RiskGuard disposes, Alpaca executes", with an ordered fail-closed chain of kill-switch check, sizing clamps and circuit breakers — [GitHub sudoTomas/trader](https://github.com/sudoTomas/trader)
- "An AI trading agent that is never allowed to make a trading decision": deterministic Python core, every rule in tested code rather than prompt text — [GitHub jkspeaks/deterministic-trader](https://github.com/jkspeaks/deterministic-trader)
- Fail-closed guardrails with typed intents, deterministic supervision, staged authority and an operator-only kill switch that nothing in code can switch off; limits are measured against broker-reported state rather than the agent's own claims — [GitHub SerenityTn/serenity-guardrails](https://github.com/SerenityTn/serenity-guardrails/tree/main)
- Practitioner write-up: route every order through a risk gate enforcing leverage caps, mandatory stop-loss and a daily-loss halt (risk-reducing trades still allowed), plus a cooldown between orders so a bug or loop cannot fire many trades — [Medium, "I'm building a crypto trading agent where the AI isn't allowed to trade"](https://medium.com/@upadhyay.suraj09/im-building-a-crypto-trading-agent-where-the-ai-isn-t-allowed-to-trade-af5d196bf077)
- Paper trading is the default in both first-party broker MCP servers (Alpaca, Kraken) — [GitHub alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server); [GitHub krakenfx/kraken-cli](https://github.com/krakenfx/kraken-cli)
- Claude API pricing as reported: Opus 4.7/4.8 $5 input / $25 output per million tokens, Sonnet 4.6 $3 / $15, Haiku 4.5 $1 / $5; one source lists a newer top model (Fable 5.1) at $10 / $50. Sources conflict on the current line-up — [DEV Community pricing summary](https://dev.to/toshanthistack/what-does-the-claude-api-actually-cost-june-2026-9mh); official page: [Claude pricing docs](https://platform.claude.com/docs/en/about-claude/pricing)
- Batch API gives a 50% discount on input and output; prompt-cache reads cost about 10% of input price (lower on some newer models), cache writes 1.25x — [Claude pricing docs](https://platform.claude.com/docs/en/about-claude/pricing)

### Inferences
- Cost estimate (my arithmetic, not from a source): a daily run of roughly 50k input and 5k output tokens costs about $0.23 on a $3/$15 model (about $5 per month of 22 trading days) and about $0.38 on a $5/$25 model (about $8 per month). An agentic loop with many tool calls and web search can be 5-10x that; intraday polling every few minutes is where costs (and overtrading) explode. Prices should be verified on the official pricing page.
- A sensible hobbyist blueprint consistent with the sources: (1) scheduled job (cron) once per day or week; (2) deterministic code fetches data and account state from the broker; (3) Claude receives a compact snapshot and returns a structured JSON intent (ticker from a whitelist, direction, size as percentage, rationale); (4) validator rejects anything off-whitelist, oversized, or beyond daily-loss/turnover limits; (5) deterministic executor places and reconciles orders; (6) everything logged (prompt, response, intent, validation result, fills); (7) kill switch as a file or flag the agent cannot touch; (8) months of paper trading after the model's knowledge cutoff before any real money, then tiny size.
- Low decision frequency is itself a risk control: the benchmark evidence links losses to overtrading, and LLM latency/nondeterminism makes it unsuited to the fast path.
- Whitelisting tickers in code removes the hallucinated-ticker failure mode entirely; typed intents plus schema validation remove malformed orders.

### Gaps
- No source with measured API cost for a real daily trading agent was readable; the cost figures are my estimate from list prices.
- No evidence that the "LLM as strategist" architecture produces alpha; the sources support it as a loss-limiting safety design, not as a profitable one.
- Scheduling/hosting specifics (Claude Agent SDK, cron, cloud versus home server) were not covered by retrieved sources.
