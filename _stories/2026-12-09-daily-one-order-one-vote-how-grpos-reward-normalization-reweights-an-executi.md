---
{
 "layout": "story",
 "title": "One Order, One Vote: How GRPO’s Reward Normalization Reweights an Execution Desk, Measured Exactly",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/09/daily/",
 "date": "2026-12-09 05:00:00 +0300",
 "summary": "Group-normalised rewards make reinforcement learning treat every order equally, which in the Almgren-Chriss model raised a desk’s risk-adjusted execution cost by 12.7% against an unbiased estimator.",
 "body": [
  "Group Relative Policy Optimization (GRPO) standardises rewards within each training instance. For an execution desk, which cares about total dollar-weighted cost, this makes each order’s update invariant to its cost scale, so every order gets one vote, much like inverse-volatility weighting. The paper makes this exact in the Almgren-Chriss model, where expected cost, gradients and the optimal schedule are in closed form.",
  "In a noise-free benchmark the exact GRPO limit costs 5.0% more than the optimum, and trained GRPO raised total risk-adjusted cost by 12.7% (95% interval 4.6–19.6%) against the leave-one-out estimator. The losses fall on the three most urgent orders, which carry half the desk’s cost. With price noise the effect shrinks to 2.1% and is not significant. Normalising once across the whole book removes it."
 ],
 "published": "2026-12-06",
 "authors": "Tiwari",
 "arxiv": "2612.09851",
 "tag": "Quantitative finance",
 "topics": [
  "Quantitative finance",
  "Market microstructure"
 ],
 "image": "/assets/og/2026-12-09-daily-one-order-one-vote-how-grpos-reward-normalization-reweights-an-executi.png"
}
---
