---
{
 "layout": "story",
 "title": "Best-of-N Selection with Discrete Judges: Exact Analysis and Rubric Design",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/09/daily/",
 "date": "2026-12-09 05:00:00 +0300",
 "summary": "With a judge that gives discrete ratings, best-of-\\(N\\) quality converges to a ceiling set by the top-scoring candidates, and the pool size needed scales roughly with the inverse of the top-score frequency.",
 "body": [
  "Best-of-\\(N\\) selection draws \\(N\\) candidates and keeps the one a judge scores highest. Most analyses assume continuous scores, but deployed judges usually give a few discrete ratings, which creates ties. The authors derive an exact expression for expected selection quality under discrete scoring.",
  "Quality approaches a ceiling equal to the average quality of candidates that receive the top score, at a speed governed by how often the top score occurs; the pool size needed scales roughly as the inverse of that frequency. Extra rubric levels matter mainly when the top score is hard to reach. In controlled experiments, moving the top-score threshold raised selected quality by 0.93 standard deviations without extra judge calls, which makes rubric design part of the test-time scaling problem."
 ],
 "published": "2026-12-07",
 "authors": "Abdaljalil et al.",
 "arxiv": "2612.10757",
 "tag": "Reasoning and inference",
 "topics": [
  "Reasoning and inference",
  "Probability"
 ],
 "math": true,
 "summary_plain": "With a judge that gives discrete ratings, best-of-N quality converges to a ceiling set by the top-scoring candidates, and the pool size needed scales roughly with the inverse of the top-score frequency.",
 "image": "/assets/og/2026-12-09-daily-best-of-n-selection-with-discrete-judges-exact-analysis-and-rubric-des.png"
}
---
