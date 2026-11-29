---
{
 "layout": "story",
 "title": "LLM Trading Agents Earn Beta, Not Alpha: A Look-Ahead-Free Benchmark",
 "kind": "paper",
 "section": "Papers that became canon",
 "edition": "weekly",
 "edition_url": "/2026/11/29/weekly/",
 "date": "2026-11-29 08:00:00 +0300",
 "summary": "A backtest benchmark that releases each headline only after its publication minute finds, over 91 runs of six models, no significant alpha. Market and style exposure explain a median 78% of returns, and the agents’ picks do no better than random stocks from the same sector on the same day.",
 "body": [
  "The paper starts from a measurement problem. Two runs of the same model that differed only in the random seed ended 5.2 points apart on average, so a single leaderboard return says little about skill. Live arenas trade once a day, and most backtests either use the few months after a training cutoff or replay years the model may remember, often joining news to prices by calendar date.",
  "The benchmark covers a rally, a bear market and a crash in US equities, plays each period both blind and named, checks every run for look-ahead, and decomposes each return into factor exposure and alpha. The agents bought the stocks with the most positive news, yet earned as much in ablations without their headlines. They did follow rules: one cash rule in the prompt cut a GPT-based agent’s equity share by 30.3 points in all six pairs. The recommendation is that builders supply the edge themselves and report exposures, and that benchmarks replay news by publication time."
 ],
 "published": "2026-11-14",
 "authors": "Jackson Wang",
 "arxiv": "2611.19530",
 "tag": "Quantitative finance",
 "topics": [
  "Quantitative finance",
  "Agents"
 ],
 "image": "/assets/og/2026-11-29-weekly-llm-trading-agents-earn-beta-not-alpha-a-look-ahead-free-benchmark.png"
}
---
