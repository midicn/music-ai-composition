---
id: "inpainting-and-editing"
site: "ai"
cat: "C"
title: "局部重绘与编辑"
title_en: "Inpainting and Editing"
summary: "只重做一小节而不是整段，难的不是生成，是把接缝藏好。"
summary_en: "Regenerating one bar instead of everything is easy to ask for and hard to make seamless."
level: "core"
tags: ["局部重绘", "接缝", "编辑", "上下文"]
tags_en: ["inpainting", "seams", "editing", "context"]
alias: ["局部重生成", "选区重绘", "inpainting"]
order: 2
links: ["[[glossary:daw]]", "[[glossary:phrase]]", "[[glossary:midi-protocol]]"]
instances: []
sources:
  - https://help.suno.com/en/articles/6141505
  - https://kb.stability.ai/knowledge-base/tips-for-using-the-audio-to-audio-api
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论局部替换与上下文接续，需要依据实际局部编辑功能并检查输入输出边界；固定播放某条 MIDI 未经局部生成，不能用它判断替换接缝或修复是否成功，因此用可核查的操作步骤与自绘图说明，不以曲目试听或合成音作证据。"
---

::: zh
整段重生成，等于把已经满意的部分一起换掉。局部重绘只让一小段变，其余保持不动。做起来不难，难在接缝。本页不提供曲目试听，而是把选区、上下文、接缝核对与评审记录写成可复算的步骤，让每次修补都可回溯。

## 起点：一个问题

新片段和前后素材往往不是同一次演奏，响度、混响、力度曲线都可能对不上，接缝处会听见一个「换人」的瞬间。选区越大，越接近整段重生成，代价也越大。判断修补是否成功，不能只听新片段本身，要把切点前后各两秒一起听。

## 读者前提与学习目标

前提：你能在 DAW 里把选区对齐到小节线，能导出带上下文的音频或 MIDI，并有一个支持局部生成或选区替换的工具。学完后你应能做到四件事：把选区落在音乐上说得通的位置；给工具足够且不过量的上下文；按响度、相位、时值与力度逐项核对接缝；把失败归到选区、上下文、电平或尾音中的一类。

## 背后的原理

边界落在音乐上说得通的位置，接缝才不明显。小节线、乐句尾、和弦切换点比小节中间安全。给工具的上下文要大于选区，前后各留一小节，它才知道该往哪里接。音频重绘会连尾音和混响一起换，MIDI 重绘只换音符，前者的接缝在频谱上，后者的接缝在时值与力度上。选区最好包含一个完整的和声进行，只换半个和弦，前后都会别扭。记录方法可参考[可复现](../reproducibility/)。

## 可执行步骤

1. 在 DAW 里把选区对齐到小节线，前后各留一拍做交叠。
2. 确认选区包含完整乐句或和声进行，不切在和弦中间。
3. 给出大于选区的上下文，前后各留一小节；连续三次接缝失败就扩大范围。
4. 生成后先独听新片段，判断它是否解决了原来的问题。
5. 再听接缝前后两秒，按响度、相位、时值与力度逐项核对。
6. 响度不一致做增益匹配，相位或音色不一致做短交叉淡化。
7. 把选区范围、上下文长度与实际参数写成记录，供下一次复用；方法见[局部返修单](../local-edit-repair-plan/)。
8. 若一次改动未奏效，回到上一版只改一个变量，见[迭代修改](../iterative-refinement/)。

## 图示：候选评审与单变量复测

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次一小节的替换

一段 96 BPM 的曲子在 0:32–0:34 有一个刺耳的尾音。选区取这一小节，前后各多留一小节作上下文，共四小节交给工具。核对记录如下，数值为教学示例，实际以你的输出文件为准。

| 核对项 | 对齐前 | 处理后 | 判定 |
|---|---|---|---|
| 选区 | 切在和弦第二拍 | 改到小节线，含完整乐句 | 通过 |
| 上下文 | 前后各 0 拍 | 前后各一小节 | 通过 |
| 响度 | 新片段高 2.1 dB | 增益匹配到同一目标 | 通过 |
| 尾音混响 | 新片段尾音短 0.3 秒 | 短交叉淡化 40 ms | 通过 |
| 接缝 | 切点可闻「换人」 | 前后两秒连贯 | 通过 |

工具能力按三类记录：官方声明取自工具文档，编辑实测取自本机按本页步骤复现的结果，编辑推断仅作流程建议；版本、价格、许可与隐私条款按 2026-11-28 核对，不写永久承诺。

## 失败案例与排查

