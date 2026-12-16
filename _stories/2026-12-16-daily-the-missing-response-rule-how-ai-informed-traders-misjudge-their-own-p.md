---
{
 "layout": "story",
 "title": "The Missing Response Rule: How AI Informed Traders Misjudge Their Own Price Impact",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/16/daily/",
 "date": "2026-12-16 05:00:00 +0300",
 "summary": "In Kyle’s model of insider trading, a language model optimises correctly once told its price impact, but left to infer it, predicts that its own orders will not move the price.",
 "body": [
  "In Albert Kyle’s 1985 model an informed trader faces a market maker who sees only total order flow and prices it as a signal. The trader’s profit is limited by its own price impact. The paper puts language models in the trader’s seat and separates three steps: recognising that the market maker infers from orders, computing the resulting impact and choosing the best order.",
  "Given the impact coefficients, the main model tested plays the four-round equilibrium or the exact myopic rule. Told only that a Bayesian market maker sets prices, it expects no impact at all, and a fifth to a third of its orders exceed five times its information advantage. One sentence describing how the market maker expects informed orders to vary with the asset’s value restores the predicted impact and removes most extreme orders.",
  "The theory shows why that first step matters most: a trader who expects no inference over-trades without bound. Five of the seven studies were pre-registered. The models are open-weight systems of 20 to 30 billion parameters, so the result need not carry over to larger ones."
 ],
 "published": "2026-12-11",
 "authors": "Li",
 "arxiv": "2612.19340",
 "tag": "Market microstructure",
 "topics": [
  "Market microstructure",
  "Quantitative finance",
  "Agents"
 ],
 "image": "/assets/og/2026-12-16-daily-the-missing-response-rule-how-ai-informed-traders-misjudge-their-own-p.png"
}
---
