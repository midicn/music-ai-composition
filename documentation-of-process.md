---
id: "documentation-of-process"
site: "ai"
cat: "H"
title: "过程记录"
title_en: "Documenting the Process"
summary: "把工具、版本、提示词、种子和改动写下来，结果才站得住"
summary_en: "Log tool, version, prompt, seed and edits so the result can be defended."
level: "core"
tags: ["记录", "提示词", "种子", "流程"]
tags_en: ["documentation", "prompts", "seeds", "process"]
alias: ["过程记录", "制作日志", "process log"]
order: 8
links: ["[[glossary:diffusion]]", "[[glossary:midi-protocol]]", "[[glossary:daw]]"]
instances: []
sources:
  - https://replicate.com/docs/topics/predictions/lifecycle
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论任务、模型设置与修改记录，需要核对真实服务任务及随机状态的记录方式；重复播放固定 MIDI 不能说明模型参数已完整记录或推理可重现。"
---

::: zh
六周后客户问这条曲子怎么做的，或者权利方问有没有用某个模型，聊天记录已经没了，工具更新了，记忆也不可靠。没有记录，结果就无法辩护，也无法复现。过程记录不是给审计看的，它是给未来的自己和接手的人看的。本页不提供任何曲目试听，因为固定播放一段 MIDI 无法证明工具版本、提示词原文、随机种子和改动历史已被完整记录；判断依据只取自主观任务记录方式、可复算的操作步骤与自绘流程图。

## 问题：为什么记不住

生成式工作流跨越多个工具和多次会话，信息天然分散。提示词留在网页输入框，参数改过又改回，候选散落在下载目录，后期编辑发生在另一个软件里。靠记忆重建链条时，人总会把成功那次当成标准流程，把失败那几次忘掉。结果有三类代价：客户或权利方追问时拿不出证据；自己返工时找不到当时的设置；团队交接时接手的人只能猜。更隐蔽的代价是，没有记录就无法判断某个改动到底有没有用，下一轮只能凭感觉重复试错。本页不把任何曲目试听当作证据，因为固定播放 MIDI 无法说明参数与版本是否被记录。

## 读者前提与学习目标

前提：你能访问生成工具的任务历史或本地输出目录，并有一个项目文件夹用于存放纯文本记录。学完后你应能做到四件事：写出一条生成的最小记录行；把提示词原文、版本与随机条件分开保存；记录失败尝试与后期改动；让别人只凭记录复现出一个可辩护的结果，即使不完全相同。

## 记什么：最小字段集

一条生成记一行，写清日期、操作人、工具与精确版本、模型、提示词原文、负面提示、种子、时长、速度、调性、参考音频及其授权状态、生成参数、候选数量、选中理由。后期同样要记：替换了哪个音、谁改的、为什么。用到的采样、循环、人声，记来源与授权状态。最后记输出文件的校验值和存放位置。失败尝试也要记，它解释为什么没走那条路，也防止下一个人重做。校验值与时间码这类可机器核对的字段，优先于主观描述。

| 字段组 | 必记内容 | 可核对的证据 |
|---|---|---|
| 身份 | 日期、操作人、工具与精确版本、模型 | 任务历史截图或导出记录 |
| 条件 | 提示词原文、负面提示、种子、采样参数 | 与渲染同名的 txt 文件 |
| 素材 | 参考音频、采样来源、授权状态 | 来源链接与许可文本副本 |
| 结果 | 候选数、选中文件、校验值、存放路径 | 文件哈希与目录清单 |
| 改动 | 谁改了哪一轨、时间、理由 | 版本对比或编辑日志 |

## 可执行步骤

