# brute-truth

**本质就是利用大模型算力优势，消除理性与感性的模糊地带，达到绝对客观与理性。**

英文口号：**Burn compute, not intuition.** 烧掉算力，不烧直觉。

`ponytail` 阻止智能体过度建造。`grill-me` 在动手前把计划问穿。`brute-truth` 阻止智能体少证明。

[English README](README.md) · [中文 Skill](skills/brute-truth/SKILL.zh-CN.md) · [English Skill](skills/brute-truth/SKILL.md) · [AGENTS.md](AGENTS.md)

---

智能体会跳过看起来麻烦的路径。它会把猜测写成测试。它会排除自己不想实现的方案。`brute-truth` 把模型算力花在直觉想跳过的工作上，直到每个候选要么被证明、要么被证伪、要么被老实标成待定。

作者：尼卡 / QtePP。

## 闭环

```mermaid
flowchart TD
  A[锚定目标、硬约束、验收标准] --> B[列全候选方案]
  B --> C[嫌麻烦清单]
  C --> D[证伪契约]
  D --> E{能否直接检验?}
  E -->|是| F[隔离端到端证据]
  E -->|否| G[递归拆解]
  G --> F
  F --> H[证据判定]
  H --> I{新候选、排除理由或隐含状态?}
  I -->|是| B
  I -->|否| J[择优、复验、交付]
```

1. **列全候选**，标出首选。
2. **嫌麻烦清单** — 单列你嫌麻烦、想跳过、认为不该做或做不到的每一项。
3. **证伪契约** — 每个排除项写明理由、什么结果能推翻该理由、以及怎样验证。
4. **隔离端到端 / 递归拆解** — 先尽力做成；该编译就实际编译；从入口跑到最终输出；无法直接检验的立刻拆开。
5. **证据判定** — `pass`、`fail`、`infeasible`、`pending` 或 `untested`。推测永远不是判定。

## 默认智能体 vs `brute-truth`

下表只描述机制与可观察行为。不报告基准百分比、star 数或实验数字。

| 时刻 | 默认智能体 | `brute-truth` |
| --- | --- | --- |
| 第一个看起来可行的想法 | 直接实现，并叙述把握 | 列全候选，标出首选，把首选当作假设 |
| 看起来麻烦的工作 | 悄悄丢掉「太难」「没必要」「做不到」 | 写入嫌麻烦清单，并在采信首选前完成验证 |
| 想排除某个方案 | 「明显不对」就够了 | 必须写明排除理由、证伪条件、验证方法 |
| 「应该能跑」 | 凭推理报成功 | 从入口跑到最终输出；没跑的保持 `untested` |
| 编译 | 可能声称构建会成功 | 凡需编译就实际编译 |
| 画面或交互 | 描述预期界面 | 用截图、录屏或操作轨迹核对 |
| 大到无法直接检验的问题 | 凭直觉作答 | 拆开，派子智能体独立验证，递归到每个分支都能直接检验 |
| 证据冲突 | 选更好听的说法 | 追查并复测 |
| 第一次失败 | 可能宣布方案不可行 | 先排查实现和环境，再重跑 |
| 交付 | 尝试过什么的摘要 | 逐项结论、原始证据、复现步骤、剩余风险 |

## 深度

| 深度 | 何时 | 做什么 |
| --- | --- | --- |
| `standard` | 非平凡工作的默认档 | 完整候选清单、嫌麻烦清单、排除项证伪、对能改变结论的事项做隔离端到端验证 |
| `exhaustive` | 高风险、架构，或用户明确要求 | 每个候选、嫌麻烦清单每一项、每处隐含分支，递归拆到可直接检验的叶子 |
| 跳过 | 琐碎错别字以及同样廉价、失败模式显而易见的改动 | 一行说明后做小修复。不为一个逗号烧掉整套协议 |

## 安装

安装前先读 skill。它会要求智能体跑命令、做编译、留证据。

### skills CLI

```bash
npx skills add QtePP/brute-truth --skill brute-truth
```

### Codex

把精简规则放到项目根目录：

```bash
curl -fsSL https://raw.githubusercontent.com/QtePP/brute-truth/main/AGENTS.md -o AGENTS.md
```

或安装 skill 目录：

```bash
npx skills add QtePP/brute-truth --skill brute-truth -a codex
```

Codex 也会读取 `.agents/skills/brute-truth/SKILL.md`。

