---
{
 "layout": "story",
 "title": "Unanimously Bullish: Correlated Bias Among Independent LLM Trading Signals, and Why Per-Call and Portfolio Scoring Disagree",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/02/daily/",
 "date": "2026-12-02 05:00:00 +0300",
 "summary": "Daily stock calls from three language models have error correlation \\(\\rho = 0.96\\), so their majority vote behaves like 1.03 independent voters and is right 59.9% of the time.",
 "body": [
  "The paper tests the assumption behind ensembles of language-model trading signals, that the models err independently, on a live ledger of daily calls from Claude, Gemini and DeepSeek on large US stocks. When all three cover the same stock, 97.0% of calls in calm markets and 95.6% after a fall are unanimous buys.",
  "The errors have correlation \\(\\rho = 0.96\\), which makes the three models equivalent to 1.03 effective voters. Their majority is right 59.9% of the time, against 64.9% for three independent voters of the same accuracy, and a correlated-jury proposition gives the loss in closed form. The author also shows that the same trading policy can look different when scored per call or as a dollar portfolio. All results are in sample."
 ],
 "published": "2026-11-28",
 "authors": "Zhang",
 "arxiv": "2611.38503",
 "tag": "Quantitative finance",
 "topics": [
  "Quantitative finance",
  "Reasoning and inference"
 ],
 "math": true,
 "summary_plain": "Daily stock calls from three language models have error correlation ρ = 0.96, so their majority vote behaves like 1.03 independent voters and is right 59.9% of the time.",
 "image": "/assets/og/2026-12-02-daily-unanimously-bullish-correlated-bias-among-independent-llm-trading-sign.png"
}
---
