---
{
 "layout": "story",
 "title": "What a 14.5% lower Brier score can prove on 824 questions",
 "kind": "explainer",
 "section": "The maths behind the news",
 "edition": "weekly",
 "edition_url": "/2026/12/27/weekly/",
 "date": "2026-12-27 08:00:00 +0300",
 "summary": "OpenAI said a candidate Voyager model beat the consensus of prediction markets by 14.5% in Brier score on 824 questions. The Brier score is a strictly proper scoring rule, but a worst-case concentration bound on 824 questions is too wide to certify a gap of that size, so the result depends on statistics OpenAI has not published.",
 "body": [
  "OpenAI reported that a candidate model for its Voyager programme reduced forecast error by 14.5% relative to the consensus of prediction markets and forecasting communities. The test used 824 ForecastBench questions from nine rounds held after the models’ knowledge cutoffs, and error was measured by the Brier score. Two questions follow. What does the Brier score reward, and how much can 824 questions establish?",
  "For a binary event \\(Y_i \\in \\{0,1\\}\\) and a forecast probability \\(p_i \\in [0,1]\\), the Brier score over \\(n\\) questions is the mean squared error of the probabilities.\n\\[ B = \\frac{1}{n}\\sum_{i=1}^{n} (p_i - Y_i)^2 \\]\nLower is better and every term lies in \\([0,1]\\). The constant forecast \\(p_i = 1/2\\) scores exactly \\(1/4\\) whatever happens, and confident mistakes are expensive: a forecast of \\(0.95\\) for an event that does not occur costs \\(0.9025\\).",
  "The score is useful because it is strictly proper. Suppose a forecaster believes the event has probability \\(q\\) and reports \\(p\\). The expected score is\n\\[ \\mathbb{E}_q\\big[(p - Y)^2\\big] = q(1-p)^2 + (1-q)p^2 = (p-q)^2 + q(1-q). \\]\nThe second term does not depend on \\(p\\), so the expectation is minimised exactly at \\(p = q\\). A forecaster gains nothing by shading a report towards 0, 1 or the crowd. The term \\(q(1-q)\\) is the irreducible uncertainty of the event, which is why Brier scores are only comparable on the same set of questions, as they are here.",
  "The comparison is paired. Write \\(m_i\\) for the consensus forecast and \\(D_i = (p_i - Y_i)^2 - (m_i - Y_i)^2\\) for the difference on question \\(i\\), so that \\(D_i \\in [-1,1]\\) and the reported result concerns the mean \\(\\bar D\\). If the \\(D_i\\) were independent, Hoeffding’s inequality for variables in an interval of length 2 would give\n\\[ \\Pr\\big(|\\bar D - \\mathbb{E}\\bar D| \\ge t\\big) \\le 2\\exp\\!\\left(-\\frac{n t^2}{2}\\right). \\]\nSetting the right-hand side equal to \\(\\delta\\) gives the half-width \\(t = \\sqrt{2\\ln(2/\\delta)/n}\\). With \\(n = 824\\) and \\(\\delta = 0.05\\), \\(t \\approx 0.095\\).",
  "A reduction of 14.5% means \\(\\bar D = -0.145\\,\\bar B_m\\), where \\(\\bar B_m\\) is the consensus score. A consensus that did worse than the constant forecast \\(1/2\\) would be of no use, so \\(\\bar B_m \\le 1/4\\) is a safe upper value, and then \\(|\\bar D| \\le 0.036\\). That is well inside the Hoeffding half-width of \\(0.095\\). A bound that uses only the range of \\(D_i\\) cannot certify the improvement.",
  "This does not make the result noise. When two forecasters are both reasonable, most differences \\(D_i\\) are close to zero, and their variance is far below the worst case that the range allows. A variance-sensitive bound such as Bernstein’s inequality, or a paired test based on the central limit theorem, could give a much narrower interval. But that needs the per-question differences, which OpenAI has not published.",
  "Independence is the second assumption. The 824 questions come from nine rounds, and questions in the same round share news and can move together, so the effective sample size is smaller than 824 and any interval computed as if they were independent is too narrow. The design of the test is sound: a strictly proper score, questions after the knowledge cutoff and searches limited to archived pages. How much the 14.5% figure proves depends on the variance and dependence of the paired differences, and until those are published it remains a company-reported result."
 ],
 "sources": [
  {
   "name": "OpenAI: Introducing OpenAI Voyager (forecasting section)",
   "url": "https://openai.com/index/voyager/"
  },
  {
   "name": "Gneiting and Raftery (2007), Strictly proper scoring rules, prediction, and estimation",
   "url": "https://doi.org/10.1198/016214506000001437"
  },
  {
   "name": "Hoeffding (1963), Probability inequalities for sums of bounded random variables",
   "url": "https://doi.org/10.1080/01621459.1963.10500830"
  }
 ],
 "topics": [
  "Probability",
  "Reasoning and inference"
 ],
 "math": true,
 "image": "/assets/og/2026-12-27-weekly-what-a-14-5-lower-brier-score-can-prove-on-824-questions.png"
}
---
