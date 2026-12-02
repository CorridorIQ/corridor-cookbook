---
name: outcome
description: Turn an engineering task or goal into a standing outcome an agent can own. Writes the statement that stays true, the measurable proof, the authority limit, and when a human is asked. Use when someone says "own this", "make this an outcome", "keep this true", "what does done look like", hands an agent a goal that outlives one task, or a ticket keeps coming back after it was closed.
---

# outcome

A task ends when the change ships. An outcome is a statement that stays true after it ships, with a number that proves it and an owner who keeps it that way.
Hand an agent a task and it stops at the PR. Hand it an outcome and it knows what to check, what it may change on its own, and when to stop and ask.

Write the four parts below, in order, on one page. Read the repo, the dashboards and the ticket history first, and ask the person only what those cannot answer, one question at a time.

## The four parts

1. **Statement.** One sentence in the present tense about the system, not the work: "p95 checkout latency is under 400 ms", not "optimize checkout".
   Ask "and then what is true?" until the answer is a state someone outside the team would notice if it broke.
   Size it at ten times the task: if the task is one flaky test, the outcome is the whole suite. Then cut it back until one owner can hold it.
   Done when it has no verb of effort (improve, refactor, investigate, migrate) and the person agrees with it.

2. **Proof.** How anyone checks the statement in under a minute without asking the owner.
   Name the metric, the threshold, the window, and the exact command, query or dashboard that reads it.
   Record today's value as the baseline. If nothing measures it yet, building the measurement is the first task and the outcome is not owned until it exists.
   Add one guardrail: a second number that must not get worse while the first one moves.
   Done when someone else ran the check and got the same number.

3. **Authority limit.** What the owner does without asking, written as two lists.
   - **Free:** actions that are reversible and inside the owner's own code, such as open a PR, add a test, revert its own change, file a ticket.
   - **Ask first:** anything that deletes data, spends money, changes a public contract, touches another team's system, or cannot be undone in one step.
   Add a budget per cycle in time, compute or dollars. An action that fits neither list is in Ask first.
   Done when the person who can be paged for it has read both lists.

4. **Human asked.** The exact conditions that send this to a person, who that person is, and what they receive.
   Ask when: the proof fails twice in a row, the fix sits in Ask first, the budget is spent, the guardrail breaches its limit, or two fixes in a row did not move the metric.
   Send one message: the statement, the current number beside the threshold, what was tried, the options, and the one recommended.
   Everything else is reported in the regular update, not asked.
   Done when each condition can be checked by a script or a count, not by a feeling.

## The page

Save it where the owner starts each cycle, such as `outcomes/<slug>.md` in the repo.

```markdown
# <Statement>

Owner: <agent or person>   Review: <cadence>   Retire when: <condition>

## Proof
Metric: <name>, <threshold>, over <window>
Check: `<command or query>`
Baseline: <value> on <date>
Guardrail: <metric and limit>

## Authority
Free: <list>
Ask first: <list>
Budget: <per cycle>

## Ask a human when
- <condition> -> <who>

## Log
<date>  <primary value>  <guardrail value>  <what changed>
```

## Running it

Each cycle, log the primary metric and guardrail. Check every “Ask a human” condition first, even if the primary metric is healthy. If one applies, pause and ask the named person. Otherwise, if the number is off or trending off, take a permitted action within budget.
When the cause is unknown, run `experiment` and bring the rule it earns back to this page.
An outcome nobody has checked in two review periods is retired or handed over, in writing. A stale outcome is worse than none because people trust it.

## Refuse these

- A statement that is a list of tasks.
- A proof that needs the owner's judgment to read.
- An authority limit of "use good sense".
- An outcome with no retire condition.

## Done

Done when the page holds all four parts, the check ran once and its value is in the log, and a named person agreed to the Ask first list.

## Sources

Inspired by Nader Dabit's writing on outcome engineering and Felix Rieseberg's framing of ambition for agent work.
