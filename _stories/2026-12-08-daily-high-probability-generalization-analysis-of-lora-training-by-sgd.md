---
{
 "layout": "story",
 "title": "High-Probability Generalization Analysis of LoRA Training by SGD",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/08/daily/",
 "date": "2026-12-08 05:00:00 +0300",
 "summary": "Training both low-rank adaptation factors with stochastic gradient descent gives high-probability stationarity bounds on the population gradient whose dimension term scales with the \\(r(m+n)\\) trainable entries, not the \\(mn\\) entries of the full matrix.",
 "body": [
  "Low-rank adaptation (LoRA) fine-tunes a weight matrix by learning two thin factors. A smooth loss in the full matrix is not smooth in the factors globally, so any analysis must also control how large the factors grow. Cheng Shou and Yunwen Lei do this for stochastic gradient descent updating both factors at once on a finite sample.",
  "For nonnegative smooth losses with bounded gradient variance, they show the average squared empirical factor-gradient norm decays at rate \\(\\widetilde{O}(T^{-1/4})\\) after \\(T\\) steps with high probability, improving to \\(O(T^{-1/2}\\log(4/\\delta))\\) under a bounded-sublevel-set condition. A uniform convergence bound that adapts to the empirical second moment of the gradients then transfers this to the population.",
  "The final bounds on the population factor-gradient norm are of order \\(\\widetilde{O}(r^{3/2}\\sqrt{(m+n)/N})\\) in general and \\(\\widetilde{O}(r(m+n)/N)\\) under the stronger condition, for rank \\(r\\), an \\(m \\times n\\) matrix and \\(N\\) samples. The dependence on \\(r(m+n)\\) is a formal version of the claim that LoRA is parameter-efficient."
 ],
 "published": "2026-12-03",
 "authors": "Shou and Lei",
 "arxiv": "2612.06649",
 "tag": "Learning theory",
 "topics": [
  "Learning theory",
  "Optimization"
 ],
 "math": true,
 "summary_plain": "Training both low-rank adaptation factors with stochastic gradient descent gives high-probability stationarity bounds on the population gradient whose dimension term scales with the r(m+n) trainable entries, not the mn entries of the full matrix.",
 "image": "/assets/og/2026-12-08-daily-high-probability-generalization-analysis-of-lora-training-by-sgd.png"
}
---
