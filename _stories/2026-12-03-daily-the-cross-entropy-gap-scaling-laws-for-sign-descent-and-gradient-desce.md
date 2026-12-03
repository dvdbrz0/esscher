---
{
 "layout": "story",
 "title": "The Cross-Entropy Gap: Scaling Laws for Sign Descent and Gradient Descent",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/03/daily/",
 "date": "2026-12-03 05:00:00 +0300",
 "summary": "On a bigram model with Zipfian token frequencies, gradient descent needs about \\(d^2\\) iterations at high accuracy while sign descent needs only a logarithmic dependence on vocabulary size \\(d\\).",
 "body": [
  "Why Adam beats gradient descent on language data is still only partly understood. The authors study gradient descent and sign descent, a simplified Adam, on a linear bigram model trained with cross-entropy loss, where the \\(k\\)th token has frequency \\(\\pi_k \\propto 1/k\\).",
  "Cross-entropy is hard to analyse exactly, so they reduce gradient descent to gradient flow and then to an exponential flow that decouples coordinates and has closed-form trajectories. For sign descent they model the oscillations near the minimum as independent uniform variables. The number of iterations to reach relative error \\(\\varepsilon\\) approaches \\(d^2\\) for gradient descent, while sign descent depends only logarithmically on \\(d\\) under their random residual model. The predictions match experiments on synthetic data and OpenWebText, which gives a clean mechanism for the advantage of sign-like methods on heavy-tailed data."
 ],
 "published": "2026-12-01",
 "authors": "Benhaim, Bach and Kunstner",
 "arxiv": "2612.02334",
 "tag": "Optimization",
 "topics": [
  "Optimization",
  "Learning theory"
 ],
 "math": true,
 "summary_plain": "On a bigram model with Zipfian token frequencies, gradient descent needs about d² iterations at high accuracy while sign descent needs only a logarithmic dependence on vocabulary size d.",
 "image": "/assets/og/2026-12-03-daily-the-cross-entropy-gap-scaling-laws-for-sign-descent-and-gradient-desce.png"
}
---
