---
id: "evaluating-generations"
site: "ai"
cat: "H"
title: "评估生成结果"
title_en: "Judging a Generation"
summary: "判断生成结果要有顺序，先听结构，最后才听混音"
summary_en: "Judge in order, form first and mix last, and ignore what post can fix."
level: "core"
tags: ["评估", "听辨", "判断顺序", "质检"]
tags_en: ["evaluation", "listening", "judgement order", "QC"]
alias: ["评估生成", "结果判断", "judging output"]
order: 1
links: ["[[glossary:timbre]]", "[[glossary:mixdown]]", "[[glossary:mastering]]"]
instances: []
sources:
  - https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en
  - https://huggingface.co/facebook/musicgen-small
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页判断依赖明确比较条件下的真实生成文件与模型限制说明；曲库 MIDI 不是受评生成器的输出，固定试听无法作为质量评分证据。"
---

::: zh
生成结果最难判断的地方，是它在前十秒往往很像样。鼓够响、混响够宽、音色够新，于是人先被混音说服，再回头发现结构是散的。评估失败通常不是耳朵不行，而是顺序错了：先听最容易改的，最后才听最难改的。本页把听辨顺序与决策门槛写成可核查的步骤，不依赖曲目试听来证明任何模型的好坏。

## 问题：前十秒的错觉

第一遍的好感最不可靠，因为最表层的信息先到达耳朵。一首由循环拼起来的曲子可以靠响鼓和宽混响撑住十秒，但段落之间没有发展，回来时也没有变化。把这种版本当成好结果，通常是因为把后期容易修补的表层当成了决定保留与否的证据。判断依据应是真实生成文件在固定条件下的反复听辨，而不是曲库里的一段固定 MIDI。

## 读者前提与学习目标

前提：你能把候选文件放在同一监听环境下反复播放，并能记录每次听辨的版本、参数与日期。学完后你应能做到：按可修改成本从高到低排列听辨层次；用四个维度给候选打分并写出理由；列出哪些问题属于后期、不该影响取舍；在任一维度得一分的情形下暂停交付。

## 判断顺序

按可修改成本从高到低听。第一遍只听形式，有没有开头、发展、回来，段落边界是否清楚，循环有没有变化。第二遍听和声，调性是否稳定，终止式落不落得住，低音是否只是跟着根音走。第三遍听演奏，时值、重音、连奏是否像一个人在做决定。第四遍听音色，乐器是否可信，有没有相位感、金属味、突然的采样切换。最后才听混音，平衡、宽度、响度。前四层在后期几乎改不动，混音层反而最容易补。

## 可执行步骤

1. 固定条件：同一监听系统、同一音量、同一时间段，先听三遍再下结论。
2. 第一遍只听形式，记录段落进入点与能量变化，不评价音质。
3. 第二遍听和声，记录调性是否稳定、终止式是否落地。
4. 第三遍听演奏与音色，记录时值、重音、相位感与采样切换。
5. 第四遍听混音，把响度、单声道兼容、立体声宽度等列为后期项。
6. 用四个维度打分：可用性、可改性、一致性、权利，每项只取一分、三分或五分，并写一句理由。
7. 任何一项为一分就暂停交付，先做双人盲听复核；任何一项低于三分就退回重做。
8. 把分数和理由发给合作者，看别人能否同意；同意度比分数本身重要。

## 图示：四维评估量表

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：四维打分

一条三十秒候选按四遍顺序听完后填入量表。可用性五分：形式完整、段落边界清楚。可改性三分：没有分轨，只能整体替换。一致性一分：第二十八秒出现突然的音色切换，与前面的音色不连续。权利三分：来源条款还需核对。因为一致性得一分，按门槛暂停交付并做双人盲听复核，而不是靠混音把断点盖过去。

| 维度 | 分数 | 理由 |
|---|---|---|
| 可用性 | 5 | 形式完整，段落边界清楚 |
| 可改性 | 3 | 无分轨，只能整体替换 |
| 一致性 | 1 | 第二十八秒音色突变 |
| 权利 | 3 | 来源条款待核对 |
| 结论 | 暂停交付 | 一致性一分，先双人盲听复核 |

忽略清单同样要写进记录：响度、单声道兼容、某一个错音、混响多少、立体声宽度，这些是后期问题，不该影响要不要这一版。提示词写对了也不加分，提示词符合不等于音乐成立。

## 失败案例与排查

- 被混音说服：按四遍顺序重听，第一遍关掉对响度和宽度的评价。
- 提示词写对就给分：回到实际听感，提示词符合不等于音乐成立。
- 想用混音救结构：前四层任何一层低于三分就退回，不在后期补救。
- 一次就下结论：听满三遍，第一遍好感最不可靠。
- 把权利当加权项：权利是硬门槛，一分即暂停，不与其他维度平均。
- 分数没人复核：把分数和理由发给合作者，看别人能否同意，而不是自己定案。

