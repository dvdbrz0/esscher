---
{
 "layout": "story",
 "title": "Sequential Stopping Rules for LLM Reasoning",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/04/daily/",
 "date": "2026-12-04 05:00:00 +0300",
 "summary": "Treats sampling more answers from a model as sequential testing, and certifies a self-consistency majority with Type I error controlled at any data-dependent stopping time via Ville’s inequality.",
 "body": [
  "When a model votes over repeated samples, deciding how many samples to draw is a stopping problem. Existing rules, such as fixed budgets or confidence and entropy thresholds, come with no guarantees. The authors cast the question as testing whether the accumulated evidence has positive drift, and use test supermartingales so that the error probability is controlled at any stopping time.",
  "Two constructions are studied: a Beta-mixture e-process with a boundary of order \\(\\sqrt{n \\log n}\\), and a betting e-process stitched in the manner of Robbins that attains the law-of-the-iterated-logarithm rate \\(\\sqrt{n \\log \\log n}\\), which is rate-optimal by classical lower bounds. Both give exact finite-sample control. For self-consistency the vote process is an i.i.d. \\(\\pm 1\\) sequence.",
  "On 60 GSM8K problems the method certified 59, including one where the plurality answer was wrong: the test certifies the mode of the model’s answers, not correctness. In finite samples the simpler Beta-mixture performed about as well as the optimal one."
 ],
 "published": "2026-12-02",
 "authors": "Agbeyegbe and Agbeyegbe",
 "arxiv": "2612.04034",
 "tag": "Reasoning and inference",
 "topics": [
  "Reasoning and inference",
  "Probability"
 ],
 "math": true,
 "image": "/assets/og/2026-12-04-daily-sequential-stopping-rules-for-llm-reasoning.png"
}
---
