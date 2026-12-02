---
{
 "layout": "story",
 "title": "When and Why Muon Wins: A Complexity-Theoretic Separation from SGD",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/02/daily/",
 "date": "2026-12-02 05:00:00 +0300",
 "summary": "With smoothness in the operator norm and matrix-valued noise, Muon beats SGD by a factor between \\(\\Theta(m)\\) and \\(\\Theta(m^2)\\), with matching lower bounds.",
 "body": [
  "Under Euclidean smoothness and bounded variance, stochastic gradient descent is already minimax optimal, so no optimiser can beat it in the worst case. The authors change the setting to match the matrix structure of network weights: smoothness in the operator norm, stationarity measured in the nuclear norm, and gradient-noise covariance bounded by a positive semidefinite matrix \\(\\Sigma^2\\).",
  "In this setting they prove matching upper and lower bounds. Muon has no explicit dimension factors, while SGD and SGD with momentum pay a factor \\(m\\) in the deterministic term and \\(m\\chi(\\Sigma)\\) in the stochastic term, where \\(m\\) is the smaller matrix dimension and \\(\\chi(\\Sigma) = m\\|\\Sigma\\|_F^2/\\|\\Sigma\\|_*^2 \\in [1, m]\\) measures how concentrated the noise spectrum is. Experiments up to 7bn parameters find strongly concentrated noise in language-model layers, where Muon speeds up pretraining, and nearly isotropic noise in convolutional layers, where the gap disappears."
 ],
 "published": "2026-11-30",
 "authors": "Tao et al.",
 "arxiv": "2611.41906",
 "tag": "Optimization",
 "topics": [
  "Optimization",
  "Large language models"
 ],
 "math": true,
 "summary_plain": "With smoothness in the operator norm and matrix-valued noise, Muon beats SGD by a factor between Θ(m) and Θ(m²), with matching lower bounds.",
 "image": "/assets/og/2026-12-02-daily-when-and-why-muon-wins-a-complexity-theoretic-separation-from-sgd.png"
}
---
