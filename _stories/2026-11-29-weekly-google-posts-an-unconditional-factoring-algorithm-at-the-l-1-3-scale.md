---
{
 "layout": "story",
 "title": "Google posts an unconditional factoring algorithm at the L[1/3] scale",
 "kind": "story",
 "section": "Mathematics",
 "edition": "weekly",
 "edition_url": "/2026/11/29/weekly/",
 "date": "2026-11-29 08:00:00 +0300",
 "summary": "Six papers written by Cogentic, a Google agent system running on Gemini 4, include a Las Vegas algorithm that factors any integer \\(N\\) in expected time \\(L_N[1/3, 105]\\) with no unproven hypotheses. The previous best rigorous bound was \\(L_N[1/2, 1]\\), proved by Lenstra and Pomerance in 1992.",
 "body": [
  "The subexponential scale is \\(L_N[a, c] = \\exp\\big(c (\\ln N)^a (\\ln \\ln N)^{1-a}\\big)\\). The general number field sieve runs in \\(L_N[1/3, 1.923]\\), but only under heuristic assumptions about how often numbers are smooth; for three decades no algorithm at the \\(1/3\\) exponent had a proof. The papers were added to Google’s research repository on 25 November and state that each was obtained without human interaction beyond the initial prompt. None has been peer reviewed, and the promised Lean formalisations have not yet been released.",
  "The constant decides the practical meaning. For a 2048-bit modulus, \\(\\ln N \\approx 1419.6\\), so the heuristic sieve costs about \\(2^{117}\\) operations, the 1992 rigorous bound about \\(2^{146}\\), and the new bound about \\(2^{6382}\\), far more than the \\(2^{1024}\\) of trial division. Ignoring lower-order terms, the new bound beats the old rigorous one only when \\(\\ln N / \\ln \\ln N > 105^6\\). The other papers include deterministic subexponential factoring in \\(\\exp(3 (\\ln N)^{3/4})\\) and a polynomial improvement on the log-rank conjecture bound."
 ],
 "sources": [
  {
   "name": "Get AI Book",
   "url": "https://getaibook.com/news/google-cogentic-six-papers-unconditional-factoring-lean/"
  }
 ],
 "published": "2026-11-26",
 "topics": [
  "Mathematics"
 ],
 "math": true,
 "summary_plain": "Six papers written by Cogentic, a Google agent system running on Gemini 4, include a Las Vegas algorithm that factors any integer N in expected time L_N[1/3, 105] with no unproven hypotheses. The previous best rigorous bound was L_N[1/2, 1], proved by Lenstra and Pomerance in 1992.",
 "image": "/assets/og/2026-11-29-weekly-google-posts-an-unconditional-factoring-algorithm-at-the-l-1-3-scale.png"
}
---
