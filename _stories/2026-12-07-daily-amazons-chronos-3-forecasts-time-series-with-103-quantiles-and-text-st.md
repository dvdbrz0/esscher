---
{
 "layout": "story",
 "title": "Amazon’s Chronos-3 forecasts time series with 103 quantiles and text steering",
 "kind": "story",
 "section": "AI and machine learning",
 "edition": "daily",
 "edition_url": "/2026/12/07/daily/",
 "date": "2026-12-07 05:00:00 +0300",
 "summary": "Amazon released Chronos-3, a family of five pretrained forecasting models that handle multivariate and covariate data, predict extreme quantiles and can be steered with a plain-language description of upcoming events.",
 "body": [
  "Chronos-3 comes in five sizes, from 25m to 1.5bn parameters, under an Apache 2.0 licence. Compared with Chronos-2 it quadruples the context to 32,768 time steps and widens the predicted distribution from 21 quantile levels to 103, running from 0.001 to 0.999. It can also forecast the sum, maximum or minimum of a series over the horizon directly, for example the peak price over the next day.",
  "Forecasts can be steered with text: a language model translates a description of upcoming events into statements the forecaster reads. Amazon says the models are the most accurate zero-shot forecasters on the fev-bench, GIFT-Eval and TIME leaderboards, and that even the smallest beats Chronos-2. Fine-tuning is not yet supported."
 ],
 "sources": [
  {
   "name": "Hugging Face model card",
   "url": "https://huggingface.co/amazon/chronos-3"
  },
  {
   "name": "Amazon Science",
   "url": "https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language"
  }
 ],
 "topics": [
  "Large language models",
  "Quantitative finance"
 ],
 "image": "/assets/og/2026-12-07-daily-amazons-chronos-3-forecasts-time-series-with-103-quantiles-and-text-st.png"
}
---
