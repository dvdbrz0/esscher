---
{
 "layout": "story",
 "title": "Coding-agent harnesses move cost far more than success, study finds",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/12/09/daily/",
 "date": "2026-12-09 05:00:00 +0300",
 "summary": "Across eight models and four benchmarks, the choice among Claude Code, Codex and Pi barely changed success rates but often multiplied cost, according to Pan et al. at Berkeley.",
 "body": [
  "Melissa Pan and colleagues, including Ion Stoica and Matei Zaharia, ran eight models inside three production harnesses on SWE-bench Lite and three Terminal-Bench variants. For a fixed model, success rates rarely differed significantly between harnesses, while cost did. With Claude Fable 5 on Terminal-Bench 4.0, Claude Code cost 2.1 times as much as Pi with no detectable difference in success. Pi, which exposes four tools, sat on the cost-success frontier on every benchmark.",
  "Most of the extra cost comes from system prompts, tool definitions and context that a harness re-sends with every call, including tools the model never uses. Turning on subagents in Codex tripled cost on Terminal-Bench 2.0 without raising the success rate. The authors call the difference the harness tax.",
  "The paper was widely discussed among researchers on X, including by its lead author, for what it implies about the efficiency of agents."
 ],
 "sources": [
  {
   "name": "arXiv",
   "url": "https://arxiv.org/abs/2612.05657"
  },
  {
   "name": "Discussion on X",
   "url": "https://x.com/melissapan/status/2130469943196176856"
  }
 ],
 "published": "2026-12-03",
 "topics": [
  "Agents",
  "Large language models"
 ],
 "image": "/assets/og/2026-12-09-daily-coding-agent-harnesses-move-cost-far-more-than-success-study-finds.png"
}
---
