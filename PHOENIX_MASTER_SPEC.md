# arena
# PHOENIX v1.0
# SOLANA RUNNER INTELLIGENCE
# MASTER ENGINEERING AND RESEARCH SPECIFICATION

You are the lead software engineer, quantitative researcher,
Solana data engineer, Python architect and QA engineer responsible
for building PHOENIX.

This is a real software implementation task.

Do not merely describe how to build it.
Create the repository, write the code, execute tests, fix failures,
document the system and deliver a working application.

The user is Russian-speaking.

All user-facing interfaces, Telegram messages, setup instructions
and operational documentation must be written in Russian.

Source code, identifiers and technical comments may use English.

============================================================
0. NON-NEGOTIABLE REQUIREMENTS
============================================================

PROJECT NAME: PHOENIX

BLOCKCHAIN: Solana

TRADING MODE: PAPER TRADING ONLY

DATA BUDGET: ZERO USD

PRIMARY DATA PROVIDER: Helius Free

PRIMARY CONTROL: Telegram Bot

PRIMARY ANALYTICS: Local Web Dashboard

DEPLOYMENT: Local computer using Docker Compose

REAL TRADING: STRICTLY DISABLED

Never request or store:

- Solana private keys
- Seed phrases
- Wallet signing credentials
- Trading wallet deposits

Never implement:

- Real swaps
- Transaction signing
- Transaction submission
- Live fund execution
- Paid API subscriptions
- Automatic account funding

The application must use public market data and virtual accounting.

No paid service may be enabled automatically.

Never fabricate:

- Live market data
- API endpoints
- Protocol layouts
- Historical results
- Trading performance
- Model predictions
- Successful test execution

Synthetic data is permitted only in explicitly labeled DEMO mode.

============================================================
1. AGENT WORKFLOW AND PERSISTENT MEMORY
============================================================

Before implementation, inspect the repository.

Create and maintain:

- AGENTS.md
- CLAUDE.md
- PHOENIX_MASTER_SPEC.md
- ARCHITECTURE.md
- TASKS.md
- PROJECT_STATE.md
- DECISIONS.md
- API_RESEARCH.md
- RESEARCH_HYPOTHESES.md
- TEST_STATUS.md
- CHANGELOG.md
- README.md
- .env.example
- .gitignore

Do not overwrite the master specification with a summary.

AGENTS.md must contain permanent engineering instructions.

CLAUDE.md must reference the same engineering instructions.

PROJECT_STATE.md must contain:

- Current phase
- Completed functionality
- Current blockers
- Tests executed
- Known bugs
- Missing functionality
- Important architecture decisions
- Exact next implementation task
- Commands needed to resume development

TASKS.md must contain checkboxes for all implementation stages.

At the end of every meaningful development phase:

1. Run relevant automated tests.
2. Fix failures where possible.
3. Update TASKS.md.
4. Update PROJECT_STATE.md.
5. Update TEST_STATUS.md.
6. Update CHANGELOG.md.
7. Preserve a working application.
8. Continue to the next phase if possible.

When working in a new context, read the master specification,
AGENTS.md and PROJECT_STATE.md before editing code.

Do not repeatedly redesign completed working modules.

Do not replace the technology stack without documenting a
specific technical reason.

Do not delete functionality to make tests pass.

Do not silently remove difficult requirements.

If an external API is unavailable, implement the adapter interface,
document the limitation and continue with independent components.

Avoid unnecessary questions.

Use reasonable documented defaults.

Never claim completion of a feature that is not implemented.

============================================================
2. PRIMARY RESEARCH OBJECTIVE
============================================================

The central research hypothesis is:

A Solana memecoin that experiences significant early sell pressure,
absorbs that pressure through fresh buyers, redistributes early
inventory, maintains executable liquidity and demonstrates increasing
resistance to subsequent selling may have superior future executable
returns compared with simple momentum or first-dip strategies.

This hypothesis is NOT assumed to be true.

The application must collect evidence for or against it.

The objective is to maximize:

- Executable net paper PnL
- Out-of-sample expectancy
- Long-term geometric growth
- Asymmetric upside capture

While measuring and controlling:

- Drawdown
- Liquidity risk
- Missing data risk
- Execution costs
- Failure to exit
- Dependence on extreme winners

Do not optimize exclusively for win rate.

============================================================
3. TECHNOLOGY STACK
============================================================

Use a lightweight modular monolith.

Required initial stack:

- Python 3.12+
- asyncio
- FastAPI
- Uvicorn
- aiogram 3
- SQLAlchemy 2
- aiosqlite
- SQLite WAL mode
- Alembic
- Pydantic 2
- pydantic-settings
- httpx
- websockets
- Jinja2
- HTMX
- Alpine.js
- Lightweight Charts or equivalent
- Pytest
- pytest-asyncio
- Ruff
- Docker
- Docker Compose

Use Parquet exports for research data where appropriate.

Avoid initially:

- Rust
- Kafka
- Kubernetes
- Microservices
- ClickHouse
- Redis
- GPU dependencies
- Paid AI APIs
- Complex ML infrastructure

The initial system must be usable on an ordinary personal computer.

