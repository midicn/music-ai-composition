---
id: "harmony-control"
site: "ai"
cat: "C"
title: "和声控制"
title_en: "Controlling Harmony"
summary: "把和弦走向写清楚，用低音与转位逐小节核对生成结果。"
summary_en: "Write the progression out and check the result bar by bar against its bass line and inversions."
level: "core"
tags: ["和声", "和弦进行", "离调", "转调"]
tags_en: ["harmony", "chord progression", "borrowed chord", "modulation"]
alias: ["和声控制", "和弦走向", "harmony control"]
order: 9
links: ["[[glossary:borrowed-chord]]", "[[glossary:modulation]]", "[[glossary:pivot-chord]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/editing-midi/
  - https://help.suno.com/en/articles/6141505
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论和声要求在符号编辑与音频生成中的落实，需要核对实际音符、低音与工具可编辑范围；固定播放某条 MIDI 无法证明模型是否遵守和弦进行或实现和声锁定，因此用可核查的操作步骤与自绘图说明，不以曲目试听或合成音作证据。"
---

::: zh
「悲伤一点的和声」只会得到模糊的小调色彩。和声是最容易被模型平均掉的维度：走向和你想要的不一样，该抬的地方没抬起来，结果通顺却不对。本页不提供任何曲目试听，而是把和弦表、低音核对与自绘流程写成可复算的步骤，让判断有据可查。

## 为什么和声会被平均掉

模型倾向于回到常见的功能进行，因为它见过最多的是这种统计常态。你写下的情绪词会被翻译成色彩，却不会自动变成指定的根音、转位和低音线条。于是出现一种典型落差：听感不刺耳，但你要的借用和弦没出现、要转调的地方没转。判断依据不能是「听起来差不多」，必须是可核对的音符。

## 读者前提与学习目标

前提：你能写出四到八小节的和弦表，能读级数或和弦名，并有一个可编辑 MIDI 或可输入和弦的生成工具。学完后你应能做到四件事：写出带小节位置的和弦表；区分符号路径与音频路径各自的证据；用低音逐小节核对走向；把失败归到根音、三音七音、色彩或接缝中的一类。

## 两条路径与共同依据

符号类工具直接编辑音符，和弦、转位、低音都能写死；走这条路线可结合[生成结果的量化](../quantization-of-generated-parts/)核对时值与力度。音频类工具只能靠提示、参考音频或事后分轨，模型倾向于回到熟悉的功能进行。两条路共通的判断依据是低音，因为转位与经过音都写在低音里，低音对了骨架就对了。功能和声之外，模型很少主动处理半音经过、挂留与低音线条，写出来它才会照做。

## 可执行步骤

1. 写四到八小节和弦表，用级数或和弦名，标明每小节几个和弦。
2. 借用和弦写清来源调，例如 C 大调里用 Fm；转调写清小节位置与经过的 pivot 和弦。
3. 符号路径直接改音符；音频路径把和弦表写进提示，并用低音与长音当参照。
4. 生成后逐小节比对，先核对低音是否落在预期根音。
5. 再核对三音与七音，最后才判断色彩与情绪。
6. 对不上的段落局部重生成，不要整首重来，方法见[分段生成](../section-by-section-generation/)。
7. 把和弦表存成纯文本，与音频同目录，保留版本以便回退，见[版本管理](../versioning-ai-projects/)。

## 图示：和弦表与逐小节核对

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：八小节走向核对

下面是一段 C 大调八小节示例，第 5 小节借用一个 Fm，第 7 小节通过 G7 转向 G 大调。核对顺序是先低音、再三音七音、最后色彩。表中数值为教学示例，实际以你的输出文件为准。

| 小节 | 计划和弦 | 低音核对 | 判定 |
|---|---|---|---|
| 1 | C | C，落在根音 | 通过 |
| 2 | Am | A，落在根音 | 通过 |
| 3 | F | F，落在根音 | 通过 |
| 4 | G | G，落在根音 | 通过 |
| 5 | Fm | 实测 F，但三音为 A 而非 Ab | 未通过，借来和弦没落实 |
| 6 | C | C，落在根音 | 通过 |
| 7 | G7 | G 接 D，转调 pivot 出现 | 通过 |
| 8 | G | G，新调根音 | 通过 |

第 5 小节只改这一处重生成，保留其余七小节，避免整首被换掉。工具能力按三类记录：官方声明取自工具文档，编辑实测取自本机按本页步骤复现的结果，编辑推断仅作流程建议；版本、价格、许可与隐私条款按 2026-11-28 核对，不写永久承诺。

## 失败案例与排查

- 低音总回到主和弦：提示里没写和弦表，或走的是音频路径，应改符号路径或把和弦表显式写入提示。
- 借用和弦没出现：只写了「忧伤」没写借自哪个调，补上来源调与具体和弦名。
- 转调没发生：没写小节位置与过渡和弦，补上 pivot 以及新调第一个和弦。
- 三音七音对但色彩不对：这是后期音色问题，不要在和声阶段反复重生成。
- 接缝处情绪突变：局部重生成时上下文给少了，前后各留一小节再试。
- 越改越乱：一次改动多个变量，回到上一版，只改一个变量再对比。

## 练习与验收标准

选一段八小节素材，写清和弦表、借用和弦来源与转调位置，按上面七步完成一次核对，交付和弦表、逐小节核对表与一段局部重生成说明。验收标准是：和弦表含小节位置；低音逐小节核对有记录；借用与转调各有明确依据；失败能归到根音、三音七音、色彩或接缝中的一类；每次只改一个变量且保留上一版；没有用曲目试听或合成音充当证据。做到这些，你核对的才是和声本身，而不是一句「听起来差不多」。
:::

::: en
Ask for a sadder harmony and you get a vague minor colour. Harmony is the dimension models average away most readily: the progression moves somewhere other than the brief, the lift you wanted never arrives, and the result sounds correct yet wrong. This page offers no track audition. It turns the chord chart, the bass check and an original diagram into reproducible steps, so the judgement has something to check against.

## Why harmony gets averaged

Models drift back toward common functional progressions because that is the statistical norm they have seen most. An emotion word becomes a colour, not a specified root, inversion or bass line. The familiar gap follows: nothing grates, yet the borrowed chord you asked for never appears and the modulation never happens. The evidence cannot be "it sounds about right"; it has to be notes you can inspect.

## Prerequisites and learning goals

You need a four-to-eight-bar chord chart in roman numerals or chord names, and a tool that lets you edit MIDI or enter chords. By the end you should be able to write a chart with bar positions; distinguish the evidence offered by the symbolic and audio paths; check the progression bar by bar against the bass; and classify a failure as a root, third-and-seventh, colour or seam problem.

## Two paths and one shared basis

Symbolic tools edit notes directly, so chords, inversions and bass can be fixed; on that route you can also check timing and velocity against [quantisation of generated parts](../quantization-of-generated-parts/). Audio tools work through prompts, references or later separation, and the model drifts back toward familiar functional progressions. What both paths share is the bass as evidence, since inversions and passing motion are written there. Beyond functional harmony the model has little sense of chromatic passing notes, suspensions or a moving bass line, so state them or they will not appear.

## Executable steps

1. Write a four-to-eight-bar chart in roman numerals or chord names, stating how many chords fall in each bar.
2. Name the key a borrowed chord comes from, for instance F minor inside C major, and give the bar and pivot chord for a modulation.
3. On the symbolic path, edit the notes directly; on the audio path, put the chart into the prompt and use bass and sustained notes as references.
4. After generation, compare bar by bar, checking first whether the bass lands on the expected root.
5. Then check the third and seventh, and only then the colour and mood.
6. Regenerate the failing bars locally instead of starting the whole piece; see [section-by-section generation](../section-by-section-generation/).
7. Keep the chart as plain text beside the audio, with versions for rollback; see [versioning](../versioning-ai-projects/).

## Diagram: chord chart and bar-by-bar check

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: checking an eight-bar progression

Here is an eight-bar example in C major. Bar 5 borrows F minor and bar 7 pivots through G7 to G major. Check in this order: bass first, then third and seventh, then colour. The values below are teaching examples; your own output files are the authority.

| Bar | Planned chord | Bass check | Verdict |
|---|---|---|---|
| 1 | C | C, on the root | Pass |
| 2 | Am | A, on the root | Pass |
| 3 | F | F, on the root | Pass |
| 4 | G | G, on the root | Pass |
| 5 | Fm | Bass F but third A instead of Ab | Fail, borrowed chord not realised |
| 6 | C | C, on the root | Pass |
| 7 | G7 | G leading to D, pivot present | Pass |
| 8 | G | G, new-key root | Pass |

Regenerate only bar 5, keeping the other seven bars intact. Record tool capability in three categories: official statements come from tool documentation, editorial tests come from reproducing the steps on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Failure cases and troubleshooting

- The bass keeps returning to the tonic: the chart was not in the prompt, or the audio path was used; switch to the symbolic path or write the chart explicitly.
- The borrowed chord never appears: only "sad" was written. Name the source key and the exact chord.
- The modulation never happens: no bar or pivot chord was given. Add the pivot and the first chord of the new key.
- Thirds and sevenths are right but the colour is wrong: that is a post-production timbre issue, not a reason to regenerate harmony repeatedly.
- Mood jumps at the seam: too little context for local regeneration; leave a bar on each side and retry.
- Each edit makes things worse: several variables changed at once. Return to the last version and change one variable.

## Exercise and acceptance criteria

Take an eight-bar passage, write the chart with the borrowed-chord source and the modulation position, run the seven steps, and submit the chart, a bar-by-bar check table and a note on the local regeneration. Pass when the chart has bar positions; the bass check is recorded for every bar; the borrowed chord and the modulation each have a stated basis; each failure is classified as root, third-and-seventh, colour or seam; one variable was changed at a time with the last version kept; and no track audition or synthesised sound was used as evidence. Then you are checking harmony itself, not "it sounds about right".
:::
