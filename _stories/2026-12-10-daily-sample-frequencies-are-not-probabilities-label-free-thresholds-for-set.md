---
{
 "layout": "story",
 "title": "Sample Frequencies Are Not Probabilities: Label-Free Thresholds for Set-Valued Self-Consistency",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/10/daily/",
 "date": "2026-12-10 05:00:00 +0300",
 "summary": "When sampled outputs are sets and candidates are kept if they appear in more than a fraction \\(\\theta\\) of samples, the F1-optimal \\(\\theta\\) is below the default \\(1/2\\) in 192 of 246 settings, and a label-free rule recovers it.",
 "body": [
  "Self-consistency for set-valued outputs, such as extracted entities or relation triples, keeps every candidate that appears in more than a fraction \\(\\theta\\) of samples, and practice defaults to \\(\\theta = 1/2\\). Across 246 model and dataset combinations, the F1-optimal threshold lies below one half in 192. The reason is that a candidate’s sample frequency overstates its probability of being correct, and the overconfidence grows with sampling sharpness, whether that comes from low temperature or from instruction tuning.",
  "The paper shows that if precision is proportional to frequency, the unknown scale of overconfidence cancels from the optimal threshold, which becomes a fixed point that depends only on the number of gold items. Estimating that number from the samples gives a rule \\(\\theta_{\\mathrm{self}}\\) with no labels and no parameters, which beats a grid search on ten labelled examples by 0.013 in F1. A version that corrects the gold count from ten inputs also helps on six real-world extraction tasks."
 ],
 "published": "2026-12-08",
 "authors": "Kotte",
 "arxiv": "2612.13423",
 "tag": "Reasoning and inference",
 "topics": [
  "Reasoning and inference",
  "Large language models"
 ],
 "math": true,
 "summary_plain": "When sampled outputs are sets and candidates are kept if they appear in more than a fraction θ of samples, the F1-optimal θ is below the default 1/2 in 192 of 246 settings, and a label-free rule recovers it.",
 "image": "/assets/og/2026-12-10-daily-sample-frequencies-are-not-probabilities-label-free-thresholds-for-set.png"
}
---
