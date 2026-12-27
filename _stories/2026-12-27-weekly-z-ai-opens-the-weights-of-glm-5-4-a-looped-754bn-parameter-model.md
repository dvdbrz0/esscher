---
{
 "layout": "story",
 "title": "Z.ai opens the weights of GLM-5.4, a looped 754bn-parameter model",
 "kind": "story",
 "section": "What mattered",
 "edition": "weekly",
 "edition_url": "/2026/12/27/weekly/",
 "date": "2026-12-27 08:00:00 +0300",
 "summary": "Z.ai released GLM-5.4 on Hugging Face, a model that stores 78 layers but runs a block of 28 of them twice, so that each token passes through 106 layer executions. The company says this gives reasoning comparable to models of 2tn to 3tn parameters; Artificial Analysis put it 6 points behind the leading open model.",
 "body": [
  "GLM-5.4 has 26 input layers, 28 middle layers applied twice with shared weights and 24 output layers, giving an effective depth of 106 layer passes per token. Z.ai did not train it from scratch. It continued training the GLM-5 base model, which its technical report describes as having 744bn parameters with 40bn active per token. Per-token gates decide how much of each pass is written to the hidden state, and the second pass keeps its own key-value cache only for the last 128 tokens, reusing the first pass for the rest of the context.",
  "Z.ai says the looping lets a 754bn-parameter model reach intelligence comparable to models of 2tn to 3tn parameters. Independent measurement is more modest so far. Artificial Analysis scored it 37 on its index, 6 points behind Kimi K3.1 Pro. The weights take about 780GB in 8-bit format, and the licence requires companies selling model access with more than $1bn of revenue over 12 months to pass a Z.ai security review.",
  "The release landed in a week when several papers studied looped transformers directly, from training recipes to their effect on calibration. GLM-5.4 is the first open model at this scale to use the technique."
 ],
 "why": "Looping trades parameters for compute per token, a different axis from the parameter and data scaling that has driven most progress.",
 "sources": [
  {
   "name": "Hugging Face: zai-org/GLM-5.4",
   "url": "https://huggingface.co/zai-org/GLM-5.4"
  },
  {
   "name": "Neurohive: GLM-5.4 opens the weights of a 754B loop transformer",
   "url": "https://neurohive.io/en/news/glm-5-4-loop-transformer-open-weights/"
  }
 ],
 "published": "2026-12-24",
 "topics": [
  "Large language models",
  "AI industry"
 ],
 "image": "/assets/og/2026-12-27-weekly-z-ai-opens-the-weights-of-glm-5-4-a-looped-754bn-parameter-model.png"
}
---