1. 建一个项目文件夹，放一条 `process-log.csv` 或纯文本日志，字段固定，先写表头。
2. 每次生成完立刻写一行，不凭记忆补；参数界面可截图，但文字条目必须能搜索。
3. 把提示词原文存成与渲染文件同名的 txt，连同种子、模型版本一起保存，不要只留在网页里。
4. 给每个候选编唯一号，记下选中与淘汰的理由；淘汰理由写成条件问题，而不是“感觉不好”。
5. 后期每次改动记一行：改了什么、谁改的、为什么、改前版本留在哪里。
6. 引用采样或参考音频时，同时保存来源链接、许可文本和核验日期，授权不明的先标待确认。
7. 交付前按文件哈希核对输出位置，把日志与[交付清单](../delivery-manifest-template/)一起归档。
8. 团队项目加两列，谁改的、什么时候；每周检查一次日志有无空行或断档。

## 图示：过程记录的链条

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一条可辩护的记录行

假设做一条三十秒的片头，记录行可以写成：日期 2026-11-28，操作人 A，工具与版本 ToolX 2.4.1，模型 M-v3，提示词原文见 `cue01_p07.txt`，种子 142857，时长 30 秒，速度 120 BPM，调性 A 小调，参考音频来源链接与许可文本见 `refs/` 目录，候选 8 个，选中第 7 个，理由是段落结构完整且尾音可修。淘汰记录中写明第 3 个因缺少转折段被否，第 5 个因参考授权不明被否。后期换掉一个鼓采样，记下替换文件、操作人与时间，原版留在 `v1/` 目录。交付时输出文件哈希为 `sha256:9f2a…`，日志与文件一起归档。这条记录能让接手的人知道哪一步值得重做、哪一步不应重复。

## 失败案例与排查

- 只记“最终版”，不记候选与淘汰理由：下次无法判断失败是否可复现，补记时至少写清被否的条件问题。
- 提示词只留网页里：工具改版或账号切换后丢失，改为与渲染同名保存 txt。
- 凭记忆事后补写：版本与参数容易串台，改为生成完立刻写，超过一天的记录标为不可靠。
- 把截图当记录：截图无法搜索也无法比对字段，截图只作补充，主记录必须是文本。
- 授权状态写“应该没问题”：授权不明进入待确认，不写肯定句；平台许可不等于著作权，也不等于不侵权。
- 日志字段各行不一致：无法汇总，固定表头，新增字段先改表头再补数据。

## 练习与验收标准

选一段已有音频，补做一条完整记录并交给同事复现。交付一份 CSV 日志、一份提示词与参数快照、一份改动说明。验收标准是：每行都有日期、工具与精确版本；提示词原文与种子单独存档；至少一条失败尝试写了具体理由；参考素材的授权状态有证据或标为待确认；输出文件有校验值；同事只凭记录能做出一个结构一致的结果。做到这些，你的记录才从“做过”变成“可辩护”。方法对比见[盲听测试](../blind-listening-tests/)，成本口径见[调用成本与配额](../ai-api-cost-map/)。
:::

::: en
Six weeks later a client asks how the track was made, or a rights holder asks whether a certain model was used. The chat log is gone, the tool has updated and memory is unreliable. Without a record the result cannot be defended or reproduced. Documentation is not for auditors; it is for your future self and whoever takes over. This page offers no track audition, because fixed playback of one MIDI cannot prove that tool versions, verbatim prompts, seeds and edit history were recorded. The evidence is limited to task-record conventions, reproducible steps and an original diagram.

## The problem: why records fail

Generative workflows span many tools and sessions, so information is scattered by nature. The prompt stays in a web field, parameters were changed and changed back, candidates sit in a download folder, and editing happened in another application. Rebuilding the chain from memory always turns the successful run into the standard procedure and forgets the failed ones. The costs are threefold: no evidence when a client or rights holder asks; no way to find the old settings when you rework; and a successor who can only guess. A subtler cost is that without records you cannot tell whether a change helped, so the next round is guesswork. This page does not use track audition as evidence, because fixed MIDI playback cannot show that parameters and versions were logged.

## Prerequisites and learning goals

