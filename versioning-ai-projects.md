---
id: "versioning-ai-projects"
site: "ai"
cat: "H"
title: "版本管理"
title_en: "Versioning AI Projects"
summary: "版本不只是一个文件，而是提示词、种子与后期的组合"
summary_en: "A version is a prompt, a seed and a set of edits, not just an audio file."
level: "core"
tags: ["版本", "命名", "种子", "归档"]
tags_en: ["versioning", "naming", "seeds", "archive"]
alias: ["版本管理", "版本命名", "version control"]
order: 6
links: ["[[glossary:daw]]", "[[glossary:diffusion]]"]
instances: []
sources:
  - https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
updated: "2026-11-28"
example_mode: "references"
example_basis: "版本管理须保存提示、种子、模型版本、参数与提交记录以便回退和比对；只播放一份成品无法重建生成过程，也无法证明版本可复现。"
---

::: zh
final、final2、final_final，这些名字说明版本已经失控。AI 项目比普通工程更容易失控：一次生成只要几十秒，一天能出几十条，提示词留在聊天窗口，种子没记，模型还悄悄更新过。客户说上周那版更好时，你已经回不去。本页用可核查的文件、参数和提交记录来定义版本，不把试听当成证据。

## 问题：版本为什么失控

普通工程只有几个文件，AI 项目每天产生几十条候选，且每条都依赖提示、种子、模型版本和后处理。聊天窗口会被清掉，下载链接会过期，模型会更新。没有记录就没有回退，所谓"上周那版"只能靠记忆。播放一段成品无法重建当时的生成条件，因此不能作为版本证据。

## 读者前提与学习目标

前提：你能导出候选音频并保存同名文本文件，理解文件校验值的基本概念。学完后你应能做到四件事：给一个版本写出完整组成；用日期加序号命名并标注状态；把提示、种子与参数随渲染同存；从通过版本分叉而不是覆盖它。

## 机制与命名规则

一个版本不只是音频文件，而是提示词、种子、模型与版本、参数、后期改动的组合。命名用日期加序号，加一个短标签和状态，例如 20261030_v003_chorus_approved，不要用 final。状态词只留四个：探索、候选、通过、交付。通过的版本复制到只读目录并算校验值，之后任何新生成都从它分叉。编号只增不减，不覆盖，不复用。

| 字段 | 记录内容 | 为什么必须记 |
|---|---|---|
| 提示原文 | 完整文本，含负面提示 | 决定生成方向的唯一依据 |
| 种子 | 数值或工具给出的标识 | 复现同一结果的条件 |
| 模型版本 | 名称、版本、核验日 | 模型会悄悄更新 |
| 参数 | 时长、速度、调性、参考音频 | 决定输出边界 |
| 后期改动 | 剪辑、修音、混音步骤 | 区分生成与处理 |
| 状态 | 探索、候选、通过、交付 | 决定能否被引用 |

## 可执行步骤

1. 每次生成后立刻写同名文本，记录提示原文、负面提示、种子、模型版本、时长、速度与调性。
2. 工具不给种子时，记录它给的一切：模型名、日期、参考音频校验值，并注明无法精确回溯。
3. 用日期加序号加短标签加状态命名，编号只增不减，不覆盖，不复用。
4. 在表里写一行：文件、提示、种子、结论和为什么改，写完再关机。
5. 通过的版本复制到只读目录，计算校验值并从它分叉下一轮生成。
6. 聊天记录不算记录，把关键答复另存到项目文件夹并标日期。
7. 交付前把通过版本、说明文件和校验值一起打包，复核方法见[交付前检查](../delivery-qc/)。
8. 定期抽查旧版本能否重新打开并回放，确认归档没有损坏。

## 图示：交付与验收流程

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一周内的三次分叉

一首三十秒候选在三天内生成三次，团队从通过版本分叉而不是各自从头开始。

| 版本 | 改动 | 种子 | 状态 | 结论 |
|---|---|---|---|---|
| 20261030_v001_draft | 初版 | 48271 | 探索 | 结构可用，音色偏亮 |
| 20261030_v002_chorus | 只改副歌提示 | 48271 | 候选 | 副歌更贴，主歌未动 |
| 20261031_v003_mix | v002 分叉加混音 | 48271 | 通过 | 复制到只读目录 |
| 20261101_v004_deliver | v003 导出 16 bit | 不适用 | 交付 | 附校验值 |

因为种子和提示都在，v002 能精确重跑；如果最初用了 final 覆盖，副歌改动就无法与主歌对照。细节见[种子与可复现](../seed-and-reproducibility/)。

## 失败案例与排查

- 文件名带 final：改为日期加序号加状态，编号只增不减。
- 提示只留在聊天窗口：每次生成后立刻另存文本，聊天会被清除。
- 种子没记且模型已更新：记录模型名与核验日，注明无法精确回溯，不假称可复现。
- 通过版本被新生成覆盖：先复制到只读目录再分叉，禁止复用编号。
- 表里没有改动理由：补写一行原因，否则下一版不知道在改什么。
- 归档多年未抽查：定期打开并回放旧版本，比对校验值。

