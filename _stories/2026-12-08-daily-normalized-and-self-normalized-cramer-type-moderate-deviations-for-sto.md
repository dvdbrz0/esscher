---
{
 "layout": "story",
 "title": "Normalized and self-normalized Cramér-type moderate deviations for stochastic gradient descent",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/08/daily/",
 "date": "2026-12-08 05:00:00 +0300",
 "summary": "For constant-step stochastic gradient descent, averages along the stationary chain have relative Gaussian tail approximations at growing deviation levels, which yields confidence intervals for the invariant mean with explicit coverage error.",
 "body": [
  "Stochastic gradient descent with a fixed step size \\(\\eta\\) does not converge to a point but settles into a stationary distribution. The authors study empirical averages \\(\\Pi_\\eta(h)\\) of a function \\(h\\) over \\(m\\) iterations, in the regime \\(\\eta \\to 0\\) with \\(\\eta^{-1} \\ll m \\ll \\eta^{-2}\\), and compare the algorithm’s invariant measure with that of a small-noise diffusion.",
  "Using the Stein equation, they split \\(\\sqrt{m}\\,(\\Pi_\\eta(h) - \\pi_{1,\\eta}(h))\\) into a martingale and negligible remainders. With a stopping-time argument and stationary exponential moment bounds, they prove Cramér-type moderate deviations: the ratio of the true tail to the Gaussian tail tends to one uniformly for deviation levels \\(x = o(m^{1/24} \\wedge (m\\eta)^{1/4} \\wedge (\\sqrt{m}\\,\\eta)^{-1})\\), even when the gradient-noise covariance is unbounded. A uniform moment condition on the noise removes the \\(m^{1/24}\\) restriction.",
  "The results hold for normalisation by both the predictable and the realised quadratic variation. The practical consequence is a confidence interval for the stationary mean of the algorithm with a non-asymptotic bound on its coverage error, provided the normaliser is positive and computable."
 ],
 "published": "2026-12-04",
 "authors": "Chen et al.",
 "arxiv": "2612.07081",
 "tag": "Probability",
 "topics": [
  "Probability",
  "Optimization"
 ],
 "math": true,
 "image": "/assets/og/2026-12-08-daily-normalized-and-self-normalized-cramer-type-moderate-deviations-for-sto.png"
}
---
