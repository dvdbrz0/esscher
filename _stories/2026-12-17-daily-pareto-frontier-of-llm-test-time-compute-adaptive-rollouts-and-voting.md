---
{
 "layout": "story",
 "title": "Pareto Frontier of LLM Test-Time Compute: Adaptive Rollouts and Voting Under Token Budgets",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/17/daily/",
 "date": "2026-12-17 05:00:00 +0300",
 "summary": "Choosing both the number of sampled answers and the voting rule for each query beats every fixed rule at every token budget. The gap to the accuracy ceiling closes exponentially.",
 "body": [
  "Self-consistency returns the most frequent of several sampled answers, and best-of-\\(n\\) returns the one with the highest score. The authors place both in one family of Boltzmann-weighted votes with temperature \\(\\tau \\ge 0\\): self-consistency is \\(\\tau = 0\\) and best-of-\\(n\\) is the limit \\(\\tau \\to \\infty\\). A query is solvable at \\(\\tau\\) if the correct answer carries the largest weight in the long run, so different queries need different \\(\\tau\\).",
  "They prove that the accuracy curves of fixed rules can cross, so none is best at every budget, while choosing \\(\\tau\\) and the number of samples per query dominates them all. As the budget grows, the gap to the ceiling decays exponentially at a rate set by the hardest solvable queries. On MATH-500 that rate is 14–17 times smaller than for a typical query, which explains the plateau seen in practice.",
  "The resulting algorithm, PRICE, estimates the needed curves from a labelled calibration set. On MATH-500 it matched the accuracy of six baselines with 2.8–3.5 times fewer tokens."
 ],
 "authors": "Wang et al.",
 "arxiv": "2612.23018",
 "tag": "Reasoning and inference",
 "topics": [
  "Reasoning and inference",
  "Large language models"
 ],
 "math": true,
 "image": "/assets/og/2026-12-17-daily-pareto-frontier-of-llm-test-time-compute-adaptive-rollouts-and-voting.png"
}
---
