---
{
 "layout": "story",
 "title": "Why three agreeing language models count as barely more than one",
 "kind": "explainer",
 "section": "The maths behind the news",
 "edition": "weekly",
 "edition_url": "/2026/12/06/weekly/",
 "date": "2026-12-06 08:00:00 +0300",
 "summary": "A study this week found that three models’ trading calls have error correlation \\(\\rho = 0.96\\), which makes them worth about 1.03 independent voters. Exchangeability, Hoeffding’s inequality and de Finetti’s theorem show why correlated majority votes stop improving, and where their accuracy settles.",
 "body": [
  "Two papers this week asked what agreement between language models is worth. Qiyu Zhang found that the errors in daily stock calls from Claude, Gemini and DeepSeek have correlation 0.96, so the three behave like 1.03 independent voters, and their majority is right 59.9% of the time against 64.9% for independent voters. A. Orhun Gun found that about one in 20 annual reports that four models all labelled negative did state a covenant threshold. Majority voting over models, or over samples of one model, rests on the intuition that errors cancel. The question is when they do.",
  "Start with the independent case. Let \\(X_1, \\dots, X_n\\) indicate that voter \\(i\\) is right, independent Bernoulli variables with mean \\(p > 1/2\\), and let \\(n\\) be odd. The majority is wrong exactly when \\(S_n = X_1 + \\dots + X_n < n/2\\). Hoeffding’s inequality for independent variables in \\([0,1]\\) bounds this probability:",
  "\\[ \\mathbb{P}\\left(S_n < \\tfrac{n}{2}\\right) \\le \\mathbb{P}\\left(\\tfrac{S_n}{n} - p \\le -\\left(p - \\tfrac12\\right)\\right) \\le \\exp\\left(-2n\\left(p - \\tfrac12\\right)^2\\right). \\]",
  "This is Condorcet’s jury theorem with a rate: the error of the majority falls exponentially in \\(n\\). For illustration, three independent voters who are each right with probability 0.6 form a majority that is right with probability \\(p^3 + 3p^2(1-p) = 0.648\\).",
  "Now let the votes be exchangeable, each with mean \\(p\\) and with pairwise correlation \\(\\rho \\ge 0\\). Expanding the variance of the sum gives",
  "\\[ \\operatorname{Var}\\left(\\frac{S_n}{n}\\right) = \\frac{p(1-p)}{n}\\bigl(1 + (n-1)\\rho\\bigr). \\]",
  "Matching this with the variance \\(p(1-p)/m\\) of \\(m\\) independent votes defines the effective number of voters \\(n_{\\text{eff}} = n/(1 + (n-1)\\rho)\\), which increases to \\(1/\\rho\\) as \\(n\\) grows. With \\(n = 3\\) and \\(\\rho = 0.96\\) it equals \\(3/2.92 \\approx 1.03\\), the figure in Zhang’s paper. However many correlated voters are added, the variance never falls below that of \\(1/\\rho\\) independent ones.",
  "A model makes the limit explicit. Give each question a latent difficulty: a random variable \\(Q\\) in \\([0,1]\\), and, given \\(Q = q\\), let the votes be independent Bernoulli(\\(q\\)). Then \\(p = \\mathbb{E}[Q]\\), the covariance of two votes is \\(\\operatorname{Var}(Q)\\), and \\(\\rho = \\operatorname{Var}(Q)/(p(1-p))\\). By de Finetti’s theorem, every infinite exchangeable sequence of binary variables is of this form. Given \\(Q\\), the strong law of large numbers gives \\(S_n/n \\to Q\\) almost surely, so if \\(\\mathbb{P}(Q = 1/2) = 0\\),",
  "\\[ \\lim_{n \\to \\infty} \\mathbb{P}(\\text{majority right}) = \\mathbb{P}\\left(Q > \\tfrac12\\right). \\]",
  "Applying Hoeffding’s inequality conditionally on \\(Q\\) gives a bound for every odd \\(n\\): the probability that the majority is wrong is at most \\(\\mathbb{P}(Q \\le 1/2) + \\mathbb{E}\\bigl[e^{-2n(Q - 1/2)^2} \\mathbf{1}\\{Q > 1/2\\}\\bigr]\\). The second term vanishes as \\(n\\) grows; the first is a floor that no amount of voting removes.",
  "Self-consistency, sampling one model many times on the same prompt, is the extreme case: given the prompt the samples are independent, so the vote converges to the mode of the model’s answers rather than to the truth. A sequential test for self-consistency posted this week shows it plainly, certifying 59 of 60 GSM8K problems including one with a wrong plurality. Agreement tells us that \\(Q\\) is far from one half on a question; it says nothing about \\(\\mathbb{P}(Q \\le 1/2)\\). In Gun’s pipeline a rule shared by all four models placed a whole class of filings below one half for every model at once. Only sources of error that differ between voters, such as different data, rules or tools, lower that floor."
 ],
 "sources": [
  {
   "name": "Zhang, Unanimously Bullish (arXiv)",
   "url": "https://arxiv.org/abs/2611.38503"
  },
  {
   "name": "Gun, When Multi-LLM Agreement Misses Shared Errors (arXiv)",
   "url": "https://arxiv.org/abs/2611.37296"
  },
  {
   "name": "Agbeyegbe and Agbeyegbe, Sequential Stopping Rules for LLM Reasoning (arXiv)",
   "url": "https://arxiv.org/abs/2612.04034"
  }
 ],
 "topics": [
  "Reasoning and inference",
  "Probability"
 ],
 "math": true,
 "summary_plain": "A study this week found that three models’ trading calls have error correlation ρ = 0.96, which makes them worth about 1.03 independent voters. Exchangeability, Hoeffding’s inequality and de Finetti’s theorem show why correlated majority votes stop improving, and where their accuracy settles.",
 "image": "/assets/og/2026-12-06-weekly-why-three-agreeing-language-models-count-as-barely-more-than-one.png"
}
---
