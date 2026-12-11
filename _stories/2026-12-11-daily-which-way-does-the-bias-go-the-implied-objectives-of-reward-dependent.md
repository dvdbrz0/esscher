---
{
 "layout": "story",
 "title": "Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR",
 "kind": "paper",
 "section": "Papers",
 "edition": "daily",
 "edition_url": "/2026/12/11/daily/",
 "date": "2026-12-11 05:00:00 +0300",
 "summary": "A calculus mapping rollout-sampling rules in reinforcement learning with verifiable rewards to the prompt-level objectives they optimise, with an adaptive estimator that exactly induces \\(\\operatorname{logit}(p)-p\\).",
 "body": [
  "Training reasoning models with verifiable rewards often discards groups of rollouts that are all right or all wrong, or refills them, as in DAPO. The paper asks what objective such reward-dependent sampling actually optimises, as a function of each prompt’s success probability \\(p\\).",
  "Under binary rewards and group-mean centring, it proves that dynamic refill leaves the relative prompt weights of the underlying estimator unchanged up to a global factor: keeping more prompts of intermediate difficulty is exactly offset by their conditional gradients. It also shows that a broad class of fixed-size estimators can only realise polynomial weights in \\(p\\), so logarithmic and log-odds objectives are out of reach.",
  "The proposed stopped-sum estimator samples until both outcomes appear and, without a cap, induces the objective \\(\\operatorname{logit}(p)-p\\). With Qwen2.5-Math-1.5B on GSM8K and MATH, it improved pass@1 over GRPO under a hard rollout cap."
 ],
 "published": "2026-12-08",
 "authors": "Zhang",
 "arxiv": "2612.14065",
 "tag": "Reasoning and inference",
 "topics": [
  "Reasoning and inference",
  "Large language models"
 ],
 "math": true,
 "summary_plain": "A calculus mapping rollout-sampling rules in reinforcement learning with verifiable rewards to the prompt-level objectives they optimise, with an adaptive estimator that exactly induces logit(p)−p.",
 "image": "/assets/og/2026-12-11-daily-which-way-does-the-bias-go-the-implied-objectives-of-reward-dependent.png"
}
---
