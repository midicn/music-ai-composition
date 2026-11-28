---
id: "interactive-layers"
site: "ai"
cat: "F"
title: "交互分层"
title_en: "Interactive Layers"
summary: "引擎要的是能单独成立、能随时开关的分层文件。"
summary_en: "An engine needs layers that stand alone and can be switched at any bar."
level: "core"
tags: ["分层", "分轨", "循环点", "电平"]
tags_en: ["layers", "stems", "loop points", "levels"]
alias: ["分层配乐", "互动分层", "interactive layers"]
order: 8
links: ["[[glossary:stems]]", "[[glossary:daw]]"]
instances: []
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.fmod.com/docs/2.04/studio/glossary.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论交互层与过渡条件，需要对照引擎事件文档并测试实际多层音频资产；单个曲库 MIDI 不含独立层开关，不能证明运行时分层与切换，因此用可核查的资产规格、操作步骤与自绘图说明，不以曲目试听或合成音作证据。"
---

::: zh
把一首完整混音交给游戏团队，他们没法用。引擎需要在战斗时加鼓、在潜行时只留低频、在剧情时淡出。这些操作要求各层是干净的分轨，有统一的起点、统一的长度、统一的电平。本页不提供曲目试听，而是把分层规格、命名与验收写成可复算的步骤。

## 阻碍在哪

生成工具默认给的是成品混音，拆层往往比重新做还慢。更麻烦的是，成品混音里各声部已经被压在一起，单独取出一层会留下空洞或串音。判断资产是否可用，不能靠「混起来好听」，要靠每层单独听是否成立、叠起来是否打架。

## 读者前提与学习目标

前提：你能导出多个立体声分轨，统一采样率与位深，并能在引擎里开关这些层。学完后你应能做到四件事：按功能而非乐器分层；为每层写清起点、长度、循环点与电平；按命名规范交付；把失败归到层内容、电平、循环点或命名中的一类。

## 它怎么运转

引擎混音和 DAW 混音不一样，它按状态在运行时开关，没有人在旁边推推子。所以每一层必须能单独听而不空，合起来又不打架。层与层之间的电平差要预先设计，否则战斗层一开就盖住对白。循环点、静音段、尾音都要在文件里说清楚，不能靠猜。分层的单位是功能而不是乐器，一把大提琴可能同时属于低频层和旋律层。

## 可执行步骤

1. 按功能分层：低频、和声、旋律、打击、氛围，每层一个立体声文件。
2. 统一采样率与位深，所有层从同一小节开始，长度取整小节。
3. 层内避免长混响，尾音单独留在最后一小节。
4. 预先设定层间电平差，避免战斗层盖住对白。
5. 命名写清项目、状态、层名、BPM、调性、版本，规范见[分轨命名规范](../stem-naming/)。
6. 在文件里写明循环点、静音段与尾音，引擎按说明开关。
7. 交付前把每一层单独听一遍，再全部叠起来听一遍。
8. 把层与状态的对应关系写成说明，随包交付，见[交付到引擎](../delivering-to-engine/)。

## 图示：切点、响度与分层验收

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张时间线的方法同样适用于分层资产：起点、切点与响度目标都要按具体投放规格写明并验收，而不是凭混音时的听感。层的数量控制在五六层以内，再多引擎和人都管不过来。

## 具体案例：五层循环资产

一个 120 BPM、八小节、16 秒的潜行场景，交付五层。每层起点为第 1 小节，长度 16 秒，命名含项目、状态、层名、BPM、调性与版本。清单如下，数值为教学示例，实际按项目规格定。

| 层 | 内容 | 电平目标 | 单独听 | 叠加听 |
|---|---|---|---|---|
| 低频 | 贝斯与低鼓 | -18 LUFS | 成立，不空 | 不盖对白 |
| 和声 | 垫子与持续音 | -22 LUFS | 成立 | 与旋律不冲突 |
| 旋律 | 主题动机 | -20 LUFS | 成立 | 主听层 |
| 打击 | 节奏型，可开关 | -21 LUFS | 成立 | 战斗时加入 |
| 氛围 | 噪声与质感 | -26 LUFS | 成立 | 铺底不抢 |

工具能力按三类记录：官方声明取自引擎文档，编辑实测取自本机按本页步骤导出的资产，编辑推断仅作流程建议；版本、价格、许可与隐私条款按 2026-11-28 核对，不写永久承诺。交付包格式见[交付清单](../delivery-manifest-template/)。

## 失败案例与排查

- 战斗层一开就盖住对白：层间电平差没预先设计，重新设定并复听。
- 单独听某层是空的：层内串音或缺失声部，回到源头重做该层。
- 循环点处有咔哒：尾音没留在最后一小节，或循环点没对齐小节线。
- 层叠起来打架：多个层抢同一频段，按功能重新分配。
- 引擎里找不到对应层：命名缺项目、状态或版本，按规范重命名。
- 层数太多管不过来：合并功能相近的层，控制在五六层以内。

