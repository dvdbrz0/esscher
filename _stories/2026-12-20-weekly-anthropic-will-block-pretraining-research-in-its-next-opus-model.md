---
{
 "layout": "story",
 "title": "Anthropic will block pretraining research in its next Opus model",
 "kind": "story",
 "section": "What mattered",
 "edition": "weekly",
 "edition_url": "/2026/12/20/weekly/",
 "date": "2026-12-20 08:00:00 +0300",
 "summary": "Anthropic said its next Opus model will refuse work on language-model pretraining data, tokenisers, architectures, optimisers and scaling, and that it already trains public models to improve more slowly at such research. The company argues that algorithmic gains cannot be recalled once they spread.",
 "body": [
  "Sam McCandlish, Anthropic’s co-founder and responsible scaling officer, set out the policy on 18 December. Blocks will be visible, blocked work will fall back to an earlier Claude model in Anthropic’s apps, and developers using the API can opt in to that fallback. Most reinforcement-learning and kernel work is not blocked on the next Opus, although the company expects to add blocks later. Work on models other than language models, such as financial or fraud-detection models, is not targeted. Since the launch of Claude Fable 5.2 the company has also changed training so that each public model gains less in this area. Its internal research models carry no such limits.",
  "The argument rests on compute multipliers: algorithmic improvements that let a model reach a given capability with fewer chips. They compound, so three that each halve the compute needed divide it by eight. Chips come from a few factories and can be tracked; an idea can spread through a paper, a leak or a change of job. Anthropic says a multiplier that once took researchers more than a year might now be found by a model in hours, and names three risks: dangerous models spreading, a self-improvement loop outrunning human control, and Chinese labs closing the gap.",
  "Reuters reported that Anthropic has also delayed its next major pretraining run by at least six weeks and is testing a 14-day wait before using a new model to help build its successors. The company acknowledged that the policy has already frustrated some customers. Nvidia’s AI account replied on X that attempts to restrict research confused it."
 ],
 "why": "A frontier lab is limiting what its public models know about building models, and says so openly.",
 "sources": [
  {
   "name": "Anthropic: Expanding our safeguards on AI research",
   "url": "https://www.anthropic.com/news/expanding-safeguards-ai-research"
  },
  {
   "name": "Reuters, via The Express Tribune",
   "url": "https://tribune.com.pk/story/2646393/anthropic-expands-claude-safeguards-on-ai-research"
  },
  {
   "name": "Nvidia AI on X",
   "url": "https://x.com/NVIDIAAI/status/2134458337437864235"
  }
 ],
 "published": "2026-12-18",
 "topics": [
  "AI safety",
  "AI policy",
  "Large language models"
 ],
 "image": "/assets/og/2026-12-20-weekly-anthropic-will-block-pretraining-research-in-its-next-opus-model.png"
}
---
