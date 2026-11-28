---
id: "breath-and-phrasing"
site: "ai"
cat: "E"
title: "换气与句读"
title_en: "Breath and Phrasing"
summary: "气口决定句子怎么被听懂，合成人声默认不会替你呼吸"
summary_en: "Breath marks decide how a line is understood, and a synthetic voice will not breathe for you."
level: "core"
tags: ["换气", "句读", "连断", "句尾"]
tags_en: ["breath", "phrasing", "legato", "line endings"]
alias: ["气口", "呼吸", "breath marks"]
order: 143
links: ["[[instrument:voice]]", "[[glossary:legato]]", "[[glossary:phrase]]"]
instances: []
sources:
  - https://docs.acestudio.ai/
  - https://www.vocaloid.com/en/
updated: "2026-11-28"
example_mode: "references"
example_basis: "换气与句读是否自然，需要查声库编辑功能并对真实歌声渲染做逐句审听；不唱歌词的 MIDI 音色没有音素与气口，试听一条旋律无法证明分句、句尾收法或辅音落点成立。"
---

::: zh
一句歌词没有逗号，歌手也会在某处换气，听者靠这个气口把句子切成意思。合成人声默认按音符切，不管语义，于是该连的地方断了，该断的地方一口气拖到底。判断一条人声自不自然，先不看音色，数一数它在哪几处呼吸。本页把五个可调项、参数范围与返工步骤写成清单，依据来自声库文档与真实歌声审听，不拿 MIDI 音色当证据。

## 问题：气口就是标点

气口位置决定句子怎么被切开，也就决定意思。合成人声按音符断句，不按语法边界，长句一口气拖到底，短句被切成碎块。这跟音色无关：一把很漂亮的嗓子照样能把意思唱错。声库能改哪些参数属于官方声明，核验日 2026-11-28；关于哪处最容易露馅的判断来自编辑实测与推断，不是厂商承诺。

## 读者前提与学习目标

前提：你能导出带歌词的合成人声，并能逐句审听、改动气口或重叠参数。学完应做到四件事：把气口位置与气口长度分开调；说出五个可调项各自的作用与过头后果；按快歌慢歌给出长度取值；在句尾仍假时定位到收力或辅音起点，而不是继续乱加呼吸声。

## 五个能改的地方

气口位置、气口长度、字间连断、句尾收法，还有辅音起点。位置由歌词和旋律共同决定，通常落在语法边界，一句六到十个音节；长度给八十到二百毫秒，太短听不出换气，太长拍子就散。重叠二十到六十毫秒，多了糊字，少了像蹦字。句尾最考验，长音要提前收力，短句要留一点余气，硬切会露馅。辅音提前十到三十毫秒，多了像抢拍。

| 参数 | 作用 | 常见做法 | 过头会怎样 |
|---|---|---|---|
| 气口位置 | 决定分句与语义 | 落在语法边界，每六到十音节一处 | 太密像喘，太疏像念经 |
| 气口长度 | 做出换气感 | 八十到二百毫秒 | 超过半拍，节奏就散 |
| 字间重叠 | 控制连断 | 二十到六十毫秒 | 多了糊字，少了像蹦字 |
| 句尾衰减 | 收住一句 | 在最后一拍内收完 | 拖长显假，切早显硬 |
| 辅音起点 | 咬字落在拍前 | 提前十到三十毫秒 | 多了像抢拍 |

## 可执行步骤

1. 先把歌词按语法边界分句，一句六到十个音节，标出气口位置。
2. 按歌曲速度定气口长度：快歌取八十到一百二十毫秒，慢歌可到二百毫秒。
3. 调字间重叠，先取二十到六十毫秒的中值，逐句听连断是否自然。
4. 处理句尾：长音提前半拍收力，短句留一点余气，不硬切。
5. 把辅音起点提前十到三十毫秒，让字头落在拍前一点点。
6. 每次只改一个参数，重听同一句，确认改动是否真的变好。
7. 把通过的参数做成模板，下一句直接套，并记下声库版本与核验日。

## 图示：先看输入再选路线

语音驱动克隆、歌声库角色与通用文本到歌声，三条路线的输入、可控性、署名与风险不同。气口能否直接编辑，取决于所选路线与声库功能；混用多条路线时，授权要分别记录。

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一句九音节歌词的返工

一句九个音节的歌词被唱成一整口气，意思听不出来。第一次把气口放在第五音节后，听者仍把后半句并到前半句；第二次把气口移到语法边界，也就是第四音节后，长度设一百二十毫秒，句意立刻清楚。第三次句尾仍显假，问题不在气口，而在最后一个音唱满时值后突然停；改成提前半拍收力并留余气后通过。

| 轮次 | 改动 | 结果 | 归类 |
|---|---|---|---|
| 第一次 | 气口放在第五音节后 | 句意仍混 | 位置错 |
| 第二次 | 移到第四音节后，一百二十毫秒 | 句意清楚 | 通过 |
| 第三次 | 句尾仍显假 | 硬件收力问题 | 句尾衰减 |
| 第四次 | 提前半拍收力留余气 | 通过 | 可做成模板 |

## 失败案例与排查

- 气口加太密：听起来像喘不上气，回到语法边界，一句六到十音节一处。
- 乱加呼吸声求自然：贴上去的呼吸反而露馅，先调气口位置与长度，不加噪声。
- 快歌用了慢歌气口长度：压掉拍点，快歌取八十到一百二十毫秒。
- 合唱每句都换气：几条线一起呼吸整齐得可疑，为声部错开气口。
- 句尾硬切：不是气口问题，改成提前半拍收力并留一点余气。
- 把唱歌模板套到口播：念白、旁白与歌唱规则不同，分开做模板。

## 练习与验收标准