- 切点明显：边界落在小节中间，改到小节线或乐句尾。
- 新片段更响或更轻：做增益匹配，不要靠听感猜。
- 接缝有相位感：用短交叉淡化，过长反而产生重影。
- 每次都在同一处出问题：上下文给少了，扩大前后范围再重来。
- 只换半个和弦导致别扭：让选区包含完整和声进行。
- 改了多处仍失败：一次只改一个变量并回到上一版，不要叠加修改。

## 练习与验收标准

选一段含瑕疵的八小节音频，做一次一小节的局部替换，交付选区说明、上下文长度、接缝核对表与是否通过的结论。验收标准是：选区落在小节线或乐句尾；上下文前后各留一小节；响度有匹配记录；相位与尾音有处理记录；接缝前后两秒连贯；失败可归到选区、上下文、电平或尾音中的一类；每次只改一个变量并保留上一版。做到这些，你交付的才是一次可解释的修补，而不是碰运气。
:::

::: en
Regenerating the whole thing throws away the parts you already approved. Inpainting changes one short region and leaves the rest alone. Asking is easy; the seam is hard. This page offers no track audition. It turns selection, context, seam checks and review records into reproducible steps, so every repair can be traced back.

## Starting point: a problem

The new fragment usually comes from a different performance, so level, reverb and dynamics may not match, and the join sounds like a player swap. The larger the selection, the closer you are to regenerating everything. A repair cannot be judged from the new fragment alone; you have to listen two seconds on either side of the join.

## Prerequisites and learning goals

You need to align a selection to bar lines in a DAW, export audio or MIDI with context, and have a tool that supports region generation or replacement. By the end you should be able to place a boundary somewhere musically sensible; give the tool enough, but not excessive, context; check level, phase, timing and dynamics across the seam; and classify a failure as a selection, context, level or tail problem.

## The principle

A seam hides when the boundary lands somewhere musical. Bar lines, phrase ends and chord changes are safer than the middle of a bar. Give the tool more context than the selection, a bar on each side, so it knows what it is joining. Audio inpainting replaces tails and reverb along with the notes, MIDI inpainting replaces only notes, so the first seam lives in the spectrum and the second in timing and dynamics. A selection that contains one whole harmonic progression behaves better than half a chord; see also [reproducibility](../reproducibility/).

## Executable steps

1. Align the selection to bar lines in the DAW and leave a beat of overlap on each side.
2. Keep the selection on a complete phrase or progression; never cut inside a chord.
3. Give more context than the selection, a bar on each side; widen the range after three failed seams.
4. After generating, listen to the new fragment alone to see whether it solved the problem.
5. Then listen to two seconds across the join, checking level, phase, timing and dynamics in order.
6. Match level with gain, and fix phase or tone with a short crossfade.
7. Log the selection, context length and actual settings for reuse; see the [local revision plan](../local-edit-repair-plan/).
8. If one attempt fails, return to the last version and change one variable; see [iterative refinement](../iterative-refinement/).

## Diagram: candidate review and single-variable retest

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: replacing one bar

A 96 BPM cue has a harsh tail at 0:32–0:34. The selection takes that bar, with one extra bar of context on each side, four bars in total given to the tool. The checks below are teaching examples; your own output files are the authority.

| Check | Before | After | Verdict |
|---|---|---|---|
| Selection | Cut on the second beat | Moved to a bar line, complete phrase | Pass |
| Context | Zero beats on each side | One bar on each side | Pass |
| Level | New fragment 2.1 dB louder | Gain-matched to one target | Pass |
| Tail reverb | New tail 0.3 s shorter | 40 ms crossfade | Pass |
| Seam | Audible player swap at the cut | Two seconds either side connect | Pass |

Record tool capability in three categories: official statements come from tool documentation, editorial tests come from reproducing the steps on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Failure cases and troubleshooting

- The cut is obvious: the boundary sits inside a bar; move it to a bar line or phrase end.
- The new fragment is louder or quieter: match gain instead of guessing by ear.
- The seam has a phase feel: use a short crossfade; a long one creates doubling.
- The same fault recurs: context was too small; widen the range before retrying.
- Half a chord feels awkward: make the selection contain a whole progression.
- Many changes still fail: change one variable at a time and return to the last version.

## Exercise and acceptance criteria

Take an eight-bar passage with a flaw and perform one one-bar local replacement. Submit the selection note, the context length, a seam-check table and a pass verdict. Pass when the selection lands on a bar line or phrase end; context includes a bar on each side; level matching is recorded; phase and tail treatment are recorded; two seconds across the join are continuous; failures are classified as selection, context, level or tail; and one variable was changed at a time with the last version kept. Then you have delivered an explainable repair, not a lucky guess.
:::
