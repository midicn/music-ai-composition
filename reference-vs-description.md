---
id: "reference-vs-description"
site: "ai"
cat: "B"
title: "参考音频与文字的分工"
title_en: "Reference Audio vs Description"
summary: "把文字与参考音频分别映射到当前工具的实际输入，不预设万能控制。"
summary_en: "Map text and reference audio to the actual controls of the chosen tool."
level: "core"
tags: ["参考音频", "提示词", "音色", "结构"]
tags_en: ["reference audio", "prompting", "timbre", "structure"]
alias: ["参考与描述", "音频条件", "reference vs text"]
order: 133
links: ["[[glossary:reference-track]]", "[[glossary:timbre]]", "[[glossary:texture]]"]
instances: []
sources:
  - https://kb.stability.ai/knowledge-base/tips-for-using-the-audio-to-audio-api
  - https://docs.acestudio.ai/ai-vocal-synth/creating-ai-vocals/vocal-parameters
  - https://docs.acestudio.ai/project/file-management/export-files
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页核对工具实际的输入路径与参数，结论只对自己测试的工具、版本和任务成立；固定播放参考片段不能证明条件控制是否生效。"
---

::: zh
文字和参考音频不是同一种控制，把它们当成同一件事，是生成结果不可复现的常见原因。文字表达意图，参考音频提供条件，但两者能被工具执行到什么程度，只能按当前版本的实际输入核对。本页用可核查的操作步骤把两条路径分开，不预设任何万能控制，也不靠固定播放一段 MIDI 来说明问题。

## 先看工具提供了什么

文字、参考音频、旋律条件和局部选区是不同的输入路径。文字通常用于表达意图，但工具能否精确执行需要检查；音频参考也不等于锁定全部节奏、音色与混音。不同入口对长度、格式与可编辑范围的规定可能不同。核对依据应是当前版本的工具说明与你自己保存的输出文件，而不是固定试听某条曲目得到的印象。

## 读者前提与学习目标

前提：你有一段有权用于测试的参考音频，并能访问工具的当前说明与导出设置。学完后你应能做到：先确认参考音频的权利与隐私；把可借鉴维度拆成清单；按工具要求准备并输入参考；用固定需求的对照区分哪些变化来自文字、哪些来自参考；把结论限定在自己测试的工具、版本和任务上。

## 选择输入的方法

| 当前需要 | 先核对 |
|---|---|
| 描述用途与声音方向 | 文本提示与可用参数 |
| 保留一段旋律或节奏线索 | 是否有对应的条件输入，以及保留范围 |
| 修改已生成的一小段 | 是否支持选区替换或需接回 DAW |
| 使用特定录音作参考 | 输入许可、上传规则、文件限制 |

一项需要落在哪条路径，取决于工具实际提供什么，而不是取决于描述得多详细。先核对再输入，能省掉大量靠猜的返工。

## 可执行步骤

1. 权利与隐私先行：确认参考音频的来源、授权范围与是否含他人声音；不清楚就不上传。
2. 拆维度：把参考写成可核查清单，例如节奏型、音色质感、段落密度，而不是更像这首歌。
3. 查输入规格：核对当前版本支持的长度、格式、上传上限与是否影响输出权利。
4. 建对照：固定同一需求，先记录仅文字的实际参数与输出文件，再记录加入参考后的版本。
5. 逐项听辨：分别听旋律、节拍、结构与音色，不把更像当成一个没有定义的总分。
6. 移除测试：想去掉某个参考影响时，核对工具参数或移除该输入，不靠在文字里写否定句。
7. 归档：保存输入与输出版本，记录工具、版本、日期和结论适用范围。

## 图示：参考音频条件控制流程

