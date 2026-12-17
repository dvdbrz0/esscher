---
{
 "layout": "story",
 "title": "Arm Elimination is Optimal for Linear Bandits",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/17/daily/",
 "date": "2026-12-17 05:00:00 +0300",
 "summary": "Phased elimination, a textbook algorithm, has expected regret at most \\(288\\,d\\sqrt{T}\\) on every fixed compact action set in the unit ball, with no logarithmic factor.",
 "body": [
  "In a linear bandit, each action \\(x\\) in a set in \\(\\mathbb{R}^d\\) has mean reward \\(\\langle x, \\theta \\rangle\\) for an unknown \\(\\theta\\), and regret is the reward lost over \\(T\\) rounds by not always playing the best action. For \\(T \\ge d^2\\), no policy can do better than order \\(d\\sqrt{T}\\) in the worst case, but standard analyses carried extra logarithms. A log-free bound was known for ellipsoids.",
  "The paper keeps the usual algorithm, which explores with a \\(G\\)-optimal design and then discards poor actions, and changes one parameter. Later phases are allowed to fail with larger probability. Since the active sets are nested, a late failure only exposes the learner to actions that are already nearly optimal, so it is cheap. Geometric sums then replace a union bound over phases, which was the source of the logarithm.",
  "The action set must stay fixed. When it changes from round to round, an extra logarithmic factor is known to be unavoidable."
 ],
 "published": "2026-12-14",
 "authors": "Kun Wang",
 "arxiv": "2612.23457",
 "tag": "Optimization",
 "topics": [
  "Optimization",
  "Learning theory"
 ],
 "math": true,
 "summary_plain": "Phased elimination, a textbook algorithm, has expected regret at most 288 d√T on every fixed compact action set in the unit ball, with no logarithmic factor.",
 "image": "/assets/og/2026-12-17-daily-arm-elimination-is-optimal-for-linear-bandits.png"
}
---
