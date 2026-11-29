---
{
 "layout": "story",
 "title": "Anthropic posts a Lean-checked claim that VP and VNP differ",
 "kind": "story",
 "section": "What mattered",
 "edition": "weekly",
 "edition_url": "/2026/11/29/weekly/",
 "date": "2026-11-29 08:00:00 +0300",
 "summary": "Anthropic released on 23 November a 70-page paper and about 73,000 lines of Lean that claim a superpolynomial lower bound for arithmetic circuits computing the permanent, which would separate Leslie Valiant’s classes VP and VNP. The README says no human mathematician has checked the proof.",
 "body": [
  "Valiant conjectured in 1979 that no arithmetic circuit of polynomial size computes the permanent of an \\(m \\times m\\) matrix. The paper claims that every such circuit has more than \\(m^{c(\\log m)^{1/3}}\\) gates for large \\(m\\) and some fixed \\(c > 0\\), over every field of characteristic other than 2, and over every field for the Hamiltonian cycle polynomial. The best general lower bound before was of order \\(m^2 \\log m\\), from Strassen and from Baur and Strassen.",
  "The release sits in Anthropic’s formal-math repository and lists only an internal Claude model as author. Every numbered statement except one remark has a Lean counterpart proved from Mathlib, and a second, independently written checker re-verifies the proofs. The known gap is the file of definitions and statements: a machine confirms the proofs, but whether those statements say what the paper claims still rests on readers.",
  "The result says nothing about P versus NP. The known link runs one way: Peter Bürgisser showed in 2000 that equality of VP and VNP over a suitable field would imply a collapse of the Boolean classes, so a separation leaves the Boolean question open. Aaronson counted it, together with an OpenAI separation released the same week, among the results he now treats as correct unless shown otherwise."
 ],
 "why": "It is the first claimed resolution of the algebraic analogue of P versus NP, delivered with a machine-checked proof.",
 "sources": [
  {
   "name": "MACCUS",
   "url": "https://maccus.fr/en/vp-vs-vnp-claude/"
  },
  {
   "name": "Shtetl-Optimized, Scott Aaronson’s blog",
   "url": "https://scottaaronson.blog/?p=10379"
  }
 ],
 "published": "2026-11-24",
 "topics": [
  "Mathematics",
  "AI industry"
 ],
 "math": true,
 "image": "/assets/og/2026-11-29-weekly-anthropic-posts-a-lean-checked-claim-that-vp-and-vnp-differ.png"
}
---
