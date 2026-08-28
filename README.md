# Investment Masters & Wealth Builder v2.0

Personal wealth advisor skill for QoderWork / Claude Code / AI coding agents.

## What It Does

Three modes in one skill:

1. **Investment Philosophy** — Synthesizes 15 investment masters (Buffett, Dalio, Simons, Soros, Marks, etc.) + CLEC passive investing school + dividend income philosophy into actionable frameworks.

2. **Asset Allocation** — Asks about your situation (age, income, risk tolerance, market access, expertise) and **proactively recommends** an optimal allocation plan. Supports US, A-share, Hong Kong, and Taiwan markets. Includes 433/442/613 framework, A-share four-layer structure, retirement withdrawal tiers, and dividend strategies.

3. **Stock Evaluation** — Runs a multi-master panel on live market data with upstream/downstream value chain analysis. Gives clear buy/hold/avoid verdicts.

## Key Design Principles

- **Proactive recommendations** — Gives you "I think you should do X" rather than "here are 5 options, pick one"
- **Flexible, not rigid** — Frameworks are reference points, not dogma. Adapts to your specific situation.
- **Multi-market** — US (QQQ/SPY/SCHD), A-share (纳指ETF/中证红利/科创50), HK, Taiwan
- **Dividend as a component** — Treats dividend income as a functional layer within the portfolio, not a separate strategy
- **Honest about limitations** — Says "I don't know" about short-term predictions, gives contingency plans instead

## Philosophy Sources

- CLEC《理财圣经》(v3.4.1) — 8 Iron Laws, 433/442/613 allocation, Buy-Borrow-Die
- 硅谷居士《财富捷径》— Long-term DCA, index fund supremacy, anti-speculation
- 15 professional fund managers — Active management methodologies for stock evaluation

## Installation

Copy the `investment-masters/` folder to your skills directory:
- QoderWork: `~/.qoderwork/skills/investment-masters/`
- Claude Code: `~/.claude/skills/investment-masters/`

## Triggers

Say any of these to activate:
- "帮我做资产配置" / "我该怎么投资"
- "XX股票值不值得投" / "is NVDA worth buying"
- "投资哲学" / "investment philosophy"
- "退休规划" / "定投策略" / "分红" / "红利"

## License

MIT
