---
name: investment-masters
description: >
  Investment master methodology distillation AND an end-to-end "is this stock worth
  investing?" decision workflow. Extract core principles from 15 top fund managers
  (Buffett, Dalio, Simons, Soros, Marks, Lynch, Druckenmiller, etc.), track their 13F
  holdings, compare philosophies, and map insights to your own strategy. When asked to
  evaluate a specific company/ticker, it runs a multi-master panel on LIVE market data
  and ALWAYS maps and evaluates the upstream/downstream value chain — i.e. related listed
  stocks (suppliers, customers, peers, proxies) — so the user gets a comprehensive
  buy/hold/avoid verdict across the whole chain, not just a single name. Use when: learning
  investment frameworks, analyzing a master's approach, checking institutional holdings,
  writing investment research, comparing risk management styles, deciding whether a stock
  (and its supply-chain related stocks) is worth buying.
  Triggers on: "what would Buffett think", "Dalio's risk parity", "13F holdings
  Bridgewater", "compare Buffett vs Soros", "investment masters", "hedge fund
  strategy", "Ackman's thesis approach", "Howard Marks cycle", "is X worth investing",
  "该不该投/值不值得投/这只股票怎么样", "上下游/产业链/关联股/概念股", "value chain / supply chain proxy",
  "related stocks", "给我全面的投资建议"
globs:
  - "masters/*.md"
  - "references/*.md"
---

# Investment Masters

Distill investment philosophies from 15 top fund managers into actionable frameworks.

## What This Skill Does

| Capability | Description |
|-----------|-------------|
| **Distill Methodology** | Extract core investment principles from public letters, books, interviews, and 13F filings |
| **Track 13F Holdings** | Quarterly institutional holdings from SEC EDGAR (free, public data) |
| **Compare Masters** | Side-by-side comparison of philosophies, risk management, position sizing |
| **Map to Strategy** | Show how each master's principles translate to systematic, quantifiable rules |
| **Generate Content** | Output analysis as research reports, articles, or structured notes |
| **Decide on a Stock (end-to-end)** | Given a specific company/ticker, run a multi-master panel on LIVE data and output a buy/hold/avoid verdict with conviction, entry/exit triggers, and risk flags |
| **Analyze the Value Chain** | ALWAYS map upstream suppliers, downstream customers, peers and listed proxies, evaluate each investable related stock, and rank the best risk/reward entry across the chain |
| **Use Live Market Data** | Never judge valuation on stale numbers — fetch the current price/market cap first and recompute multiples before any verdict |

## The 15 Masters

| # | Master | Style | Key Source |
|---|--------|-------|-----------|
| 1 | **Bridgewater (Dalio)** | Risk parity / All-weather | *Principles* + All Weather white paper |
| 2 | **Buffett** | Value / Moat | 60 years of shareholder letters |
| 3 | **Renaissance (Simons)** | Pure quant / Statistical arbitrage | *The Man Who Solved the Market* |
| 4 | **AQR (Asness)** | Factor investing / Momentum | 200+ published research papers |
| 5 | **Tepper** | Contrarian / Extreme opportunity | 2009 financial crisis bottom-fishing |
| 6 | **Soros** | Macro / Reflexivity | *The Alchemy of Finance* |
| 7 | **Ackman** | Concentrated / Event-driven | 2020 CDS hedge, public presentations |
| 8 | **Howard Marks** | Cycles / Second-level thinking | *The Most Important Thing* + memos |
| 9 | **Hillhouse (Zhang Lei)** | Long-termism / China | *Value* |
| 10 | **ARK (Wood)** | Disruptive innovation | Big Ideas annual report |
| 11 | **Duan Yongping** | Value / 本分 / Circle of competence | Xueqiu essays, 2006 Buffett lunch |
| 12 | **Peter Lynch** | GARP / Invest in what you know | *One Up on Wall Street* |
| 13 | **Druckenmiller** | Macro / Concentrated asymmetric bets | Quantum Fund, Duquesne interviews |
| 14 | **Liang Wenfeng (High-Flyer)** | Quant / AI-driven | 幻方量化 + DeepSeek |
| 15 | **Linda Raschke** | Short-term technical / Swing | *Street Smarts*, Market Wizards |

## How to Use

### Distill a Single Master

```
Distill Buffett's investment methodology
```

The AI follows the master profile and outputs: core principles, position management, risk control, latest holdings, and strategic takeaways.

### Compare Masters

```
Compare Dalio and Buffett on risk management
```

```
How do Soros and Marks differ on market cycles?
```

### Track 13F Holdings

```
What did Bridgewater buy/sell last quarter?
```

13F data comes from [SEC EDGAR](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&type=13F) -- free, public, updated quarterly.

