---
{
 "layout": "story",
 "title": "Platonic Reasoning: Open-World Multimodal Reasoning Without Training on Paired Data",
 "kind": "paper",
 "section": "Papers that became canon",
 "edition": "weekly",
 "edition_url": "/2026/12/06/weekly/",
 "date": "2026-12-06 08:00:00 +0300",
 "summary": "With a frozen encoder of a scientific modality, unpaired text and only 10 paired examples, a language model answers open questions about physical simulations better than fine-tuned vision-language models. The authors prove that the frozen encoder bounds how well any text encoder can align with it, and that the bound is attained.",
 "body": [
  "Most scientific modalities, such as brain recordings or simulations, will never have the paired text that multimodal models are trained on. The paper calls the frozen encoder of such a modality the anchor and shows that a text-only joint-embedding model, trained with automatically searched views, can reach the best alignment with the anchor that any text encoder could achieve; one linear map then connects the two spaces.",
  "A 109-million-parameter model trained on Wikipedia alone aligns with DINOv2 better than language models of up to 284 billion parameters. With 10 pairs, the method beats Qwen3.8 and Gemma 4 on questions about simulations even when those models are fine-tuned on the same pairs, and it captions sleep EEG better than the best fine-tuned vision-language model. For learning theory the interest is the bound itself, which turns cross-modal alignment into a quantity with a provable ceiling. It was among the most viewed papers on alphaXiv during the week."
 ],
 "published": "2026-11-30",
 "authors": "Balestriero and LeCun",
 "arxiv": "2611.41696",
 "tag": "Learning theory",
 "topics": [
  "Learning theory",
  "Large language models"
 ],
 "image": "/assets/og/2026-12-06-weekly-platonic-reasoning-open-world-multimodal-reasoning-without-training-on.png"
}
---
