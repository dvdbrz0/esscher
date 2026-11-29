---
{
 "layout": "story",
 "title": "Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability",
 "kind": "paper",
 "section": "Papers that became canon",
 "edition": "weekly",
 "edition_url": "/2026/11/29/weekly/",
 "date": "2026-11-29 08:00:00 +0300",
 "summary": "The second most upvoted paper of the week on Hugging Face traces training failures in Gated DeltaNet-2 to non-normal erase operators whose gains compound across tokens. A symmetric erase restores non-expansive state updates with growth bounded by \\(O(\\sqrt{T})\\).",
 "body": [
  "Linear attention keeps a fixed-size recurrent state, which makes long sequences cheap but exposes training to instability. In Gated DeltaNet-2, erasure reads and modifies the state along different directions; the resulting operators are not normal, and their directional gains accumulate over tokens, so the state can grow exponentially even with no new writes.",
  "The fix makes erasure symmetric and regulates the residual write with a decay, keeping chunkwise parallel training. The authors prove an \\(O(\\sqrt{T})\\) bound on state growth over \\(T\\) tokens. At about 1.6bn parameters the model trains stably and raises the average 128K RULER score by 6.80 points over the original in the recurrent setting."
 ],
 "published": "2026-11-25",
 "authors": "Zhang et al.",
 "arxiv": "2611.34051",
 "tag": "Large language models",
 "topics": [
  "Large language models",
  "Optimization"
 ],
 "math": true,
 "summary_plain": "The second most upvoted paper of the week on Hugging Face traces training failures in Gated DeltaNet-2 to non-normal erase operators whose gains compound across tokens. A symmetric erase restores non-expansive state updates with growth bounded by O(√T).",
 "image": "/assets/og/2026-11-29-weekly-stable-gated-deltanet-2-understanding-and-mitigating-recurrent-state-i.png"
}
---
