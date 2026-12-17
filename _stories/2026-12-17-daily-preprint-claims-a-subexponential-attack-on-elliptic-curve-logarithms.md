---
{
 "layout": "story",
 "title": "Preprint claims a subexponential attack on elliptic-curve logarithms",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/12/17/daily/",
 "date": "2026-12-17 05:00:00 +0300",
 "summary": "Kaiyi Zhang of Tsinghua University posted a largely AI-written algorithm with a claimed running time of \\(L_q[1/2,\\sqrt{12}]\\). It has not been independently reviewed and is no faster at key sizes in use.",
 "body": [
  "The preprint describes a deterministic classical algorithm for discrete logarithms on any elliptic curve over a finite field \\(\\mathbb{F}_q\\), with worst-case time \\[ L_q[1/2,\\sqrt{12}] = \\exp\\!\\left((\\sqrt{12}+o(1))\\sqrt{\\ln q\\,\\ln\\ln q}\\right). \\] It turns the search into weighted sums over lattice points, evaluated through elliptic nets and theta functions.",
  "OpenAI’s Codex contributed substantially to the algorithm, the proofs and the text, and the author states that no part has been both checked and understood by a human. A Lean 4 proof covers a different algorithm with an unspecified constant \\(c\\) in place of \\(\\sqrt{12}\\). The explicit bound has no end-to-end formal check.",
  "The gain is asymptotic. A note by two MachineFi Labs researchers, also unreviewed, estimates about \\(2^{1490}\\) operations at 256 bits, against \\(2^{126.5}\\) for Pollard’s rho method. Separately, a group from Bochum posted an algorithm this month with expected time \\(2^{O(b/(\\log b)^{1/4})}\\) for \\(b\\)-bit prime fields, and its authors also place the crossover far beyond deployed curves. Matt Corallo, a Bitcoin developer, said he saw no reason to link Zhang’s preprint to the unpublished weakness that OpenAI and Anthropic announced on 5 December."
 ],
 "why": "Elliptic curves are used at short key lengths because no subexponential attack was known for general curves.",
 "sources": [
  {
   "name": "Hexagon: the preprint",
   "url": "https://hexagonmath.org/abs/2612.02490v1"
  },
  {
   "name": "Unchained, via Yahoo",
   "url": "https://tech.yahoo.com/cybersecurity/articles/codex-built-math-proof-chips-113001920.html"
  },
  {
   "name": "Cryptology ePrint Archive: Akshima et al.",
   "url": "https://eprint.iacr.org/2026/3187"
  },
  {
   "name": "Discussion on X",
   "url": "https://x.com/BTCconsortium/status/2133289695471710552"
  }
 ],
 "published": "2026-12-15",
 "topics": [
  "Mathematics",
  "AI safety",
  "Reasoning and inference"
 ],
 "math": true,
 "summary_plain": "Kaiyi Zhang of Tsinghua University posted a largely AI-written algorithm with a claimed running time of L_q[1/2, √12]. It has not been independently reviewed and is no faster at key sizes in use.",
 "image": "/assets/og/2026-12-17-daily-preprint-claims-a-subexponential-attack-on-elliptic-curve-logarithms.png"
}
---