```image
{"src":"assets/images/reference-audio-conditioning.svg","alt":"参考音频先确认权利和隐私，再分析可借鉴维度，按模型要求输入，生成后比较并记录差异。","alt_en":"Reference audio is cleared for rights and privacy, analysed for transferable traits, submitted in the model's required form, then compared and archived.","caption":"自绘示意图：参考音频是条件，不是复制许可证。","caption_en":"Original diagram: reference audio is a condition, not a copying licence.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：文字与参考的对照

固定一条三十秒广告的需求，先做仅文字版本，再做加入参考音频的版本，保存两份参数与输出文件。仅文字版本可能在结构上有开头和落点，但音色质感偏通用；加入参考后，节奏型和音色质感更接近清单里的描述，结构却未必更清楚。逐项听旋律、节拍、结构与音色，分别写在表里，不写一个笼统的更像分数。

| 听辨项 | 仅文字 | 加入参考 | 结论 |
|---|---|---|---|
| 旋律 | 轮廓完整 | 轮廓相近 | 无明显变化 |
| 节拍 | 稳定但通用 | 节奏型接近参考 | 参考有效 |
| 结构 | 开头与落点清楚 | 段落边界略模糊 | 文字更可靠 |
| 音色 | 质感偏通用 | 质感接近参考 | 参考有效 |

若参考把结构带偏，先把硬条件交给可编辑的制作步骤，而不是在文字里写否定句碰运气。想去掉某个参考影响时，核对工具参数或移除该输入，再重做对照。

## 失败案例与排查

- 音频参考被当成锁定全部节奏与混音：拆成节奏型、音色质感、段落密度逐项核对实际保留范围。
- 用更像当总分：换成上表那样的分项记录，每项只写可听辨的差异。
- 以为写一句否定就能消除参考：核对工具参数或移除该输入，重做对照。
- 不同版本用了不同需求：固定同一需求，只改输入路径，否则无法归因。
- 参考音频权利不清：先确认来源、授权与是否含他人声音，不清楚就不上传。
- 结论外推到其他工具：写明测试的工具、版本和日期，把结论限定在本次任务内。

## 练习与验收标准

选一段你有权使用的参考音频，按上面七个步骤做一次文字与参考的对照，交付一份输入清单、一张分项听辨表和一段适用范围结论。验收标准是：参考音频的权利与隐私已确认；可借鉴维度写成清单而不是形容词；当前版本的长度、格式与上传限制有记录；两组候选的需求完全相同且各自保存了参数与文件；旋律、节拍、结构、音色逐项打分；移除测试通过工具参数或移除输入完成；结论写明工具、版本、日期和适用范围。做到这些，文字与参考才各司其职，而不是互相牵制。
:::

::: en
Text and reference audio are not the same kind of control. Treating them as one is a common reason why generations cannot be reproduced. Text states intent and reference audio supplies a condition, but how far a tool can execute either is something you check against the current version's actual inputs. This page separates the two paths with checkable steps, assumes no universal control, and does not use fixed playback of a MIDI clip as evidence.

## Inspect the available inputs

Text, reference audio, melody conditioning and region selection are different input paths. Text expresses intent but does not prove precise execution. An audio reference does not automatically lock rhythm, texture and mix together. Length, format and editable scope can vary by feature. The basis for checking is the current version's documentation and the output files you saved yourself, not the impression from playing some fixed track.

## Prerequisites and learning goals

You need a reference audio clip you are entitled to use and access to the tool's current documentation and export settings. By the end you should be able to clear rights and privacy first; break transferable traits into a checklist; prepare and submit the reference in the tool's required form; use a fixed-brief comparison to separate what came from text and what came from the reference; and limit conclusions to the tool, version and task you actually tested.

## Choose an input route

| Need | Verify first |
|---|---|
| State use and sound direction | Text prompting and supported parameters |
| Retain melody or rhythmic cues | Relevant conditioning and its scope |
| Revise a short existing section | Region editing or a DAW route |
| Supply a recording | Permission, upload rules and file limits |

Which route a need belongs to depends on what the tool actually offers, not on how detailed the description is. Checking before submitting saves a great deal of guesswork.

## Executable steps

1. Clear rights and privacy first: confirm the reference's source, licence scope and whether it contains anyone's voice; do not upload if unsure.
2. Break down dimensions: write the reference as a checkable list, such as rhythmic pattern, textural character and section density, rather than sounds more like this song.
3. Check input specs: verify supported length, format, upload limit and any effect on output rights in the current version.
4. Build a comparison: hold one brief fixed, record actual settings and output files for text-only first, then for the reference-assisted version.
5. Listen item by item: assess melody, timing, form and texture separately rather than using an undefined similarity score.
6. Removal test: to drop a reference's influence, inspect tool controls or remove that input instead of writing a negative sentence.
7. Archive: preserve input and output versions and record the tool, version, date and scope of the conclusion.

## Diagram: reference-audio conditioning flow

```image
{"src":"assets/images/reference-audio-conditioning.svg","alt":"参考音频先确认权利和隐私，再分析可借鉴维度，按模型要求输入，生成后比较并记录差异。","alt_en":"Reference audio is cleared for rights and privacy, analysed for transferable traits, submitted in the model's required form, then compared and archived.","caption":"自绘示意图：参考音频是条件，不是复制许可证。","caption_en":"Original diagram: reference audio is a condition, not a copying licence.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: text versus reference

Hold one thirty-second advertising brief fixed. Produce a text-only version and a reference-assisted version, saving both sets of settings and output files. The text-only version may have an opening and a landing point but a generic texture; with the reference, rhythmic pattern and textural character move closer to the checklist, while the form may become less clear. Assess melody, timing, form and texture separately in a table rather than writing one vague similarity score.

| Item | Text only | With reference | Conclusion |
|---|---|---|---|
| Melody | Complete contour | Similar contour | No clear change |
| Timing | Steady but generic | Pattern closer to reference | Reference effective |
| Form | Clear opening and landing | Section boundaries blur | Text more reliable |
| Texture | Generic character | Character closer to reference | Reference effective |

If the reference pulls the form off target, move strict requirements to an editable production stage rather than hoping a negative sentence will work. To remove a reference's influence, inspect tool controls or remove that input, then rerun the comparison.

## Failure cases and troubleshooting

- An audio reference treated as locking all rhythm and mix: break it into rhythmic pattern, textural character and section density, then check what is actually retained.
- Similarity used as a single score: switch to an itemised table like the one above, with only audible differences recorded.
- Assuming a negative sentence cancels a reference: inspect tool controls or remove the input and rerun the comparison.
- Different briefs across versions: hold one brief fixed and change only the input path, or attribution is impossible.
- Unclear reference rights: confirm source, licence and any voice content first; do not upload if unsure.
- Conclusions generalised to other tools: record the tool, version and date and keep the conclusion inside this task.

## Exercise and acceptance criteria

Choose a reference clip you are entitled to use, run one text-versus-reference comparison through the seven steps, and submit an input checklist, an itemised listening table and a scope statement. Pass when rights and privacy are cleared; transferable traits are a checklist rather than adjectives; current-version length, format and upload limits are recorded; both candidate sets share one brief and keep their own settings and files; melody, timing, form and texture are scored separately; the removal test uses tool controls or input removal; and the conclusion states tool, version, date and scope. Then text and reference do their own jobs instead of pulling against each other.
:::
