---
{
 "layout": "story",
 "title": "A Stability Theory of Cross-Validation: Bias and Variance in High Dimensions",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/16/daily/",
 "date": "2026-12-16 05:00:00 +0300",
 "summary": "When parameters grow in proportion to the sample size \\(n\\), \\(k\\)-fold cross-validation has mean squared error of order \\(k^{-2}+n^{-1}\\) up to logarithms, so 5 or 10 folds can mislead at any sample size.",
 "body": [
  "Each model in \\(k\\)-fold cross-validation is trained on a fraction \\(1-1/k\\) of the data, while the final model uses all of it. With few parameters the mismatch fades as the sample grows. The paper studies the regime in which the number of parameters grows in proportion to \\(n\\), where it does not.",
  "For smooth, strongly convex regularised estimators the authors prove a bias of order \\(1/k\\) and an estimation-error variance of order \\(1/n\\), up to logarithmic factors. Matching lower bounds for ridge regression show that these rates cannot be improved in general. With a fixed number of folds the estimate can therefore concentrate tightly around the wrong value.",
  "Taking \\(k\\) of order \\(\\sqrt{n}\\) is enough to reach the worst-case error rate of \\(1/n\\), far short of the \\(n\\) fits needed to leave out one observation at a time. The conditions are verified for a class of generalised linear models."
 ],
 "published": "2026-12-14",
 "authors": "Zou et al.",
 "arxiv": "2612.22189",
 "tag": "Learning theory",
 "topics": [
  "Learning theory"
 ],
 "math": true,
 "summary_plain": "When parameters grow in proportion to the sample size n, k-fold cross-validation has mean squared error of order k⁻²+n⁻¹ up to logarithms, so 5 or 10 folds can mislead at any sample size.",
 "image": "/assets/og/2026-12-16-daily-a-stability-theory-of-cross-validation-bias-and-variance-in-high-dimen.png"
}
---