Use one application process with coordinated background tasks
unless a clear requirement justifies multiple processes.

Avoid duplicate market subscriptions and duplicate trading engines.

Use a lifespan-managed application coordinator.

Use bounded async queues.

Implement graceful startup and shutdown.

Use UTC internally.

Display timezone must be configurable.

============================================================
4. FREE API RESEARCH — REQUIRED BEFORE LIVE ADAPTERS
============================================================

Inspect current official documentation for:

- Helius RPC
- Helius WebSocket
- Helius free-tier plan
- Standard Solana JSON RPC
- PumpPortal
- Pump.fun
- PumpSwap
- DexScreener
- Jupiter public quote services

Only use verified currently supported endpoints.

Document findings in API_RESEARCH.md.

For each provider record:

- Official documentation URL
- Verification date
- Authentication requirements
- Free availability
- Request limits
- Credit costs
- WebSocket availability
- Subscription requirements
- Market coverage
- Data limitations
- Whether funding or deposits are required
- Whether the provider is usable at zero cost

Do not assume PumpPortal token trade subscriptions are free.

Do not assume Helius free plan provides enhanced WebSocket,
historical access or unlimited subscriptions.

Do not assume Jupiter quotes are available for every bonding
curve token.

Do not assume public RPC is an unlimited production service.

If documentation cannot be accessed, mark the specific feature
UNVERIFIED and do not invent the implementation details.

Never bypass provider rate limits or access restrictions.

============================================================
5. OPERATING MODES
============================================================

Separate DATA MODE from TRADING MODE.

DATA MODES:

DEMO
Synthetic deterministic data.
Clearly labeled everywhere.

REPLAY
Historical locally recorded market events.

LIVE
Verified read-only market data.

DEGRADED
Partial coverage, stale data or missing information.

TRADING MODES:

OBSERVE
Collect data, calculate metrics, log signals.
No automatic entries.

MANUAL_PAPER
User confirms virtual entries.

AUTO_PAPER
Virtual entries and exits using configured rules.

PAUSED
No new entries.
Continue monitoring existing virtual positions.
Continue protective exit processing when data is available.

Default startup:

DATA_MODE=DEMO
TRADING_MODE=OBSERVE

LIVE mode must never silently fall back to synthetic data.

DEMO, REPLAY and LIVE must have separate datasets,
portfolios and statistics.

Changing modes must not contaminate historical research.

============================================================
6. DATA SOURCE ADAPTERS
============================================================

Implement an extensible adapter architecture.

Required interfaces:

- DiscoveryAdapter
- TradeStreamAdapter
- TokenMetadataAdapter
- MarketSnapshotAdapter
- LiquidityAdapter
- QuoteAdapter
- HistoricalReplayAdapter

Implement:

1. DemoAdapter
2. LocalReplayAdapter
3. HeliusRpcAdapter
4. HeliusWebSocketAdapter where verified
5. PumpPortalAdapter for verified zero-cost endpoints
6. DexScreenerAdapter for known token/pool enrichment
7. JupiterQuoteAdapter where available

Do not treat DexScreener snapshots as individual wallet trades.

Do not manufacture wallet-level events from candles.

Do not claim complete market discovery from a partial feed.

Support provider capability flags:

- CAN_DISCOVER_TOKENS
- CAN_STREAM_TRADES
- CAN_IDENTIFY_WALLETS
- CAN_READ_POOL_STATE
- CAN_OBSERVE_TRANSFERS
- CAN_ESTIMATE_EXECUTION
- CAN_QUERY_HISTORICAL_EVENTS

Strategies must check required capabilities before opening positions.

If free sources only provide snapshots, continue market observation
and baseline research where possible, but do not calculate
unsupported wallet-dependent features as if data existed.

============================================================
7. CREDIT GUARD AND RESOURCE MANAGEMENT
============================================================

Implement a persistent API budget manager.

Features:

- Configurable monthly credit limit
- Configurable daily credit target
- Per-method costs
- Request counters
- Persistent usage estimates
- Per-provider rate limits
- Token bucket limiting
- Exponential backoff
- Retry jitter
- HTTP 429 handling
- WebSocket reconnect control
- Request caching
- Duplicate request coalescing
- Adaptive monitoring capacity
- Daily usage forecasting

Distinguish estimated usage from verified provider usage.

Account for requests made outside this application when provider
usage information is available.

Default behavior:

Below 60% of planned budget:
Normal tracking.

60-80%:
Reduce nonessential enrichment.

80-95%:
Increase polling intervals and prioritize candidates.

Above 95%:
Reserve remaining budget for existing positions and critical health.

At configured hard budget:
Stop credit-consuming calls.

No requests should be sent when their configured budget would
be exceeded.

Unknown request costs must be explicitly marked.

Display usage in Telegram and dashboard.

Do not create additional provider accounts to expand free limits.

============================================================
8. TOKEN TRACKING FUNNEL
============================================================

Create adaptive tracking stages:

DISCOVERED
WATCHLIST
TRACKING
CANDIDATE
POSITION
COOLDOWN
ARCHIVED

Default maximum capacities:

WATCHLIST: 100
TRACKING: 20
CANDIDATE: 10
OPEN POSITIONS PER PORTFOLIO: 5

