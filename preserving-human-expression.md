---
id: "preserving-human-expression"
site: "ai"
cat: "E"
title: "保留人味"
title_en: "Preserving Human Expression"
summary: "机器越准，人味越少，呼吸、弹性速度和微小偏差要故意留"
summary_en: "The more precise the machine, the less human it sounds; keep breaths, rubato and small errors on purpose."
level: "core"
tags: ["表情", "弹性速度", "呼吸", "人性化"]
tags_en: ["expression", "rubato", "breath", "humanisation"]
alias: ["人味", "表情保留", "human feel"]
order: 10
links: ["[[glossary:rubato]]", "[[glossary:vibrato]]", "[[glossary:dynamics]]"]
instances: []
sources:
  - https://www.ableton.com/en/live-manual/12/using-grooves/
  - https://helpcenter.celemony.com/M5/doc/melodyneAssistant5/en/M5tour_QuickStart_assistant?env=live
updated: "2026-11-28"
example_mode: "references"
example_basis: "演奏表情要比较同一演奏在量化、力度和音高编辑前后的变化，并记录参数；无关曲目的播放不能证明某次处理保留或损失了表情，故用可核查的参数对照与自绘图作证据。"
---

::: zh
量化、修音、对齐，每一步都在去掉偏差。偏差去掉之后，拍子准了，音也准了，听起来却像演示文件。本页不提供曲目试听，因为播放一段成品无法说明某次处理保留或损失了表情；判断只取自同一素材的处理前后对照与下面这些可核查的步骤。

## 问题：量化修音把人味修没了

人味不是玄学，它是几类可以被指认的偏差，能被去掉，也能被故意放回去。把人声修到完美，往往先失去的是换气声；把所有音符吸到网格，往往先失去的是触键的轻重。要保留它，先要能指出它在哪里。

## 读者前提与学习目标

前提：你有一份自己演奏或生成的 MIDI/人声素材，并能在 DAW 里编辑时序、力度与包络。学完后你应能做到四件事：指出人味来自时间、力度、噪声哪三类偏差；对同一素材做可对照的处理前后版本；按可听结果而非默认值保留偏差；为用到的歌声路线记录署名与授权。

## 背后的机制：时间、力度、噪声

表情主要来自三处。时间，rubato 的借与还，旋律相对伴奏的提前或延后。力度，不是音量，是触键和气息的变化，同一个音弹两次不会一样。噪声，换气、指法、弓噪、踏板，这些声音不写进谱子，却告诉听众这是一个人在演奏。听众靠这些线索判断演奏者是否投入，而不是靠音准表。机器的默认是取平均，平均恰好把这三处一起抹平，而且抹得很均匀。

## 可执行步骤

1. 留偏差：不要全量化，留十到二十毫秒的偏差；长音结尾做渐弱，不要一刀切。
2. 留换气：每个乐句留换气口，管乐尤其明显，弦乐也要留；不要把所有噪声都降掉。
3. 多遍拼：同一段录三遍，用不同的力度与时间，再挑着拼，不要只留最准的那一遍。
4. 成句：力度变化要成句，不要一个字一个音量；rubato 要有借有还，快的地方后面要补回来。
5. 轻处理：给生成部分手动加百分之五左右的时间与力度变化，别用同一个种子重复；保留一点手指离开琴键的噪声。
6. 并排听：把手录版和全自动版并排听，差异就是你要保留的东西；按听感决定保留量，不按默认值。

## 图示：先分清歌声路线

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

要保留人声表达，先分清输入是语音驱动克隆、歌声库角色还是通用文本到歌声；三者在可控性、署名与风险上不同。混用路线时分别记录授权，平台许可不等于著作权，也不等于不侵权。

## 具体案例：一段人声的三次处理

同一段八小人声，分别做三种处理，只靠并排听判断哪种保留了表情。下表是教学用的参数假设，实际保留量以听感为准。

| 处理 | 量化/修音设置 | 保留的偏差 | 听感结果 |
|---|---|---|---|
| 全自动 | 全量化、力度归一 | 几乎无 | 像演示文件 |
| 轻度 | 六成量化、渐弱保留 | 换气、十毫秒偏差 | 接近演奏 |
| 手动修 | 只修错音、rubato 借还 | 力度成句、指法噪声 | 最像真人 |

## 失败案例与排查

- 听起来像演示文件：先查是否全量化与力度归一，再按上表逐级减少处理。
- 换气声被降噪掉：把降噪量调低，手动保留乐句间的气口。
- rubato 只有快没有还：检查后段是否补回时间，借与要成对出现。
- 力度一字一音量：改成成句的包络，让同一音的两次演奏不同。
- 混用歌声路线却漏记授权：按图逐条记录署名与授权来源；平台条款不替代权利核验。

