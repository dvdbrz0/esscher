---
{
 "layout": "story",
 "title": "OpenAI’s GPT-6.2 Astra rebuilds protein structures from raw cryo-EM data",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/12/11/daily/",
 "date": "2026-12-11 05:00:00 +0300",
 "summary": "OpenAI and Ligo Biosciences released CryoAnalysisBench, 100 tasks in cryo-electron microscopy, and said GPT-6.2 Astra approached or matched expert results without specialised software such as RELION or Coot.",
 "body": [
  "Cryo-electron microscopy (cryo-EM) recovers the three-dimensional shape of a molecule from terabytes of noisy two-dimensional images of particles frozen in ice. Turning those images into a density map and then an atomic model usually takes weeks of computation and expert judgement over which particles to keep, which symmetry to impose and when refinement helps.",
  "OpenAI said that GPT-6.2 Astra, working in an isolated container without internet access, wrote its own code for motion correction, particle picking, classification and refinement when specialised packages were withheld. One run went from raw movies of the 20S proteasome to a 2.2 Å map matching the experts’ resolution in hours. The benchmark, built with Ligo Biosciences, has 50 map reconstruction tasks, 30 model-building tasks, 10 end-to-end workflows and 10 local resolution tasks, on complexes from 40 kDa to 3.4 MDa.",
  "The results are OpenAI’s own and come with a technical preprint. According to MLQ.ai, OpenAI noted that the strongest results cluster on easier complexes and that early mistakes in particle selection or symmetry can carry through the rest of an analysis."
 ],
 "why": "Structure determination is a bottleneck in drug discovery, and the benchmark tests agents on raw experimental data rather than curated figures.",
 "sources": [
  {
   "name": "OpenAI",
   "url": "https://openai.com/index/reconstructing-molecular-structures-with-ai/"
  },
  {
   "name": "MLQ.ai",
   "url": "https://mlq.ai/news/openais-gpt-62-astra-writes-its-own-gpu-code-to-match-cryo-em-experts-in-hours/"
  },
  {
   "name": "Discussion on X",
   "url": "https://x.com/OpenAI/status/2131129311134650805"
  }
 ],
 "published": "2026-12-10",
 "topics": [
  "Agents",
  "AI industry"
 ],
 "image": "/assets/og/2026-12-11-daily-openais-gpt-6-2-astra-rebuilds-protein-structures-from-raw-cryo-em-dat.png"
}
---
