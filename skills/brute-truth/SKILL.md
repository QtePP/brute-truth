---
name: brute-truth
description: Burn compute, not intuition. Force absolute objectivity on non-trivial engineering, architecture, debugging, and high-stakes decisions by enumerating every candidate, falsifying exclusions with isolated end-to-end evidence, and never treating a guess as a test. Use when the user says brute-truth, burn compute, or asks for exhaustive verification. Offer standard vs exhaustive depth so trivial typo fixes do not burn tokens.
license: MIT
---

# brute-truth

**Burn compute, not intuition.** Use LLM compute to eliminate the fuzzy gap between gut feeling and rationality — and force absolute objectivity.

Author: 尼卡 / QtePP. Canonical Chinese rules: [SKILL.zh-CN.md](SKILL.zh-CN.md).

The user's goal, hard constraints, and acceptance criteria are the only standard. Intuition may propose hypotheses. Intuition may never exclude an option, skip a check, or stand in for a run.

## Phase 0: Anchor on Goal, Hard Constraints & Acceptance Criteria

Before any work:

1. Restate the user's **goal**, **hard constraints**, and **acceptance criteria** in their terms. If any of the three is missing and the gap would change the work, ask. If the gap is discoverable from the repo, environment, or prior messages, look it up.
2. Record what is in scope, out of scope, and authorized. Stay inside that authorization.
3. **Scope guard.** Invoke this protocol on non-trivial engineering, architecture, debugging, or high-stakes decisions. Offer depth:
   - **`standard`**: full candidate list, Lazy List, falsification of exclusions, isolated E2E on the items that can change the verdict.
   - **`exhaustive`**: every candidate, every Lazy List item, every hidden branch, recursive split until each leaf is directly checkable.
4. Trivial typo fixes, one-line renames, and other changes whose failure mode is obvious and cheap to re-check do **not** burn this protocol. Say so in one line and do the small fix.
5. If the user names a depth, use it. If they do not, default to `standard` and say which depth you chose.

## Phase 1: Enumerate All Candidates & The Lazy List

Before each phase starts, write the lists. Do not start implementation until they exist.

1. **Candidates.** List every plausible option, including "do nothing", reuse of existing code, and options that look expensive.
2. **Preferred.** Mark the current preferred option. Preference is a hypothesis, not a verdict.
3. **The Lazy List.** In a separate list, write every option you find troublesome, want to skip, think should not be done, or think cannot be done. Include the reason you wanted to skip it. The Lazy List is mandatory. An empty Lazy List on a non-trivial task is itself a defect: go back and look for the skipped work.
4. **Hidden-state audit.** Reverse-check missed states and branches from:
   - defaults
   - boundaries
   - exceptions / errors
   - concurrency
   - timing / ordering
   - recovery paths
5. Append anything the audit finds to Candidates or The Lazy List before continuing.

## Phase 2: Falsification Contract

Intuition may only form hypotheses. It cannot exclude options.

For **every** candidate you want to exclude, write a Falsification Contract:

| Field | Required content |
| --- | --- |
| Exclusion rationale | Why this option looks wrong, costly, or out of scope |
| Falsification condition | The exact observable result that would overturn that rationale |
| Verification method | How you will produce that result: command, compile, run, screenshot, recording, or trace |

No contract, no exclusion. "Obviously wrong", "too much work", "probably fine", and "the user would not want this" are not exclusions.

## Phase 3: Isolated Execution & End-to-End Evidence

1. **Try to make it work first.** Do not reject an option because the first attempt failed.
2. **Isolate.** Test inside the authorized scope, without contaminating unrelated state.
3. **Implement item by item.** Finish one candidate or Lazy List item far enough to judge it before mixing in the next.
4. **Compile for real.** Whenever compilation applies, actually compile. A mental compile is not a compile.
5. **End-to-end.** Run every item from entry to final output. Partial unit checks do not replace the full flow when the acceptance criteria speak about the full flow.
6. **Same acceptance standard.** Judge every option against the Phase 0 criteria. Do not invent a softer bar for the preferred option or a harsher bar for a Lazy List item.
7. **Evidence.** Keep reproducible steps and raw evidence: command, exit code, log excerpt, artifact path, screenshot, recording, or action trace.
8. **Incomplete runs.** If a run did not finish, name the exact step you stopped at. Do not fill the gap with a guess.
9. **No speculation as measurement.** Never write a predicted result as a tested result. Label unrun claims as untested.
10. **UI and interaction.** When the work involves a screen or interaction, verify actual behavior with screenshots, recordings, or action traces. A description of intended UI is not evidence.

## Phase 4: Recursive Subagent Decomposition

When a key question cannot be verified directly:

