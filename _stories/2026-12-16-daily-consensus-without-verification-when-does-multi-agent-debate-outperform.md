---
{
 "layout": "story",
 "title": "Consensus Without Verification: When Does Multi-Agent Debate Outperform Majority Voting?",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/16/daily/",
 "date": "2026-12-16 05:00:00 +0300",
 "summary": "Debate between copies of a model beats a simple majority vote for reasoning models but hurts instruction-tuned ones, and extra rounds raise agreement more reliably than accuracy.",
 "body": [
  "When several copies of a language model answer a question, they can vote or they can first read and criticise one another’s answers. The authors compare the two on six datasets with 14 models. Average accuracy after debate rose for all seven reasoning models, by 0.2 to 11.5 percentage points over the initial vote, and fell for all seven instruction-tuned models.",
  "They model each agent’s belief with a Dirichlet-compound-multinomial distribution and split its change into three parts: the pull of peers, correct evidence gained and correct evidence lost. Belief in the right answer grows exactly when the evidence gained outweighs the loss and any adverse pull from peers. Instruction-tuned models follow the majority and hardly check it.",
  "The practical rule is to debate only with models that can verify, and only on questions without a strong initial consensus. On the seven reasoning models this beat majority voting with matched computation by 4.05 points on average and used 65.7% fewer tokens than standard debate. The paper was accepted to AAAI 2027."
 ],
 "published": "2026-12-13",
 "authors": "Zhang et al.",
 "arxiv": "2612.20577",
 "tag": "Reasoning and inference",
 "topics": [
  "Reasoning and inference",
  "Large language models",
  "Agents"
 ],
 "image": "/assets/og/2026-12-16-daily-consensus-without-verification-when-does-multi-agent-debate-outperform.png"
}
---
