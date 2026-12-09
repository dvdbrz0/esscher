---
{
 "layout": "story",
 "title": "Where Should the Next Sample Go? A Marginal-Gain Policy for Budgeted Self-Consistency",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/09/daily/",
 "date": "2026-12-09 05:00:00 +0300",
 "summary": "A controller that sends each extra sample to the question where it is most likely to fix the majority vote reaches the same accuracy as uniform self-consistency with 29.8% fewer tokens.",
 "body": [
  "Self-consistency answers by majority vote over sampled reasoning chains, and usually spends the same number of samples on every question. The authors give a batch of questions one shared token budget and let a controller choose, after each response, which question gets the next sample. The value of a sample is the signed change in whether the vote is correct, since a new answer can rescue a wrong leader or overturn a right one; it factors into the probability that the leader changes times the conditional benefit of that change.",
  "They predict this gain with a ridge regression on three features (sample count, vote margin and whether the latest answer agrees with the leader), divide by a forecast of token cost and sample greedily. Across 12 transfers between answer pools from Qwen2.5 models, the policy matches uniform sampling’s accuracy with 29.8% fewer tokens and beats five adaptive baselines by 12.7–24.9%. A richer ten-feature predictor did worse at 20 of 24 targets, and the authors show that a predictor with lower squared error can be a strictly worse allocator."
 ],
 "published": "2026-12-07",
 "authors": "Wang et al.",
 "arxiv": "2612.10487",
 "tag": "Reasoning and inference",
 "topics": [
  "Reasoning and inference",
  "Large language models"
 ],
 "image": "/assets/og/2026-12-09-daily-where-should-the-next-sample-go-a-marginal-gain-policy-for-budgeted-se.png"
}
---
