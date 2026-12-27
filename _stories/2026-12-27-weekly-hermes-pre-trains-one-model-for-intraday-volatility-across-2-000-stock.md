---
{
 "layout": "story",
 "title": "HERMES pre-trains one model for intraday volatility across 2,000 stocks",
 "kind": "story",
 "section": "Quantitative finance and markets",
 "edition": "weekly",
 "edition_url": "/2026/12/27/weekly/",
 "date": "2026-12-27 08:00:00 +0300",
 "summary": "A Transformer encoder pre-trained on 22.5 years of one-minute bars for the 500 most traded US stocks forecasts quantiles of intraday volatility, volume and path functionals without stock-specific calibration. Fine-tuned, it beat its competitors on next-hour forecasts over a 17-month held-out period.",
 "body": [
  "Price levels, volatility and volume differ by orders of magnitude across stocks and drift over time, which usually leads to a separate model per stock or task. HERMES uses a scale-free representation of the input window and a daily context token so that one model can serve nearly 2,000 stocks.",
  "It learns quantiles of path functionals, the highest high, lowest low, close, volume and realised volatility, over horizons of 5 to 60 minutes. On a chronologically held-out 17-month period the fine-tuned model was best on next-hour forecasts and had the lowest error among supervised methods on rest-of-day forecasts. The design matters for execution and risk systems, where per-asset recalibration is costly."
 ],
 "sources": [
  {
   "name": "arXiv: HERMES",
   "url": "https://arxiv.org/abs/2612.35709"
  }
 ],
 "published": "2026-12-21",
 "topics": [
  "Quantitative finance",
  "Market microstructure"
 ],
 "image": "/assets/og/2026-12-27-weekly-hermes-pre-trains-one-model-for-intraday-volatility-across-2-000-stock.png"
}
---
