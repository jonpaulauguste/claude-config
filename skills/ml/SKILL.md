---
name: ml
description: How to build, evaluate and debug machine learning and predictive models, including data preparation, features, train/test splits, baselines, metrics, tuning and experiment logs. Use for any model training, prediction, backtest or "why is my model doing this" work. Not for maths problem sets.
---

# Machine learning

ML code can run without errors and still be wrong. The job is to find out whether a result is real.

Use the `coding` skill for general code quality.

## 1. Frame the problem

Before any modelling, state:

- What is predicted, and for which decision.
- When the prediction is made, and what is known at that moment.
- The metric, and why it matches the decision.
- The baseline to beat.

If I can't answer one of these, ask.

## 2. Check the data

- Count rows, and look at ranges, duplicates and missing values per period and group.
- Look for zeros or defaults that really mean "missing".
- Check that IDs mean the same thing across files and time. Verify row counts after every join.
- Check that labels like team or category were true at the time, not just true today.

## 3. Prevent leakage

- Every feature must be known at prediction time.
- Time-ordered data: train on the past, test on the future (walk-forward). Never shuffle.
- Grouped data (same person or item in many rows): keep each group on one side of the split, unless predicting that group's future.
- Fit scalers, encoders, imputers and priors on training data only.
- A surprisingly good score is a bug until shown otherwise.

## 4. Model

- Start with the baseline, then the simplest model that could beat it.
- Change one thing at a time.
- Set random seeds and record data and library versions.
- Explain what the model does in plain words.

## 5. Evaluate

- Report model and baseline side by side, on the same rows.
- Break results down by the groups that matter, not only the average.
- For probabilities, check calibration as well as accuracy.
- Say how uncertain the difference is. A gap within noise is not an improvement.
- Don't tune on the test set. Keep a final period or set untouched.
- Look at real predictions. Ones that seem obviously wrong usually point to a bug.

## 6. Debug

1. Check the data and the split before changing the model.
2. Inspect the worst errors and find what they share.
3. Fix the cause, and add a test that would have caught it.

## 7. Record

Log each experiment in the project's model log, or `docs/model-log.md` if there isn't one:

- Date, hypothesis and what changed.
- Results against the baseline.
- What was learned, including failures.
- Next step.

## 8. Report

- The result, the baseline and how sure we are.
- What wasn't checked.
- One ML idea worth learning from this work, explained simply.