### Claude Code

```bash
npx skills add QtePP/brute-truth --skill brute-truth -a claude-code
```

手动安装：

```bash
mkdir -p .claude/skills
git clone https://github.com/QtePP/brute-truth.git /tmp/brute-truth
cp -R /tmp/brute-truth/skills/brute-truth .claude/skills/brute-truth
```

全局使用：把同一目录复制到 `~/.claude/skills/brute-truth`。

### Cursor

```bash
npx skills add QtePP/brute-truth --skill brute-truth -a cursor
```

手动安装：把 `skills/brute-truth/` 复制到 `.cursor/skills/brute-truth/` 或 `.agents/skills/brute-truth/`。也可以把 [AGENTS.md](AGENTS.md) 放到项目根目录，作为始终生效的规则。

### Grok Bot

项目级 skill（Grok Build 终端）：

```bash
mkdir -p .grok/skills
git clone https://github.com/QtePP/brute-truth.git /tmp/brute-truth
cp -R /tmp/brute-truth/skills/brute-truth .grok/skills/brute-truth
```

Agents Window / 通用布局：把同一目录复制到 `.agents/skills/brute-truth/` 或 `.cursor/skills/brute-truth/`。用 `/brute-truth` 调用，或把 [skills/brute-truth/SKILL.zh-CN.md](skills/brute-truth/SKILL.zh-CN.md) 贴进对话，并要求按该文件执行。始终生效的精简规则：把 [AGENTS.md](AGENTS.md) 复制进项目。

## 智能体必须交付

- 目标、硬约束、验收标准
- 标出首选的候选清单
- 嫌麻烦清单
- 每个排除项的证伪契约
- 带证据位置与复现步骤的逐项结论
- 对选定方案的最终端到端复验
- 剩余风险与每一项待定

跑到一半停下，报告必须写明停在哪一步。证据不够，该项保持待定。

## 作者原文（可直接复制）

```
以我的目标、硬约束和验收标准为准。每个阶段动手前，列全候选方案，标出首选，单列你嫌麻烦、想跳过、认为不该做或做不到的每一项。从默认值、边界、异常、并发、时序和恢复路径反查遗漏的状态与分支。直觉只能用来提出假设，不能据此排除方案。对每个想排除的方案，写明排除理由、什么结果能推翻这个理由，以及怎样验证。先尽力把它做成。在授权范围内隔离试验，逐项实现，凡需编译就实际编译。每项都要从入口到最终输出跑一遍完整流程。按同一标准验收，保留复现步骤和原始证据。没跑完就写明停在哪一步，不得把推测写成实测。涉及画面或交互时，结合截图、录屏或操作轨迹核对实际表现。遇到无法直接检验的关键问题，立即拆成更小的问题，派子智能体独立验证。子智能体沿用这条规则，递归到每个分支都能直接检验为止。每层只传必要上下文，只回传结论、证据位置、复现步骤和未决项。无法派发时，分开记录，逐项验证。关键结论经独立复核后再采信，证据冲突就追查并复测。失败时先排查实现和环境，修正后重跑。只有证据表明在给定约束下无法达标，才能判为不可行。可行却不采用，须结合我的目标和实测差异说明取舍。反例成立就撤回原判断。证据不足或执行受阻时，标为待定，记录已做的尝试和缺失条件，继续不受影响的工作。所有待排除项验证完毕后，才按同一流程实测首选及其余方案。任何阶段一旦发现新的候选方案、排除理由或隐含状态，先补列并验证，再继续受影响的工作。最后按我的目标择优，完成端到端复验后交付成果，附上逐项结论、证据和剩余风险。本质就是利用大模型算力优势，消除理性与感性的模糊地带，达到绝对客观。
```

## 文件

| 路径 | 作用 |
| --- | --- |
| [skills/brute-truth/SKILL.md](skills/brute-truth/SKILL.md) | 英文协议，可加载的 Agent Skill |
| [skills/brute-truth/SKILL.zh-CN.md](skills/brute-truth/SKILL.zh-CN.md) | 中文协议，含作者原文 |
| [AGENTS.md](AGENTS.md) | 给 Codex、Claude Code、Cursor、Grok Bot 的精简常驻规则 |
| [README.md](README.md) | 英文说明 |
| [LICENSE](LICENSE) | MIT |

## 许可

[MIT](LICENSE) © 2026 QtePP
