---
{
 "layout": "story",
 "title": "Models that manage their own context score higher at tight budgets",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/11/30/daily/",
 "date": "2026-11-30 05:00:00 +0300",
 "summary": "NVIDIA researchers let models decide when and what to compact through a context interface; GPT 6.1 rose from 21% to 56% on a document-research task at a 32,000-token budget.",
 "body": [
  "Agent software usually manages a model’s context for it, summarising the history once the window fills. The paper tests the alternative, in which the model itself decides when and what to compact through an API, inside NVIDIA’s open-source agent software, on document research and machine-learning engineering tasks with budgets from 8,000 to 512,000 tokens.",
  "Models that used the interface well reached higher accuracy, often with fewer input tokens, and the gains were largest at tight budgets: GPT 6.1 nearly tripled its score on OfficeQA Pro v2 at 32,000 tokens, and Kimi improved while using up to 41% fewer input tokens. Models differed widely in how often and how aggressively they compacted, and prompt changes moved the timing.",
  "The authors also show that an inference engine can reuse the cached keys and values of the unchanged part of the context after an edit, cutting prefill compute by up to 15% per request with no measurable loss of accuracy."
 ],
 "sources": [
  {
   "name": "arXiv: Letting Models Manage Their Own Context: Where We Stand",
   "url": "https://arxiv.org/abs/2611.34147"
  }
 ],
 "published": "2026-11-25",
 "topics": [
  "Agents",
  "Large language models"
 ],
 "image": "/assets/og/2026-11-30-daily-models-that-manage-their-own-context-score-higher-at-tight-budgets.png"
}
---