## 练习与验收标准

为一个九十秒项目建立版本表，生成三条候选，每条写同名记录文件，并把其中一条标为通过、复制到只读目录后分叉出第四条。交付版本表、四条记录文件、校验值和一次旧版本回放结论。验收标准是：命名含日期、序号、短标签与状态；状态词只用四个；提示、种子、模型版本、参数与后期改动齐全；通过版本只读且校验值一致；编号未覆盖或复用；至少一条能凭记录精确重跑。做到这些，客户说"上周那版更好"时你能立刻拿出来。
:::

::: en
Final, final2, final_final: the names alone show version control has collapsed. AI projects collapse faster than ordinary sessions because a generation takes seconds, a day produces dozens, prompts live in a chat window, seeds go unrecorded and the model quietly updates. When a client says last week's version was better, there is no way back. This page defines a version through checkable files, parameters and commit records, and uses no audition as evidence.

## The problem: why versions collapse

An ordinary session has a few files; an AI project produces dozens of candidates a day, each depending on a prompt, seed, model version and post-processing. Chats get cleared, download links expire and models update. Without records there is no rollback, and last week's version becomes a matter of memory. Playing a final cannot reconstruct the generation conditions, so it cannot serve as version evidence.

## Prerequisites and learning goals

You need to export candidates, save a same-named text file and understand checksums. By the end you should be able to write the full composition of a version; name it with a date and sequence plus state; store prompts, seeds and parameters beside renders; and branch from an approved version instead of overwriting it.

## Mechanism and naming rules

A version is not only an audio file; it is prompt, seed, model and version, settings and post edits. Name with a date and sequence plus a short slug and a state, such as 20261030_v003_chorus_approved, never final. Keep four state words only: explore, candidate, approved, delivered. Copy approved versions to a read-only folder, compute a checksum and branch every new generation from that point. Numbers only increase; never overwrite or reuse.

| Field | What to record | Why it matters |
|---|---|---|
| Verbatim prompt | Full text including negatives | The only basis for generation direction |
| Seed | Value or vendor identifier | Condition for reproducing the same result |
| Model version | Name, version, verification date | Models update quietly |
| Settings | Duration, tempo, key, reference audio | Bound the output |
| Post edits | Edit, tuning and mixing steps | Separate generation from processing |
| State | Explore, candidate, approved, delivered | Decides whether it can be cited |

## Executable steps

1. Immediately after each generation, write a same-named text file with the verbatim prompt, negative prompt, seed, model version, duration, tempo and key.
2. If the tool exposes no seed, record everything it does expose: model name, date, reference audio checksum, and state that exact recall is impossible.
3. Name with date, sequence, short slug and state; numbers only increase, never overwrite or reuse.
4. Write one table row: file, prompt, seed, conclusion and why the change was made, before shutting down.
5. Copy approved versions into a read-only folder, compute a checksum and branch the next round from that point.
6. Chat history is not a record; save key replies into the project folder with dates.
7. Before delivery, package the approved version, notes and checksum together; see the [delivery checklist](../delivery-qc/).
8. Periodically check that old versions still open and replay, confirming the archive is intact.

## Diagram: the delivery and review flow

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three branches in one week

A thirty-second candidate was generated three times in three days. The team branched from the approved version instead of starting over each time.

| Version | Change | Seed | State | Conclusion |
|---|---|---|---|---|
| 20261030_v001_draft | First pass | 48271 | Explore | Structure works, too bright |
| 20261030_v002_chorus | Chorus prompt only | 48271 | Candidate | Chorus closer, verse untouched |
| 20261031_v003_mix | Branch from v002, mix | 48271 | Approved | Copied to read-only folder |
| 20261101_v004_deliver | v003 export at 16 bit | N/A | Delivered | Checksum attached |

Because seed and prompt were present, v002 could be rerun exactly. If final had overwritten it, the chorus change could not be compared with the verse. See [seed and reproducibility](../seed-and-reproducibility/).

## Failure cases and troubleshooting

- File names containing final: switch to date, sequence, slug and state; numbers only increase.
- Prompts left only in chat: save text immediately after generation because chats get cleared.
- Seed missing and model updated: record model name and verification date, state that exact recall is impossible, and do not claim reproducibility.
- Approved version overwritten by a new run: copy to a read-only folder before branching and never reuse a number.
- No reason recorded in the table: add one line of rationale or the next version will not know what it changes.
- Archive unchecked for years: open and replay old versions periodically and compare checksums.

## Exercise and acceptance criteria

Build a version table for a ninety-second project, generate three candidates with same-named records, mark one approved, copy it to a read-only folder and branch a fourth version from it. Submit the table, four record files, checksums and one old-version replay conclusion. Pass when names carry date, sequence, short slug and state; only four state words are used; prompt, seed, model version, settings and post edits are complete; the approved copy is read-only with a matching checksum; no number was overwritten or reused; and at least one version can be rerun exactly from its record. Then when a client says last week's version was better, you can produce it immediately.
:::
