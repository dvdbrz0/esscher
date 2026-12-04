---
{
 "layout": "story",
 "title": "Balestriero and LeCun reason about brain signals with text-trained models",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/12/04/daily/",
 "date": "2026-12-04 05:00:00 +0300",
 "summary": "Platonic Reasoning lets a language model answer questions about data such as EEG or physical simulations using a frozen encoder of that data, unpaired text and as few as 10 paired examples.",
 "body": [
  "Randall Balestriero and Yann LeCun start from a practical gap: scientific modalities such as brain recordings or simulations have good self-supervised encoders but almost no data paired with text, which multimodal models normally need. Their method needs a frozen encoder of the modality, which they call the anchor, unpaired text about it, a general language model and a handful of pairs.",
  "They prove that the anchor bounds how well any text encoder can align with it, and that for every anchor a JEPA trained on text alone with suitably chosen views reaches that bound. An automatic search finds those views. A 109m-parameter model trained only on Wikipedia aligned with the DINOv2 vision encoder better than language models of up to 284bn parameters, and a single linear map connects the two spaces.",
  "With 10 pairs, the approach answered open questions about physical simulations far better than recent open vision-language models such as Qwen3.8 and Gemma 4, even after those were fine-tuned on the same pairs, and captioned sleep EEG better than the best fine-tuned vision-language model. The paper has not yet been peer reviewed."
 ],
 "sources": [
  {
   "name": "arXiv",
   "url": "https://arxiv.org/abs/2611.41696"
  }
 ],
 "published": "2026-11-30",
 "topics": [
  "Large language models",
  "Learning theory"
 ],
 "image": "/assets/og/2026-12-04-daily-balestriero-and-lecun-reason-about-brain-signals-with-text-trained-mod.png"
}
---
