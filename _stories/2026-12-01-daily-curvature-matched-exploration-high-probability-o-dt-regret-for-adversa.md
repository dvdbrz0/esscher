---
{
 "layout": "story",
 "title": "Curvature-Matched Exploration: High-Probability Õ(√(dT)) Regret for Adversarial Linear Bandits on the Euclidean Ball",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/01/daily/",
 "date": "2026-12-01 05:00:00 +0300",
 "summary": "Gives an algorithm with \\(\\widetilde{O}(\\sqrt{dT})\\) high-probability anytime regret against adaptive adversaries on the unit ball, using \\(O(d)\\) time and memory per round.",
 "body": [
  "For adversarial linear bandits on the \\(d\\)-dimensional unit ball, the algorithm matches the second moment of its exploration distribution to the inverse Hessian of the spherical log-barrier. This controls the variance of each comparator’s estimated loss difference by its squared distance from the leader, and occasional contraction of the accumulated estimate earns a matching credit in the regret.",
  "A martingale dilation argument then gives uniform control over the ball without the extra \\(\\sqrt{d}\\) factor a covering argument would cost. The paper also shows a lower bound: any learner whose regret is an additive term plus a multiple of the square root of cumulative local squared losses, at confidence \\(1 - 1/(16T)\\), needs that additive term or squared multiplier to grow as \\(\\Omega(T^{1/4})\\)."
 ],
 "published": "2026-11-27",
 "authors": "Mayo",
 "arxiv": "2611.37836",
 "tag": "Learning theory",
 "topics": [
  "Learning theory",
  "Optimization"
 ],
 "math": true,
 "summary_plain": "Gives an algorithm with Õ(√dT) high-probability anytime regret against adaptive adversaries on the unit ball, using O(d) time and memory per round.",
 "image": "/assets/og/2026-12-01-daily-curvature-matched-exploration-high-probability-o-dt-regret-for-adversa.png"
}
---
