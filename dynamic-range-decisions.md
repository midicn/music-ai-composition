---
id: "dynamic-range-decisions"
site: "ai"
cat: "D"
title: "动态范围取舍"
title_en: "Choosing a Dynamic Range"
summary: "AI 素材天生偏平，留多少起伏是审美决定，不是参数默认"
summary_en: "AI material is born flat, and how much contrast to keep is an aesthetic call rather than a setting."
level: "core"
tags: ["动态范围", "段落对比", "音量自动化", "峰均比"]
tags_en: ["dynamic range", "section contrast", "volume automation", "crest factor"]
alias: ["动态取舍", "动态对比", "dynamic range"]
order: 6
links: ["[[glossary:dynamics]]", "[[glossary:compressor]]", "[[glossary:loudness-war]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/live-audio-effect-reference/
  - https://tech.ebu.ch/publications/r128
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论实际音频的动态和响度描述，需要结合处理链、表计与真实段落检查；普通 MIDI 试听不能证明压缩量、母带动态或节目响度达标。"
---

::: zh
AI 生成的音乐常常从头到尾一样满。主歌和副歌的差别只在配器，不在力度。直接压成母带，听起来专业却没有起伏。另一头，为了制造对比硬拉音量，又会做出抽吸和忽大忽小的假动态。留多少动态，是一个取舍，不是参数默认值。本页不提供曲目试听或合成音作证据，因为普通 MIDI 不包含真实段落电平、表计读数和压缩处理链；判断只依据处理标准、操作步骤与自绘决策图。

## 问题：为什么要做取舍

动态不足的成品有两个极端。一端是全程满负荷：每一段都在同一个响度平台上，副歌没有到来的感觉，听三分钟后注意力涣散。另一端是硬造对比：把主歌拉得很低、副歌推得很高，得到的是音量跳变而不是音乐起伏，还伴随压缩器的抽吸。真正的问题是，AI 生成环节往往已经做了限幅与密度归一化，把原本可能存在的起伏抹平，所以你在后期面对的不是“如何保留所有动态”，而是“在已经变平的材料上，重新决定哪几处该有落差”。这个决定必须写在工程里，而不能交给默认预设。

## 读者前提与学习目标

前提：你能导出带分轨的音频工程，看到响度表与真峰值表，并能写音量自动化。学完后你应能做到四件事：区分宏观段落动态与微观峰均比；用自动化写出段落落差而不是用压缩挤出来；按用途确定响度范围目标；用低音量复听判断动态是否依赖音量撑着。

## 背后的原理

动态分两层。宏观是段落之间的电平差，微观是音符与瞬态之间的峰均比。AI 素材通常宏观平、微观也平，因为生成时按固定密度输出，后处理又做了限幅。压缩能缩小动态，不能创造动态：它把已经存在的峰值压低，让整体更均匀，却不会凭空制造段落之间的落差。真正的起伏来自编曲密度、演奏力度和音量自动化，压缩只负责把已经存在的起伏收拢，避免个别瞬态冲出。响度归一化改变的是整体电平，不等于压缩动态；峰值、真峰值与响度是三个不同指标，不能互相代替。关于对齐方法见[盲听测试](../blind-listening-tests/)。

## 可执行步骤

1. 先定每个段落的相对电平：主歌比副歌低 2 到 4 LU，桥段可以再低一点，用音量自动化写出来，不要用压缩器压出来。
2. 段落之间的过渡用两到四小节渐变，不要一步跳到位，耳朵对突变比对差距更敏感。
3. 鼓组保留 2 到 4 dB 的峰均比，别把所有击打压成同一高度；必要时只削掉离群的几个峰。
4. 总线压缩只在需要收拢时使用，增益衰减不超过 2 dB；衰减更大时应回头检查编曲与自动化。
5. 用整体响度范围检查目标：流行歌 5 到 8 LU 算正常，古典与影视可以更宽，背景音乐可以更窄。
6. 按接收用途确认响度与真峰值目标，不把实验室数值当成平台规格。
7. 做完把监听音量调低听一遍，动态还在说明不是靠响度撑起来的；如果落差消失，说明动态是假象。
8. 保存处理链与参数快照，把自动化曲线与工程一起归档。

## 图示：动态决策顺序

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一段三段式流行歌的落差

以一段三分钟的流行歌为例，设定目标响度范围 6 LU。主歌自动化电平设为 -3 LU 相对副歌，桥段 -5 LU，副歌为 0 LU 基准。过渡在主歌末两小节用 2 小节斜坡抬升，不在小节线上跳变。鼓组峰均比保留 3 dB，只把两个离群瞬态削掉 1.5 dB。总线压缩设置为 2:1，平均增益衰减 1.5 dB，峰值衰减 2 dB。导出后测得整体响度范围 5.8 LU，落在目标内。低音量复听时，副歌仍然明显比主歌响，说明落差来自自动化而不是响度。若测得范围只有 2 LU，则先加大自动化落差，而不是继续压缩。

| 段落 | 相对电平 | 过渡 | 检查点 |
|---|---|---|---|
| 主歌 | -3 LU | 进入副歌前 2 小节斜坡 | 能量低于副歌但仍有推动 |
| 桥段 | -5 LU | 抽掉低频后进入 | 落差可听但不塌陷 |
| 副歌 | 0 LU 基准 | 主题完整出现 | 瞬态不被削平 |
| 全曲 | 响度范围 5.8 LU | 目标 5 到 8 LU | 低音量复听仍成立 |

## 失败案例与排查

- 副歌不比主歌响：先查自动化曲线是否被覆盖，再查总线压缩是否吃了落差；不要靠继续提升副歌增益解决。
- 出现抽吸：总线压缩衰减超过 2 dB，降低压缩比或把处理移回分轨。
- 低音量下落差消失：动态被响度撑住，回到自动化重新写段落电平。
- 段落切换有台阶：过渡太短，改为两到四小节渐变；耳朵对突变更敏感。
- 鼓组听起来没有冲击力：峰均比被压没，保留 2 到 4 dB，只处理离群峰。
- 响度范围达标但听感不对：范围为统计值，回到参考对齐与听感复核，不只看数字；参考的响度本身也要对齐。

## 练习与验收标准

取一段 AI 生成的三段式素材，写出段落自动化并对齐响度范围。交付一份工程、一张段落电平表、一次低音量复听结论。验收标准是：每段相对电平写明具体 LU 值；过渡为两到四小节渐变；鼓组峰均比在 2 到 4 dB；总线压缩衰减不超过 2 dB；响度范围落在目标区间并有表计记录；低音量复听落差仍在。做到这些，你留下的就是有意选择的动态，而不是默认值。电平基础见[AI 分轨的增益结构](../gain-staging-ai/)。
:::

::: en
AI music often stays equally full from start to finish. Verse and chorus differ in instrumentation but not in force. Compress that into a master and it sounds professional without ever moving. Push levels the other way to manufacture contrast and you get pumping and fake swells. How much range to keep is a decision, not a default. This page offers no track audition or synthesised sound as evidence, because ordinary MIDI carries no real section levels, meter readings or compression chain; the evidence is limited to processing standards, operational steps and an original decision map.

## The problem: why a choice is needed

A finished mix with poor dynamics fails in two ways. At one extreme everything runs at full load: every section sits on the same loudness plateau, the chorus never feels like it arrives, and attention fades after three minutes. At the other, contrast is manufactured by pulling the verse down and pushing the chorus up, producing level jumps rather than musical movement, along with compressor pumping. The deeper issue is that generation has often already limited and density-normalised the material, flattening any movement that existed. You are not deciding how to preserve all dynamics; you are deciding, on already flattened material, where a gap should exist. That decision belongs in the session, not in a default preset.

## Prerequisites and learning goals

You need an audio session with stems, access to loudness and true-peak meters, and the ability to write volume automation. By the end you should be able to distinguish macro section dynamics from micro crest factor; write section gaps with automation rather than squeezing them out of a compressor; set a loudness-range target by intended use; and check at low monitoring level whether the movement survives without loudness propping it up.

## The principle

Dynamics work on two levels. Macro dynamics are the level differences between sections; micro dynamics are the crest factor between notes and transients. AI material is usually flat on both, because generation outputs a fixed density and post-processing limits it. Compression can reduce dynamics but cannot create them: it lowers existing peaks and evens things out, yet it cannot invent a gap between sections. Real movement comes from arrangement density, playing force and volume automation; a compressor only gathers what already exists so stray transients stay in line. Loudness normalisation changes overall level and is not the same as compressing dynamics; peak, true peak and loudness are three different measurements and cannot substitute for each other. See [blind listening tests](../blind-listening-tests/) for alignment method.

## Executable steps

1. Set a relative level for each section: a verse 2 to 4 LU below the chorus, a bridge perhaps lower still, written with volume automation rather than squeezed out of a compressor.
2. Shape transitions over two to four bars instead of stepping, since the ear notices a jump more than a gap.
3. Leave the drum bus 2 to 4 dB of crest factor instead of flattening every hit; if needed, trim only the stray peaks.
4. Use bus compression only where you need to gather, with no more than 2 dB of gain reduction; if more is needed, revisit arrangement and automation.
5. Check the loudness-range target: 5 to 8 LU is normal for pop, wider for classical and film, narrower for background music.
6. Confirm loudness and true-peak targets against the receiving use; never treat a lab figure as a platform specification.
7. Turn the monitor level down; if the movement survives, it was not carried by loudness. If the gap disappears, the dynamics were an illusion.
8. Save the processing chain and a parameter snapshot, and archive the automation curves with the session.

## Diagram: decision order for dynamics

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a three-section pop song

Take a three-minute pop song with a target loudness range of 6 LU. Set the verse at -3 LU relative to the chorus, the bridge at -5 LU, and the chorus as the 0 LU reference. Raise level over the last two bars of the verse with a two-bar ramp rather than a step on the bar line. Keep 3 dB of drum crest factor, trimming only two stray transients by 1.5 dB. Set bus compression to 2:1 with 1.5 dB average and 2 dB peak reduction. The export measures 5.8 LU loudness range, inside the target. At low level the chorus still reads louder than the verse, so the gap comes from automation rather than loudness. If the range measured only 2 LU, increase automation gaps instead of compressing further.

| Section | Relative level | Transition | Check |
|---|---|---|---|
| Verse | -3 LU | Two-bar ramp into chorus | Lower energy but still driving |
| Bridge | -5 LU | Low end pulled before entry | Audible gap without collapse |
| Chorus | 0 LU reference | Theme stated in full | Transients not flattened |
| Whole song | 5.8 LU range | Target 5 to 8 LU | Gap survives low-level listening |

## Failure cases and troubleshooting

- Chorus no louder than verse: check whether automation was overwritten, then whether bus compression ate the gap; do not just push chorus gain.
- Pumping: bus reduction above 2 dB; lower the ratio or move processing back to stems.
- Gap disappears at low level: dynamics are propped up by loudness; rewrite section levels in automation.
- Stepped section changes: transition too short; use a two-to-four-bar ramp since jumps are more noticeable than gaps.
- Drums lack impact: crest factor was crushed; keep 2 to 4 dB and treat only stray peaks.
- Range on target but sound wrong: range is a statistic; return to reference alignment and listening. The reference's own loudness must be aligned too.

## Exercise and acceptance criteria

Take a three-section AI-generated piece, write section automation and align the loudness range. Submit a session, a section-level table and a low-level listening conclusion. Pass when each section has explicit LU values; transitions are two-to-four-bar ramps; drum crest factor sits at 2 to 4 dB; bus reduction stays under 2 dB; loudness range is on target with meter evidence; and the gap survives low-level listening. Then you have kept dynamics you chose rather than defaults. For level fundamentals see [gain staging AI stems](../gain-staging-ai/).
:::
