---
id: "mastering-ai-tools"
site: "ai"
cat: "A"
title: "母带 AI 工具"
title_en: "AI Mastering Tools"
summary: "自动母带能快速给出可听的结果，但目标响度与动态取舍仍要人定。"
summary_en: "Automatic mastering returns a listenable result fast, but loudness targets and dynamics remain human calls."
level: "core"
tags: ["母带", "自动母带", "响度", "动态"]
tags_en: ["mastering", "automated mastering", "loudness", "dynamics"]
alias: ["自动母带", "AI 母带", "AI mastering"]
order: 6
links: ["[[glossary:lufs]]", "[[glossary:headroom]]", "[[glossary:compressor]]"]
instances: []
sources:
  - https://www.izotope.com/en/products/ozone/engineers
  - https://downloads.izotope.com/guides/iZotopeMasteringGuide_MasteringWithOzone.pdf
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论自动母带助手的工作方式与人工审查，需核对官方功能说明、处理前后对照与响度测量口径；固定曲目试听或浏览器合成音不是助手输出，无法评价建议或音质，因此以可核查资料与自绘图为证据。"
---

::: zh
自动母带工具上传一个混音，几分钟后返回一个更响、更完整的版本。它省时间，也容易让人以为母带只是响度问题。实际上母带要判断动态、频段平衡、段落起伏与交付规格，这些判断不能由工具代替。

## 问题：母带不只是响度

工具通常做均衡匹配、压缩、限幅与响度归一，参照一批训练曲目的统计特征。它倾向于把结果推向平均好听：低频更饱满、高频更亮、整体更响。这对小样很有效，对动态本来就大的音乐则可能过度处理。工具的参考集不包含你的意图，它不知道哪一段应该留白。本页不用曲目试听或合成音作证据：固定的一段 MIDI 不是助手输出，无法评价自动母带建议或音质优劣；依据只取官方说明、可复算步骤与自绘图。

## 读者前提与学习目标

前提：你能导出一条平衡过的立体声混音，知道目标交付场景，并能对齐响度做处理前后比较。学完后你应能做到：说明工具推荐背后的统计逻辑；按场景而不是按最响来选目标；在等响条件下听动态是否保留；写出什么时候改用人工母带。

## 可执行步骤

1. 先平衡混音，别指望母带修混音问题；总线上留 4 到 6 dB 余量。
2. 确认交付场景与响度目标，把目标值写进项目记录，不选最响档。
3. 上传前保留未处理版本，文件名写清工具、版本与目标。
4. 生成两到三个候选，每次只改一个主变量，例如目标响度或参考曲。
5. 处理前后对齐响度再比较，重点听动态段落与留白是否还在。
6. 检查真峰值与格式规格，参考[交付前检查](../delivery-qc/)。
7. 由人耳在手机与监听系统上复核，写下采用或退回的理由。

## 图示：混音决策图

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：小样与动态曲的两种结果

同一工具、同一设置处理两条素材。第一条是只有人声与吉他的小样，返回版更亮更稳，动态损失不明显，可作交付稿。第二条是动态范围较大的器乐曲，弱段被抬起来、强段被限住，首尾几乎一样响，听感变紧。差异不在工具好坏，而在素材是否需要保留起伏。第二条的正确做法是提高余量、换更温和的目标，或者转人工母带。

| 素材 | 工具倾向 | 复核结论 | 下一步 |
|---|---|---|---|
| 人声吉他小样 | 更亮更稳 | 可接受 | 采用 |
| 宽动态器乐曲 | 弱段抬高、强段限住 | 不可接受 | 提高余量或转人工 |
| 同一工具同一设置 | 结果因素材而异 | 不是音质排名 | 按素材决策 |

## 失败案例与排查

- 处理前后一亮一暗就被判为更好：没对齐响度，先按积分响度对齐再听。
- 动态段落被压平：目标过响或压缩过强，换温和目标并保留余量。
- 高频发刺：均衡匹配抬得过多，降低亮度量或换参考曲。
- 低频在小音箱上消失：限幅挤压低频，回混音修低频平衡。
- 参考曲越靠越不像：参考曲响度与编制不同，换同类型素材。
- 每个版本都像同一个模板：工具统计倾向使然，接受它或改用人工处理。

