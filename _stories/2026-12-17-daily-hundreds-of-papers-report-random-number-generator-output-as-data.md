---
{
 "layout": "story",
 "title": "Hundreds of papers report random number generator output as data",
 "kind": "story",
 "section": "Must-read · Science · Probability",
 "edition": "daily",
 "edition_url": "/2026/12/17/daily/",
 "date": "2026-12-17 05:00:00 +0300",
 "summary": "A company screened more than a million papers for the sequences that common generators produce from common seeds. In 500 of them, values presented as measurements match.",
 "body": [
  "A pseudorandom generator started from a given seed always returns the same stream, so its output can be recognised. Blacklight, a research-integrity company, searched source data for such streams. In a 2026 PLOS One study, the oxygen uptake of 15 athletes equals \\(3.58 + 0.25 Z_i\\) to 14 decimal places, where \\(Z_1, \\dots, Z_{15}\\) are the first normal draws of NumPy with seed 42. The company puts the probability of such a match by chance at around \\(10^{-200}\\).",
  "Dan Elton of the Metascience Observatory ran a separate GPU search over about eight million open-access papers and listed 380 cases, 147 of them also on Blacklight’s list. His hit rate was about five papers in 100,000. Blacklight, which tested more seeds on fewer papers, estimates that the true share among empirical papers exceeds 1%. Both set aside legitimate uses such as declared simulations and plotting jitter.",
  "One flagged paper, published in Nature in May, is co-authored by David Baker, a 2024 Nobel laureate in chemistry. He apologised on 12 December, and two days later his laboratory published particle sizes remeasured by hand from 67 micrographs. How the generated values entered the paper is still under investigation. Blacklight makes no claim about intent, since some numbers may be placeholders that were never replaced."
 ],
 "why": "A seed match shows exactly how a number was produced, which earlier statistical tests for implausible data could not do.",
 "links": [
  {
   "label": "Blacklight: the report",
   "url": "https://blacklight.science/posts/papers-report-rng-data/"
  },
  {
   "label": "Dan Elton: the second search",
   "url": "https://moreisdifferent.blog/p/detecting-random-number-generator"
  },
  {
   "label": "GeekWire: Baker’s response",
   "url": "https://www.geekwire.com/2026/research-from-uw-nobel-laureate-david-baker-among-publications-flagged-by-ai-for-errors/"
  }
 ],
 "published": "2026-12-10",
 "topics": [
  "Probability",
  "Mathematics"
 ],
 "math": true,
 "image": "/assets/og/2026-12-17-daily-hundreds-of-papers-report-random-number-generator-output-as-data.png"
}
---
