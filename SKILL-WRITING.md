# How To Write Good Skills

这份文档整理了最初关于 skill 编写的总结，作为后续编写和评审 skills 的固定参考。

## Core Idea

写好一个 agent skill，核心不是把流程记下来，而是把模型平时不一定会主动想到、但专家会稳定使用的判断和套路写清楚。

公式可以简单记成：

$$
好\ Skill = 专家增量知识 - 模型本来就知道的常识
$$

如果一个 skill 主要在解释基础概念、通用最佳实践，或者显而易见的操作步骤，那它的价值通常不高。真正有价值的是触发条件、决策树、失败信号、反模式、边界条件和验证方法。

## How To Write

1. 先写触发条件，再写流程。
`description` 首先要回答“什么时候该用它”，而不是“它里面做了什么”。

2. 不要在 `description` 里概括完整 workflow。
如果描述把流程说得太细，模型可能只看描述，不再认真读正文。

3. 正文只保留专家增量知识。
多写判断、信号、fallback、验证和常见误判，少写显而易见的机械步骤。

4. 明确写出不要做什么。
高质量 skill 往往不是多教几步，而是明确指出哪些做法是错的，以及为什么错。

5. 让结构可扫读。
常见结构足够好用：Overview、When to Use、When Not to Use、Workflow、Error Handling、Common Mistakes、Example。

6. 用可执行的语言。
尽量写成明确动作、明确输入、明确停止条件，而不是抽象原则堆砌。

7. 做检索优化。
把用户可能会说的话、相关命令、典型报错和同义词写进描述或正文，让 skill 更容易被命中。

8. 控制体积。
SKILL.md 应该是行动指南，不是百科。大段参考资料拆到附属文件。

9. 做对照测试。
拿真实 prompt 分别跑“没有 skill”和“有 skill”，确认 skill 到底改善了什么。

10. 写完不要直接收工。
skill 初稿通常只能说明“你知道自己想表达什么”，不能说明“模型会稳定用对”。写完之后还要做一次 review，再做一轮优化，直到触发条件、结构、反模式和验证方式都足够清楚。

## After Writing: Review And Optimize

写完 skill 之后，建议固定再走一轮 review 和优化，而不是把初稿直接当成完成品。

### Step 1: 先做结构化 Review

- 检查 `description` 是否只写触发条件，没有混入 workflow。
- 检查正文是否主要是专家增量知识，而不是基础解释或教程化步骤。
- 检查是否写清楚了失败信号、fallback、停止条件和验证方式。
- 检查是否明确写了 `When Not to Use` 和常见误区。
- 检查结构是否可扫读，是否有明显冗余。

### Step 2: 再做效果优化

- 用真实 prompt 做对照测试，看 skill 是否真的改善触发和执行质量。
- 如果 skill 没被稳定触发，优先收紧 `description`、补关键词、补真实症状。
- 如果 skill 被触发了但执行仍然不稳定，优先补失败信号、切换条件、反模式和验证步骤。
- 如果 skill 让输出变长但没有明显增益，优先删掉模型本来就知道的常识。
- 如果不同模型表现差异很大，把优化重点放在检索词、顶层规则和高信号示例上。

### Recommended Skills

下面几类 skills 很适合放到“写完之后”的固定流程里。

1. `obra/superpowers@writing-skills`
适合在写 skill 和补测试方法时使用。它强调 skill 也要走类似 TDD 的流程：先看没有 skill 时会怎么失败，再补最小必要说明，再根据新漏洞继续收紧。

安装命令：

```bash
npx skills add https://github.com/obra/superpowers --skill writing-skills -g -y
```

2. `softaworks/agent-toolkit@skill-judge`
适合在初稿完成后做结构化评审。它会从 knowledge delta、description 质量、progressive disclosure、anti-pattern、usability 等维度审查 skill 是否真的合格。

安装命令：

```bash
npx skills add https://github.com/softaworks/agent-toolkit --skill skill-judge -g -y
```

3. `mcollina/skills@skill-optimizer`
适合在 skill 已经能用，但还想继续优化触发率、上下文预算、回归问题和模型间一致性时使用。它更偏效果优化，而不是纯结构审稿。

安装命令：

```bash
npx skills add https://github.com/mcollina/skills --skill skill-optimizer -g -y
```

4. `trailofbits/skills@skill-improver`
适合在一个 skill 存在多处明显问题时，反复执行“review -> 修复 -> 再 review”的闭环。它更像自动化的改进流程。

安装命令：

```bash
npx skills add https://github.com/trailofbits/skills --skill skill-improver -g -y
```

注意：这个 skill 依赖 `plugin-dev` 里的 `skill-reviewer` agent，没有对应插件时不适合直接上。

### Recommended Default Flow

如果只想要一个简单可复用的默认流程，可以固定成下面这套：

1. 用 `writing-skills` 检查写法和测试方式。
2. 用 `skill-judge` 做一轮结构化 review。
3. 按 review 结果修改后，再用真实 prompt 做一次有无 skill 对照测试。
4. 如果还要继续提升触发率和稳定性，再用 `skill-optimizer` 做迭代。

## A Good Skill Usually Contains

```md
---
name: your-skill-name
description: Use when the user asks for ..., when ... fails, or when ... needs a repeatable workflow.
---

# Skill Title

## Overview
一句话说明这个 skill 解决什么问题。

## When to Use
- 用户会怎么说
- 会出现什么症状
- 什么时候适用

## When Not to Use
- 什么时候不该用

## Workflow
1. 先做什么
2. 成功则停止
3. 出现哪些信号时切换策略
4. 最后如何验证

## Common Mistakes
- 不要做 X，因为 Y
- 不要在 Z 情况下使用 A

## Example
Input: ...
Expected behavior: ...
```

## Common Mistakes

- 把 skill 写成教程，而不是判断指南。
- `description` 太空泛，导致 skill 很难被触发。
- `description` 讲太多流程细节，导致模型不再读正文。
- 没有写失败信号和 fallback 条件，结果模型只会试一次就结束。
- 没有写验证步骤，导致模型把“命令执行完”误当成“任务完成”。
- 例子过于理想化，没有覆盖真实用户会怎么问。

## Review Checklist

- 这个 skill 是否真的提供了模型不稳定具备的判断？
- `description` 是否只写了触发条件，没有偷写 workflow？
- 正文里是否写清了失败信号、切换条件和验证方式？
- 是否明确说明了什么时候不要使用这个 skill？
- 是否包含容易踩坑的常见误区？
- 是否可以用 2 到 3 个真实 prompt 验证它的效果？
- 是否做过至少一轮 review，再根据 review 结果优化过？
- 如果触发效果不稳定，是否检查过关键词、症状描述和顶层规则是否足够明确？

## Bottom Line

Skill 不是知识堆砌，也不是流程抄录。它的价值，在于把专家会稳定做对、但模型不一定会主动想到的那部分经验，压缩成一个短、小、准、可触发、可执行的说明。

而且“写完”不等于“完成”。一个真正可用的 skill，应该经过 review、测试和优化，最后留下的是高信号的触发条件、清晰的判断框架和可验证的执行方式。