## 练习与验收标准

取一段自己演奏或生成的八小节素材，做全自动、轻度、手动修三个版本，写出每个版本的参数并把三版并排盲听，记录你选择哪一版及理由。验收标准是：三版来自同一素材且参数可复算；明确指出时间、力度、噪声三类偏差各保留了多少；rubato 有借有还；换气与指法噪声未被全部抹掉；用到歌声路线时记录了署名与授权；结论来自并排听感而不是默认值。
:::

::: en
Quantising, tuning and aligning each remove deviation. Once the deviations are gone, the beat is exact and the pitch is exact, and the result sounds like a demonstration file. This page offers no track audition, because playing a finished piece cannot show whether a given process kept or lost expression; the judgement rests on before-and-after comparisons of the same material and the checkable steps below.

## The problem: quantising and tuning erase the human touch

Human feel is not mysterious. It consists of identifiable deviations that can be removed and can also be put back deliberately. Tune a vocal to perfection and the first thing lost is often the breath; snap every note to the grid and the first thing lost is the weight of the touch. To keep it, you must first be able to point to where it lives.

## Prerequisites and learning goals

You need a MIDI or vocal passage you played or generated and a DAW that can edit timing, velocity and envelopes. By the end you should be able to name the three classes of deviation, time, dynamics and noise; make comparable before-and-after versions of the same material; keep deviations by ear rather than by default; and record credit and licence for any voice route you use.

## The mechanism: time, dynamics, noise

Expression comes from three places. Time: rubato borrowing and repaying, melody arriving slightly ahead of or behind the accompaniment. Dynamics: not loudness but changes of touch and breath, so the same note played twice is never identical. Noise: breaths, finger noise, bow noise, pedal, sounds that never appear in the score yet tell a listener a person is playing. A machine defaults to the average, and the average flattens all three at once, very evenly.

## Executable steps

1. Keep deviation: do not quantise everything; leave ten to twenty milliseconds of deviation and fade the ends of long notes instead of cutting them.
2. Keep breaths: leave a breath at every phrase, obvious in wind playing and still necessary in strings; do not remove all noise.
3. Assemble from takes: record a passage three times with different weight and timing, then assemble from the best moments rather than keeping the most accurate take.
4. Shape phrases: make dynamic changes phrase-shaped rather than one volume per word; let rubato pay back what it borrows, so a rush is recovered later.
5. Process lightly: add roughly five percent timing and velocity variation to generated parts by hand, avoid repeating the same seed, and keep a little finger-off-key noise.
6. Compare side by side: listen to the played version against the fully automatic one; the difference is what you are trying to keep, and the amount is decided by ear, not by default.

## Diagram: identify the voice route first

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

To keep vocal expression, first tell whether the input is speech-driven cloning, a voicebank character or general text-to-singing; the three differ in control, credit and risk. When routes are mixed, record rights for each one: platform terms are not copyright ownership and not a guarantee of non-infringement.

## Worked case: three passes on one vocal

Take one eight-bar vocal and process it three ways, judging by side-by-side listening which pass keeps the expression. The settings below are teaching assumptions; the amount to keep is decided by ear.

| Pass | Quantise and tune | Deviation kept | Result |
|---|---|---|---|
| Full automation | Full quantise, normalised velocity | Almost none | Sounds like a demonstration file |
| Light | Sixty percent quantise, fades kept | Breaths, ten-ms deviation | Close to a performance |
| Manual repair | Fix wrong notes only, rubato paid back | Phrase-shaped dynamics, finger noise | Most human |

## Failure cases and troubleshooting

- Sounds like a demonstration file: check for full quantisation and normalised velocity first, then reduce processing step by step using the table.
- Breaths removed by denoising: lower the denoise amount and restore phrase breaths by hand.
- Rubato only rushes: check that later bars repay the time, so borrowing and paying back come in pairs.
- One volume per word: shape a phrase envelope so the same note played twice differs.
- Mixed voice routes with missing rights: record credit and licence for each route using the diagram; platform terms do not replace rights checks.

## Exercise and acceptance criteria

Take an eight-bar passage you played or generated, make fully automatic, light and manually repaired versions, write each version's parameters and blind-compare the three side by side, then record which you chose and why. Pass when all three come from the same material with reproducible parameters; you state how much of each deviation class, time, dynamics and noise, was kept; rubato both borrows and repays; breaths and finger noise are not fully erased; voice routes have recorded credit and licence; and the conclusion comes from side-by-side listening rather than defaults.
:::
