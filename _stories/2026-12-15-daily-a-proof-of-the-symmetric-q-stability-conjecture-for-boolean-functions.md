---
{
 "layout": "story",
 "title": "A Proof of the Symmetric q-Stability Conjecture for Boolean Functions on [1/2,9]",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/15/daily/",
 "date": "2026-12-15 05:00:00 +0300",
 "summary": "Copying one input bit is the most noise-stable balanced yes-or-no rule for every exponent \\(q\\) from \\(1/2\\) to \\(9\\); the proof, found with Gemini 4 models, is checked in 1.78 billion lines of Lean.",
 "body": [
  "Several people see noisy copies of the same random bits and each must reduce a copy to one balanced yes or no, aiming to agree. Reporting a single fixed bit, a dictator function, is the natural strategy. The symmetric \\(q\\)-stability conjecture says it is optimal for a score that depends on an exponent \\(q\\); when \\(q\\) is an integer, the score is the probability that \\(q\\) people all agree. It was previously known for \\(q\\) from \\(2\\) to \\(5\\).",
  "The paper proves the conjecture for all \\(q\\) in \\([1/2, 1) \\cup (1, 9]\\) and every noise level, with dictators and their negations the only optimal functions at intermediate noise. The range cannot reach the next integer: at \\(q = 10\\) a majority vote over three bits beats copying one, as Mossel and O’Donnell showed in 2005.",
  "The three authors, all affiliated with Google, say the results were obtained through extensive use of Gemini 4 models in a multi-agent system. The Lean 4 code fills 656,221 files, almost all of them machine-generated numerical certificates; the readable proof for the hardest case is about 138,000 lines."
 ],
 "published": "2026-12-07",
 "authors": "Javanmard et al.",
 "arxiv": "2612.11578",
 "tag": "Probability",
 "topics": [
  "Probability",
  "Mathematics"
 ],
 "math": true,
 "summary_plain": "Copying one input bit is the most noise-stable balanced yes-or-no rule for every exponent q from 1/2 to 9; the proof, found with Gemini 4 models, is checked in 1.78 billion lines of Lean.",
 "image": "/assets/og/2026-12-15-daily-a-proof-of-the-symmetric-q-stability-conjecture-for-boolean-functions.png"
}
---
