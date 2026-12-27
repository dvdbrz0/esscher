---
{
 "layout": "story",
 "title": "Is loop depth a new scaling axis? This week’s papers disagree on returns",
 "kind": "story",
 "section": "The debates",
 "edition": "weekly",
 "edition_url": "/2026/12/27/weekly/",
 "date": "2026-12-27 08:00:00 +0300",
 "summary": "Z.ai claims looping gives a 754bn-parameter model the depth of a much larger one, while the OmegaLoop paper finds that gains from extra loops diminish quickly as decoding latency grows roughly linearly with loop depth. Other work this week finds looping helps calibration and can be trained stably.",
 "body": [
  "The case for looping is that reusing a block of layers adds depth without adding parameters. Z.ai’s GLM-5.4 applies that at the 754bn scale and claims reasoning comparable to models of 2tn to 3tn parameters, a claim not yet independently tested.",
  "The OmegaLoop paper states the main objection. Controlled studies show gains from additional loops fall off rapidly, while latency rises roughly in proportion to loop depth. Its authors propose cross-loop residual updates, training supervised at every loop depth and speculative decoding that uses shallow loops as early verifiers, validated on a 4.8bn-parameter mixture-of-experts model.",
  "Two other papers shift the question from accuracy to how extra compute is spent. Ni et al. find that extra recurrence improves calibration more cheaply than longer explicit reasoning, and the polyphase model averages over several latent states in one pass. The open question is whether these gains survive at the scale where GLM-5.4 now sits."
 ],
 "sources": [
  {
   "name": "arXiv: OmegaLoop",
   "url": "https://arxiv.org/abs/2612.35519"
  },
  {
   "name": "arXiv: Looping Can Improve LLM Self-Assessment",
   "url": "https://arxiv.org/abs/2612.36998"
  },
  {
   "name": "Hugging Face: zai-org/GLM-5.4",
   "url": "https://huggingface.co/zai-org/GLM-5.4"
  }
 ],
 "topics": [
  "Large language models",
  "Reasoning and inference"
 ],
 "image": "/assets/og/2026-12-27-weekly-is-loop-depth-a-new-scaling-axis-this-weeks-papers-disagree-on-returns.png"
}
---
