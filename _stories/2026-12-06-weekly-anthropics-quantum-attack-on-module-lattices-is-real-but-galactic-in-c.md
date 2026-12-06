---
{
 "layout": "story",
 "title": "Anthropic’s quantum attack on module lattices is real but galactic in cost",
 "kind": "story",
 "section": "What mattered",
 "edition": "weekly",
 "edition_url": "/2026/12/06/weekly/",
 "date": "2026-12-06 08:00:00 +0300",
 "summary": "Anthropic published four papers with a quantum algorithm that solves some Ring-LWE and Module-LWE problems in quasi-polynomial time, \\(n^{O(\\log n)}\\) at fixed rank. The Cryptography Incident Review Group said the cost against the NIST standards ML-KEM and ML-DSA is far beyond reach, and that the transition to post-quantum cryptography should continue.",
 "body": [
  "Anthropic shared the results with outside cryptographers on 16 November and published them two weeks later. The main claim is a quantum algorithm for certain module-lattice problems whose running time, ignoring polynomial factors, is \\(n^{\\mathrm{poly}(k)\\log n}\\) for modules of rank \\(k\\) over power-of-two cyclotomic rings of degree \\(n\\), which is \\(n^{O(\\log n)}\\) when \\(k\\) is fixed. Anthropic found no improvement in classical attacks on mainstream lattice schemes, and no quantum improvement for unstructured lattices.",
  "The Cryptography Incident Review Group (CIRG), 21 cryptographers including Dan Boneh, Nadia Heninger and Chris Peikert, assessed the work on 30 November. Its point is that the speed-up is asymptotic in the ring degree \\(n\\), while ML-KEM and ML-DSA keep \\(n = 256\\) fixed and raise security by increasing the rank \\(k\\). Even \\(2^{1000}\\) quantum operations would fall far short of the attack’s cost on the smallest parameter sets, under assumptions favourable to the attacker.",
  "The group expects the attack to be improved and asks whether improvements will cut the cost of breaking practical schemes. It recommends the highest security level each application can bear, hybrids of schemes with different mathematical foundations, and standardisation of more diverse public-key systems. It also read other parts of the work as evidence for the security of unstructured lattices."
 ],
 "why": "It is the first published case of an AI system lowering the theoretical security of a deployed post-quantum standard family, even if only asymptotically.",
 "sources": [
  {
   "name": "CIRG: initial assessment",
   "url": "https://cirg.org/statements/1/"
  },
  {
   "name": "Anthropic: the first paper",
   "url": "https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf"
  },
  {
   "name": "Discussion on X",
   "url": "https://x.com/AnthropicAI/status/2127538548119339339"
  }
 ],
 "published": "2026-11-30",
 "topics": [
  "AI safety",
  "Mathematics"
 ],
 "math": true,
 "summary_plain": "Anthropic published four papers with a quantum algorithm that solves some Ring-LWE and Module-LWE problems in quasi-polynomial time, nᴼ⁽ˡᵒᵍⁿ⁾ at fixed rank. The Cryptography Incident Review Group said the cost against the NIST standards ML-KEM and ML-DSA is far beyond reach, and that the transition to post-quantum cryptography should continue.",
 "image": "/assets/og/2026-12-06-weekly-anthropics-quantum-attack-on-module-lattices-is-real-but-galactic-in-c.png"
}
---
