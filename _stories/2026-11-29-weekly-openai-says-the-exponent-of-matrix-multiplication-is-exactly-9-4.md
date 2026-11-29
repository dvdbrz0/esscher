---
{
 "layout": "story",
 "title": "OpenAI says the exponent of matrix multiplication is exactly 9/4",
 "kind": "story",
 "section": "What mattered",
 "edition": "weekly",
 "edition_url": "/2026/11/29/weekly/",
 "date": "2026-11-29 08:00:00 +0300",
 "summary": "OpenAI posted a 111-page manuscript on 24 November that proves a lower bound matching the 9/4 upper bound it released in October, which would fix \\(\\omega = 9/4\\) over every field. If correct, it refutes the long-held conjecture that \\(\\omega = 2\\). The paper has not been peer reviewed.",
 "body": [
  "The exponent \\(\\omega\\) is the smallest number such that two \\(n \\times n\\) matrices can be multiplied with \\(O(n^{\\omega+\\varepsilon})\\) arithmetic operations for every \\(\\varepsilon > 0\\). Since Volker Strassen’s 1969 algorithm, work on the problem had pushed the upper bound to about 2.371, while the only lower bound was the trivial \\(\\omega \\ge 2\\). In October OpenAI released a proof that \\(\\omega \\le 9/4\\), which other researchers then extended from the complex numbers to every field.",
  "The new paper states a concrete bound for every size: for all \\(n \\ge 2\\), an arithmetic circuit multiplying two \\(n \\times n\\) matrices needs at least \\(\\lceil n^{9/4}/2 \\rceil\\) multiplication or division gates, even with free additions. The argument runs by contradiction. A faster algorithm would compress a family of tensor networks so far that testing whether a list of binary words has distinct entries would become cheaper than a separate result allows. A companion paper supplies a Euclidean geometry on the asymptotic spectrum of tensors in which 9/4 appears as a ratio fixed by a tripod with three unit arms.",
  "Scott Aaronson, a complexity theorist at the University of Texas at Austin, wrote that the lower bound surprised him more than the value, because he had not expected any proof of \\(\\omega > 2\\) to be much easier than P versus NP. The paper also places the dual exponent \\(\\alpha\\) of rectangular multiplication between \\(1/2\\) and \\(2/3\\)."
 ],
 "why": "A proven lower bound above 2 would close a question open since 1969 and redirect work on fast linear algebra.",
 "sources": [
  {
   "name": "OfficeChai",
   "url": "https://officechai.com/ai/openai-says-it-has-pinned-down-the-exact-speed-limit-for-matrix-multiplication-9-4/"
  },
  {
   "name": "Shtetl-Optimized, Scott Aaronson’s blog",
   "url": "https://scottaaronson.blog/?p=10379"
  }
 ],
 "published": "2026-11-25",
 "topics": [
  "Mathematics",
  "AI industry"
 ],
 "math": true,
 "summary_plain": "OpenAI posted a 111-page manuscript on 24 November that proves a lower bound matching the 9/4 upper bound it released in October, which would fix ω = 9/4 over every field. If correct, it refutes the long-held conjecture that ω = 2. The paper has not been peer reviewed.",
 "image": "/assets/og/2026-11-29-weekly-openai-says-the-exponent-of-matrix-multiplication-is-exactly-9-4.png"
}
---
