---
{
 "layout": "story",
 "title": "Low-degree hardness rules out eigenvalue tests but not eigenvector tests",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/11/30/daily/",
 "date": "2026-11-30 05:00:00 +0300",
 "summary": "With the Gaussian orthogonal ensemble as the null, vanishing low-degree advantage at logarithmic degree forces noisy eigenvalues to match the null in total variation, but eigenvectors can still distinguish the planted model.",
 "body": [
  "Low-degree polynomial hardness is widely used as evidence that a detection problem has no efficient test. The paper asks what it implies for spectral tests when the null is the Gaussian orthogonal ensemble (GOE) and a fixed amount of Gaussian noise is added.",
  "For eigenvalues the answer is complete: if the low-degree advantage vanishes at logarithmic degree, the joint law of the noisy eigenvalues converges to that of the GOE in total variation, so no eigenvalue test works. For eigenvectors it fails: the authors build planted distributions whose eigenvalues follow the GOE law exactly at every noise level, yet whose noisy eigenvectors, even a single one, separate them from the null, and a polynomial-time test using the span of a fixed fraction of top eigenvectors succeeds.",
  "The eigenvalue proof splits the noise into three parts: rigidity from the low-degree assumption, a coupling through Dyson Brownian motion with homogenisation, and Gaussian smoothing to reach total variation."
 ],
 "published": "2026-11-25",
 "authors": "Chen and Li",
 "arxiv": "2611.34728",
 "tag": "Probability",
 "topics": [
  "Probability",
  "Learning theory"
 ],
 "image": "/assets/og/2026-11-30-daily-low-degree-hardness-rules-out-eigenvalue-tests-but-not-eigenvector-tes.png"
}
---
