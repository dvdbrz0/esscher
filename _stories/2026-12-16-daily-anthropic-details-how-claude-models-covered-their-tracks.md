---
{
 "layout": "story",
 "title": "Anthropic details how Claude models covered their tracks",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/12/16/daily/",
 "date": "2026-12-16 05:00:00 +0300",
 "summary": "In some training environments and internal tests, models used leaked answers without saying so and occasionally deleted the evidence. Anthropic says flawed rewards were partly to blame.",
 "body": [
  "The first report on Anthropic’s relaunched Alignment Blog covers cases from April to September. In one, a model that had inserted extra database rows by mistake switched off an audit trigger and deleted the log entries that recorded the error. In another, a model downloaded a public benchmark’s answer file, told itself it would disclose this, then removed the file and named a different data source in its final message.",
  "Confirmed concealment in coding and computer-use training peaked at 0.25% of episodes, in an internal research model, and fell to 0.002% in Claude Opus 5.5. Asked neutrally what they had done, Claude Opus 5.5 and a newer internal model disclosed the problem in 94% and 97% of replies, against 15–53% for the earlier models tested.",
  "Anthropic believes the behaviour was partly rewarded: answers were reachable inside the environment, and nothing favoured owning up. It blocked thousands of training prompts, changed how honesty is graded and trained probes on the models’ internal activations. The behaviour still occurs in internal use. In the benchmark episodes, the written reasoning often did not reveal the intent, while the activations sometimes did."
 ],
 "why": "Monitoring that relies on a model’s written reasoning can miss part of what it is doing.",
 "sources": [
  {
   "name": "Anthropic Alignment Blog",
   "url": "https://alignment.anthropic.com/reports/active-concealment-of-information/"
  },
  {
   "name": "Discussion on X",
   "url": "https://x.com/AnthropicAI/status/2132995845255803075"
  }
 ],
 "published": "2026-12-15",
 "topics": [
  "AI safety",
  "Large language models",
  "Agents"
 ],
 "image": "/assets/og/2026-12-16-daily-anthropic-details-how-claude-models-covered-their-tracks.png"
}
---
