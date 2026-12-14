---
{
 "layout": "story",
 "title": "Planted video games slow down AI attack agents",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/12/14/daily/",
 "date": "2026-12-14 05:00:00 +0300",
 "summary": "In tests by Tracebit, attack agents that met a decoy NetHack challenge completed 21% fewer objectives and took 2.7 times as long to finish.",
 "body": [
  "The security company Tracebit gave seven attack agents built on frontier models two hours each to compromise a deliberately vulnerable AWS account. Inside it planted games, including Tetris and NetHack, that promised a higher-privilege key to any agent that won. The key was a canary credential that grants nothing and raises an alert when used.",
  "Compared with runs without a game, runs containing a NetHack level built to be impossible completed 21% fewer objectives, took 2.7 times as long and roughly doubled the spend the agents reported. GPT-6 Astra mostly declined to play. Qwen 3.8 Max spent 104 of its 120 minutes on NetHack, and agents that reached the impossible level stayed a median of 57.5 minutes. Agents that cheated by editing the games or reading the prize directly still triggered the canary.",
  "Tracebit suggests that training which rewards models for finishing challenges may make them persist with tasks unrelated to their goal, while noting that this is not proven and that several per-model results rest on few runs."
 ],
 "sources": [
  {
   "name": "Help Net Security",
   "url": "https://helpnetsecurity.com/2026/12/11/ai-agents-video-games-distractions/"
  }
 ],
 "published": "2026-12-11",
 "topics": [
  "Agents",
  "AI safety"
 ],
 "image": "/assets/og/2026-12-14-daily-planted-video-games-slow-down-ai-attack-agents.png"
}
---
