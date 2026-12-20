---
{
 "layout": "story",
 "title": "Why counting solutions overshoots the random 3-SAT threshold",
 "kind": "explainer",
 "section": "The maths behind the news",
 "edition": "weekly",
 "edition_url": "/2026/12/20/weekly/",
 "date": "2026-12-20 08:00:00 +0300",
 "summary": "A new proof places the random 3-SAT threshold at \\(\\alpha \\approx 4.2668\\) clauses per variable. Counting satisfying assignments gives an easy upper bound of about 5.19, and the gap between the two numbers shows why the problem resisted simple methods.",
 "body": [
  "On 13 December Dimitris Achlioptas and Fedor Vorobyev posted a 97-page proof that the satisfiability threshold of random k-SAT is exactly the value predicted by statistical physics, for every \\(k \\ge 3\\). For three literals per clause it is \\(\\alpha_{\\mathrm{SAT}}(3) = 4.26678\\ldots\\) clauses per variable. A second version on 16 December extended the Lean verification to all \\(k \\ge 3\\). The paper has not yet been peer-reviewed.",
  "The model is simple. Take \\(n\\) Boolean variables and a density \\(\\alpha > 0\\), and form a formula \\(F\\) from \\(m = \\alpha n\\) clauses (assume \\(\\alpha n\\) is an integer). Each clause is drawn independently: choose \\(k\\) distinct variables uniformly at random and negate each with probability \\(1/2\\). The threshold statement is that there is a number \\(\\alpha_{\\mathrm{SAT}}(k)\\) such that, as \\(n \\to \\infty\\), \\(\\mathbb{P}(F \\text{ is satisfiable}) \\to 1\\) for \\(\\alpha < \\alpha_{\\mathrm{SAT}}(k)\\) and \\(\\to 0\\) for \\(\\alpha > \\alpha_{\\mathrm{SAT}}(k)\\). Ding, Sly and Sun proved this in 2014 for all \\(k\\) above an absolute constant \\(k_0\\); small \\(k\\), including the classical case \\(k = 3\\), stayed open.",
  "The first estimate is a count. Fix an assignment \\(\\sigma \\in \\{0,1\\}^n\\). A random clause is false under \\(\\sigma\\) only if all \\(k\\) of its literals are false, which happens for exactly one of the \\(2^k\\) equally likely sign patterns, so with probability \\(2^{-k}\\). Clauses are independent, so \\(\\sigma\\) satisfies \\(F\\) with probability \\((1 - 2^{-k})^m\\). Let \\(Z\\) be the number of satisfying assignments. Linearity of expectation gives the identity below.",
  "\\[ \\mathbb{E}[Z] = 2^n (1 - 2^{-k})^{\\alpha n} = \\exp\\Big( n \\big[ \\ln 2 + \\alpha \\ln(1 - 2^{-k}) \\big] \\Big). \\] Markov’s inequality gives \\(\\mathbb{P}(Z \\ge 1) \\le \\mathbb{E}[Z]\\), so the formula is unsatisfiable with probability tending to one once the bracket is negative, that is for \\(\\alpha > \\alpha_1(k) = \\ln 2 / \\big(-\\ln(1 - 2^{-k})\\big)\\). Since \\(-\\ln(1 - x) \\ge x\\), this bound is at most \\(2^k \\ln 2\\). For \\(k = 3\\), \\(\\alpha_1(3) = \\ln 2 / \\ln(8/7) \\approx 5.19\\).",
  "The bound is far from 4.2668, and the reason is instructive. At \\(\\alpha = 4.2668\\) the bracket equals \\(\\ln 2 + 4.2668 \\ln(7/8) \\approx 0.123\\), so the expected number of solutions is about \\(e^{0.123 n}\\), exponentially large. Yet just above this density almost every formula has no solution at all. The expectation is carried by a vanishing fraction of formulas with enormous numbers of solutions, and Markov’s inequality cannot see that \\(Z\\) is usually zero.",
  "Bounds in the other direction usually start from the second-moment inequality \\[ \\mathbb{P}(Z > 0) \\ge \\frac{\\mathbb{E}[Z]^2}{\\mathbb{E}[Z^2]}, \\] which follows from the Cauchy–Schwarz inequality applied to \\(Z = Z \\mathbf{1}\\{Z > 0\\}\\). The term \\(\\mathbb{E}[Z^2]\\) sums over pairs of satisfying assignments and depends on how much they overlap. For k-SAT the raw count is badly correlated, because satisfying assignments lean towards the sign each variable appears with most often, so pairs with large overlap dominate and the ratio collapses. Earlier work recovered the leading term \\(2^k \\ln 2\\) by applying the method to carefully weighted counts, which is still too crude to pin down the threshold for small \\(k\\).",
  "The new proof takes one idea from physics: count the fixed points of warning propagation, a message-passing scheme on the formula. The survey propagation equations and the criterion that the complexity of the solution space vanishes at the threshold then appear as optimality conditions of a variational formula for \\(\\alpha_{\\mathrm{SAT}}(k)\\). The distance between 5.19 and 4.27 is the cost of ignoring how solutions cluster, and closing it required a description of that geometry, not a sharper inequality."
 ],
 "sources": [
  {
   "name": "Achlioptas and Vorobyev, The random k-SAT threshold (arXiv)",
   "url": "https://arxiv.org/abs/2612.21251"
  },
  {
   "name": "Ding, Sly and Sun, Proof of the satisfiability conjecture for large k (arXiv)",
   "url": "https://arxiv.org/abs/1411.0650"
  }
 ],
 "published": "2026-12-13",
 "topics": [
  "Probability",
  "Mathematics"
 ],
 "math": true,
 "summary_plain": "A new proof places the random 3-SAT threshold at α ≈ 4.2668 clauses per variable. Counting satisfying assignments gives an easy upper bound of about 5.19, and the gap between the two numbers shows why the problem resisted simple methods.",
 "image": "/assets/og/2026-12-20-weekly-why-counting-solutions-overshoots-the-random-3-sat-threshold.png"
}
---
