---
{
 "layout": "story",
 "title": "Prophet Inequalities for Mixtures of I.I.D. Random Variables",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/11/30/daily/",
 "date": "2026-11-30 05:00:00 +0300",
 "summary": "When values are i.i.d. given an unknown latent index \\(J \\in \\{1,\\dots,k\\}\\), the best guaranteed fraction of \\(\\mathbb{E}[\\max_i X_i]\\) is \\(\\alpha = \\frac{1}{e} + k^{-2/3-o(1)}\\).",
 "body": [
  "In the classical prophet problem a gambler sees non-negative values one at a time and must stop on one, aiming to compete with \\(\\mathbb{E}[\\max_i X_i]\\). Here a latent index \\(J\\) is drawn from a known prior \\(\\pi\\) over \\(k\\) components, and conditional on \\(J = j\\) the values \\(X_1, \\dots, X_n\\) are i.i.d. from \\(F_j\\). The gambler knows \\(n\\), \\(\\pi\\) and every \\(F_j\\), but not \\(J\\).",
  "The authors show that the largest constant the gambler can guarantee for every such instance is \\[ \\alpha = \\frac{1}{e} + \\frac{1}{k^{2/3+o(1)}}. \\] The lower bound comes from the better of two variants of the standard secretary rule; the upper bound from a tuned instance of the common-scale model, which multiplies independent variables by one latent scale. The result interpolates between the secretary problem’s \\(1/e\\) and the i.i.d. prophet setting, and measures exactly how much uncertainty about the distribution costs."
 ],
 "published": "2026-11-25",
 "authors": "Fischer and Schewior",
 "arxiv": "2611.34264",
 "tag": "Probability",
 "topics": [
  "Probability",
  "Optimization"
 ],
 "math": true,
 "summary_plain": "When values are i.i.d. given an unknown latent index J ∈ {1, …, k}, the best guaranteed fraction of 𝔼[max ᵢXᵢ] is α = 1/e+k^(−2/3−o(1)).",
 "image": "/assets/og/2026-11-30-daily-prophet-inequalities-for-mixtures-of-i-i-d-random-variables.png"
}
---
