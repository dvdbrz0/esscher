---
{
 "layout": "story",
 "title": "Deterministic hash tables cannot run in constant time",
 "kind": "story",
 "section": "Mathematics",
 "edition": "weekly",
 "edition_url": "/2026/12/20/weekly/",
 "date": "2026-12-20 08:00:00 +0300",
 "summary": "Sorrachai Yingchareonthawornchai and Goran Zuzic proved that no deterministic structure can store \\(N\\) keys from a universe of size \\(N^2\\) in \\(O(N)\\) words with constant-time insertions and lookups, even amortised.",
 "body": [
  "This was the first problem on Thorup’s list of open problems in memory of Mihai Pătraşcu. In the cell-probe model, some sequence of \\(O(N)\\) operations takes \\(\\Omega(N \\log\\log\\log N)\\) time, and if lookups take constant time, insertions take polynomial time.",
  "The authors also classify the key lengths for which constant time is possible, and all main results are verified in Lean."
 ],
 "sources": [
  {
   "name": "arXiv",
   "url": "https://arxiv.org/abs/2612.15100"
  }
 ],
 "published": "2026-12-09",
 "topics": [
  "Mathematics"
 ],
 "math": true,
 "summary_plain": "Sorrachai Yingchareonthawornchai and Goran Zuzic proved that no deterministic structure can store N keys from a universe of size N² in O(N) words with constant-time insertions and lookups, even amortised.",
 "image": "/assets/og/2026-12-20-weekly-deterministic-hash-tables-cannot-run-in-constant-time.png"
}
---
