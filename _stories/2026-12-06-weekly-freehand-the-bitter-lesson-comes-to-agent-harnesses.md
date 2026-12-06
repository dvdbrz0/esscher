---
{
 "layout": "story",
 "title": "Freehand: The Bitter Lesson Comes to Agent Harnesses",
 "kind": "paper",
 "section": "Papers that became canon",
 "edition": "weekly",
 "edition_url": "/2026/12/06/weekly/",
 "date": "2026-12-06 08:00:00 +0300",
 "summary": "A harness that gives a frontier model only a shell, its own memory and a cost meter beats Codex, Claude Code and Gemini CLI in all 11 settings tested, by 5.1 points on average at 49% lower cost. With weaker models the first-party harnesses win again.",
 "body": [
  "Microsoft Research starts from the observation that agent harnesses decide much on the model’s behalf before it sees a task: prompts prescribe an approach, tool suites and timeouts fix how it acts, and threshold compaction decides what it remembers. Freehand removes those choices and leaves the model a shell, a memory it manages itself and a meter of what it has spent.",
  "Across five domains and three frontier model families, Freehand outscored each model’s own harness in every setting and ran fastest on average; in a controlled rerun, the other harnesses took 17–62% longer. It also beat several open harnesses and a bash-only harness with a fixed workflow. With lower-tier models the ordering reverses, which the authors read as the bitter lesson reaching agent design: structure helps weak models and constrains strong ones. It was among the most upvoted papers of the week on Hugging Face."
 ],
 "published": "2026-12-01",
 "authors": "Zeng et al.",
 "arxiv": "2612.02442",
 "tag": "Agents",
 "topics": [
  "Agents",
  "Large language models"
 ],
 "image": "/assets/og/2026-12-06-weekly-freehand-the-bitter-lesson-comes-to-agent-harnesses.png"
}
---