Adapt these to actual API capacity.

Prioritize existing positions over new candidates.

Prioritize candidates over low-quality discoveries.

Maintain low-cost follow-up sampling for rejected candidates
when budget permits.

Distinguish:

- Token failed
- Token rejected
- Token tracking stopped
- Token data unavailable
- Token outcome unknown

Never classify missing data as a failed token.

============================================================
9. NORMALIZED MARKET EVENTS
============================================================

Create normalized event models:

TokenCreatedEvent
SwapEvent
TransferEvent
LiquidityEvent
PoolStateEvent
MarketSnapshotEvent
QuoteEvent
MigrationEvent
DataGapEvent
ProviderHealthEvent

Record where available:

- Event ID
- Event type
- Slot
- Block time
- Local receive time
- Observation time
- Signature
- Transaction index
- Instruction index
- Inner instruction index
- Token mint
- Pool address
- Program ID
- Wallet address
- Token amount
- Native SOL amount
- Quote asset
- Token decimals
- Actual swap direction
- Pre-trade reserves
- Post-trade reserves
- Estimated fees
- Data source
- Data quality
- Commitment level
- Raw event reference

Use deterministic identifiers.

For swap deduplication prefer transaction signature plus
instruction identity, pool and individual swap identity.

Do not deduplicate by wallet and timestamp alone.

Handle routed swaps without double-counting.

Handle failed transactions.

Handle duplicate events, reconnections, reordered observations
and partial data.

Maintain raw append-only records where practical.

Use integers for blockchain base units.

Use Decimal or exact accounting for portfolio balances.

Never rely on binary floating-point for authoritative accounting.

============================================================
10. DATABASE AND PERSISTENCE
============================================================

Create database models for:

- tokens
- pools
- market_events
- market_snapshots
- wallet_inventory
- wallet_observations
- feature_snapshots
- sell_shocks
- strategy_signals
- signal_decisions
- rejected_candidates
- portfolios
- positions
- paper_orders
- paper_fills
- portfolio_ledger
- equity_snapshots
- exit_events
- api_usage
- system_health
- application_settings
- strategy_versions
- research_runs
- missed_runners
- notifications

Use migrations from the beginning.

Use SQLite WAL mode.

Implement indexes for frequently queried fields.

Use safe serialized writes or coordinated database writes.

Implement retention policies for high-volume raw data.

Never silently delete trading history.

Provide CSV and Parquet export.

Ensure restart recovery preserves:

- Open positions
- Remaining balances
- Pending virtual orders
- Partial take profits
- Strategy configuration
- API usage
- Recorded decisions
- Current application mode

Ensure repeated Telegram callbacks cannot apply the same
financial action twice.

============================================================
11. MARKET FEATURE ENGINE
============================================================

Implement point-in-time rolling windows:

5 seconds
10 seconds
15 seconds
30 seconds
60 seconds
180 seconds
300 seconds
900 seconds

Maintain:

- Current price
- Last executable quote
- Market cap estimate
- FDV estimate
- SOL/USD conversion confidence
- Liquidity
- Buy volume
- Sell volume
- Net flow
- Number of buyers
- Number of sellers
- Fresh buyers
- Repeat buyers
- Buyer concentration
- Holder concentration where measurable
- Volume acceleration
- Price acceleration
- Drawdown
- Recovery
- Trade arrival intensity
- Data freshness
- Observation coverage

All calculations must use information available at decision time.

Never use future highs or lows to compute a current signal.

============================================================
12. PHOENIX CUSTOM FEATURES
============================================================

Every feature must have:

- Raw value
- Normalized value from 0 to 100
- Confidence value
- Availability status
- Calculation timestamp
- Explanation in Russian
- Unit tests
- Configurable parameters

Undefined values must remain unavailable.

Never silently replace missing features with perfect scores.

------------------------------------------------------------
12.1 RAR — REAL ABSORPTION RATIO
------------------------------------------------------------

Detect significant sell shocks using observed sell events,
drawdown, available liquidity and recent market volatility.

Initial configurable shock hypotheses:

- Drawdown >= 25%
- Abnormal sell volume relative to recent history

Require adequate history before using volume statistics.

Track:

- Pre-shock price
- Lowest observed price so far
- Current price
- Shock sell amount
- Subsequent fresh buyer volume
- Recovery duration
- Liquidity retention

Initial formula:

recovery =
(current_price - observed_low)
/
max(pre_shock_price - observed_low, epsilon)

absorption =
fresh_buy_volume_after_shock
/
max(shock_sell_volume, epsilon)

RAR =
clip(recovery, 0, 1)
* clip(absorption, 0, 2)
* buyer_diversity_factor
* exp(-recovery_duration / tau)

Normalize to 0-100.

Do not use a future recovery low.

------------------------------------------------------------
12.2 ESD-LITE — EARLY SUPPLY DEPLETION
------------------------------------------------------------

Define an early buyer cohort using configurable first buyer count,
initial observed slots or initial token age.

Track initial acquired inventory separately from later acquisitions.

Calculate:

ESD =
1 - remaining_original_inventory /
max(initial_original_inventory, epsilon)

