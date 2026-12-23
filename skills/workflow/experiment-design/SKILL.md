---
name: experiment-design
description: "Set up an experiment, trial, spike or A/B comparison before running it: write the question and the result that would change the decision, run it, then record what happened, including a failure. Use when you're about to try something to find out whether it works, or to register an experiment. To judge numbers you already have, use benchmark-readiness-review."
tags:
  - experiment
  - evidence
---

# Experiment design

Once you've seen a result, almost any rule can be made to fit it. So the rule
goes into the record first, and the first measurement comes after.

## 1. Write the record before the first run

Create the file where the project keeps its experiments; ask
`documentation-hygiene` when it has no place for them. Look at the code and the
measuring tool as much as you need, but don't measure either side yet, the
baseline included.

```markdown
# Does the candidate parser reject fewer valid files?

**Status:** registered 2026-05-04, before any run. Exploratory.

- **Decision:** switch the importer to the candidate, or keep the current one.
- **Rule:** switch if it rejects at least 5 fewer of the 200 sample files and
  accepts none of the 30 broken ones. Anything else keeps the current parser.
- **Method:** `node compare.mjs`, once per parser, at commit 1a2b3c4.
- **Already known:** the candidate passed its own unit tests. No sample file
  has been run through it.
```

- **The rule names a number, a direction and what each outcome leads to,**
  including the unclear one. Set it by what would justify the cost of the
  change, not by what you expect to see. If the owner should choose it and
  can't be asked, choose one, say why and mark it as yours.
- **Already known** lists anything seen that could have shaped the rule. A
  rule written after a run is still useful when it says so.

This much is enough for an internal probe.

## 2. Run it as written

Keep the rule and the sample as they are. When something forces a change, add a
dated line saying what changed, why, and which results you had seen. A new
question suggested by the data is a new experiment.

## 3. Record what happened

Add the result under the record without editing what was registered:

- **Result:** the numbers for every side, the number of runs, and the commit.
- **Verdict:** `met`, `not met` or `inconclusive`, by the rule as written.
  A failure gets the same detail as a success: it stops the next person from
  repeating the work.
- **Limits:** what the run doesn't show, such as other inputs, machines or
  models.

Then tell whoever decides, and update the decision the experiment fed.

## Before a public claim or a choice that's hard to undo

An exploratory record isn't enough. Label the record **registered** and also:

- commit it, with the scripts, prompts and sample, before the first run, so the
  history shows the order;
- disclose every earlier run, exclusion and change;
- have someone else rerun it from the commit alone;
- check the exact wording of the claim with `benchmark-readiness-review`.
