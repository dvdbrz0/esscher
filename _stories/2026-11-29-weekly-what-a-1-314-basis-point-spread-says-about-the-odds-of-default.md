---
{
 "layout": "story",
 "title": "What a 1,314 basis-point spread says about the odds of default",
 "kind": "explainer",
 "section": "The maths behind the news",
 "edition": "weekly",
 "edition_url": "/2026/11/29/weekly/",
 "date": "2026-11-29 08:00:00 +0300",
 "summary": "Five-year credit default swaps on CoreWeave reached 1,314 basis points, a level reported as implying a 68% chance of default within five years. A model with a constant default intensity turns the spread into that probability in two lines, and shows how much the answer depends on the assumed recovery.",
 "body": [
  "On 25 November five-year credit default swap (CDS) spreads on Oracle, Alphabet, SpaceX and CoreWeave reached their widest on record, according to S&P Global Market Intelligence data. CoreWeave’s spread was 1,314 basis points, Oracle’s 356 and SoftBank’s 501, and the report put CoreWeave’s implied probability of default within five years at 68%. The question is how an insurance premium quoted in basis points becomes a probability.",
  "A CDS buyer pays a premium \\(s\\) per year on a notional of 1 until the maturity \\(T\\) or the default time \\(\\tau\\), whichever comes first. If default occurs before \\(T\\), the seller pays \\(1 - R\\), where \\(R\\) is the fraction of face value recovered. The simplest reduced-form model takes \\(\\tau\\) to be the first jump of a Poisson process with constant intensity \\(\\lambda\\) under the pricing measure \\(\\mathbb{Q}\\), so that \\(\\mathbb{Q}(\\tau > t) = e^{-\\lambda t}\\) and \\(\\tau\\) has density \\(\\lambda e^{-\\lambda t}\\). Assume also a constant interest rate \\(r\\) and a premium paid continuously.",
  "The value of the premium leg is the discounted premium, received only while the name survives:",
  "\\[ V_{\\text{prem}} = s \\int_0^T e^{-rt} e^{-\\lambda t} \\, dt = s \\, \\frac{1 - e^{-(r+\\lambda)T}}{r+\\lambda}. \\]",
  "The protection leg pays \\(1 - R\\) at the default time, so its value integrates the payment against the density of \\(\\tau\\):",
  "\\[ V_{\\text{prot}} = (1-R) \\int_0^T e^{-rt} \\lambda e^{-\\lambda t} \\, dt = (1-R) \\, \\lambda \\, \\frac{1 - e^{-(r+\\lambda)T}}{r+\\lambda}. \\]",
  "The fair spread makes the two legs equal. The common factor cancels and leaves the credit triangle \\(s = \\lambda (1-R)\\). Under these assumptions it is exact and does not depend on \\(r\\) or \\(T\\); with quarterly premiums, accrued premium at default or a term structure of intensities it holds only approximately. Inverting it gives \\(\\lambda = s/(1-R)\\) and a probability of default before \\(T\\) of \\(1 - e^{-\\lambda T}\\).",
  "Standardised contracts fix the recovery used in quoting at 40% for senior debt and 20% for subordinated debt. With \\(R = 0.4\\) and \\(s = 0.1314\\), the intensity is \\(\\lambda \\approx 0.219\\) per year and \\(1 - e^{-5\\lambda} \\approx 0.67\\), close to the 68% in the report, which need not use the flat model. The same calculation gives about 26% for Oracle and 34% for SoftBank. The answer moves with the recovery assumption: with \\(R = 0.2\\), CoreWeave’s figure falls to about 56%, because each default then costs the seller more and fewer defaults are needed to justify the same premium.",
  "Two cautions apply. The intensity \\(\\lambda\\) lives under \\(\\mathbb{Q}\\), so it includes compensation for bearing default and liquidity risk and is not a forecast of how often companies default. And names this distressed trade with an upfront payment plus a fixed coupon, so a running spread of 1,314 basis points is itself a conversion that depends on the recovery chosen. What the calculation does show is the scale of the repricing: at 1,314 basis points, the market charges for protection as if default within five years were more likely than not."
 ],
 "sources": [
  {
   "name": "Disruption Banking",
   "url": "https://www.disruptionbanking.com/2026/11/25/why-are-ai-credit-default-swaps-hitting-record-spreads/"
  },
  {
   "name": "Beumee, Brigo, Schiemert and Stoyle, Charting a course through the CDS Big Bang (Fitch Solutions, 2009)",
   "url": "https://www.ma.imperial.ac.uk/~dbrigo/cdsbigbang.pdf"
  },
  {
   "name": "ISDA CDS Standard Model",
   "url": "https://www.cdsmodel.com/"
  }
 ],
 "topics": [
  "Credit risk",
  "Mathematics"
 ],
 "math": true,
 "image": "/assets/og/2026-11-29-weekly-what-a-1-314-basis-point-spread-says-about-the-odds-of-default.png"
}
---
