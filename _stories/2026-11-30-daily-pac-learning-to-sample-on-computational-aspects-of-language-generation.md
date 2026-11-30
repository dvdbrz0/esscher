---
{
 "layout": "story",
 "title": "PAC Learning to Sample: On Computational Aspects of Language Generation",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/11/30/daily/",
 "date": "2026-11-30 05:00:00 +0300",
 "summary": "A PAC model of generation asks for a sampler close in total variation to the uniform distribution on \\(f^{-1}(1)\\); online learnability turns out not to be necessary for efficient sampling.",
 "body": [
  "Language generation in the limit, introduced by Kleinberg and Mullainathan, gives general but qualitative guarantees. This paper seeks sample and time bounds using a PAC model from De, Diakonikolas and Servedio: a Boolean concept class \\(C\\) over \\(\\{-1,1\\}^n\\) defines the target languages, and from uniformly random positive examples of an unknown \\(f \\in C\\) the learner must output a sampler whose distribution is close in total variation to uniform on \\(f^{-1}(1)\\).",
  "Earlier work gives an efficient algorithm from an online learner, approximate sampling and counting oracles and a statistical-query learner. The authors construct a class for which online learning is cryptographically hard yet PAC learning to sample is efficient, and give new algorithms that replace the online learner with offline empirical risk minimisation oracles."
 ],
 "published": "2026-11-24",
 "authors": "Kalavasis et al.",
 "arxiv": "2611.33464",
 "tag": "Learning theory",
 "topics": [
  "Learning theory",
  "Large language models"
 ],
 "math": true,
 "summary_plain": "A PAC model of generation asks for a sampler close in total variation to the uniform distribution on f⁻¹(1); online learnability turns out not to be necessary for efficient sampling.",
 "image": "/assets/og/2026-11-30-daily-pac-learning-to-sample-on-computational-aspects-of-language-generation.png"
}
---
