---
{
 "layout": "story",
 "title": "HarnessTax: How Much Does the Harness Matter for Coding Agents?",
 "kind": "paper",
 "section": "Papers that became canon",
 "edition": "weekly",
 "edition_url": "/2026/12/13/weekly/",
 "date": "2026-12-13 08:00:00 +0300",
 "summary": "For a fixed model, the choice between the Claude Code, Codex and Pi harnesses barely changes success rates but can multiply cost. Pi, with four tools, sits on the cost-success Pareto frontier on every benchmark tested.",
 "body": [
  "The authors evaluate eight models in three production harnesses on SWE-bench Lite, Terminal-Bench 2.0 and 4.0 and Terminal-Bench Science 0.1. With Claude Fable 5 on Terminal-Bench 4.0, Claude Code cost 2.1 times as much as Pi with no statistically detectable difference in success. Models also perform competitively outside their own provider’s harness, often at lower cost.",
  "Most of the extra cost comes from the system prompt, tool definitions and accumulated context re-sent with every call, including tools the model never uses. Changing one component at a time, the authors find that enabling subagents in Codex triples the cost on Terminal-Bench 2.0 without improving success."
 ],
 "published": "2026-12-03",
 "authors": "Pan et al.",
 "arxiv": "2612.05657",
 "tag": "Agents",
 "topics": [
  "Agents",
  "Large language models"
 ],
 "image": "/assets/og/2026-12-13-weekly-harnesstax-how-much-does-the-harness-matter-for-coding-agents.png"
}
---