You need access to the generation tool's task history or local output folder, plus a project folder for plain-text records. By the end you should be able to write a minimal record row for one generation; store the verbatim prompt, version and random conditions separately; log failed attempts and post edits; and let someone else reproduce a defensible result from the record alone, even if not identical.

## What to log: a minimal field set

One row per generation: date, operator, tool and exact version, model, prompt verbatim, negative prompt, seed, duration, tempo, key, reference audio and its licence status, settings, candidate count and why one was chosen. Log post work too: which note was replaced, by whom and why. Log samples, loops and voices with source and licence status. Log the hash and location of each output. Log failures as well; they explain why a path was abandoned and stop the next person from repeating it. Machine-checkable fields such as hashes and timecodes outrank subjective descriptions.

| Field group | What to log | Checkable evidence |
|---|---|---|
| Identity | Date, operator, tool and exact version, model | Task-history screenshot or export |
| Conditions | Prompt verbatim, negative prompt, seed, sampling settings | txt file named after the render |
| Material | Reference audio, sample source, licence status | Source links and licence text copies |
| Result | Candidate count, selected file, hash, storage path | File hash and directory listing |
| Changes | Who changed which track, when, why | Version comparison or edit log |

## Executable steps

1. Create a project folder with one `process-log.csv` or plain-text log, fixed fields, header first.
2. Write a row immediately after each generation rather than from memory; screenshots are fine, but text entries must be searchable.
3. Save the verbatim prompt as a txt file named after the render, with seed and model version; do not leave it only in a web page.
4. Give every candidate a unique number and record why it was kept or rejected; write rejection reasons as condition problems, not “felt wrong”.
5. Log every post edit in a row: what changed, by whom, why, and where the pre-edit version lives.
6. When citing a sample or reference, save the source link, licence text and verification date together; mark unclear rights as pending.
7. Before delivery, verify outputs by file hash and archive the log with the [delivery manifest](../delivery-manifest-template/).
8. For teams add two columns, who changed it and when; check weekly for empty rows or gaps.

## Diagram: the documentation chain

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one defensible record row

For a thirty-second opener, a row might read: date 2026-11-28, operator A, tool and version ToolX 2.4.1, model M-v3, verbatim prompt in `cue01_p07.txt`, seed 142857, duration 30 seconds, tempo 120 BPM, key A minor, reference links and licence texts under `refs/`, eight candidates, candidate seven selected because the form is complete and the tail can be repaired. Rejections state that candidate three lacked a turn and candidate five had unclear reference rights. One drum sample was replaced later, with the file, operator and time logged and the original kept in `v1/`. At delivery the output hash is `sha256:9f2a…`, archived with the log. Such a record tells a successor which step is worth redoing and which should not be repeated.

## Failure cases and troubleshooting

- Only the final version is logged: next time you cannot tell whether a failure was reproducible; at least add the condition problem behind each rejection.
- The prompt only lives in a web page: tools change and accounts close; save a txt named after the render.
- Records written from memory later: versions and parameters get mixed; write immediately and mark anything older than a day as unreliable.
- Screenshots treated as records: they cannot be searched or compared field by field; keep text as the primary record.
- Rights written as “probably fine”: mark unclear rights as pending rather than asserting; platform terms are not copyright ownership and not a guarantee of non-infringement.
- Field order varies by row: aggregation fails; fix the header and change the header before adding fields.

## Exercise and acceptance criteria

Take an existing piece and write one complete record for it, then hand it to a colleague to reproduce. Submit one CSV log, one prompt-and-settings snapshot and one change note. Pass when every row has a date and exact tool version; the verbatim prompt and seed are stored separately; at least one failed attempt has a concrete reason; reference material has licence evidence or is marked pending; outputs have hashes; and the colleague can produce a structurally consistent result from the record alone. Then your record has moved from “done” to “defensible”. For comparison methods see [blind listening tests](../blind-listening-tests/), and for cost basis see [API cost and quotas](../ai-api-cost-map/).
:::
