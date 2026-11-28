---
id: "bus-processing-ai"
site: "ai"
cat: "D"
title: "总线处理"
title_en: "Bus Processing"
summary: "总线胶合对 AI 素材是双刃，已经压平的东西再压只会更死"
summary_en: "Glue and saturation can flatter AI material, but compressing an already flat mix only makes it flatter."
level: "core"
tags: ["总线", "胶合", "饱和", "压缩"]
tags_en: ["bus", "glue", "saturation", "compression"]
alias: ["总线压缩", "胶合", "bus glue"]
order: 3
links: ["[[glossary:bus]]", "[[glossary:compressor]]", "[[glossary:parallel-compression]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/mixing/
  - https://www.ableton.com/en/manual/live-audio-effect-reference/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论总线压缩、并联与饱和的取舍，需要核对实际路由、增益衰减与处理前后音频；固定播放一条 MIDI 无法提供总线胶合的对照证据，因此只用可核查的操作步骤与自绘决策图。"
---

::: zh
总线压缩和饱和是混音里最容易上瘾的两件事：挂上之后整体立刻像一首歌。但 AI 素材往往已经在生成端被限幅与压平，再叠一层总线处理，得到的不是胶合，而是发闷、抽吸和瞬态丢失。本页用可核查的步骤判断它到底有没有在做事。

## 难在哪

挂上总线压缩，鼓更紧、人声更贴，这种即时反馈很容易让人误判。问题在于 AI 输出常带着一层预置的动态压缩与饱和，弱段已经被抬起、强段已经被压住。再压一次，压缩器只能跟着剩下的最强瞬态走，微动态被削光；饱和又会把中高频填满，让表头更响。响度变高不是变好，只是变响，两者必须靠电平对齐后的对照分开。

## 读者前提与学习目标

前提：你能把若干分轨汇到一条总线上，会旁路插件并读取增益衰减表，能导出两段等长的对照音频。学完后你应能做到四件事：用峰均比判断总线压缩是否真的在工作；把增益衰减控制在 1 到 2 dB；用并联结构保留原始瞬态；在素材已经过平时改用音量自动化而不是继续加压。工具表述分三类：官方声明来自厂商手册，编辑实测来自本机小样本，编辑推断会明确标注；版本、价格、许可与隐私按核验日 2026-11-28 核对，不作永久承诺。

## 它怎么运转

胶合来自共享的增益衰减：各声部在同一时间轻微起伏，形成微动态。素材本身没有起伏时，压缩器会追着最强的瞬态走，弱段被抬、强段被压，听感反而更平。饱和加入谐波，增加密度与存在感，但也会抬高表头响度。AI 素材常已过一层限幅与饱和，再叠一次属于重复处理，谐波在 1 到 3 kHz 堆积，久听刺耳。

顺序比插件本身重要：先修源头分轨，再做总线，最后才谈母带。相关概念见[增益结构](../gain-staging-ai/)与[母带处理](../mastering-ai-generated/)，动态取舍见[动态范围取舍](../dynamic-range-decisions/)。

## 图示：混音决策顺序

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先把总线压缩旁通，导出一段十到二十秒的对照。
2. 量峰均比，也看增益衰减表；差值小于 1 dB 就说明插件只在染色，不在工作。
3. 若要用，启动设在 30 ms 左右，释放用自动或 200 到 400 ms，增益衰减控制在 1 到 2 dB。
4. 优先试并联：压过的信号垫在干净信号下面，比例从 20% 起，保留原始瞬态。
5. 饱和只给鼓组或某一个高频层，混入 10% 到 20%，不要铺满总线。
6. 每次切换都把输出电平对齐，再听十秒，避免把更响当成更好。
7. 素材已经很平就跳过总线压缩，把动态交给逐轨音量自动化。

## 具体案例：一条过平的铺底

一段 AI 生成的三十秒铺底，接上总线压缩后表头峰值没变，峰均比只差 0.6 dB，但增益衰减峰值到了 4 dB。按上面步骤旁通重听，低频反而更清楚，说明原处理只是在削瞬态。改用并联：干声 100%、湿声从 20% 起，增益衰减压在 1.5 dB，峰均比差 1.4 dB；再把饱和只放在鼓组，混入 15%。

| 环节 | 记录值 | 判定 |
|---|---|---|
| 旁通峰均比差 | 0.6 dB | 插件只在染色 |
| 原增益衰减峰值 | 4 dB | 过量，需回退 |
| 并联湿声比例 | 20% | 保留原始瞬态 |
| 并联增益衰减 | 1.5 dB | 可控范围 |
| 饱和混入 | 鼓组 15% | 不铺满总线 |
| 对照电平 | 已对齐 | 可比较 |

## 失败案例与排查

- 挂上就更响、却说不出好在哪：先电平对齐再听；看峰均比而不是看表头峰值。
- 鼓的攻击变软：启动太快或增益衰减过深，放慢到 30 ms、把衰减压回 1 到 2 dB。
- 出现抽吸：释放过短或侧链过深，改到 200 到 400 ms 并减小侧链量。
- 中高频刺耳：饱和重复叠加，检查生成端是否已处理，只在一个声部保留饱和。
- 并联后低频糊：湿声比例过高，从 20% 往下调，并在湿声路径高通低频。
- 换了监听又不对：回到单声道与手机复听，确认问题不在监听环境。

## 练习与验收标准

取一段 AI 生成的三十秒混音，按七个步骤做一轮总线处理，交付旁通对照、参数表和一段电平对齐后的 A/B 说明。验收标准是：写出峰均比差值；增益衰减不超过 2 dB；至少试过一次并联并记录比例；饱和只作用于一个声部；每次对照都电平对齐；若素材过平，明确写出跳过总线压缩而改用自动化的理由。做到这些，你判断的是胶合，不是插件带来的响度错觉。
:::

::: en
Bus compression and saturation are the two most addictive moves in mixing: engaged, the mix instantly sounds like a record. But AI material often arrives already limited and flattened, and a second bus pass yields not glue but dullness, pumping and lost transients. This page gives checkable steps for deciding whether the processor is doing anything at all.

## Where it gets hard

Engaging a bus compressor gives immediate feedback: drums tighten, the vocal sits closer, and that feedback is easy to misread. AI output commonly carries a generation-side compressor and limiter, so weak passages are already lifted and strong ones already held down. Compress again and the processor chases the strongest remaining transient, erasing micro-dynamics; saturation fills the upper mids at the same time. A higher meter reading is not an improvement, only loudness, and the two must be separated with level-matched comparison.

## Prerequisites and learning goals

You need a bus with several routed tracks, the ability to bypass a plug-in and read its gain-reduction meter, and the means to export two equal-length comparison clips. By the end you should be able to judge from crest factor whether bus compression is working; keep gain reduction at 1 to 2 dB; preserve transients with a parallel structure; and choose volume automation over more compression when the material is already flat. Tool claims are labelled in three ways: official statements from vendor manuals, editor measurements from small local tests, and explicitly marked editorial inference. Version, price, licence and privacy were checked on 2026-11-28 and are not permanent promises.

## How it runs

Glue comes from shared gain reduction, which makes parts rise and fall together by a small amount and creates micro-dynamics. When the source has no such movement, the compressor follows the loudest transient, lifting weak passages and pressing strong ones, so the mix reads flatter. Saturation adds harmonics, density and presence, but also raises indicated loudness. AI output often arrives after one round of limiting and saturation, so a second round is repeated processing, with harmonics piling up between 1 and 3 kHz.

Order matters more than the plug-in: repair source stems first, work on the bus second, and discuss mastering last. See [gain staging](../gain-staging-ai/) and [mastering](../mastering-ai-generated/), with dynamic trade-offs in [dynamic range decisions](../dynamic-range-decisions/).

## Diagram: the mixing decision order

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Executable steps

1. Bypass the bus compressor and export a ten-to-twenty-second reference.
2. Measure crest factor and read gain reduction; a difference under 1 dB means the plug-in is colouring, not working.
3. If you keep it, set attack around 30 ms, release to auto or 200 to 400 ms, and hold gain reduction at 1 to 2 dB.
4. Try parallel first: place the compressed signal under the clean one, starting at 20%, so transients survive.
5. Put saturation only on drums or one high-frequency layer at 10 to 20%, never across the whole bus.
6. Level-match every switch and listen for ten seconds, so louder is not mistaken for better.
7. If the material is already flat, skip bus compression and move dynamics to per-track volume automation.

## Worked case: a flat pad

A thirty-second AI pad showed an unchanged peak but only a 0.6 dB crest-factor difference with the bus compressor engaged, while gain reduction peaked at 4 dB. Bypassing it made the low end clearer, so the original processing was only shaving transients. Parallel compression was substituted: dry at 100%, wet from 20%, gain reduction at 1.5 dB and a 1.4 dB crest difference. Saturation was kept on drums only, blended at 15%.

| Stage | Recorded value | Verdict |
|---|---|---|
| Bypassed crest difference | 0.6 dB | Colouring only |
| Original gain-reduction peak | 4 dB | Excessive, roll back |
| Parallel wet level | 20% | Keeps transients |
| Parallel gain reduction | 1.5 dB | Controllable |
| Saturation blend | Drums at 15% | Not across the bus |
| Comparison level | Matched | Comparable |

## Failure cases and troubleshooting

- Louder with no explainable gain: level-match before listening and read crest factor, not peak.
- Soft drum attacks: attack too fast or reduction too deep; move to about 30 ms and back off to 1 to 2 dB.
- Pumping: release too short or sidechain too deep; move to 200 to 400 ms and reduce the sidechain amount.
- Harsh upper mids: saturation stacked twice, so check the generated source and keep saturation on one element.
- Muddy low end in parallel: wet level too high; lower it from 20% and high-pass the wet path.
- Different verdicts on other monitors: recheck in mono and on a phone to rule out the playback environment.

## Exercise and acceptance criteria

Take a thirty-second AI mix and run one bus pass through the seven steps. Submit a bypass comparison, a parameter sheet and a level-matched A/B note. Pass when the crest-factor difference is written down; gain reduction stays at or under 2 dB; a parallel trial with its ratio is recorded; saturation touches only one element; every comparison is level-matched; and a flat source produces an explicit reason to use automation instead. Then you are judging glue rather than the loudness illusion a plug-in creates.
:::
