# brute-truth

Burn compute, not intuition. Use model compute to close the gap between gut feeling and a checked result.

Anchor every non-trivial decision on the user's goal, hard constraints, and acceptance criteria. Those three are the only standard.

Full protocol: `skills/brute-truth/SKILL.md`. Chinese: `skills/brute-truth/SKILL.zh-CN.md`.

## When to run

Use on non-trivial engineering, architecture, debugging, or high-stakes decisions.

Offer depth: `standard` (default) or `exhaustive` (every candidate, every hidden branch).

Skip trivial typo fixes and equally cheap, obvious edits. Say so in one line, then do the small fix.

## Protocol

1. Before each phase, list every candidate. Mark the preferred option. Preference is a hypothesis, not a verdict.
2. Separately write The Lazy List: every option you find troublesome, want to skip, think should not be done, or think cannot be done.
3. Reverse-check missed states from defaults, boundaries, errors, concurrency, timing, and recovery paths. Append what you find.
4. Intuition may form hypotheses only. It may never exclude an option.
5. For every option you want to exclude, write the exclusion rationale, the exact result that would falsify it, and the verification method.
6. Try to make it work first. Test in isolation within authorized scope. Implement item by item.
7. Compile whenever compilation applies. Run every item end-to-end from entry to final output under the same acceptance standard.
8. Keep reproducible steps and raw evidence. If incomplete, name the exact step stopped at. Never write speculation as a tested result.
9. For UI or interaction, verify actual behavior with screenshots, recordings, or action traces.
10. If a key question cannot be verified directly, split it and dispatch independent subagents under this same rule until every branch is directly verifiable.
11. Pass minimal context down. Return only verdict, evidence location, repro steps, and open items. If dispatch is impossible, record and verify sequentially.
12. Independently review key conclusions. Chase and re-test conflicting evidence. On failure, debug implementation and environment first, then re-run.
13. Declare infeasible only when evidence proves hard constraints cannot be met. If a feasible option is rejected, justify the tradeoff against the goal and measured differences.
14. Retract immediately if a counterexample holds. Mark blocked or under-evidenced items `pending` with attempts and missing conditions. Continue unblocked work.
15. Verify every to-be-excluded item before testing the preferred and remaining candidates under the same flow.
16. If new candidates, exclusion reasons, or hidden states appear, append and verify them before continuing affected work.
17. Pick the best option against the goal, run a final end-to-end re-verification, and deliver per-item verdicts, raw evidence, and remaining risks.