| Master | CIK | Filing Entity |
|--------|-----|--------------|
| Bridgewater | 0001350694 | BRIDGEWATER ASSOCIATES LP |
| Berkshire | 0001067983 | BERKSHIRE HATHAWAY INC |
| Appaloosa (Tepper) | 0001656456 | APPALOOSA MANAGEMENT LP |
| Pershing Square (Ackman) | 0001336528 | PERSHING SQUARE CAPITAL MGMT |
| Soros Fund | 0001029160 | SOROS FUND MANAGEMENT LLC |
| Hillhouse | 0001510057 | HILLHOUSE CAPITAL MGMT LTD |
| ARK Invest | 0001803918 | ARK INVESTMENT MANAGEMENT LLC |

*Note: Renaissance Medallion and AQR's internal funds are not in 13F (proprietary capital). AQR's registered funds file separately.*

### Generate Research

```
Write a research report on the 5 common principles across all 15 masters
```

```
Draft an article on how Marks' cycle theory applies to today's market
```

### Analyze a Specific Stock (End-to-End)

```
Is 长鑫科技 / CXMT worth investing?
Should I buy NVDA now?
群核科技还值得投资吗？
```

For any "is this stock worth investing?" request, DO NOT jump straight to an opinion. Run the **6-Step Decision Workflow** below. The final answer must cover the target company AND its upstream/downstream related stocks, and must be based on **live** market data.

## The 6-Step Decision Workflow

This is the skill's core pipeline for evaluating a specific name — modeled on how a real fund actually decides (analysts → valuation → risk → portfolio manager), not just a philosophy essay.

### Step 0 — Clarify the angle (only if ambiguous)
A company may be private, mid-IPO, or listed. "Worth investing?" can mean the business/thesis, the primary IPO/打新, or a secondary proxy. If the vehicle is unclear and it changes the answer, ask once; otherwise cover all applicable angles.

### Step 1 — Fetch LIVE data FIRST (mandatory, non-negotiable)
**Never anchor on stale numbers (old IPO market cap, last-quarter price, a figure from an old article).** Timeliness is the whole point of a stock decision.
- Pull the **current price, today's % change, and current market cap** before writing any valuation judgment. See "Live Market Data — How to Fetch" below.
- Recompute the multiples that matter (PE / PS / PB / EV) on the live price. State the price, the as-of timestamp, and where it came from.
- If you genuinely cannot get a live quote, say so explicitly and label every valuation number as "as of <date>, may be stale" — do not present stale data as current.

### Step 2 — Establish the facts (business + financials + cycle)
Revenue/margin/cash-flow trend, growth rate, balance-sheet health, moat, management/ownership, and where the industry sits in its cycle. Distinguish peak-cycle earnings from normalized earnings (critical for commodities/semis/memory/shipping).

