---
{
 "layout": "story",
 "title": "Why a feasible attack on a 256-bit curve cannot be a generic one",
 "kind": "explainer",
 "section": "The maths behind the news",
 "edition": "weekly",
 "edition_url": "/2026/12/13/weekly/",
 "date": "2026-12-13 08:00:00 +0300",
 "summary": "The best generic attack on the elliptic-curve discrete logarithm needs about \\(\\sqrt{\\pi n/2} \\approx 2^{128}\\) group operations for P-256, and Shoup’s theorem says no generic method does much better. An attack within a state’s reach would therefore have to exploit the structure of specific curves.",
 "body": [
  "On 5 December OpenAI and Anthropic said that AI models had found mathematical weaknesses in cryptography in use. According to the New York Times, elliptic-curve cryptography is involved and the attack needs no quantum computer. The mathematics has not been published. Standard theory still says how hard the underlying problem should be, and what kind of attack could make it easy.",
  "The points of an elliptic curve over a finite field form a finite abelian group. In ECDSA and elliptic-curve Diffie–Hellman, a public base point \\(G\\) has prime order \\(n\\), a private key is an integer \\(d \\in \\{1, \\dots, n-1\\}\\) and the public key is \\(Q = dG\\). Recovering \\(d\\) from \\(G\\) and \\(Q\\) is the elliptic-curve discrete logarithm problem. For the NIST curve P-256, the order given in NIST SP 800-186 is a prime \\(n \\approx 1.158 \\times 10^{77}\\), so \\(\\log_2 n \\approx 256\\).",
  "A generic algorithm uses only group operations and equality tests, never the coordinates of points. Shoup proved in 1997 that such an algorithm, after \\(m\\) operations, finds a discrete logarithm in a group of prime order \\(n\\) with probability at most of order \\(m^2/n\\). A constant probability of success therefore needs \\(m\\) of order \\(\\sqrt{n}\\). The Pohlig–Hellman reduction shows that what matters is the largest prime factor of the group order, which is why standard curves use groups of prime order.",
  "Pollard’s rho method attains this bound, and the reason is the birthday problem. It walks pseudo-randomly through points of the form \\(aG + bQ\\) and waits for a repeat. A collision \\(aG + bQ = a'G + b'Q\\) with \\(b \\ne b'\\) gives \\(d \\equiv (a - a')(b' - b)^{-1} \\pmod{n}\\). For \\(k\\) independent uniform draws from \\(n\\) values, the inequality \\(1 - x \\le e^{-x}\\) gives",
  "\\[ \\mathbb{P}(\\text{no repeat}) = \\prod_{i=1}^{k-1} \\left(1 - \\frac{i}{n}\\right) \\le \\exp\\!\\left(-\\frac{k(k-1)}{2n}\\right). \\] A repeat thus becomes likely once \\(k\\) is a small multiple of \\(\\sqrt{n}\\), and the expected time to the first repeat of a truly random sequence is asymptotically \\(\\sqrt{\\pi n/2}\\). Assuming the rho walk behaves like a random one, for P-256 this is about \\(4.3 \\times 10^{38}\\), or \\(2^{128.3}\\), group operations. Running many walks in parallel shortens the elapsed time but not the total work. This is the basis for NIST SP 800-57 rating curves with orders of 256 to 383 bits at a security strength of 128 bits.",
  "The generic bound depends only on \\(n\\). An attack within the reach of a large state’s computers, far below \\(2^{128}\\) operations, cannot be generic: it must use the way points are represented, through the arithmetic of a particular curve or field. Such attacks exist for special families. On anomalous curves, where \\(n\\) equals the field size \\(p\\), the problem is solvable in polynomial time, and on curves with small embedding degree \\(k\\) the MOV reduction maps it to a discrete logarithm in \\(\\mathbb{F}_{p^k}^{*}\\), where faster index-calculus methods apply. Standard curves are chosen to avoid both, and no comparable method is publicly known for general prime-field curves.",
  "This is why the reports matter even without details. Shor’s algorithm already solves discrete logarithms in polynomial time on a large quantum computer, which is why migration to post-quantum schemes was planned. A classical attack below the generic bound would be a new structural result about elliptic curves, and its scale, whether per key or once per curve, cannot be judged until the mathematics is published."
 ],
 "sources": [
  {
   "name": "NIST SP 800-186: elliptic curve domain parameters",
   "url": "https://csrc.nist.gov/pubs/sp/800/186/final"
  },
  {
   "name": "NIST SP 800-57 Part 1 Rev. 5: security strengths",
   "url": "https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final"
  },
  {
   "name": "Shoup, Lower bounds for discrete logarithms and related problems (1997)",
   "url": "https://link.springer.com/chapter/10.1007/3-540-69053-0_18"
  },
  {
   "name": "Pollard, Monte Carlo methods for index computation (mod p) (1978)",
   "url": "https://www.ams.org/journals/mcom/1978-32-143/S0025-5718-1978-0491431-9/"
  },
  {
   "name": "Science News: the AI cryptography findings",
   "url": "https://sciencenews.org/article/ai-internet-security-encryption-data"
  }
 ],
 "topics": [
  "Mathematics",
  "AI policy"
 ],
 "math": true,
 "summary_plain": "The best generic attack on the elliptic-curve discrete logarithm needs about √(πn/2) ≈ 2¹²⁸ group operations for P-256, and Shoup’s theorem says no generic method does much better. An attack within a state’s reach would therefore have to exploit the structure of specific curves.",
 "image": "/assets/og/2026-12-13-weekly-why-a-feasible-attack-on-a-256-bit-curve-cannot-be-a-generic-one.png"
}
---