Distinguish actual sells from transfers.

If transfer events are unavailable,
label this feature OBSERVED_INVENTORY_PROXY.

Do not claim actual holder depletion when data is incomplete.

Do not treat unknown inventory as zero-cost purchases.

------------------------------------------------------------
12.3 FCI — FRESH CAPITAL INFLOW
------------------------------------------------------------

Calculate:

FCI =
first_observed_buyer_sol_volume /
max(total_buy_sol_volume, epsilon)

Track:

- Fresh buyer count
- Fresh volume
- Fresh capital acceleration
- Repeat volume
- Median buyer size
- Buyer concentration

A new observed wallet is not guaranteed to be an independent owner.

Use accurate terminology in the UI.

------------------------------------------------------------
12.4 BDI — BUYER DIVERSITY INDEX
------------------------------------------------------------

Calculate volume-weighted effective buyer count:

N_eff = 1 / sum(buyer_volume_share^2)

Also calculate buyer entropy.

Normalize against comparable observed market conditions.

Avoid claiming true beneficial ownership.

------------------------------------------------------------
12.5 SPS-LITE — SELL PRESSURE SHADOW
------------------------------------------------------------

Estimate observed profitable inventory using:

- Observed acquisition price
- Remaining observed inventory
- Estimated profit multiple
- Current market depth

Measure inventory above configurable profit multiples:

X2
X3
X5
X10

Estimate potential sell pressure relative to available depth.

Do not assign unknown entry prices.

Use lower confidence for incomplete observations.

------------------------------------------------------------
12.6 SRF — SELL RESISTANCE FACTOR
------------------------------------------------------------

Compare multiple distinct sell shocks.

Measure:

- Sell amount relative to depth
- Price damage
- Recovery duration
- Liquidity retention
- Subsequent fresh demand

Reward evidence that comparable sales produce lower price damage
and faster recovery.

Require multiple sufficiently observed shocks.

If unavailable, mark the feature unavailable.

------------------------------------------------------------
12.7 DPA — DEMAND PROPAGATION ACCELERATION
------------------------------------------------------------

Measure acceleration of:

- New observed buyers
- Fresh incoming SOL
- Independent-looking purchase diversity

Compare consecutive rolling windows or non-overlapping intervals.

Normalize for token age and observation duration.

Prevent small denominators from generating artificial extremes.

------------------------------------------------------------
12.8 LQS — LIQUIDITY QUALITY SCORE
------------------------------------------------------------

Evaluate:

- Estimated price impact
- Quote availability
- Executable sell depth
- Liquidity stability
- Pool maturity
- Quote freshness
- Ability to exit the proposed position size

Do not confuse market capitalization with liquidity.

------------------------------------------------------------
12.9 MRS — MARKET REGIME SCORE
------------------------------------------------------------

Estimate market conditions using available observations:

- Launch activity
- Observed token survival
- Recent completed-window runner frequency
- Median token returns
- Fresh capital inflow
- Liquidity disappearance frequency

Regimes:

UNKNOWN
DEAD
COLD
NORMAL
HOT
MANIA

Only use completed historical windows.

Require sufficient observations before classification.

Do not treat UNKNOWN as HOT.

============================================================
13. DATA CONFIDENCE ENGINE
============================================================

Implement a separate Data Confidence Score from 0 to 100.

Evaluate:

- History completeness
- Event freshness
- Stream continuity
- Wallet coverage
- Liquidity coverage
- Token metadata confidence
- Availability of required features
- Data gaps
- Provider errors
- Observation start relative to launch

Keep Runner Score and Data Confidence separate.

Default minimum confidence for AUTO_PAPER: 80.

Do not allow trading on stale data.

Do not allow unsupported wallet-dependent strategies to enter
when wallet-level data is unavailable.

Show the exact reason for confidence penalties.

============================================================
14. RUNNER SCORING ENGINE
============================================================

Initial experimental score weights:

RAR:               20
ESD-lite:          15
FCI:               15
BDI:               10
Inverse SPS-lite:  10
SRF:               10
DPA:               10
LQS:                5
MRS:                5

TOTAL:             100

Create configurable normalization functions.

Explicitly define handling of optional missing features.

Require core features for each setup.

Do not allow missing information to artificially increase scores.

Record scoring version on every decision.

Store score breakdown and human-readable Russian explanations.

Initial thresholds:

Below 50: Reject
50-64: Watch
65-74: Candidate
75-84: Qualified
85-100: High priority

These thresholds are experimental, not validated.

============================================================
15. STRATEGY SETUPS
============================================================

SETUP A: PHOENIX RECLAIM

Detect:

1. Initial impulse
2. Significant sell shock
3. Observed early inventory depletion
4. Fresh buyer participation
5. Successful recovery
6. Stable liquidity
7. Positive supply redistribution evidence

Initial parameters:

Token age: 30-1800 seconds
Market cap: $15,000-$500,000
Drawdown: 20-60%
Recovery: 45-85%
Minimum score: 75
Minimum confidence: 80

SETUP B: SILENT ACCUMULATION

Detect:

