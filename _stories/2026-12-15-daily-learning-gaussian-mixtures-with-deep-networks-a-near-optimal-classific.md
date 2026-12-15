---
{
 "layout": "story",
 "title": "Learning Gaussian mixtures with deep networks: a near optimal classification accuracy",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/15/daily/",
 "date": "2026-12-15 05:00:00 +0300",
 "summary": "Stochastic gradient descent trains all hidden layers of a fixed-depth network to error \\(\\varepsilon\\) on a two-class Gaussian mixture once the separation is of order \\(\\sqrt{\\log(2/\\varepsilon)}\\), whatever the dimension.",
 "body": [
  "The data are \\(X = aYu + G\\), where \\(Y\\) is a random sign, \\(u\\) an unknown unit vector and \\(G\\) Gaussian noise with a well-conditioned covariance. The best classifier is linear, and it needs a separation \\(a\\) of order \\(\\sqrt{\\log(1/\\varepsilon)}\\) to reach error \\(\\varepsilon\\). The question is whether an ordinary deep network, trained by gradient descent, matches that.",
  "The paper shows that it does, up to a constant factor. The network has any fixed number \\(L \\ge 2\\) of hidden layers with leaky ReLU activations and width \\(m\\) at most of order the input dimension \\(n\\), and all hidden layers are trained together by minibatch stochastic gradient descent. After a number of steps polynomial in \\(n\\) and \\(m\\), the error is at most \\(\\varepsilon\\) with high probability, provided \\(a \\ge C\\sqrt{\\log(2/\\varepsilon)}\\) with \\(C\\) independent of \\(n\\). The author states that the paper is an exposition of an AI-generated mathematical argument."
 ],
 "published": "2026-12-11",
 "authors": "Tikhomirov",
 "arxiv": "2612.17802",
 "tag": "Learning theory",
 "topics": [
  "Learning theory",
  "Optimization"
 ],
 "math": true,
 "summary_plain": "Stochastic gradient descent trains all hidden layers of a fixed-depth network to error ε on a two-class Gaussian mixture once the separation is of order √(log(2/ε)), whatever the dimension.",
 "image": "/assets/og/2026-12-15-daily-learning-gaussian-mixtures-with-deep-networks-a-near-optimal-classific.png"
}
---
