---
{
 "layout": "story",
 "title": "Looping Can Improve LLM Self-Assessment",
 "kind": "paper",
 "section": "Papers that became canon",
 "edition": "weekly",
 "edition_url": "/2026/12/27/weekly/",
 "date": "2026-12-27 08:00:00 +0300",
 "summary": "In looped language models, more recurrent depth improves accuracy and lowers confidence mainly on wrong answers, which improves calibration. Longer explicit reasoning instead raises confidence on right and wrong answers alike, and recurrence is usually the cheaper way to spend extra compute.",
 "body": [
  "Language models tend to be overconfident, and longer chains of reasoning do not always help them judge their own answers. The authors compare two ways of spending extra compute in looped models across six knowledge and reasoning benchmarks: more passes through the recurrent block, or more explicit reasoning tokens.",
  "The looped models stay overconfident. But extra recurrence raised accuracy and reduced confidence mostly on incorrect responses, improving both calibration and discrimination, while extra explicit reasoning raised confidence on correct and incorrect responses together. The result arrived in the same week as GLM-5.4 and gives a calibration argument for looping, alongside the usual parameter-efficiency one."
 ],
 "published": "2026-12-22",
 "authors": "Ni et al.",
 "arxiv": "2612.36998",
 "tag": "Reasoning and inference",
 "topics": [
  "Reasoning and inference",
  "Large language models",
  "Probability"
 ],
 "image": "/assets/og/2026-12-27-weekly-looping-can-improve-llm-self-assessment.png"
}
---