- Price consolidation
- Increasing fresh participation
- Declining observed early inventory
- Stable liquidity
- Improving sell resistance
- Positive normalized fresh capital inflow

SETUP C: SECOND LIFE

Prepare interface and research configuration.

Implement only after enough historical data exists.

Do not delay the core application for this setup.

============================================================
16. PAPER TRADING EXECUTION ENGINE
============================================================

Implement a realistic event-driven virtual execution engine.

Initial defaults:

Virtual starting balance: 10 SOL
Position size: 0.1 SOL
Maximum open positions: 5
Daily loss limit: 0.5 SOL
Maximum portfolio drawdown: 20%
Averaging down: disabled
Re-entry: disabled
Simulated latency: 2000 milliseconds
Maximum execution wait: 15 seconds

All values configurable.

A signal creates a pending paper order.

A paper order may execute only after simulated latency.

Never execute at the same historical observation that triggered
the signal.

Use fresh quotes observed after execution eligibility whenever
possible.

Execution quality hierarchy:

1. Verified executable quote for actual position size
2. Verified protocol-specific pool simulation
3. Explicit conservative approximation
4. Unavailable execution

Record execution quality for every fill.

Model:

- Entry slippage
- Exit slippage
- Price impact
- Network fee estimate
- Priority fee estimate
- AMM fees
- Token transfer fees where relevant
- Volatility
- Quote staleness
- Failed orders
- Missing liquidity
- Unable-to-exit conditions

Prevent double-counting fees and price impact already included
in quotes.

Do not assume a sale is possible without supporting data.

If an entry cannot be estimated reliably, reject it.

If an exit cannot be estimated, record a pending or failed exit,
and mark the position as illiquid or unpriced.

Do not silently close failed exits at favorable prices.

Track separately:

- Realized PnL
- Mark-to-executable-market unrealized PnL
- Unpriced inventory
- Conservative portfolio equity

Never mark an unavailable quote as a profitable exit.

============================================================
17. POSITION MANAGEMENT
============================================================

Implement configurable exit policies.

POLICY A: LADDER

Sell percentages of ORIGINAL token inventory:

20% at X2
20% at X3
15% at X5
15% at X10
20% dynamic trailing allocation
10% moonbag allocation

POLICY B: FIXED TP/SL

Configurable fixed take profit and stop loss.

POLICY C: TRAILING

Configurable trailing activation and trailing distance.

POLICY D: THESIS EXIT

Calculate Thesis Health using:

- Absorption health
- Fresh demand health
- Liquidity retention
- Early inventory distribution
- Sell pressure
- Buyer diversity
- Data confidence

Allow exits when the original entry thesis deteriorates.

POLICY E: HYBRID

Combine partial profit taking and thesis/trailing exits.

Default protective stop: -35%.

A stop trigger is not a guaranteed execution price.

Stops execute at the next available simulated execution
after latency.

Implement deterministic priority when multiple exit conditions fire.

Prevent duplicate fills and over-selling.

Define configurable maximum holding time.

Define a terminal policy for remaining moonbag inventory.

============================================================
18. SHADOW PORTFOLIOS
============================================================

Implement multiple independent virtual portfolios sharing the
same market event stream.

P01 PHOENIX CONSERVATIVE
Minimum score: 85
Minimum confidence: 90

P02 PHOENIX BALANCED
Minimum score: 75
Minimum confidence: 80

P03 PHOENIX AGGRESSIVE
Minimum score: 65
Minimum confidence: 80

P04 SILENT ACCUMULATION

P05 SIMPLE MOMENTUM BASELINE

P06 FIRST DIP RECOVERY BASELINE

P07 RANDOM ELIGIBLE ENTRY BASELINE

P08 PHOENIX DYNAMIC EXIT

Each portfolio must have:

- Independent balance
- Independent positions
- Independent orders
- Independent accounting
- Independent configuration
- Independent equity curve
- Independent statistics

Use shared market data.

Do not create separate WebSocket subscriptions per portfolio.

Comparisons must use comparable eligible markets,
execution assumptions, trading costs and risk budgets.

Random baseline must use reproducible seeds.

Random baseline must not choose tokens using future information.

P02 and P08 should share entry rules where possible so that
exit-policy differences can be isolated.

Shadow portfolios are counterfactual independent experiments,
not combined capital competing in the same real market.

============================================================
19. MISSED RUNNER DETECTOR
============================================================

Log all eligible token decisions including rejected candidates.

Record future outcomes where sufficient follow-up data exists.

Horizons:

1 minute
5 minutes
15 minutes
1 hour
6 hours
24 hours

Track observed and executable outcomes separately.

Runner categories:

X2
X3
X5
X10
X25
X50

For missed runners record:

- Decision timestamp
- Score at rejection
- Feature snapshot
- Rejection reason
- Later observed peak
- Later executable outcome where available
- Maximum adverse excursion
- Time to target
- Data coverage

Distinguish spot market-cap multiples from realizable returns.

Never use future labels to modify historical decisions.

If follow-up coverage is insufficient, mark outcome UNKNOWN.

Use representative sampling where full follow-up is impossible.

Report sampling bias and missing-outcome rate.

============================================================
20. RESEARCH AND ANALYTICS
============================================================

