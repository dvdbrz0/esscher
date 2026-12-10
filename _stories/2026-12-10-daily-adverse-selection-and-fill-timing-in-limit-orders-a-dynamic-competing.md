---
{
 "layout": "story",
 "title": "Adverse Selection and Fill Timing in Limit Orders: A Dynamic Competing-Risks Framework",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/10/daily/",
 "date": "2026-12-10 05:00:00 +0300",
 "summary": "A competing-risks survival model predicts jointly when a limit order fills and whether the fill will be adversely selected, updating both as the order book changes.",
 "body": [
  "Resting limit orders are exposed to adverse selection: informed traders tend to fill them just before the price moves against the order. The authors model fill timing and toxicity together as competing risks in a survival framework, re-evaluated at every update of the limit order book.",
  "They compare four sequence encoders: GRU, Transformer, a hybrid of the two, and Mamba. All predict fill timing much better than an uninformed baseline, while toxicity prediction helps at short markout horizons and fades at long ones, where toxic fills are rare. No encoder wins on both tasks, but Mamba, which runs in linear time, is fastest at the small batch sizes of live order management and gives the largest cut in toxic cost in a backtest."
 ],
 "published": "2026-12-07",
 "authors": "Cheung et al.",
 "arxiv": "2612.12087",
 "tag": "Market microstructure",
 "topics": [
  "Market microstructure",
  "Quantitative finance"
 ],
 "image": "/assets/og/2026-12-10-daily-adverse-selection-and-fill-timing-in-limit-orders-a-dynamic-competing.png"
}
---
