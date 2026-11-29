---
id: "reproducibility"
site: "ai"
cat: "H"
title: "可复现"
title_en: "Reproducibility"
summary: "能复现的是流程与决策，不是波形"
summary_en: "What reproduces is the process and the decisions, not the waveform."
level: "core"
tags: ["复现", "种子", "模型版本", "配方"]
tags_en: ["reproducibility", "seeds", "model version", "recipe"]
alias: ["可复现", "复现测试", "reproducibility"]
order: 9
links: ["[[glossary:diffusion]]", "[[glossary:sample-rate]]"]
instances:
  - atepp-000001 | 作为固定输入的对照素材，用它记录同一参数下的三次输出，比较校验值、长度与段落边界是否一致。
  - atepp-000002 | 适合比较不同工具版本或设置下的可重建程度，检验流程可复现而波形未必相同的边界。
  - atepp-000003 | 结构清晰，适合做三次重复生成测试并记录接受条件，是流程对照而非模型输出。
sources:
  - https://docs.pytorch.org/docs/2.15/notes/randomness.html
  - https://www.tensorflow.org/api_docs/python/tf/config/experimental/enable_op_determinism
updated: "2026-11-28"
---

::: zh
AI 音乐的复现要求应先写清：是输出文件完全相同、同一环境中可重复生成，还是足够相近以便继续编辑。本页不把固定节奏的重复播放当作复现证据：它只说明播放器再次读取固定数据，不等于模型重复推理得到同一输出；判断只取自配方记录、输出对照与下面这些可核查的步骤。

## 问题：先定义复现到什么程度

在线服务可能更新模型或隐藏设置，本地流程则可能固定更多条件。无论采用哪种方式，输出音频都应独立保存，不能只留下提示词。本页的 C1 曲目只作流程对照，不是同一模型重复推理的结果，不能用来验证种子或生成漂移。

## 读者前提与学习目标

前提：你能记录工具版本、检查点、完整输入与可见参数，并能保存每次输出与计算校验值。学完后你应能做到四件事：为任务预先定义接受条件；写出一份可复算的配方；区分种子、模型版本与隐藏设置的作用；按三次重复生成的结果决定继续编辑还是换路线。

## 为什么复现不了

种子控制随机数起点，不会自动固定模型权重、预处理、运算精度和非确定性算子。本地流程有时可以配置为确定性计算；在线服务没有暴露的设置，应写成未知。跨版本或硬件是否仍可复现，需要单独验证，不应一概说"只能复现流程，不能复现波形"。

## 配方与测试

记录工具版本、检查点、完整输入、可见参数、参考素材校验值与后期步骤，并保存每次输出。为任务预先确定接受条件：研究试验可能要求文件校验一致，配乐修改可能只要求旋律、长度和段落可重建。重复生成差异较大时，可改用已冻结音频继续编辑，或选择控制能力更适合任务的流程。

## 可执行步骤

1. 定条件：动笔前写明本次要逐位一致、同环境重复，还是足够相近可继续编辑。
2. 写配方：记录工具版本、检查点、完整输入、可见参数、参考素材校验值与后期步骤。
3. 存输出：每次生成都独立保存音频或 MIDI，不只留提示词，并计算校验值。
4. 做记录：重复生成三次，记录校验值、长度、段落边界与听感差异；隐藏设置记为未知而不是猜测。
5. 判结果：按预先定义的接受条件判定，不事后放宽；差异较大时改用已冻结音频或换控制能力更强的流程。
6. 交档案：把配方、三次输出、判定结论与接受条件一起归档，便于下一版对照。

## 图示：候选评审流程

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测；评审记录要留下理由和版本，而不只留下最终文件，这正是复现所需的证据线。

## 具体案例：三次重复生成

以 C1 曲目 atepp-000001 为固定输入的参照，在同一参数下做三次重复生成并记录。下表是教学用的记录模板，是否接受取决于预先定义的条件。

| 轮次 | 记录项 | 观察点 |
|---|---|---|
| 1 | 校验值、长度、段落边界、听感 | 建立基线 |
| 2 | 同上 | 与基线逐项比较 |
| 3 | 同上 | 确认差异是否稳定 |

若三轮校验值相同，记为逐位一致；若校验值不同但长度与段落边界可重建，记为流程可复现；若连结构都漂移，改用冻结音频继续编辑。

