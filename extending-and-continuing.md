---
id: "extending-and-continuing"
site: "ai"
cat: "C"
title: "续写与接续"
title_en: "Extending and Continuing"
summary: "续写的难点不在第一个音，而在八小节之后往哪里去"
summary_en: "Continuation rarely fails at the first note; it fails where the form has to decide what comes next."
level: "core"
tags: ["续写", "接续", "曲式", "动机"]
tags_en: ["continuation", "extension", "form", "motif"]
alias: ["继续生成", "往后接", "continuation"]
order: 3
links: ["[[glossary:thematic-transformation]]", "[[glossary:sonata-form]]", "[[glossary:tempo]]"]
instances: []
sources:
  - https://help.suno.com/en/articles/6141505
  - https://kb.stability.ai/knowledge-base/tips-for-using-the-audio-to-audio-api
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论续写输入、上下文与接续编辑，需要以具体工具功能及真实续写文件核验；普通曲名和固定 MIDI 不能证明已有续写结果或接缝成功。"
---

::: zh
续写看起来最省事，给一段已有的音频或 MIDI，让它往后接。失败很少发生在第一个音，而是从第八小节开始。动机原地打转，段落没有目标，该换段的地方还在重复，结尾草草收住。听的人说不出哪里错，只觉得这不像同一首曲子。这类问题在纯音乐配乐里最明显，因为没有歌词替你撑住结构。本页不提供曲目试听或合成音作证据，因为普通曲名与固定 MIDI 无法证明已有续写结果、上下文窗口或接缝处理；判断只依据可核查的工具功能、操作步骤与自绘评审流程。

## 问题：为什么从第八小节开始坏

续写模型拿到的是前面那一段，它擅长延续表面特征，却不替你决定曲式。开头八小节靠惯性也能对上：速度、调性、音色、织体密度都能延续，听上去像同一首曲子。问题出现在需要“做决定”的位置：该换段了没有换，该转调了没有转，该结束了还在重复。动机原地打转，是因为条件里没有告诉它下一轮要变形；段落没有目标，是因为总长度与段落位置没写进条件。听者说不出哪错，只觉得不像同一首，这正是结构缺失而非音质问题的典型症状。

## 读者前提与学习目标

前提：你有一段可编辑的起点音频或 MIDI，能在 DAW 里裁切与对齐，并能访问工具的续写或音频到音频功能说明。学完后你应能做到四件事：选一个适合续写的起点切口；把曲式目标写成条件；用一延续一发展两个版本做对照；单独试听接缝并修好结尾两小节。

## 它怎么运转：条件决定去向

续写的条件只有前面那一段。模型擅长延续表面特征，速度、调性、音色、织体密度都能对上，但它不替你决定曲式。所以往哪去必须写进条件：总长度、是否转调、第几小节换段、结尾怎么收。调性与拍号是底线，给动机一个下一步的变形，比给一堆形容词有用。上下文窗口的大小也限制它能“记住”多少前文，超过窗口的早期动机会被淡化，因此长段落要在中段重新给出动机提示。工具的具体功能边界须按当前版本说明核验，不写永久承诺。

## 可执行步骤

1. 截取八到十六小节做起点，最好停在乐句的开放处；停在终止上，续写往往只再补一个终止。
2. 把速度、调性、拍号写进提示或工程，生成后重新对齐一次，避免续写段自行漂移。
3. 在条件里写明总长度、段落切换的小节号、是否转调、结尾收束方式。
4. 给动机一个下一步的变形方向，例如节奏缩减或幅度上行，比堆形容词有效。
5. 一次要两个版本：一个只延续，一个做发展，变奏或转调，比较哪个更像同一首曲子。
6. 接上后先改结尾两小节，让收束落在你安排的段落位置上。
7. 接上的部分先单独听一遍，站得住再往下写；接缝处检查尾音、情绪与音色。
8. 保存起点、条件与两个候选，把选择理由和[过程记录](../documentation-of-process/)一起归档。

## 图示：候选评审与接缝

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一段三十二小节的纯音乐续写

起点取前八小节，停在第四小节后半的开放句上，而不是第八小节的终止。条件写明：总长三十二小节，第十六小节进副歌式段落，第二十四小节用动机节奏缩减做发展，第三十二小节用原调完全终止，不转调。第一版只延续，结果是第八到第十六小节动机重复四次，没有推进。第二版加入“第十六小节起每两小节提升一层密度”与“第二十四小节动机减半”两个条件，段落推进明显。接缝单独试听发现第十六小节尾音被截断，画一个两小节淡出再进入新段后解决。结尾两小节重写，让终止落在第三十二小节而不是提前收住。两个版本与选择理由一并保存，便于下一轮只改一个变量。

| 小节 | 目标 | 条件写法 | 检查点 |
|---|---|---|---|
| 1–8 | 起点 | 停在开放句 | 可无缝继续 |
| 9–16 | 延续 | 保持织体与调性 | 不提前收束 |
| 17–24 | 发展 | 每两小节加一层密度 | 动机可辨认 |
| 25–32 | 收束 | 动机减半，原调终止 | 落在指定小节 |

## 失败案例与排查

- 动机原地打转：条件里没有变形方向，补写节奏缩减或幅度上行，再生成一版。
- 该换段还在重复：段落切换小节号没写，把位置与总长度同时写进条件。
- 结尾草草收住：起点停在终止上导致续写补终止，改从开放句切，并重写结尾两小节。
- 接缝有音量跳变：尾音被截断，画短淡出或对齐包络后再接，不靠母带掩盖。
- 长段落后期忘了早期动机：超出上下文窗口，在中段重新给出动机提示。
- 两版都说“更像”：缺少对照标准，先固定一个判据，例如段落目标是否达成，再比较。