## 练习与验收标准

选一条小样和一条宽动态曲目，各跑一次自动母带，交付未处理版、两到三个候选、一张等响对照表和一份采用或退回的结论。验收标准是：混音平衡且留有余量；目标响度写明场景与数值；候选一次只改一个主变量；处理前后在等响条件下比较；动态段落有明确听感记录；退回时写明改目标还是转人工；工具名称、版本与当时条款已记录。做到这些，工具给出的是可挑选的候选，而不是替你做完决定。
:::

::: en
An automated mastering tool takes a mix and returns a louder, more finished version in minutes. It saves time and tempts you into thinking mastering is a loudness problem. Mastering actually judges dynamics, spectral balance, the arc between sections and delivery standards, and those judgements are not the tool's to make.

## The problem: mastering is more than loudness

These tools usually apply EQ matching, compression, limiting and loudness normalisation against statistics learned from a reference set. They push toward an averaged pleasantness: fuller lows, brighter highs, more level. That works well for demos and can over-process music that is already dynamic. The reference set does not include your intent and does not know which passage should stay empty. This page uses no track audition or synthetic sound as evidence: a fixed MIDI is not an assistant output, so it cannot evaluate the assistant's suggestions or sound quality. The evidence is limited to official documentation, reproducible steps and an original diagram.

## Prerequisites and learning goals

You need a balanced stereo mix, a defined delivery context and the ability to level-match before-and-after comparisons. By the end you should be able to explain the statistics behind a tool's recommendation; choose a target by context rather than by maximum loudness; hear whether dynamics survived at matched level; and state when to switch to human mastering.

## Executable steps

1. Balance the mix first; never expect mastering to fix a mixing problem, and keep 4 to 6 dB of headroom on the bus.
2. Confirm the delivery context and loudness target, and write the target into the project record instead of choosing the loudest setting.
3. Keep an unprocessed version before uploading, naming the tool, version and target in the filename.
4. Generate two or three candidates, changing one main variable at a time, such as the target or the reference.
5. Compare before and after at matched loudness, listening for dynamics and space that may have disappeared.
6. Check true peak and format specifications against the [delivery checklist](../delivery-qc/).
7. Have a human review on a phone and on monitors, recording the reason for accepting or rejecting each version.

## Diagram: the mixing decision map

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a demo and a dynamic piece

The same tool with the same settings processes two pieces. The first is a demo with voice and guitar; the return is brighter and steadier, with little dynamic loss, and can be delivered. The second is a wide-dynamic instrumental; quiet passages are lifted, loud passages are limited, the beginning and end are nearly equally loud, and the result feels tense. The difference is not tool quality but whether the material needs its dynamic arc preserved. For the second piece, increase headroom, choose a gentler target or move to human mastering.

| Material | Tool tendency | Review | Next step |
|---|---|---|---|
| Voice and guitar demo | Brighter and steadier | Acceptable | Deliver |
| Wide-dynamic instrumental | Quiet lifted, loud limited | Unacceptable | More headroom or human mastering |
| Same tool and settings | Results differ by material | Not a quality ranking | Decide per piece |

## Failure cases and troubleshooting

- A brighter version is judged better without level matching: align integrated loudness first.
- Dynamic passages are flattened: the target is too loud or compression too strong; use a gentler target and keep headroom.
- Harsh highs: EQ matching lifted too much; reduce the brightness amount or change the reference.
- Low end vanishes on a small speaker: limiting squeezed the lows; fix low-end balance in the mix.
- The reference never matches: its loudness or ensemble differs; use a similar piece.
- Every version looks like the same template: that is the tool's statistical tendency; accept it or switch to human processing.

## Exercise and acceptance criteria

Take one demo and one wide-dynamic piece, run each through automated mastering, and submit the unprocessed version, two or three candidates, a level-matched comparison table and an accept-or-reject conclusion. Pass when the mix is balanced with headroom; the loudness target names its context and value; each candidate changes one main variable; before and after are compared at matched level; dynamic passages have explicit listening notes; a rejection states whether the target changed or the job moved to human mastering; and the tool name, version and applicable terms are recorded. Then the tool produces candidates to choose from rather than making the decision for you.
:::
