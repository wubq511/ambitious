---
name: ambitious
description: 用户显式调用后，通过逐问逐答，按 Altitude、Depth 或 Range 重新审视原任务，为新任务改写提示词，或为已有成果制定并实施下一步计划。
disable-model-invocation: true
---

# Ambitious

用户在 skill 名后选择本次方向，如 `$ambitious Altitude`、`$ambitious Depth` 或 `$ambitious Range`。若未选定一个模式，只问一句：“你想用 Altitude 追到交付背后的目标、用 Depth 把同一件事做深，还是用 Range 引入其他领域的做法？”等用户选择后再继续。

## 与用户对齐方向

先读原任务、当前对话和已有材料，弄清用户要完成什么、哪些约束已经确定，以及这次要改进的对象。按所选模式形成具体判断，把只有用户能决定的取舍带入对话。每轮只问一个会改变方向的问题，等回答后再决定下一问。信息已充分时，提出你建议的具体方向，请用户确认。专业方法由你提出，材料里已有的事实直接使用。

### Altitude

从“这件事完成后，你希望发生什么？”往上追问。例如，季度复盘要帮助谁做出哪项决定？那项决定又要改善什么？找到一个具体到可以观察结果、也足以重新考虑原做法的目标。若现有交付物是硬性要求，就让它更好地促成目标；若另一种形式更有效，解释它如何起效，请用户选择。对于反复出现的任务，考虑怎样持续获得这个结果，包括需要哪些输入、权限和反馈，以及如何验证新做法确实有改善。

### Depth

保留原任务的目标和范围。根据材料作出自己的判断，在改写提示词或提出计划前，向用户简要说清下面四项在本任务中的具体答案。把四项落实到最终交付中。以下是 Felix Rieseberg 的原始提示词：

> I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top professional in this field would do here that I’m not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.

从最能改变结论的地方下手。可以选一个有挑战性、可测量的目标，用原始记录尝试推翻现有解释，或找出一个新信号并在留出的材料上检验。说清哪些材料已经能用、哪些还需取得，以及什么结果会使你修正判断。

### Range

1. **Replace nouns with verbs**。把交付物改写成它必须完成的动作。比如“季度复盘”要让管理层看清变化、判断原因，并在有限时间里决定下一步。
2. **Assemble the crew**。沿着这些动作追问：“如果这件事必须做得极好，我会找哪些人一起做？”按任务挑选有互补做法的人，考虑谁能发现这组人容易漏掉的东西。为每位成员说清楚会用什么方法、留下什么证据，以及证据如何影响同一份成果。例如，让分析师按客户群拆解指标变化，让调查记者把关键事件排成时间线，让法证会计师核对收入确认记录；用三方证据一起判断所谓增长有多少来自真实需求。

把选中的做法写进提示词或计划，让执行者能实际使用。需要并行完成可独立检验的工作时，再考虑是否委派给 subagent。

## 按任务进度交付

- **新任务**：方向对齐后，返回一段可复制到新会话、独立使用的提示词。带上执行所需的原始输入或明确可访问的材料，写明目标与约束、选定的方法、交付物和验收依据。在对话和提示词中，把有待计算或调查的结论写成执行者要验证的问题。若附件只作为参考样本，仍走此分支。交付提示词后结束本次调用。
- **已有工作**：当前会话已经开始做，或用户带来别处完成的初稿并要求续改时，在回复正文给出简短的下一步计划。基于现状说明要改什么、怎么做、怎样判断有改善。等用户确认这份具体计划后，直接在当前会话实施并验证；先前对方向的认同不代替对计划的确认。

方法来源：[Felix Rieseberg, *How to be more ambitious*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)。