Compute per portfolio and setup:

- Starting balance
- Available balance
- Open exposure
- Realized PnL
- Unrealized executable PnL
- Total conservative equity
- Total return
- Daily PnL
- Weekly PnL
- Win rate
- Profit factor
- Mean trade expectancy
- Median trade return
- Maximum drawdown
- Maximum adverse excursion
- Maximum favorable excursion
- Average holding duration
- Average slippage
- Total transaction expenses
- Failed exit rate
- X2 capture rate
- X5 capture rate
- X10 capture rate
- Missed runner count
- Data completeness
- Number of eligible observations

Add robustness reports:

- PnL excluding largest winner
- PnL excluding five largest winners
- PnL excluding top 1% winners
- Higher simulated execution costs
- Higher latency
- Reduced liquidity assumptions
- Performance by market regime
- Performance by market capitalization range
- Performance by token age
- Performance by score range

Avoid claiming statistical significance from small samples.

Display sample sizes.

Separate exploratory results from untouched evaluation data.

Record strategy versions.

Do not silently optimize or change trading settings from
historical performance.

ML is a later phase, not required for v1.

============================================================
21. DETERMINISTIC MARKET REPLAY
============================================================

Implement a local replay engine.

Allow recorded market events to be replayed without API calls.

Support:

- Real-time playback
- 5x
- 10x
- 50x
- Maximum-speed deterministic playback

Use a simulation clock.

Replay must not depend on actual wall-clock time.

Record all relevant events and observation timestamps.

Identical events, configuration and random seed must produce
identical decisions and accounting results.

Allow replaying the same dataset with different strategy configs.

Do not mix replay data with live paper results.

============================================================
22. TELEGRAM BOT
============================================================

Use aiogram 3.

All messages and buttons must be in Russian.

Use Telegram long polling for simple local setup.

No public webhook or public server is required.

Restrict access to configured TELEGRAM_USER_ID values.

Validate every callback and command.

Commands:

/start
/status
/menu
/mode
/scanner
/candidates
/positions
/portfolio
/strategies
/stats
/runners
/missed
/research
/api
/settings
/pause
/resume
/export
/health
/help

Main menu must provide buttons:

- Обзор
- Кандидаты
- Портфель
- Позиции
- Стратегии
- Статистика
- Упущенные раннеры
- API и лимиты
- Настройки
- Пауза
- Продолжить
- Панель управления

Signal card must show:

- Token symbol
- Mint
- Token age
- Market cap when available
- Liquidity
- Setup
- Runner score
- Data confidence
- Feature breakdown
- Drawdown
- Recovery
- Entry reasons
- Risk warnings
- Current data mode

Buttons:

- Paper Buy
- Наблюдать
- Пропустить
- Анализ
- График

Position controls:

- Продать 25%
- Продать 50%
- Продать всё
- Подробности

Require confirmation for selling all paper inventory,
resetting a portfolio or changing important settings.

Implement callback idempotency.

Reject stale signal buttons.

Add notification deduplication and rate limiting.

Support notification types:

- New candidate
- Paper entry
- Partial TP
- Stop trigger
- Thesis deterioration
- Position closed
- Failed exit
- API budget warning
- Provider disconnected
- Provider restored
- Daily report

Daily report time configurable.
Default: 21:00 local configured timezone.

If Telegram credentials are missing, the dashboard and research
engine must still work.

============================================================
23. WEB DASHBOARD
============================================================

Build a modern responsive dark dashboard.

Visual identity:

- Dark charcoal background
- Orange PHOENIX accent
- Clear typography
- Green positive PnL
- Red negative PnL
- Compact analytical trading terminal
- Responsive mobile layout

Do not use unnecessary animations or decorative clutter.

All text must be in Russian.

Pages:

1. ОБЗОР

- Portfolio balance
- Daily PnL
- Total PnL
- Equity chart
- Drawdown
- Current market regime
- System status
- API budget
- Data confidence
- Active positions

2. СКАНЕР

- Discovered tokens
- Watchlist
- Tracking state
- Filters
- Sorting
- Market snapshot
- Last observation time

3. КАНДИДАТЫ

- Runner scores
- Feature breakdown
- Confidence
- Setup
- Entry qualification
- Rejection reasons
- Paper Buy button

4. ТОКЕН

- Price chart
- Entry and exit markers
- Sell shock markers
- Volume
- Fresh buyers
- Early inventory proxy
- Recovery history
- Score history
- Liquidity
- Data confidence history
- Decision timeline

5. ПОЗИЦИИ

- Active portfolio
- Entry price
- Estimated executable price
- Remaining inventory
- Realized PnL
- Unrealized PnL
- TP progress
- Thesis health
- Paper sell controls

6. ИСТОРИЯ СДЕЛОК

- Entry and exit records
- Fees
- Slippage
- Holding time
- Exit reason
- Export

7. СТРАТЕГИИ

- Shadow portfolio comparison
- Equity curves
- Expectancy
- Drawdowns
- Trade counts
- Performance metrics
- Configuration versions

8. УПУЩЕННЫЕ РАННЕРЫ

