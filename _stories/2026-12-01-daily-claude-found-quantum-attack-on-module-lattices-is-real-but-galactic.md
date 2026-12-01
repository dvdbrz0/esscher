---
{
 "layout": "story",
 "title": "Claude-found quantum attack on module lattices is real but galactic",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/12/01/daily/",
 "date": "2026-12-01 05:00:00 +0300",
 "summary": "Anthropic released four papers on lattice cryptography, led by a quasi-polynomial quantum algorithm for some module-lattice problems. Independent cryptographers say it poses no practical threat to ML-KEM or ML-DSA.",
 "body": [
  "Anthropic published four theoretical papers on lattice cryptography produced with its unreleased Claude models, together with Lean 4 proofs of 132 main statements. The main result is a quantum algorithm running in quasi-polynomial time for certain module-lattice problems, including some versions of Ring-LWE and Module-LWE, the problems underlying the NIST standards ML-KEM and ML-DSA. The company said it found no improvement in classical attacks on any mainstream lattice system, and the other three papers strengthen the theoretical case for cryptography built on unstructured lattices.",
  "The Cryptography Incident Review Group, 21 academic and industry cryptographers, published an initial assessment the same day. For module lattices of rank \\(k\\) over power-of-two cyclotomic rings of degree \\(n\\), the running time is \\(n^{\\mathrm{poly}(k)\\log n}\\), which is \\(n^{O(\\log n)}\\) for fixed \\(k\\). The speed-up is asymptotic in \\(n\\). ML-KEM and ML-DSA keep \\(n = 256\\) fixed and raise security by increasing \\(k\\), and at standardised sizes the attack needs far more than \\(2^{1000}\\) quantum operations.",
  "Both the group and Anthropic recommend continuing the move to post-quantum cryptography, using the highest security level each application can bear and hybrid schemes. The group expects the attack to be improved and asked AI labs to share what they tried, including which systems resisted."
 ],
 "why": "It is the first AI-derived asymptotic improvement against the algebraic structure of the deployed post-quantum standards.",
 "sources": [
  {
   "name": "CIRG: initial assessment",
   "url": "https://cirg.org/statements/1/"
  },
  {
   "name": "Anthropic: the quasi-polynomial paper",
   "url": "https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf"
  },
  {
   "name": "The Hacker News",
   "url": "https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html"
  },
  {
   "name": "Discussion on X",
   "url": "https://x.com/AnthropicAI/status/2127538548119339339"
  }
 ],
 "published": "2026-11-30",
 "topics": [
  "Mathematics",
  "AI industry"
 ],
 "math": true,
 "image": "/assets/og/2026-12-01-daily-claude-found-quantum-attack-on-module-lattices-is-real-but-galactic.png"
}
---
