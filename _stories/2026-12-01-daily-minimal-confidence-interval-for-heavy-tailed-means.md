---
{
 "layout": "story",
 "title": "Minimal Confidence Interval for heavy-tailed means",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/01/daily/",
 "date": "2026-12-01 05:00:00 +0300",
 "summary": "Builds confidence intervals for a mean under only a \\(1+\\epsilon\\) moment bound that match the asymptotic lower bound, with width \\((\\log(1/\\delta)/n)^{\\min\\{1/2,\\,\\epsilon/(1+\\epsilon)\\}}\\).",
 "body": [
  "The setting is a \\((1-\\delta)\\)-valid confidence interval for the mean from i.i.d. samples when only \\(\\mathbb{E}|X|^{1+\\epsilon} \\le B\\) is known. The natural statistic is the moment-constrained Kullback-Leibler projection \\(\\mathrm{KL}_{\\inf}\\), which also governs regret lower bounds in heavy-tailed bandits and error exponents of tests for the mean.",
  "Existing anytime intervals carry a \\(2\\log(n+1)\\) dependence on the sample size. Dropping the anytime requirement, the authors obtain intervals free of that term that match the lower bound asymptotically and have width \\((\\log(1/\\delta)/n)^{\\min\\{1/2,\\,\\epsilon/(1+\\epsilon)\\}}\\). The key step is a combinatorial bound on the moment generating function of \\(n\\,\\mathrm{KL}_{\\inf}\\), rather than a regret-minimisation argument. With martingale techniques they also cut the anytime overhead to \\(O(\\log\\log n)\\)."
 ],
 "published": "2026-11-26",
 "authors": "Rana et al.",
 "arxiv": "2611.36050",
 "tag": "Probability",
 "topics": [
  "Probability",
  "Learning theory"
 ],
 "math": true,
 "summary_plain": "Builds confidence intervals for a mean under only a 1+ϵ moment bound that match the asymptotic lower bound, with width (log(1/δ)/n)^(min{1/2, ϵ/(1+ϵ)}).",
 "image": "/assets/og/2026-12-01-daily-minimal-confidence-interval-for-heavy-tailed-means.png"
}
---
