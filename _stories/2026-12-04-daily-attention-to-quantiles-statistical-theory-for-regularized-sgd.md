---
{
 "layout": "story",
 "title": "Attention to Quantiles: Statistical Theory for Regularized SGD",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/04/daily/",
 "date": "2026-12-04 05:00:00 +0300",
 "summary": "Proves finite-sample error bounds and last-iterate asymptotic normality for projected SGD fitting a softmax-attention model to conditional quantiles, despite a nonsmooth loss and nonconvex architecture.",
 "body": [
  "Transformers are trained with stochastic gradient methods whose estimators have little statistical theory. The authors study projected SGD for conditional quantile estimation with a softmax-attention model, where each prompt holds covariate-response pairs and a query with its response masked. A strong enough \\(\\ell_2\\) penalty makes the density-smoothed population objective strongly convex on a bounded region.",
  "With step sizes \\(\\gamma_t = \\gamma_0 t^{-a}\\), the last iterate has squared \\(L^p\\) error of order \\(\\gamma_t\\) around the regularised target for \\(a \\in (0,1)\\). For \\(a \\in (1/2, 1)\\) it is asymptotically normal at scale \\(\\sqrt{\\gamma_t}\\), with covariance given by a continuous Lyapunov equation. The results guide the choice of learning-rate schedule and penalty, and support confidence statements for quantile forecasts made by attention models."
 ],
 "published": "2026-12-01",
 "authors": "Chen et al.",
 "arxiv": "2612.02713",
 "tag": "Optimization",
 "topics": [
  "Optimization",
  "Learning theory"
 ],
 "math": true,
 "image": "/assets/og/2026-12-04-daily-attention-to-quantiles-statistical-theory-for-regularized-sgd.png"
}
---