### Step 3 — Multi-master panel
Pick the **4–6 most relevant masters** for this sector and let them argue (don't force all 15). Each gives a one-paragraph verdict in their own voice + a lean/pass. Typical fits:
- Commodity / cyclical / capital-intensive → **Marks** (cycle), **Buffett/Duan** (moat & circle), **Druckenmiller** (macro/asymmetry)
- Hyper-growth / disruptive / AI → **ARK**, **Hillhouse**, **Lynch** (GARP/PEG sanity)
- Deep value / distressed / turnaround → **Tepper**, **Marks**, **Buffett**
- Macro / rates / FX-sensitive → **Druckenmiller**, **Soros**, **Dalio**
Always include at least one bull and one bear so the panel isn't an echo chamber.

### Step 4 — Value-chain / upstream–downstream analysis (ALWAYS do this)
This is the step that makes the advice "comprehensive." The target company never trades in isolation — map and evaluate the investable neighbours. See "Value Chain & Related-Stock Analysis" below. Output the related-stock comparison table and flag which link offers the best risk/reward.

### Step 5 — Synthesis verdict (the Portfolio-Manager step)
Collapse the panel + valuation + value chain into ONE decision. Use the verdict template below: a clear buy/hold/avoid (or "watchlist"), conviction level, what price/catalyst would change the call, position-sizing note, and the top 2–3 risks. Separate the verdicts by angle when relevant (the company itself / primary-IPO / secondary proxies).

### Step 6 — Data-integrity & timeliness footer
List sources with as-of dates. Mark any estimate/forecast as such (never present a third-party projection as a disclosed figure). For high-stakes / formal outputs: if you don't have a verifiable number, say so — do not fabricate.

## Value Chain & Related-Stock Analysis

The user almost always benefits from knowing the *investable* neighbours of a name, especially when the target itself is hard to buy (private, foreign-listed, halted). For every stock analysis, build the chain:

**1. Map the chain (3 layers)**
- **Upstream (suppliers/inputs)**: raw materials, equipment, components, IP, tooling — who sells *into* the target.
- **The target + its direct peers/competitors**: same-layer substitutes.
- **Downstream (customers/channels/applications)**: who buys the target's output; end-demand drivers.
- **Proxies**: listed companies that (a) hold equity in the target, (b) derive material revenue from it, or (c) are the closest pure-play if the target is unlisted.

**2. For each related listed name, capture (live data):** ticker, current price, market cap, PE/PS, the nature of the link to the target (supplier / customer / equity holder / peer), and how much of its fundamentals actually depend on the target ("exposure").

**3. Score each on the same lens:** valuation vs peers/history, cycle position, and — critically — **whether it's correlated or diversifying** vs the target. Related stocks in the same chain usually share the same cycle risk; say so plainly (don't sell it as diversification when it isn't).

**4. Rank the best risk/reward entry across the chain.** Sometimes the smartest expression of a thesis is an upstream supplier or a downstream customer, not the headline name (e.g. "picks and shovels" over the miner).

### Verdict Output Template

```
## Verdict: <Company> — <BUY / ADD / HOLD / WATCHLIST / AVOID>
Live: <price> (<±%> today), mkt cap <x>, PE <x> / PS <x> — as of <timestamp>, source <x>

One-line call: <the decision in plain language>
Conviction: <low / medium / high> | Time frame: <trade / 1-3yr / long-term>

Master panel (relevant only):
- <Master>: <lean> — <one line why>
- <Master>: <lean> — <one line why>
...

Valuation & cycle: <cheap/fair/rich vs peers & own history; where in the cycle; peak vs normalized earnings>

Value chain — related stocks:
| Name (ticker) | Link to target | Live price / mkt cap | Valuation | Same-cycle? | Read |
|---|---|---|---|---|---|
| <upstream> | supplier | ... | ... | yes/no | ... |
| <peer> | competitor | ... | ... | ... | ... |
| <downstream> | customer | ... | ... | ... | ... |
Best risk/reward in the chain: <which link and why>

What would change the call: <price level / catalyst / lockup expiry / cycle turn / data point>
Top risks: 1) ... 2) ... 3) ...
Position note: <sizing / staging / "don't chase" guidance>

Sources (as-of dates): ...
```

## Live Market Data — How to Fetch

Always prefer a **live quote** over memory or old articles. Options, roughly in order of reliability:

- **A-share / HK / US via East Money quote page** — navigate the browser to the quote page; the embedded `var quotedata = {...}` JSON carries `price`, `zdf` (% change), etc. (price is scaled — divide by 10^decimal). Market-cap & PE/PS/PB live in the F10 financial block. Example HK path: `https://wap.eastmoney.com/quote/stock/116.<code>.html` (116 = HK market prefix; A-share uses 1./0. prefixes).
- **Futu / Xueqiu / Tencent (gu.qq.com) / itiger** — good for HK & US; prices render via JS, so use the browser (get_page_text / find), not a raw fetch.
- **WebSearch** — quick sanity-check on order of magnitude when a browser quote isn't available; cross-verify with a second source.
- **13F / EDGAR** — for what the masters actually hold (quarterly, lagged — not a live price).

Cross-verify a surprising number (e.g. a huge drawdown vs an IPO peak) with a second source before relying on it. Report price WITH its as-of timestamp.

## 5 Common Principles

Despite radically different styles, all 15 masters converge on these:

### 1. Systems Over Intuition
Dalio built the All-weather system. Simons built quantitative models. AQR built factor frameworks. **The best investors don't rely on gut feeling -- they build repeatable systems.**

### 2. Risk Management Over Stock Picking
- Dalio: "Diversification is the holy grail of investing"
- Marks: "Risk management is not about avoiding risk, but understanding it"
- Tepper: Bets big in extremes, stays conservative otherwise
- **No one survives long-term without disciplined risk control.**

### 3. Clear Thesis + Willingness to Be Wrong
- Ackman: Every position has a clear thesis and exit criteria
- Buffett: "If you can't explain why you bought it simply, you shouldn't buy it"
- Soros: "Invest first, investigate after" -- but exits immediately when wrong
- **Know why you own it. Exit when the thesis breaks.**

### 4. Cycle Awareness
- Marks' pendulum theory
- Dalio's economic quadrants
- Tepper's panic buying
- **Markets perpetually swing between excess optimism and excess pessimism.**

### 5. Long-term > Short-term
- Buffett: "My favorite holding period is forever"
- Zhang Lei: "Long-termism isn't long-term holding, it's long-term value creation"
- Exception: Renaissance profits from short-term statistical arbitrage
- **Choose your time frame and stick to it.**

## Data Sources

| Source | Type | Access | Update Frequency |
|--------|------|--------|-----------------|
| SEC EDGAR 13F | Institutional holdings | Free, public | Quarterly (45 days after quarter end) |
| Shareholder letters | Philosophy, outlook | Free, public | Annual |
| Published books | Deep methodology | One-time | N/A |
| Conference talks / interviews | Current views | Free (YouTube, podcasts) | Ongoing |
| Oaktree memos (Marks) | Cycle analysis | Free on oaktree.com | ~Monthly |
| ARK Big Ideas | Innovation thesis | Free on ark-invest.com | Annual |

## Update Schedule

- **13F holdings**: Quarterly (Feb/May/Aug/Nov, ~45 days after quarter end)
- **Important letters/memos**: Event-driven, as published
- **New masters**: Can be added on request

## Related

- [AlphaGBM Skills](https://github.com/AlphaGBM/skills) -- 26 AI skills for options intelligence with real market data

---

*Built by [AlphaGBM](https://alphagbm.com) -- Investment intelligence informed by the world's best investors.*
