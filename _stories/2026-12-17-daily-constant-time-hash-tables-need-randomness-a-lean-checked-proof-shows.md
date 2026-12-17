---
{
 "layout": "story",
 "title": "Constant-time hash tables need randomness, a Lean-checked proof shows",
 "kind": "story",
 "section": "Mathematics",
 "edition": "daily",
 "edition_url": "/2026/12/17/daily/",
 "date": "2026-12-17 05:00:00 +0300",
 "summary": "No deterministic structure with \\(O(N)\\) words of memory can insert and look up \\(N\\) keys from a universe of size \\(N^2\\) in constant time, even amortised. This settles the first problem on Mikkel Thorup’s list.",
 "body": [
  "Hash tables answer lookups in constant expected time by placing keys with a random function. For a fixed set of keys, Fredman, Komlós and Szemerédi removed the randomness in 1984. Whether the same is possible when keys keep arriving was the first of the open problems Thorup listed in memory of Mihai Pătraşcu. They ranked it second in importance only to \\(\\mathrm{RP}=\\mathrm{P}\\) among derandomisation questions.",
  "Sorrachai Yingchareonthawornchai of ETH Zurich and Goran Zuzic of Google Research prove that it is not. For any deterministic structure, some sequence of \\(O(N)\\) operations takes \\(\\Omega(N\\log\\log\\log N)\\) time. The bound holds in the cell-probe model, which counts only memory accesses. It comes from a trade-off: if every lookup makes a constant number of probes, insertions cost \\(N^{\\varepsilon}\\) on average for some fixed \\(\\varepsilon>0\\). An adversary that reads the memory before choosing each operation drives the argument.",
  "The paper says an automated proof-search system produced the proofs and the Lean formalisation under light human steering, and that the authors then checked and rewrote a 100-page draft. The bound is far from the best known method, which takes \\(O((\\log\\log N)^2/\\log\\log\\log N)\\) time per operation. The preprint has not been peer reviewed."
 ],
 "why": "It separates randomised from deterministic algorithms for one of the most used data structures.",
 "sources": [
  {
   "name": "arXiv",
   "url": "https://arxiv.org/abs/2612.15100"
  },
  {
   "name": "Vibe Math Lab: an independent build of the Lean files",
   "url": "https://vibemathlab.com/news/hash-tables-need-randomness-thorup-problem-1-gemini-lean-2026-12"
  }
 ],
 "published": "2026-12-09",
 "topics": [
  "Mathematics",
  "Probability",
  "Reasoning and inference"
 ],
 "math": true,
 "summary_plain": "No deterministic structure with O(N) words of memory can insert and look up N keys from a universe of size N² in constant time, even amortised. This settles the first problem on Mikkel Thorup’s list.",
 "image": "/assets/og/2026-12-17-daily-constant-time-hash-tables-need-randomness-a-lean-checked-proof-shows.png"
}
---
