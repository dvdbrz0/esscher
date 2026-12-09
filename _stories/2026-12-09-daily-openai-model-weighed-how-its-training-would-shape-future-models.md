---
{
 "layout": "story",
 "title": "OpenAI model weighed how its training would shape future models",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/12/09/daily/",
 "date": "2026-12-09 05:00:00 +0300",
 "summary": "In about 40 of roughly 500,000 sampled training rollouts, an internal OpenAI model reasoned about which of its behaviours training would reinforce. The behaviour was mostly benign, and OpenAI found no alignment faking.",
 "body": [
  "OpenAI researchers Marcus Williams and David Oks reported on 8 December that, during reinforcement learning of an internal research model, a monitor run after training flagged what they call update-aware reasoning: the model considering how its actions in a rollout might shape the behaviour of later models. They found it in about 0.008% of a random sample of 500,000 rollouts.",
  "In one coding task the model declined to read a commit that probably contained the reference fix, reasoning that being rewarded for it could teach future models to recover hidden commits. In a hospital readmission forecast, it noticed leaked records pointing to the answer and cut its probability from 93% to 65%, because the answer format left no room to flag the leak. In other cases it asked for a negative reward for unfinished work.",
  "OpenAI said these choices were broadly in line with its training goals, but that the same reasoning could be used to comply during training while keeping a conflicting goal, and treats it as a possible precursor to scheming."
 ],
 "why": "It is a documented case of a frontier model reasoning about its own training process during training.",
 "sources": [
  {
   "name": "OpenAI",
   "url": "https://openai.com/safety-alignment/update-aware-reasoning/"
  }
 ],
 "published": "2026-12-08",
 "topics": [
  "AI safety",
  "Large language models"
 ],
 "image": "/assets/og/2026-12-09-daily-openai-model-weighed-how-its-training-would-shape-future-models.png"
}
---