## 听辨素材

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":120,"label":"固定节奏参照","label_en":"Fixed-pattern reference","hint":"重复播放同一节奏只说明播放器再次读取固定数据，不等于模型重复推理得到了同一输出。","hint_en":"Repeating a fixed pattern shows playback of fixed data, not identical output from repeated model inference."}
```

## 失败案例与排查

- 只存了提示词没存音频：无法比对校验值，回到源文件补存三次输出；提示词不是可复现的证据。
- 换了模型版本却沿用旧配方：校验值必然变化，把版本号写进配方并单独起一轮测试，不要合并结论。
- 把固定节奏反复播放当成复现证据：那只是播放器重读数据，改用三次独立推理并比对输出。
- 三轮里有一轮参数被悄悄改动：逐项核对可见设置与输入，把未记录的设置标成未知，不要猜值。
- 跨设备或跨精度直接宣称逐位一致：先做同环境重复，再单独做跨环境测试，两种结论不能互相替代。
- 事后放宽验收条件让结果通过：预先写死条件，未达标就记为不可复现并换用冻结音频。

## 练习与验收标准

选一个你能控制参数的工具，预设"同环境三次输出的长度与段落边界一致"为验收条件，按配方做三次并归档。验收标准是：开工前写下了条件；配方含版本、检查点、完整输入与可见设置；三次输出都留存且有校验值；未公开的项标为未知而非猜测；比对结论对照原条件判定；若结构漂移则明确改用冻结音频并记录原因。把配方、三次输出、判定和条件放在同一目录，交给另一位读者，只凭这些材料重做一次并得到同一结论；若对方需要追问你才能判定，就说明记录还不够。
:::

::: en
Define the reproduction requirement first: identical output files, repeatable generation in one environment, or a result similar enough for further editing. This page does not treat repeated playback of a fixed pattern as reproduction evidence: it only shows the player reading fixed data again, not a model producing the same output on repeated inference. The judgement rests on recipe records, output comparisons and the checkable steps below.

## The problem: define the level of reproduction

Online services may update models or hide settings; local pipelines may expose more controls. In every case, preserve output audio rather than prompts alone. The C1 tracks here are workflow comparisons, not repeated outputs from one model, and cannot test seeds or generation drift.

## Prerequisites and learning goals

You can record tool version, checkpoint, complete inputs and visible settings, and can save every output and compute checksums. By the end you should be able to define an acceptance condition before starting; write a reproducible recipe; distinguish the roles of seed, model version and hidden settings; and decide from three repeated runs whether to keep editing or change route.

## Why it fails

A seed fixes a random-number starting point, not weights, preprocessing, precision or nondeterministic operations. Local pipelines can sometimes use deterministic computation; unexposed service settings should be recorded as unknown. Reproduction across versions or hardware needs a separate test rather than a blanket claim that waveforms cannot be reproduced.

## Recipe and testing

Record tool version, checkpoint, complete inputs, visible settings, reference checksums and later processing, retaining every output. Set acceptance conditions for the task: research may need identical checksums, while score revision may need reconstructable melody, duration and sections. If regeneration varies too much, edit frozen audio or choose a workflow with more suitable controls.

## Executable steps

1. Fix the condition: state before starting whether you need bit identity, same-environment repeatability or a result close enough to keep editing.
2. Write the recipe: record tool version, checkpoint, complete inputs, visible settings, reference checksums and later processing.
3. Save outputs: preserve every generated audio or MIDI file rather than prompts alone, and compute checksums.
4. Keep records: run three times, recording checksums, length, section boundaries and listening differences; mark hidden settings as unknown rather than guessing.
5. Judge the result: decide against the pre-defined acceptance condition, without relaxing it afterwards; if variation is large, use frozen audio or a workflow with stronger controls.
6. Archive: keep the recipe, three outputs, verdict and acceptance condition together for the next version to compare.

## Diagram: the candidate review flow

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Candidates move from a pool to blind screening, then to written rejection reasons and single-variable retests; keep reasons and versions in the record, not only the final file, because those are the evidence lines reproduction needs.

## Worked case: three repeated runs

Using C1 track atepp-000001 as a fixed-input reference, run three generations under the same parameters and record each. The table below is a teaching record template; acceptance depends on the pre-defined condition.

| Round | Recorded | Watch point |
|---|---|---|
| 1 | Checksum, length, section boundaries, listening | Establish baseline |
| 2 | Same | Compare item by item with baseline |
| 3 | Same | Check whether differences are stable |

If all three checksums match, record bit identity; if checksums differ but length and section boundaries are reconstructable, record process reproducibility; if even the structure drifts, switch to frozen audio for further editing.

## Listening material

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":120,"label":"Fixed-pattern reference","label_en":"Fixed-pattern reference","hint":"Repeating a fixed pattern shows playback of fixed data, not identical output from repeated model inference.","hint_en":"Repeating a fixed pattern shows playback of fixed data, not identical output from repeated model inference."}
```

## Failure cases and checks

- Only the prompt was saved, not the audio: there is nothing to checksum; go back and preserve all three outputs. A prompt is not reproduction evidence.
- The model version changed but the old recipe was reused: checksums will differ by definition. Record the version and run a separate test instead of merging conclusions.
- A fixed pattern played repeatedly was treated as reproduction: that is the player rereading data. Use three independent inferences and compare their outputs.
- One of three runs had a parameter changed quietly: check each visible setting and input, mark unrecorded settings as unknown, and never guess a value.
- Bit identity was claimed across devices or precision levels: test same-environment repeatability first, then cross-environment separately; neither conclusion substitutes for the other.
- The acceptance condition was relaxed after the fact to pass: freeze the condition before starting; if unmet, record non-reproducibility and switch to frozen audio.

## Exercise and acceptance criteria

Pick a tool whose parameters you control, set "length and section boundaries match across three same-environment runs" as the acceptance condition, run three times from the recipe and archive them. Criteria: the condition was written before starting; the recipe contains version, checkpoint, complete inputs and visible settings; all three outputs are retained with checksums; undisclosed items are marked unknown rather than guessed; the verdict is judged against the original condition; and if structure drifts, frozen audio is chosen with the reason recorded. Keep the recipe, three outputs, verdict and condition together, and hand them to another reader who redoes the run using only those materials and reaches the same verdict; if they must ask you to decide, the record is not yet sufficient.
:::
