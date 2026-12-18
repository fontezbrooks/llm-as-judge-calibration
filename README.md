# Writeup: Calibrating an LLM-as-Judge to Human Reviewers

*By [Fontez Brooks](https://github.com/fontezbrooks). The domain, names, and internal data are generalized; the method and the numbers are real.*

## The setup

A generation system produced AI candidates that a human expert then reviewed Yes or No. The human review was the source of truth, and it was slow. Every prompt change to the generator meant waiting days to learn whether it helped or hurt, judged anecdotally against a handful of examples. That is a bad way to improve a prompt: you ship blind, you cherry-pick the wins, and you miss the regressions.

I built an evaluation harness so the team could measure quality in minutes instead of days, using an LLM as a stand-in judge calibrated against the human's real labels. The judge was never a gate on production. It was a fast, directional signal that let prompt changes be tested before a human ever saw them.

## Why an LLM-as-judge, and how to keep it trustworthy

An LLM judge is only useful if you know how much to trust it, so the harness is built around measuring agreement with the human, not assuming it.

- Each candidate gets two outputs: a binary verdict calibrated to the human Yes/No, and a set of structured sub-checks (rubric pass/fail, hallucination flags, grounding evidence). The verdict is the headline; the sub-checks are diagnostics that tell you *why* the judge ruled the way it did.
- I report a confusion matrix, Cohen's kappa (agreement corrected for chance), and a per-rule failure distribution. A raw accuracy number hides the thing you care about; kappa and the confusion matrix do not.
- The report includes a side-by-side disagreement table: judge verdict, human verdict, and both rationales. That table is where every next improvement comes from.

## The key methodology call: addressable vs not-addressable

The human rejected candidates for two very different kinds of reasons. Some were web-verifiable and therefore fair game for an LLM judge with search: a hallucinated fact, a stale job title, an event too old to count, dates that do not actually overlap. Others were internal pipeline and CRM constraints the judge could not possibly know from public information.

If you calibrate the judge against both kinds, it scores unfairly badly and the signal is useless. So I split the human's rationales into addressable and not-addressable, and calibrated only on the addressable subset. This one decision is what made the agreement numbers meaningful.

## The iteration loop

The harness exists to power a disciplined loop, and the discipline is the point:

1. **Observe.** Run the eval, group the disagreements by the human's stated reason, find the dominant cluster.
2. **Diagnose.** Trace that cluster to a specific rule in the prompt, by file and line. If you cannot point at a line, you are not done diagnosing. You are not allowed to blame "the model."
3. **Hypothesize.** Write down the exact prompt edit and the metric moves you predict, *before* rerunning. Falsifiable predictions you cannot rationalize away after the fact.
4. **A/B.** Pin the baseline, bump the prompt version (a content-addressed cache keyed by prompt version, model, and provider invalidates automatically), rerun, and diff against your predictions.
5. **Decide.** Ship, iterate, or revert based on whether the predictions held, not on vibes.

```mermaid
flowchart LR
  G[Generator prompt vN] --> C[Candidates]
  C --> H[Human Yes/No<br/>ground truth]
  C --> J[LLM judge<br/>verdict + sub-checks]
  H --> S{Split rationales}
  S -->|addressable| K[Calibrate: confusion matrix,<br/>Cohen's kappa, per-rule failures]
  S -->|not addressable| X[Excluded from calibration]
  J --> K
  K --> D[Disagreement table]
  D --> O[Observe: dominant cluster]
  O --> Dg[Diagnose: prompt rule, file:line]
  Dg --> Hy[Hypothesize: predicted metric moves]
  Hy --> AB[A/B: pin baseline, bump prompt version]
  AB --> Dec{Predictions held?}
  Dec -->|ship| G
  Dec -->|revert / iterate| Dg
```

One documented cycle: κ 0.20 → 0.37, false approvals 50% → 33%, recall held at 0.80.

## The result

In one documented cycle, the dominant failure was a cluster the human labeled as fabricated work-history connections. I traced it to a single rule in the generator prompt that treated a shared employer as sufficient evidence of a real connection, when the human required more. I wrote down five predicted metric moves, tightened that one rule, and reran.

Every one of the five predictions held in a single working session:

- Agreement (Cohen's kappa) rose from 0.20 to 0.37.
- The false-approval rate fell from 50 percent to 33 percent.
- Positive-class recall held at 0.80 (the tightening did not start throwing away good candidates).
- The targeted fabricated-connection cases flipped to correct rejections.
- The per-rule failure mass moved to the next defect, which told me what to chase next.

## What I take from it

The model is rarely the bottleneck; the measurement loop is. Calibrate the judge honestly, separate what the judge can know from what it cannot, write your predictions down before you run, and let the numbers (not the anecdotes) decide. Done that way, prompt iteration goes from a days-long guessing game to a tight, rigorous loop you can run several times in an afternoon.
