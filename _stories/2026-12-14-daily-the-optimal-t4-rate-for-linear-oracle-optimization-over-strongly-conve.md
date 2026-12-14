---
{
 "layout": "story",
 "title": "The Optimal T⁻⁴ Rate for Linear-Oracle Optimization over Strongly Convex Sets",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/14/daily/",
 "date": "2026-12-14 05:00:00 +0300",
 "summary": "Over strongly convex sets of fixed curvature and diameter, a projection-free method reaches error \\(O(T^{-4})\\), and a matching \\(\\Omega(T^{-4})\\) lower bound holds for every randomised method.",
 "body": [
  "Frank–Wolfe methods minimise a smooth function over a convex set using only a linear minimisation oracle, and over strongly convex sets the short-step variant converges at rate \\(T^{-2}\\). Earlier lower bounds of order \\(T^{-4}\\) used hard sets that shrank with the horizon, so the optimal rate at fixed geometry was open.",
  "Fixing the curvature \\(\\alpha\\) and diameter \\(D\\) with \\(0 < \\alpha D < 2\\), and taking an \\(L\\)-smooth, \\(\\mu\\)-strongly convex objective, the paper gives a deterministic algorithm with error \\(O(T^{-4})\\) after \\(T\\) oracle calls, of which only \\(O(\\kappa \\log T)\\) are gradient evaluations, where \\(\\kappa = L/\\mu\\); acceleration lowers this to \\(O(\\sqrt{\\kappa}\\log T)\\). A matching \\(\\Omega(T^{-4})\\) bound holds for every randomised method, while even fully corrective Frank–Wolfe can be stuck at \\(\\Omega(T^{-2})\\). For \\((\\alpha, q)\\)-uniformly convex sets the optimal rate becomes \\(T^{-(q+2)/(q-1)}\\)."
 ],
 "published": "2026-12-10",
 "authors": "Pokutta",
 "arxiv": "2612.16902",
 "tag": "Optimization",
 "topics": [
  "Optimization"
 ],
 "math": true,
 "summary_plain": "Over strongly convex sets of fixed curvature and diameter, a projection-free method reaches error O(T⁻⁴), and a matching Ω(T⁻⁴) lower bound holds for every randomised method.",
 "image": "/assets/og/2026-12-14-daily-the-optimal-t4-rate-for-linear-oracle-optimization-over-strongly-conve.png"
}
---