## 练习与验收标准

选一段八到十六小节的纯音乐，做一次三十二小节续写。交付起点文件、条件文本、两个候选、接缝试听结论。验收标准是：起点停在开放句并注明小节位置；条件包含总长度、段落切换小节与结尾方式；两版只差一个主要变量；接缝单独试听且尾音已处理；结尾落在指定小节；选择理由写成可核对的条件问题。做到这些，续写就从碰运气变成有方向的制作。变体筛选见[生成变体](../generation-variants/)。
:::

::: en
Continuing looks like the easy job: hand over an existing audio file or MIDI part and ask for more. Failure seldom happens on the first note. It starts around bar eight, where the motif circles, the section has no destination, the place that should change keeps repeating, and the ending stops abruptly. Listeners cannot name the fault, they just feel it is no longer the same piece. It shows most in instrumental cues, where no lyric holds the structure up. This page offers no track audition or synthesised sound as evidence, because a plain title and fixed MIDI cannot prove an existing continuation, context window or seam treatment; the evidence is limited to checkable tool features, operational steps and an original review diagram.

## The problem: why bar eight breaks it

A continuation model receives only the passage before it. It is good at carrying surface features, but it will not decide the form for you. The first eight bars survive on momentum: tempo, key, timbre and texture density all carry over, so it sounds like the same piece. Failure arrives where a decision is needed: the section should change but does not, the key should move but does not, the ending should arrive but repetition continues. A motif circles because the conditions never said how it should transform next; a section has no destination because total length and section positions were not written in. Listeners cannot name the fault and only feel it is no longer the same piece, which is the typical symptom of missing structure rather than poor sound.

## Prerequisites and learning goals

You need an editable starting passage of audio or MIDI, the ability to cut and align in a DAW, and access to the tool's continuation or audio-to-audio feature notes. By the end you should be able to choose a suitable entry cut; write form targets as conditions; compare one continuing and one developing version; and audition the seam alone and repair the last two bars.

## How it runs: conditions decide the destination

The only condition a continuation model gets is the passage before it. It is good at carrying surface features, tempo, key, timbre and texture density, but it will not decide the form for you. So the destination belongs in the conditions: total length, whether to modulate, which bar changes section and how to close. Key and meter are the floor; a suggested next transformation of the motif is worth more than a pile of adjectives. Context window size also limits how much earlier material it can “remember”, so early motifs fade beyond the window and long passages need the motif reintroduced midway. Check the tool's current feature notes for exact boundaries; no permanent promise is made here.

## Executable steps

1. Cut eight to sixteen bars as the start, ideally ending on an open phrase; a continuation after a cadence usually just adds another cadence.
2. Put tempo, key and meter into the prompt or session, and realign after generating so the continued passage does not drift.
3. Write total length, the bar number of the section change, whether to modulate and how to close into the conditions.
4. Give the motif a next transformation, such as rhythmic reduction or ascending contour; that beats a stack of adjectives.
5. Ask for two versions, one that merely continues and one that develops, by variation or modulation, and compare which sounds like the same piece.
6. After joining, rewrite the last two bars so the close lands where your form needs it.
7. Audition the joined passage alone before extending further, checking tail, mood and timbre at the seam.
8. Save the start, conditions and both candidates, and archive the choice reason with the [process log](../documentation-of-process/).

## Diagram: candidate review and the seam

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a thirty-two-bar instrumental continuation

Take the first eight bars as the start, ending on the open phrase in the second half of bar four rather than the cadence at bar eight. Conditions state: thirty-two bars total, a chorus-like section at bar sixteen, motif rhythmic reduction at bar twenty-four, a full cadence in the original key at bar thirty-two, no modulation. Version one merely continues and repeats the motif four times between bars eight and sixteen with no development. Version two adds “one more layer of density every two bars from bar sixteen” and “halve the motif at bar twenty-four”, and the sections now move. Auditioning the seam alone reveals a cut tail at bar sixteen; a two-bar fade-out before the new section fixes it. The last two bars are rewritten so the cadence lands at bar thirty-two. Both versions and the choice reason are kept so the next round can change one variable.

| Bars | Target | Condition wording | Check |
|---|---|---|---|
| 1–8 | Start | End on an open phrase | Can continue seamlessly |
| 9–16 | Continue | Keep texture and key | No early cadence |
| 17–24 | Develop | Add one layer every two bars | Motif still recognisable |
| 25–32 | Close | Halve motif, cadence in original key | Lands on the specified bar |

## Failure cases and troubleshooting

- Motif circles: no transformation in the conditions; add rhythmic reduction or ascending contour and generate again.
- Repetition where a section should change: section-change bar was not written; state position and total length together.
- Abrupt ending: the start ended on a cadence, so the continuation adds another; cut from an open phrase and rewrite the last two bars.
- Level jump at the seam: the tail was cut; draw a short fade or align the envelope instead of hiding it under mastering.
- Early motif forgotten in a long passage: context window exceeded; reintroduce the motif midway.
- Both versions “look more alike”: no comparison criterion; fix one, such as whether the section target was met, then compare.

## Exercise and acceptance criteria

Take eight to sixteen bars of an instrumental piece and make a thirty-two-bar continuation. Submit the start file, condition text, two candidates and a seam-listening conclusion. Pass when the start ends on an open phrase with its bar position noted; conditions include total length, section-change bar and closing method; the two versions differ in one main variable; the seam was auditioned alone with the tail repaired; the cadence lands on the specified bar; and the choice reason is written as a checkable condition problem. Then continuation becomes a directed process rather than luck. For candidate selection see [generating variants](../generation-variants/).
:::