选一句六到十个音节的歌词，按上面七步做一轮返工，交付分句标注、五参数表、四轮改动记录与一份模板。验收标准是：气口落在语法边界；长度按歌速取值且不超过半拍；重叠与辅音起点在给定范围内；句尾提前收力且留余气；每次只改一个参数；四轮记录各有归类与结论；模板写明声库版本与核验日；未通过的句子明确写原因。路线对比见[口音与语言](../accent-and-language/)，人声后期见[人声修音](../vocal-tuning-ai/)。做到这些，你调的是句子怎么被听懂，而不是把音色调得更响亮。
:::

::: en
A line of lyrics has no comma printed on it, yet a singer breathes somewhere and the listener uses that break to parse the sentence. A synthetic voice cuts on notes rather than meaning, so it joins what should break and holds what should close. To judge whether a take sounds human, count the breaths before judging the tone. This page turns five adjustable items, parameter ranges and rework steps into a list, grounded in voicebank documentation and real sung renders rather than a MIDI timbre.

## The problem: a breath is punctuation

Breath position decides how a line is split and therefore what it means. A synthetic voice breaks on notes, not syntax, dragging long lines through in one breath and chopping short ones. This has nothing to do with timbre: a beautiful voice can still sing the wrong meaning. Which parameters a voicebank exposes is an official statement verified on 2026-11-28; where a take most often gives itself away is editorial testing and inference, not a vendor promise.

## Prerequisites and learning goals

You can export a synthetic vocal with lyrics and can re-listen line by line while changing breath or overlap settings. By the end you should be able to separate breath position from breath length; name the five adjustable items with their effects and failure modes; choose lengths for fast and slow songs; and locate a still-fake ending in decay or consonant onset instead of adding random breath noise.

## Five things to change

Breath position, breath length, note overlap, line ending and consonant onset. Position follows lyrics and melody, usually a syntactic boundary with one breath every six to ten syllables. Length runs from eighty to two hundred milliseconds: too short and the breath disappears, too long and the pulse sags. Overlap runs twenty to sixty milliseconds: more smears words, fewer makes them jump. Endings are hardest, because a long note has to release early and a short one keeps a little air. Consonants arrive ten to thirty milliseconds early; more sounds like rushing.

| Parameter | What it does | Common practice | When pushed too far |
|---|---|---|---|
| Breath position | Parses the phrase | On a syntactic boundary, every six to ten syllables | Too frequent reads as gasping, too rare as chanting |
| Breath length | Creates the intake | Eighty to two hundred milliseconds | Past half a beat, the pulse falls apart |
| Note overlap | Controls joins | Twenty to sixty milliseconds | More smears words, less makes them jump |
| Ending decay | Closes the phrase | Finish inside the last beat | Drawn out sounds fake, cut early sounds stiff |
| Consonant onset | Places the attack | Ten to thirty milliseconds ahead of the beat | Too far ahead sounds like rushing |

## Executable steps

1. Split the lyrics at syntactic boundaries, six to ten syllables per line, and mark breath positions.
2. Set breath length by tempo: eighty to one hundred twenty milliseconds for fast songs, up to two hundred for slow ones.
3. Set note overlap near the middle of twenty to sixty milliseconds and listen to each join.
4. Treat endings: release a long note half a beat early, keep a little air on a short one, and never hard-cut.
5. Move consonant onset ten to thirty milliseconds early so the attack lands just before the beat.
6. Change one parameter at a time and re-listen to the same line to confirm the change helped.
7. Turn approved settings into a template for the next line, recording the voicebank version and verification date.

## Diagram: identify the input, then choose a route

Speech-driven cloning, voicebank characters and general text-to-singing differ in input, control, credit and risk. Whether breaths can be edited directly depends on the chosen route and voicebank features; when several routes are combined, rights must be recorded for each.

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: reworking a nine-syllable line

A nine-syllable line was sung in one breath and the meaning was lost. The first breath was placed after the fifth syllable and listeners still merged the halves. The second moved it to the syntactic boundary after the fourth syllable at one hundred twenty milliseconds, and the line became clear. A third listen found the ending still fake, not because of the breath but because the last note was filled to its full value and stopped; releasing half a beat early with a little air passed.

| Pass | Change | Result | Class |
|---|---|---|---|
| First | Breath after the fifth syllable | Meaning still merged | Wrong position |
| Second | Moved after the fourth, 120 ms | Meaning clear | Pass |
| Third | Ending still fake | Decay at the last note | Ending decay |
| Fourth | Released half a beat early with air | Pass | Saved as template |

## Failure cases and troubleshooting

- Breaths packed too closely: they sound like panic; return to the syntactic boundary and six to ten syllables.
- Breath noise added for realism: pasted noise gives the take away; fix position and length first and add no noise.
- A slow-song breath length used in a fast song: it covers the beat; use eighty to one hundred twenty milliseconds.
- A breath on every backing line: several lines breathing together sound suspiciously tidy, so stagger them.
- A hard cut at the ending: that is not a breath fault; release half a beat early and leave a little air.
- A singing template applied to voice-over: narration and singing follow different rules, so keep separate templates.

## Exercise and acceptance criteria

Take a line of six to ten syllables and run one rework through the seven steps. Submit the split marking, a five-parameter table, four rounds of changes and one template. Pass when breaths land on syntactic boundaries; length follows the tempo and stays under half a beat; overlap and consonant onset stay inside the given ranges; endings release early with air; one parameter changed per round; each round has a class and a conclusion; the template records the voicebank version and verification date; and failed lines state why. Compare routes in [accent and language](../accent-and-language/) and finishing in [vocal tuning](../vocal-tuning-ai/). Then you are shaping how the line is understood, not merely making the timbre louder.
:::
