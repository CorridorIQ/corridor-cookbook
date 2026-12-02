---
name: experiment
description: Structure a fast, falsifiable engineering experiment. Writes the hypothesis, the smallest test, the metric and its kill line, the result, and the rule learned. Use when someone says "let's try", "spike this", "would this be faster", "is it worth migrating", "test this idea", debates an approach without data, or an outcome's number is off and the cause is unknown.
---

# experiment

An experiment is the cheapest way to stop arguing. It is worth running only if a result could change what you do next.
Write the first three parts before touching any code, so the result cannot bend the question. Keep the whole record to one page.

## The five parts

1. **Hypothesis.** One sentence: "If we <change>, then <metric> moves from <baseline> to <target>, because <mechanism>."
   The mechanism matters most. A result with no stated cause teaches nothing you can reuse.
   Write the decision beside it: what you do if it holds, and what you do if it fails. If both answers are the same, do not run it.
   Done when someone could prove it wrong with one number.

2. **Smallest test.** The least work that could falsify the hypothesis.
   Change one variable. Use one endpoint, one table, one service, a sample of real data, or a branch that never merges.
   Set a time box, an hour to a day, and write it down. Stop when it expires; do not extend it to get a number.
   Prefer a test that can fail in minutes over a build that can only succeed in weeks.
   Done when the test fits the box and leaves nothing behind in production.

3. **Metric.** One number, how it is read, and the lines drawn before the run.
   - **Baseline:** measured now, with the same command the run will use. Run it three times to learn the noise.
   - **Pass line:** the improvement needed to adopt the change, provided the guardrail holds.
   - **Kill line:** the value at which you drop it. Between the two is "inconclusive", and that is a legal result.
   - **Guardrail:** a limit on errors, memory or cost. A breach fails the test even if the primary metric passes. An unmeasured guardrail cannot support adoption.
   A difference smaller than the noise is no difference.
   Done when the lines are written and dated before testing the change.

4. **Result.** Record the primary metric and guardrail beside their limits, then give the verdict: held, failed, or inconclusive.
   If the box expires before a measurement, write “not measured” for the missing value and record where the test stopped. A timeout alone is inconclusive, not evidence for or against the change.
   Keep the raw output, the commit and the command so anyone can rerun it.
   Record what surprised you, even when the hypothesis held.
   Do not move the lines, swap the metric or extend the box after seeing the number. If the question changed, that is a new experiment.
   A failed hypothesis is a full result. Report it as plainly as a win.

5. **Rule learned.** One sentence that changes a future decision, in the form "When <situation>, do <action>, because <evidence>."
   Write the general rule, not the story: "Batch writes over 500 rows; single inserts cost 8x in this ORM", not "the import was slow".
   If no rule comes out, say so and write none.
   Put the rule where the next person will meet it: the repo's agent rules, the outcome page, or `learnings.md` through `learn`.

## The record

Save it as `experiments/<date>-<slug>.md`.

```markdown
# <Hypothesis>

Decision: if held, <action>. If failed, <action>.
Time box: <duration>   Started: <date>

## Test
<what changes, on what, and how to run it>

## Metric
Read with: `<command>`
Baseline: <value> (noise: <range>)
Pass: <value>   Kill: <value>   Guardrail: <metric and limit>

## Result
Primary: <value or not measured>   Guardrail: <value or not measured>
Verdict: held | failed | inconclusive
Evidence: <commit and output, or last completed step on timeout>
Surprise: <one line>

## Rule
When <situation>, do <action>, because <evidence>.
```

## Keep it fast

- One experiment answers one question. A second question gets a second page.
- Run cheap experiments in parallel when they do not share a variable.
- If runs are repeatedly inconclusive, check whether noise hides the effect or the test does not fit the time box.
- Delete the spike code when the record is written. The record is the output.

## Done

Done when the record holds a dated hypothesis and lines written before the run, a result with its evidence, and either one rule in the place it will be read or a plain statement that there was none.

## Sources

Inspired by Nader Dabit's writing on outcome engineering and Felix Rieseberg's framing of ambition for agent work.
