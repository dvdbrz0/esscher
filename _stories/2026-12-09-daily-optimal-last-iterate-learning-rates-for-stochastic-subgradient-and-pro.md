---
{
 "layout": "story",
 "title": "Optimal Last-Iterate Learning Rates for Stochastic Subgradient and Proximal Point Methods with Constant Stepsizes",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/09/daily/",
 "date": "2026-12-09 05:00:00 +0300",
 "summary": "With a tuned constant stepsize, the last iterate of one-pass projected stochastic subgradient and proximal point methods attains the minimax excess risk \\(DG/\\sqrt{n}\\) in expectation and with high probability.",
 "body": [
  "The setting is convex statistical learning with \\(G\\)-Lipschitz losses on a closed convex set in \\(\\mathbb{R}^d\\), from \\(n\\) i.i.d. samples. Following Asi and Duchi, the authors study one-pass methods that update \\(W_t = \\arg\\min_h \\{M_t(h) + \\|h - W_{t-1}\\|^2/(2\\eta)\\}\\) with a constant stepsize \\(\\eta\\), where \\(M_t\\) is a convex model of the loss that covers both projected subgradient and proximal point steps.",
  "They show that the last iterate attains the minimax rate \\(DG/\\sqrt{n}\\) in expectation and \\(DG\\min\\{1, \\sqrt{\\ln(e/\\delta)/n}\\}\\) with probability \\(1-\\delta\\), up to constants depending only on \\(d\\), where \\(D\\) is the distance from the start to the minimisers; the averaged iterate gets dimension-free constants. This separates sample-based learning from optimisation with generic unbiased subgradient oracles, where even in dimension two no constant stepsize achieves the optimal last-iterate rate."
 ],
 "published": "2026-12-07",
 "authors": "Cesari and Colomboni",
 "arxiv": "2612.11644",
 "tag": "Optimization",
 "topics": [
  "Optimization",
  "Learning theory"
 ],
 "math": true,
 "summary_plain": "With a tuned constant stepsize, the last iterate of one-pass projected stochastic subgradient and proximal point methods attains the minimax excess risk DG/√n in expectation and with high probability.",
 "image": "/assets/og/2026-12-09-daily-optimal-last-iterate-learning-rates-for-stochastic-subgradient-and-pro.png"
}
---
