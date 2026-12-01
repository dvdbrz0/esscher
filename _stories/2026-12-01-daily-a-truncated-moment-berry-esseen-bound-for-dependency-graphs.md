---
{
 "layout": "story",
 "title": "A truncated-moment Berry-Esseen bound for dependency graphs",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/01/daily/",
 "date": "2026-12-01 05:00:00 +0300",
 "summary": "Proves a Berry-Esseen bound for sums with a dependency graph of maximum degree \\(D\\), settling a conjecture of Janisch and Lehéricy and the third-moment case conjectured by Raič in 2003.",
 "body": [
  "Let \\(X_1, \\dots, X_n\\) be centred, square-integrable random variables whose dependency graph has maximum degree \\(D\\), with \\(S = \\sum_i X_i\\) and \\(\\sigma^2 = \\mathrm{Var}(S) > 0\\). The paper shows that the Kolmogorov distance between \\(S/\\sigma\\) and the standard normal is at most \\[ C(D+1)\\,\\sigma^{-2} \\sum_{i=1}^n \\mathbb{E}\\big[X_i^2 \\min\\{1, (D+1)|X_i|/\\sigma\\}\\big]. \\]",
  "For \\(2 < \\delta \\le 3\\) this gives \\(C(D+1)^{\\delta-1}\\sigma^{-\\delta}\\sum_i \\mathbb{E}|X_i|^\\delta\\) with a single absolute constant across the whole range, which includes the third-moment case. The proof combines Stein’s method, a deterministic inequality for adjacent pairs and induction on the number of summands, and comes with a Lean 4 formalisation.",
  "Dependency graphs are the standard way to handle local dependence in U-statistics, random graphs and sampling without replacement, so a sharp truncated-moment bound is directly usable."
 ],
 "published": "2026-11-26",
 "authors": "Janisch",
 "arxiv": "2611.36519",
 "tag": "Probability",
 "topics": [
  "Probability",
  "Mathematics"
 ],
 "math": true,
 "summary_plain": "Proves a Berry-Esseen bound for sums with a dependency graph of maximum degree D, settling a conjecture of Janisch and Lehéricy and the third-moment case conjectured by Raič in 2003.",
 "image": "/assets/og/2026-12-01-daily-a-truncated-moment-berry-esseen-bound-for-dependency-graphs.png"
}
---