## 练习与验收标准

做一个八小节、四到六层的循环场景，按上面八步导出并交付说明，附单独听与叠加听各一份记录。验收标准是：按功能分层；各层采样率、位深、起点与长度一致；循环点与尾音写明；层间电平差有记录；命名含项目、状态、层名、BPM、调性与版本；每层单独听成立且叠加不打架；失败能归到层内容、电平、循环点或命名中的一类。做到这些，交付的才是引擎能用的资产，而不是一首好听却拆不开的混音。
:::

::: en
Hand a game team a finished mix and they cannot use it. The engine needs to add drums in combat, leave only low end in stealth, fade out under a story beat. That requires clean layers with one start point, one length and one level. This page offers no track audition. It turns layer specifications, naming and acceptance into reproducible steps.

## Where it blocks

Generation tools deliver a finished mix, and separating it afterwards often takes longer than rebuilding it. Worse, the parts in a finished mix are already glued together, so pulling out one layer leaves holes or bleed. An asset cannot be judged by how good it sounds when summed; it has to stand alone and still fit when stacked.

## Prerequisites and learning goals

You need to export several stereo stems with matching sample rate and bit depth, and an engine that can switch them on and off. By the end you should be able to split by function rather than instrument; state the start, length, loop point and level of every layer; deliver with consistent names; and classify a failure as a layer-content, level, loop-point or naming problem.

## How it runs

Engine mixing differs from DAW mixing. It switches stems on and off at runtime with nobody riding a fader, so every layer must sound complete on its own and still fit when stacked. Level differences between layers have to be designed in advance, or the combat layer buries dialogue the moment it starts. Loop points, silence and tails must be stated in the file rather than guessed. Layers are divided by function, not by instrument; a single cello may belong to both the low layer and the melody layer.

## Executable steps

1. Split by function: low end, harmony, melody, percussion, atmosphere, one stereo file each.
2. Match sample rate and bit depth; start every layer at the same bar and keep lengths to whole bars.
3. Avoid long reverb inside a layer and leave tails in the final bar.
4. Design level differences in advance so the combat layer never buries dialogue.
5. Name files with project, state, layer, BPM, key and version; see [stem naming](../stem-naming/).
6. State loop points, silence and tails in the file so the engine switches correctly.
7. Listen to each layer alone before delivery, then to all of them together.
8. Ship a note mapping every layer to its states; see [delivering to engine](../delivering-to-engine/).

## Diagram: edit points, loudness and layer acceptance

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The same discipline applies to layered assets: write down start points, cut points and loudness targets against the actual placement specification, rather than trusting how the mix felt while you were building it. Keep the count to five or six; beyond that neither the engine nor the team can track them.

## Worked case: five loop layers

A stealth scene at 120 BPM runs eight bars or sixteen seconds and ships in five layers. Every layer starts at bar 1 and runs sixteen seconds, with names carrying project, state, layer, BPM, key and version. The list below is a teaching example; tune it to your project's specification.

| Layer | Content | Level target | Alone | Stacked |
|---|---|---|---|---|
| Low end | Bass and low drums | -18 LUFS | Complete, not empty | Does not mask dialogue |
| Harmony | Pad and sustained tones | -22 LUFS | Complete | No clash with melody |
| Melody | Theme motif | -20 LUFS | Complete | Focus layer |
| Percussion | Rhythm, switchable | -21 LUFS | Complete | Added in combat |
| Atmosphere | Noise and texture | -26 LUFS | Complete | Bed that does not intrude |

Record tool capability in three categories: official statements come from engine documentation, editorial tests come from assets exported by the steps on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made. See the [delivery manifest](../delivery-manifest-template/) for package format.

## Failure cases and troubleshooting

- The combat layer buries dialogue: level differences were not designed in; reset them and listen again.
- A layer sounds empty alone: bleed or a missing part; take that layer back to the source.
- A click at the loop point: the tail is not in the final bar, or the loop point misses a bar line.
- Layers clash when stacked: several compete for the same band; reassign by function.
- The engine cannot find a layer: the name lacks project, state or version; rename to the convention.
- Too many layers to manage: merge similar functions and stay within five or six.

## Exercise and acceptance criteria

Build an eight-bar, four-to-six-layer loop, export it through the eight steps with a mapping note, and attach one solo-listening record and one stacked-listening record. Pass when layers are split by function; sample rate, bit depth, start and length match across layers; loop points and tails are stated; level differences are recorded; names carry project, state, layer, BPM, key and version; every layer stands alone and fits when stacked; and each failure is classified as layer content, level, loop point or naming. Then you have delivered something the engine can actually use, not a nice mix that cannot be taken apart.
:::