## 练习与验收标准

选一条候选，按四遍顺序听辨并填写四维量表，交付一张量表、一份忽略清单和一段复核结论。验收标准是：四遍顺序与记录齐全；每项只取一分、三分或五分且各带一句理由；低于三分的项写明退回；得一分的项写明暂停与双人盲听；忽略清单至少列出响度、单声道兼容、错音、混响、立体声宽度五项；有合作者复核意见；全程没有用曲目试听充当质量证据。做到这些，分数才是筛子，而不是法律意见或作品排名。
:::

::: en
A generation often sounds convincing for the first ten seconds. The drums are loud, the reverb is wide, the timbre is novel, so the mix persuades you before you notice the form is a pile of loops. Evaluation usually fails on order, not on ears, because the cheapest layer gets judged first and the most expensive layer last. This page turns listening order and decision gates into checkable steps, without relying on track audition to prove any model's quality.

## The problem: the first-ten-second illusion

The first impression is the least reliable, because the most superficial information arrives first. A track assembled from loops can survive ten seconds on loud drums and wide reverb, yet have no development between sections and no change on return. Accepting it usually means treating a surface that post production can fix as evidence for keeping the version. The basis for judgement is repeated listening to real generated files under fixed conditions, not a fixed MIDI clip from a library.

## Prerequisites and learning goals

You need to play candidates repeatedly in one monitoring environment and record the version, settings and date of each listen. By the end you should be able to order listening layers from most expensive to cheapest; score a candidate on four dimensions with written reasons; list which problems belong to post production and should not affect the decision; and pause delivery when any dimension scores one.

## The order

Listen from the most expensive layer to the cheapest. Pass one, form only: is there an opening, a development, a return; are section boundaries audible; does the loop change. Pass two, harmony: does the key hold, do cadences land, is the bass doing more than doubling roots. Pass three, performance: are timing, accent and articulation making decisions like a player. Pass four, timbre: are instruments plausible, is there phasing, metallic residue, an audible sample switch. Mix comes last, balance, width, loudness. The first four are nearly impossible to fix in post; the mix is the easiest to repair.

## Executable steps

1. Fix conditions: same monitoring system, same volume, same time window, and three listens before deciding.
2. Pass one, form only: note section entrances and energy changes, without judging sound quality.
3. Pass two, harmony: note whether the key holds and cadences land.
4. Pass three, performance and timbre: note timing, accents, phasing and sample switches.
5. Pass four, mix: list loudness, mono compatibility and stereo width as post items.
6. Score four dimensions: usability, editability, consistency and rights; use only one, three or five, with one sentence of justification each.
7. Any one-point score pauses delivery pending an independent blind review; any score below three sends the version back.
8. Send the scores and reasons to a collaborator; whether they agree matters more than the numbers.

## Diagram: four-dimension rubric

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: scoring four dimensions

A thirty-second candidate is scored after four listening passes. Usability gets five: the form is complete and section boundaries are clear. Editability gets three: there are no stems, so only whole-item replacement is possible. Consistency gets one: at 00:28 the timbre switches abruptly and no longer matches what came before. Rights gets three: the source terms still need checking. Because consistency scores one, delivery pauses and an independent blind review follows, instead of using the mix to hide the break.

| Dimension | Score | Reason |
|---|---|---|
| Usability | 5 | Complete form, clear section boundaries |
| Editability | 3 | No stems; whole-item replacement only |
| Consistency | 1 | Abrupt timbre change at 00:28 |
| Rights | 3 | Source terms unverified |
| Verdict | Pause delivery | Consistency at one; independent blind review first |

The ignore list also goes into the record: loudness, mono compatibility, one wrong note, reverb amount and stereo width are post problems and should not decide whether the version is kept. Prompt adherence earns no points; a track can match the brief and still fail as music.

## Failure cases and troubleshooting

- Persuaded by the mix: replay in the four-pass order and suspend judgement of loudness and width on pass one.
- Points for a correct prompt: return to actual listening; a matching brief is not proof that the music works.
- Trying to rescue form with mix: send back any of the first four layers scoring below three rather than repairing in post.
- A decision after one listen: complete three listens; the first impression is the least reliable.
- Rights treated as a weighted term: rights is a hard gate, so one blocks delivery and is never averaged with other dimensions.
- No review of the scores: send numbers and reasons to a collaborator instead of deciding alone.

## Exercise and acceptance criteria

Choose one candidate, listen through the four passes and fill in the four-dimension rubric. Submit the rubric, an ignore list and a review conclusion. Pass when all four passes are recorded in order; each dimension uses only one, three or five with one written reason; any score below three is marked for rejection; any score of one states the pause and blind review; the ignore list includes loudness, mono compatibility, wrong notes, reverb and stereo width; a collaborator's review is present; and no track audition is used as quality evidence. Then scores work as a screen, not as legal advice or a ranking of artworks.
:::