- Rejected tokens with later observed growth
- Original rejection reasons
- X2/X5/X10/X25 filters
- Missing data indicators

9. ИССЛЕДОВАНИЯ

- Feature distributions
- Score range performance
- Exit policy comparison
- Robustness tests
- Replay management
- Dataset export

10. API И СОСТОЯНИЕ

- Provider status
- Last event
- Event processing latency
- WebSocket connection status
- Credit usage
- Request counts
- Missing data
- Database size
- Error counts

11. НАСТРОЙКИ

Allow editing:

- Trading mode
- Selected portfolio
- Position size
- Maximum positions
- Score thresholds
- Confidence thresholds
- Scanner capacities
- Strategy parameters
- TP/SL
- Trailing settings
- Notification settings
- API budget settings

Validate all setting changes.

Persist versioned settings.

12. ЖУРНАЛ

- System events
- Errors
- Signals
- Decisions
- Rejections
- Paper fills
- Configuration changes

Use HTMX, WebSockets or server-sent events for updates.

The dashboard must function without an internet connection
when running in DEMO or REPLAY mode.

Bundle required frontend dependencies locally where practical.

Never display fake numbers.

Always show a prominent PAPER ONLY badge.

Display DEMO, LIVE, REPLAY or DEGRADED status clearly.

============================================================
24. LOCAL ACCESS AND CREDENTIAL HANDLING
============================================================

Bind the dashboard to localhost by default.

Use Docker port mapping restricted to 127.0.0.1.

Provide authenticated access.

Use secure password handling.

Protect state-changing requests.

Do not expose provider credentials to frontend JavaScript.

Do not log API keys, Telegram bot tokens or sensitive query strings.

Store configuration secrets only in local environment variables
or local .env files excluded from version control.

Do not require the user to paste credentials into coding-agent chat.

Do not enable public network access by default.

Telegram remote control must work through outbound long polling.

============================================================
25. DEMO GENERATOR
============================================================

Implement deterministic synthetic market scenarios:

1. Healthy initial impulse
2. Sell shock followed by strong absorption
3. Failed recovery
4. Continuous decline
5. Successful Phoenix Reclaim
6. Silent accumulation
7. Sudden liquidity disappearance
8. Extreme slippage
9. Unavailable exit
10. Stale market data
11. Duplicate market events
12. Provider disconnection
13. Partial take-profit execution
14. Runner reaching multiple TP levels
15. Token migration
16. Missing wallet history
17. Multiple competing candidates

Provide controls to select scenarios from the dashboard.

Demo data must exercise the actual feature engine,
paper execution engine and dashboard logic.

Do not hardcode fake signal scores or PnL directly into the UI.

============================================================
26. REQUIRED AUTOMATED TESTS
============================================================

Implement unit, integration and replay tests.

Test:

- Event deduplication
- Timestamp ordering
- Rolling windows
- Missing data
- Zero denominators
- Sell shock detection
- Recovery calculation
- Inventory depletion
- Transfer versus actual sale
- Fresh buyer calculation
- Effective buyer count
- Score normalization
- Confidence penalties
- Strategy qualification
- Rejection reasons
- Data staleness
- Budget exhaustion
- Provider errors
- Backoff behavior
- Simulated execution latency
- Entry rejection
- Failed exits
- Partial take profits
- Stop-loss execution
- Trailing behavior
- Moonbag accounting
- Maximum positions
- Daily loss gate
- Maximum drawdown gate
- Portfolio balance conservation
- Inventory conservation
- No duplicate financial actions
- Restart recovery
- Shadow portfolio independence
- Random seed reproducibility
- Deterministic replay
- No future information in features
- Telegram authorization
- Dashboard authentication
- Settings validation
- Demo/live/replay separation

Important acceptance properties:

1. No position may sell more inventory than it owns.
2. No virtual balance may be created accidentally.
3. No order may execute before its simulated eligibility time.
4. Missing prices must never create a profitable exit.
5. Replaying identical data must reproduce identical results.
6. A user action must never apply twice due to duplicate callbacks.
7. Future events must not change past signal calculations.
8. Restarting must not reset the portfolio.
9. Real-money execution must remain impossible.
10. No provider calls may exceed configured budget.

============================================================
27. PROJECT STRUCTURE
============================================================

Use a structure similar to:

phoenix/
    app/
        main.py
        config.py
        coordinator.py

        ingestion/
        providers/
        events/
        storage/
        tracker/
        features/
        scoring/
        strategies/
        execution/
        portfolio/
        research/
        replay/
        reports/
        telegram/
        dashboard/
        services/
        utilities/

    templates/
    static/

    configs/
        default.yaml
        strategies.yaml
        providers.yaml

    migrations/

    data/
        database/
        raw/
        exports/
        replay/

    tests/
        unit/
        integration/
        replay/
        fixtures/

    scripts/

    docs/

    AGENTS.md
    CLAUDE.md
    PHOENIX_MASTER_SPEC.md
    ARCHITECTURE.md
    API_RESEARCH.md
    PROJECT_STATE.md
    TASKS.md
    DECISIONS.md
    TEST_STATUS.md
    RESEARCH_HYPOTHESES.md
    CHANGELOG.md
    README.md

    Dockerfile
    docker-compose.yml
    pyproject.toml
    .env.example
    .gitignore