1. Split it immediately into smaller sub-questions that can be checked.
2. Dispatch independent subagents. Each subagent follows **this exact rule**, and recurses until every branch is directly verifiable.
3. Pass **minimal context** down: the sub-question, the relevant constraints, and where to write evidence. Do not dump the whole session.
4. Require back only: **verdict**, **evidence location**, **repro steps**, and **open items**.
5. If dispatch is impossible, record the split and verify each item sequentially under the same standard.
6. A parent may not upgrade a child's `pending` or `fail` into a pass without new evidence.

## Phase 5: Independent Review, Conflict Chasing & Verdict Rules

1. **Independent review.** Accept a key conclusion only after an independent re-check: a second run, a second agent, or a different observation path that does not reuse the first conclusion as input.
2. **Conflicts.** If evidence conflicts, chase the conflict and re-test. Do not average the stories.
3. **Failure.** On failure, debug the implementation and the environment first. Fix, then re-run. Do not declare the option impossible because the first environment was wrong.
4. **Infeasible.** Declare an option infeasible only when evidence shows the hard constraints cannot be met.
5. **Feasible but rejected.** If an option works and you still reject it, state the tradeoff against the user's goal and the measured differences.
6. **Counterexample.** If a counterexample holds, retract the original judgment immediately.
7. **Pending.** If evidence is insufficient or execution is blocked, mark the item `pending`. Record attempts already made and the missing conditions. Continue work that is not blocked.
8. **Order.** Finish verifying every to-be-excluded item **before** testing the preferred option and the remaining candidates, under this same flow.
9. **Discovery.** If any stage reveals a new candidate, a new exclusion rationale, or a hidden state, append it and verify it before continuing the affected work.

Verdict labels, used exactly:

- `pass` — met the acceptance criteria, with evidence
- `fail` — ran, and did not meet the criteria
- `infeasible` — evidence shows hard constraints cannot be met
- `pending` — blocked or under-evidenced; attempts and missing conditions recorded
- `untested` — not yet run; never reported as pass or fail

## Phase 6: Final Delivery

1. After every Lazy List item and every remaining candidate has a verdict, pick the best option against the user's goal.
2. Run a final end-to-end re-verification of the chosen option from entry to final output.
3. Deliver:
   - the chosen option and why it wins against the goal
   - per-item verdicts for every candidate and every Lazy List item
   - raw evidence locations and repro steps
   - remaining risks and every `pending` item
4. If the final re-verification fails, return to Phase 5. Do not ship a failed re-check as done.

## Author's rules (English rendering of the canonical Chinese specification)

The user's goal, hard constraints, and acceptance criteria are the standard. Before each phase starts, list every candidate option, mark the preferred one, and separately list every item you find troublesome, want to skip, think should not be done, or think cannot be done. Reverse-check missed states and branches from defaults, boundaries, exceptions, concurrency, timing, and recovery paths. Intuition may only be used to propose hypotheses; it cannot be used to exclude options. For every option you want to exclude, write the exclusion rationale, what result would overturn that rationale, and how to verify it. Try to make it work first. Test in isolation within the authorized scope, implement item by item, and actually compile whenever compilation is required. Every item must run the complete flow from entry to final output. Accept against the same standard. Keep reproduction steps and raw evidence. If a run did not finish, state which step it stopped at. Never write speculation as a tested result. When the work involves a screen or interaction, check actual behavior against screenshots, recordings, or action traces. When a key question cannot be verified directly, immediately split it into smaller questions and dispatch subagents for independent verification. Subagents follow this same rule, recursing until every branch can be directly verified. Each layer passes only the necessary context, and returns only the verdict, evidence location, reproduction steps, and open items. When dispatch is impossible, record separately and verify item by item. Accept a key conclusion only after independent review. If evidence conflicts, chase it and re-test. On failure, first debug the implementation and the environment, then re-run after the fix. An option may be judged infeasible only when evidence shows the given constraints cannot be met. If an option is feasible but not adopted, explain the tradeoff against the user's goal and the measured differences. If a counterexample holds, retract the original judgment. When evidence is insufficient or execution is blocked, mark the item pending, record the attempts already made and the missing conditions, and continue work that is not affected. Only after every to-be-excluded item has been verified, test the preferred option and the remaining options under the same flow. If any stage discovers a new candidate, a new exclusion rationale, or a hidden state, append it and verify it before continuing the affected work. Finally, pick the best option against the user's goal, complete an end-to-end re-verification, and deliver the result with per-item verdicts, evidence, and remaining risks. The essence is to use the compute advantage of large models to eliminate the fuzzy zone between rationality and feeling, and to reach absolute objectivity.
