---
{
 "layout": "story",
 "title": "Why and When Does Random Reshuffling Beat SGD?",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/10/daily/",
 "date": "2026-12-10 05:00:00 +0300",
 "summary": "Comparing expected update operators, the paper shows that random reshuffling contracts at least as fast as with-replacement SGD for all step sizes \\(0 \\le \\alpha \\lesssim 1/\\sqrt{n}\\), settling the step-size scale in a COLT 2021 open problem.",
 "body": [
  "Sampling without replacement, known as random reshuffling, is observed to converge faster than stochastic gradient descent with replacement, but the theory has lagged. The paper compares the norms of the two methods’ expected update operators, where a smaller norm means faster convergence.",
  "Using probabilistic and combinatorial arguments, it shows that pairwise interactions among the \\(n\\) samples induce a contraction that favours reshuffling. It then proves that the operator norm of random reshuffling is at most that of SGD for every step size \\(\\alpha\\) with \\(0 \\le \\alpha \\lesssim 1/\\sqrt{n}\\), which settles the optimal step-size scale for the inequality posed as an open problem at COLT 2021."
 ],
 "published": "2026-12-07",
 "authors": "Liu",
 "arxiv": "2612.12053",
 "tag": "Optimization",
 "topics": [
  "Optimization",
  "Learning theory"
 ],
 "math": true,
 "summary_plain": "Comparing expected update operators, the paper shows that random reshuffling contracts at least as fast as with-replacement SGD for all step sizes 0 ≤ α ≲ 1/√n, settling the step-size scale in a COLT 2021 open problem.",
 "image": "/assets/og/2026-12-10-daily-why-and-when-does-random-reshuffling-beat-sgd.png"
}
---
