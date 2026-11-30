---
{
 "layout": "story",
 "title": "Looped Models are Fast Multi-Token Predictors",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/11/30/daily/",
 "date": "2026-11-30 05:00:00 +0300",
 "summary": "Floodgates uses the shallow loops of a looped language model to draft several future tokens in parallel, verified by deep loops, reaching up to 7.5 times faster decoding without changing the output.",
 "body": [
  "Looped language models reuse the same parameters across a variable number of passes, so shallow loops can act as a fast draft model and deep loops as the verifier in self-speculative decoding. The authors show that shallow loops can predict several future tokens, not only the next one.",
  "Their method, Floodgates, appends a block of mask tokens and learns with low-rank adaptation to draft them in parallel. Across seven models, five benchmarks, a range of batch sizes and both greedy and sampled decoding, it is the fastest lossless method in most cases, with speed-ups of up to 7.5 times. The analysis attributes the gain to training looped models at all depths, which lets the shallow drafter use the deep prefix cache computed during verification."
 ],
 "published": "2026-11-25",
 "authors": "Suleymanzade et al.",
 "arxiv": "2611.33896",
 "tag": "Reasoning and inference",
 "topics": [
  "Reasoning and inference",
  "Large language models"
 ],
 "image": "/assets/og/2026-11-30-daily-looped-models-are-fast-multi-token-predictors.png"
}
---
