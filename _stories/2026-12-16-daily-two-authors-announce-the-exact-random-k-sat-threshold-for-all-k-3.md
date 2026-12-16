---
{
 "layout": "story",
 "title": "Two authors announce the exact random k-SAT threshold for all k ≥ 3",
 "kind": "story",
 "section": "Mathematics",
 "edition": "daily",
 "edition_url": "/2026/12/16/daily/",
 "date": "2026-12-16 05:00:00 +0300",
 "summary": "Dimitris Achlioptas and Fedor Vorobyev say the threshold is the value statistical physics predicted, about 4.26678 clauses per variable for \\(k = 3\\). The proof has not yet been independently reviewed.",
 "body": [
  "A random \\(k\\)-SAT formula joins \\(m\\) random clauses of \\(k\\) literals on \\(n\\) variables. As the density \\(\\alpha = m/n\\) grows, it passes sharply from almost surely satisfiable to almost surely unsatisfiable. Physicists predicted the critical density with the cavity method two decades ago. Ding, Sly and Sun proved the prediction for large \\(k\\), and recent work showed that a threshold exists for every \\(k \\ge 3\\) without identifying its value.",
  "The 97-page paper writes the threshold as the minimum of an explicit function and shows that it equals the density at which the complexity of survey propagation vanishes. For \\(k = 3\\) it is \\(4.266784294\\ldots\\), computed to within \\(4\\cdot 10^{-21}\\). The physicists’ full hierarchy of refinements gives the same point, which settles a doubt that had remained for small \\(k\\).",
  "OpenAI’s Astra models produced a first write-up, including most of the mathematical arguments, and Claude rewrote the exposition and added several sections, according to the authors, who say they checked the paper and take full responsibility. A Lean formalisation covers \\(k \\ge 5\\). The cases \\(k = 3\\) and \\(k = 4\\), which rely on computer-assisted inequalities, are still being formalised."
 ],
 "why": "Random 3-SAT is the standard test case for phase transitions in computation.",
 "sources": [
  {
   "name": "arXiv: The random k-SAT threshold",
   "url": "https://arxiv.org/abs/2612.21251"
  }
 ],
 "published": "2026-12-13",
 "topics": [
  "Probability",
  "Mathematics"
 ],
 "math": true,
 "summary_plain": "Dimitris Achlioptas and Fedor Vorobyev say the threshold is the value statistical physics predicted, about 4.26678 clauses per variable for k = 3. The proof has not yet been independently reviewed.",
 "image": "/assets/og/2026-12-16-daily-two-authors-announce-the-exact-random-k-sat-threshold-for-all-k-3.png"
}
---
