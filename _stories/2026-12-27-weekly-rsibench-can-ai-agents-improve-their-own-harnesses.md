---
{
 "layout": "story",
 "title": "RSIBench: Can AI Agents Improve Their Own Harnesses?",
 "kind": "paper",
 "section": "Papers that became canon",
 "edition": "weekly",
 "edition_url": "/2026/12/27/weekly/",
 "date": "2026-12-27 08:00:00 +0300",
 "summary": "A benchmark of recursive self-improvement in which an agent revises its own open-source harness with model weights fixed, and the final harness is scored on held-out tasks. Claude Opus 5 gained 8.33 percentage points; GPT-5.5 gained 0.55 points overall and lost ground on held-out science tasks.",
 "body": [
  "Recursive self-improvement is usually discussed as a loop over model weights. RSIBench tests a nearer version: in each round an agent reads its task trajectories and edits the code that wraps the model, and the edit is kept only if it improves performance on training tasks. The 100 tasks span terminal work, environment learning, software engineering and science.",
  "The key design choice is scoring on held-out tasks. Across seven models the lift varied widely. Claude Opus 5 improved by 8.33 percentage points, while GPT-5.5 improved on science training tasks but lost 8.33 points on held-out ones. The paper is being read as evidence that self-improvement claims mean little without out-of-sample evaluation, the same lesson as overfitting a backtest."
 ],
 "published": "2026-12-24",
 "authors": "Zhang et al.",
 "arxiv": "2612.41450",
 "tag": "Agents",
 "topics": [
  "Agents",
  "Learning theory"
 ],
 "image": "/assets/og/2026-12-27-weekly-rsibench-can-ai-agents-improve-their-own-harnesses.png"
}
---
