# brute-truth

**Burn compute, not intuition.**

`ponytail` stops AI agents from over-building. `brute-truth` stops them from under-proving.

[中文说明](README.zh-CN.md) · [中文 Skill](skills/brute-truth/SKILL.zh-CN.md) · [English Skill](skills/brute-truth/SKILL.md) · [AGENTS.md](AGENTS.md)

---

Agents skip the path that looks annoying. They call a guess a test. They exclude the option they did not want to implement. `brute-truth` spends model compute on the work intuition wants to skip, until every candidate is either proven, disproven, or honestly marked `pending`.

The author's thesis, 尼卡 / QtePP:

> 本质就是利用大模型算力优势，消除理性与感性的模糊地带，达到绝对客观与理性。

In English: use LLM compute to eliminate the fuzzy gap between gut feeling and rationality — and force absolute objectivity.

## The loop

```mermaid
flowchart TD
  A[Anchor goal, constraints, acceptance] --> B[Enumerate all candidates]
  B --> C[The Lazy List]
  C --> D[Falsification Contract]
  D --> E{Directly verifiable?}
  E -->|Yes| F[Isolated E2E evidence]
  E -->|No| G[Recursive split]
  G --> F
  F --> H[Evidence verdict]
  H --> I{New candidate, exclusion, or hidden state?}
  I -->|Yes| B
  I -->|No| J[Pick best, re-verify, deliver]
```

1. **Enumerate** every candidate. Mark the preferred option.
2. **The Lazy List** — separately list every option you find troublesome, want to skip, think should not be done, or think cannot be done.
3. **Falsification Contract** — for each exclusion: rationale, the result that would overturn it, and how to verify.
4. **Isolated E2E / Recursive Split** — try to make it work; compile for real; run entry to final output; split what cannot be checked directly.
5. **Evidence Verdict** — `pass`, `fail`, `infeasible`, `pending`, or `untested`. Speculation is never a verdict.

## Default agent vs `brute-truth`

This table describes mechanism and observable behavior. It does not report benchmarks, star counts, or experiment numbers.

| Moment | Default agent | `brute-truth` |
| --- | --- | --- |
| First plausible idea | Implements it and narrates confidence | Lists every candidate, marks a preferred option, and treats preference as a hypothesis |
| Work that looks annoying | Silently drops "too hard", "unnecessary", or "can't be done" | Writes those items on The Lazy List and must verify them before trusting the preferred path |
| Wanting to exclude an option | "Obviously wrong" is enough | Must state rationale, falsification condition, and verification method |
| "It should work" | Reports success from reasoning | Runs entry to final output; unrun claims stay `untested` |
| Compilation | May claim a build would succeed | Actually compiles whenever compilation applies |
| UI or interaction | Describes the intended screen | Checks screenshots, recordings, or action traces |
| A question too large to check | Answers from intuition | Splits it, dispatches independent subagents, recurses until each branch is directly checkable |
| Conflicting evidence | Picks the nicer story | Chases the conflict and re-tests |
| First failure | May declare the option impossible | Debugs implementation and environment, then re-runs |
| Delivery | Summary of what was attempted | Per-item verdicts, raw evidence, repro steps, remaining risks |

## Depth

| Depth | When | What runs |
| --- | --- | --- |
| `standard` | Default for non-trivial work | Full candidate list, Lazy List, falsification of exclusions, isolated E2E on items that can change the verdict |
| `exhaustive` | High-stakes, architecture, or when the user asks | Every candidate, every Lazy List item, every hidden branch, recursive split to directly checkable leaves |
| skip | Trivial typo fixes and equally cheap, obvious edits | One-line note, then the small fix. Do not burn the protocol on a comma. |

## Install

Read the skill before you install it. It tells an agent to run commands, compile, and keep evidence.

### skills CLI

```bash
npx skills add QtePP/brute-truth --skill brute-truth
```

### Codex

Copy the compact rules file into the project root:

```bash
curl -fsSL https://raw.githubusercontent.com/QtePP/brute-truth/main/AGENTS.md -o AGENTS.md
```

Or install the skill folder:

```bash
npx skills add QtePP/brute-truth --skill brute-truth -a codex
```

Codex also reads project skills from `.agents/skills/brute-truth/SKILL.md`.

### Claude Code

```bash
npx skills add QtePP/brute-truth --skill brute-truth -a claude-code
```

Manual:

```bash
mkdir -p .claude/skills
git clone https://github.com/QtePP/brute-truth.git /tmp/brute-truth
cp -R /tmp/brute-truth/skills/brute-truth .claude/skills/brute-truth
```

User-wide: copy the same folder to `~/.claude/skills/brute-truth`.

### Cursor

```bash
npx skills add QtePP/brute-truth --skill brute-truth -a cursor
```

Manual: copy `skills/brute-truth/` to `.cursor/skills/brute-truth/` or `.agents/skills/brute-truth/`. You can also drop [AGENTS.md](AGENTS.md) in the project root for always-on rules.

### Grok Bot

Project skill (Grok Build terminal):

```bash
mkdir -p .grok/skills
git clone https://github.com/QtePP/brute-truth.git /tmp/brute-truth
cp -R /tmp/brute-truth/skills/brute-truth .grok/skills/brute-truth
```

Agents Window / shared layout: copy the same folder to `.agents/skills/brute-truth/` or `.cursor/skills/brute-truth/`. Invoke with `/brute-truth`, or paste [skills/brute-truth/SKILL.md](skills/brute-truth/SKILL.md) into the chat and tell the bot to follow it for the task. Compact always-on rules: copy [AGENTS.md](AGENTS.md) into the project.

## What the agent must deliver

- Goal, hard constraints, acceptance criteria
- Candidate list with the preferred option marked
- The Lazy List
- A Falsification Contract for every exclusion
- Per-item verdicts with evidence locations and repro steps
- Final E2E re-verification of the chosen option
- Remaining risks and every `pending` item

If a run stopped early, the report names the exact step. If evidence is missing, the item stays `pending`.

## Files

| Path | Role |
| --- | --- |
| [skills/brute-truth/SKILL.md](skills/brute-truth/SKILL.md) | English protocol, loadable Agent Skill |
| [skills/brute-truth/SKILL.zh-CN.md](skills/brute-truth/SKILL.zh-CN.md) | Chinese protocol, including the author's verbatim rules |
| [AGENTS.md](AGENTS.md) | Compact always-on rules for Codex, Claude Code, Cursor, Grok Bot |
| [README.zh-CN.md](README.zh-CN.md) | Chinese documentation |
| [LICENSE](LICENSE) | MIT |

## License

[MIT](LICENSE) © 2026 QtePP
