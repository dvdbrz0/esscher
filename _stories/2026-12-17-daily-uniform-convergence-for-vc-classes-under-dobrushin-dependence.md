---
{
 "layout": "story",
 "title": "Uniform Convergence for VC Classes under Dobrushin Dependence",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/17/daily/",
 "date": "2026-12-17 05:00:00 +0300",
 "summary": "For \\(m\\) dependent observations with total influence at most \\(a<1\\), empirical and true risk differ uniformly by order \\(\\sqrt{(d+\\log(2/\\delta))/(m(1-a))}\\). The factor \\((1-a)^{-1/2}\\) is optimal.",
 "body": [
  "Uniform convergence says that the training error of every classifier in a class is close to its true error at once. The classical theory assumes independent examples. Here the \\(m\\) examples share a marginal law but may influence one another, as on a network, and Dobrushin’s condition requires that the total influence on any one of them be at most \\(a < 1\\).",
  "For a class of VC dimension \\(d\\), the paper proves that with probability at least \\(1-\\delta\\) \\[ \\sup_{h} |L_S(h) - L_D(h)| \\le C\\sqrt{\\frac{d+\\log(2/\\delta)}{m(1-a)}}. \\] This answers a question asked by Dagan, Daskalakis, Dikkala and Jayanti in 2019 for zero-one loss. Dependence costs no more than shrinking the sample from \\(m\\) to \\(m(1-a)\\).",
  "Standard symmetrisation fails because swapping two dependent observations can change their joint law. The authors instead compare a random subsample with independent draws and use a concentration inequality for rare counts. A beta-Bernoulli example shows that the factor is needed even for a single classifier."
 ],
 "published": "2026-12-15",
 "authors": "Chen et al.",
 "arxiv": "2612.24970",
 "tag": "Learning theory",
 "topics": [
  "Learning theory",
  "Probability"
 ],
 "math": true,
 "summary_plain": "For m dependent observations with total influence at most a < 1, empirical and true risk differ uniformly by order √((d+log(2/δ))/(m(1−a))). The factor (1−a)^(−1/2) is optimal.",
 "image": "/assets/og/2026-12-17-daily-uniform-convergence-for-vc-classes-under-dobrushin-dependence.png"
}
---