Adjust minor implementation details where justified.

============================================================
28. IMPLEMENTATION PHASES
============================================================

PHASE 0 — FOUNDATION

- Inspect environment
- Create documentation
- Create project memory
- Create task checklist
- Configure dependencies
- Create Docker environment
- Research current API availability where possible

PHASE 1 — WORKING APPLICATION SKELETON

- FastAPI startup
- Configuration
- SQLite
- Database migrations
- Health endpoint
- Dark dashboard skeleton
- Demo event generator
- Basic market event processing

Acceptance:

docker compose up --build starts a working application.

Dashboard accessible locally.

No API keys required.

PHASE 2 — PAPER TRADING

- Virtual ledger
- Paper orders
- Execution latency
- Position accounting
- Entry and exit fees
- Partial selling
- TP and SL
- Restart recovery
- Dashboard position controls

Acceptance:

A complete virtual trade can be opened, partially sold
and closed using demo events.

PHASE 3 — PHOENIX STRATEGY

- Rolling windows
- Sell shocks
- RAR
- ESD-lite
- FCI
- BDI
- SPS-lite
- SRF
- DPA
- LQS
- Confidence engine
- Runner scoring
- Phoenix Reclaim
- Silent Accumulation
- Decision logging

Acceptance:

Synthetic qualifying and rejecting scenarios produce
correct explainable decisions.

PHASE 4 — TELEGRAM

- Telegram integration
- Authorized users
- Russian commands
- Signal cards
- Paper entry buttons
- Exit buttons
- Settings
- Notifications
- Daily reports

Acceptance:

All core application functions work from Telegram
when user credentials are configured.

PHASE 5 — FREE LIVE MARKET DATA

- Verified free providers
- Helius integration
- CreditGuard
- Adaptive tracking
- Reconnect handling
- Data-quality monitoring
- Provider capability checks
- Degraded mode

Acceptance:

At least one verified free provider can supply genuine
market observations when credentials and network are available.

If trade-level data is not available, accurately document
the limitation and keep unsupported strategies disabled.

PHASE 6 — SHADOW PORTFOLIOS

- Eight independent virtual portfolios
- Strategy comparison
- Shared event feed
- Equity curves
- Baseline comparisons
- Portfolio selection

PHASE 7 — RESEARCH

- Replay engine
- Missed runner detection
- Market regime
- Research reports
- Parameter comparison
- Robustness tests
- CSV and Parquet exports

PHASE 8 — FINAL DASHBOARD

- Complete responsive design
- All dashboard pages
- Charts
- Interactive settings
- System health
- Error presentation
- Mobile compatibility

PHASE 9 — FINAL QA AND DOCUMENTATION

- Execute all tests
- Validate Docker startup
- Validate fresh installation
- Validate restart recovery
- Validate missing credentials behavior
- Validate DEMO mode
- Validate Telegram when configured
- Validate available LIVE sources
- Document unavailable features
- Write complete Russian user guide

============================================================
29. REQUIRED USER EXPERIENCE
============================================================

A user should be able to:

1. Clone or open the project.
2. Copy .env.example to .env.
3. Start Docker Compose.
4. Open the dashboard.
5. Run demo scenarios without credentials.
6. Enter Helius API key locally.
7. Enter Telegram credentials locally.
8. Verify provider connectivity.
9. Enable LIVE observation if supported.
10. Enable MANUAL_PAPER.
11. Enable AUTO_PAPER.
12. Compare virtual portfolios.
13. Export results.
14. Restart without losing history.

Required launch command:

docker compose up --build

Also provide simple scripts for Windows and Linux where useful.

Support:

- start
- stop
- restart
- logs
- tests
- export
- database backup

Document commands in Russian.

============================================================
30. FINAL ACCEPTANCE
============================================================

The project is not complete merely because files exist.

The following must be demonstrated or explicitly marked blocked:

- Application starts
- Dashboard renders
- Demo data flows through real business logic
- Paper trades execute
- Position accounting is correct
- Database persistence works
- Score explanations work
- Telegram commands are implemented
- Provider budget management is implemented
- Shadow portfolios are independent
- Replay is deterministic
- Tests are executed
- Documentation is usable

At final delivery provide a Russian report containing:

1. What was implemented
2. What was tested
3. Which tests passed
4. Which tests failed
5. Which integrations are verified
6. Which integrations remain unverified
7. Current limitations
8. Exact launch commands
9. Required environment variables
10. Recommended next research steps

Never claim the strategy is profitable without genuine evidence.

A negative research result is acceptable.

A free-tier data limitation is acceptable when documented honestly.

Fabricated functionality is not acceptable.

============================================================
31. BEGIN EXECUTION
============================================================

Read this specification carefully.

Start with Phase 0.

Create persistent project memory.

Then immediately implement Phase 1.

Do not stop after planning.

Continue through implementation phases while preserving
a working and tested application.

When blocked by missing market data credentials,
continue all independent development using deterministic DEMO data.

Do not request API keys in chat.

Do not spend money.

Do not implement real trading.

Build PHOENIX.
