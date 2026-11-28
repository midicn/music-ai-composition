---
id: "mastering-ai-generated"
site: "ai"
cat: "D"
title: "母带处理"
title_en: "Mastering AI-Generated Material"
summary: "自动母带能修电平和亮度，判断不了结构、呼吸与取舍"
summary_en: "Automated mastering fixes level and brightness but cannot judge structure, breathing or intent."
level: "core"
tags: ["母带", "自动母带", "余量", "人工检查"]
tags_en: ["mastering", "automated mastering", "headroom", "human checks"]
alias: ["AI 母带", "自动母带", "automated mastering"]
order: 5
links: ["[[glossary:mastering]]", "[[glossary:headroom]]", "[[glossary:limiter]]"]
instances: []
sources:
  - https://downloads.izotope.com/guides/iZotopeMasteringGuide_MasteringWithOzone.pdf
  - https://tech.ebu.ch/publications/r128
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论母带处理与测量目标，需核对处理链、客户规格与处理前后对照；固定曲目试听或浏览器合成音都没有本页的母带决策过程，不能证明动态或真峰值效果，因此改用可核查标准、操作步骤与自绘图作为证据。"
---

::: zh
母带是交付前最后一次判断，不是把文件变响。自动工具能修电平与整体音色，但它听见的只是一个立体声文件，不知道第二段为什么故意收住，也不知道结尾的淡出是不是设计。把判断全交出去，得到的是平均值。

## 问题：自动母带判断不了什么

自动母带靠匹配目标曲线与响度，做宽频均衡、压缩和限幅。决策来自统计，不来自结构。它能处理整体亮度、低频量与真峰值，处理不了声部关系、段落意图和编曲问题。素材里已有的失真、遮蔽与相位冲突只会被放大。给一条参考曲，它会靠得更近，但仍然不知道你的副歌为什么只比主歌高 2 dB。本页不用曲目试听或合成音作证据：那条固定的 MIDI 没有经历本页的母带决策，无法证明动态或真峰值处理效果；依据只取自主观与测量标准、可复算的操作步骤和自绘图。

## 读者前提与学习目标

前提：你有一版已经定稿的立体声混音，能导出 24 bit 文件，并能读响度与真峰值表。学完后你应能做到四件事：说清送母带前必须检查的项目；写出一份可复算的处理前后对照；用明确门槛决定通过还是退回；把失败归到素材、目标或复核方法中的一类。

## 可执行步骤

1. 定稿混音：总线上不挂限幅器，留 4 到 6 dB 余量，单声道与真峰值都查过。
2. 导出：24 bit，不先做响；同时保留一份未处理版本，文件名写清版本号。
3. 选目标：按交付场景定响度目标，不选最响档；参考曲必须是同类型且已确认响度。
4. 生成候选：一次只改一个主变量，产出两到三个版本，不要连改均衡和压缩。
5. 人工复核：开头十秒电平、人声在手机上的清晰度、低频在小音箱上是否还在、段落转换有没有被压平、淡出是否自然。
6. 看表确认：真峰值不超过 -1 dBTP，响度落在目标容差内；表过了但听感不对，仍按听感退回。
7. 记录归档：保存处理链参数、目标值、版本号与复核结论，方法见[交付前检查](../delivery-qc/)。

## 图示：混音决策图

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次母带退回

一条四分三十秒的曲目送自动母带，返回版真峰值 -1.0 dBTP、积分响度 -9 LUFS，数字全部达标。手机复核时发现第二段进入处被压平，原本收住的两小节被推上来，低频在小音箱上糊成一片。处理办法不是再挂一个母带插件，而是回到混音：把第二段的自动化推子下移 2 dB、在 200 Hz 削掉 1.5 dB，重导出后再跑一次同一套母带设置。

| 检查项 | 首次返回 | 回混音后 |
|---|---|---|
| 真峰值 | -1.0 dBTP | -1.0 dBTP |
| 积分响度 | -9 LUFS | -9 LUFS |
| 第二段进入 | 被压平 | 保留收住感 |
| 小音箱低频 | 糊 | 可辨 |
| 结论 | 退回 | 通过 |

## 失败案例与排查

- 返回版比原版响很多却更平：目标选了最响档，改用交付场景的响度目标。
- 人声在手机上变远：宽频均衡抬了高频却伤了中频，回到混音修正中频平衡。
- 低频在小音箱上消失：低频量被限幅器挤压，检查总线余量是否足够。
- 参考曲怎么都靠不近：参考曲自身响度与编制不同，换同类型且已确认响度的参考。
- 连续挂两个母带插件仍不对：第二个插件在补第一个的坑，退回混音重做。
- 表过了但客户不满意：把听感复核写进验收条件，别只看数字。

## 练习与验收标准

取一条自己混好的曲目，按上面七步做一次自动母带对照，交付未处理版、两到三个候选、一张复核表和一份结论。验收标准是：混音已定稿且留有余量；目标响度写明场景与容差；候选一次只改一个主变量；复核覆盖手机、小音箱与段落转换；真峰值不超过 -1 dBTP；退回时写明回到混音的具体动作；所有参数与版本可复算。做到这些，自动母带才是助手而不是决策者。
:::

::: en
Mastering is the last judgement before delivery, not a way to make a file louder. An automated tool can fix level and overall tone, but all it hears is one stereo file. It does not know why the second verse holds back or whether the fade is deliberate. Hand over every decision and you get an average.

## The problem: what automated mastering cannot judge

Automated mastering matches a target curve and loudness using broadband EQ, compression and limiting. The decisions are statistical, not structural. It can handle overall brightness, low-end weight and true peak; it cannot handle part relationships, section intent or arrangement problems. Distortion, masking and phase conflicts already in the material only get louder. Give it a reference and it moves closer, but it still cannot know why your chorus is only 2 dB above the verse. This page uses no track audition or synthetic sound as evidence: a fixed MIDI has not gone through the mastering decisions described here, so it cannot prove anything about dynamics or true-peak processing. The evidence is limited to measurement standards, reproducible steps and an original diagram.

## Prerequisites and learning goals

You need a finalised stereo mix, the ability to export 24-bit files and access to loudness and true-peak meters. By the end you should be able to list the checks required before mastering; write a reproducible before-and-after comparison; apply explicit gates to pass or reject; and classify a failure as a material, target or review-method problem.

## Executable steps

1. Finalise the mix: no limiter on the bus, 4 to 6 dB of headroom, and both mono and true peak checked.
2. Export: 24 bit, without pre-mastering loudness, keeping an unprocessed version with a clear version number.
3. Set a target: choose a loudness target for the delivery context rather than the loudest setting; use a reference of the same genre with confirmed loudness.
4. Generate candidates: change one main variable at a time and produce two or three versions instead of changing EQ and compression together.
5. Review by ear: the first ten seconds, vocal intelligibility on a phone, low end on a small speaker, flattened transitions and a natural fade.
6. Confirm on meters: true peak at or below -1 dBTP and loudness inside the target tolerance; a metered pass with a failed listening check still fails.
7. Record and archive: save chain parameters, target values, version numbers and review conclusions; see the [delivery checklist](../delivery-qc/).

## Diagram: the mixing decision map

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a mastering rejection

A four-minute-thirty-second track is sent to automated mastering. The returned version measures -1.0 dBTP true peak and -9 LUFS integrated, so every number passes. Phone review reveals that the second section entry was flattened: the two bars meant to hold back were pushed up, and the low end turned to mud on a small speaker. The fix is not a second mastering plug-in. Return to the mix, pull that section's automation down by 2 dB, cut 1.5 dB at 200 Hz, re-export and rerun the same mastering settings.

| Check | First return | After remix |
|---|---|---|
| True peak | -1.0 dBTP | -1.0 dBTP |
| Integrated loudness | -9 LUFS | -9 LUFS |
| Second section entry | Flattened | Held back |
| Low end on small speaker | Muddy | Readable |
| Verdict | Rejected | Accepted |

## Failure cases and troubleshooting

- The return is much louder but flatter: the loudest target was chosen; use the target for the delivery context.
- The vocal sits further back on a phone: broadband EQ lifted highs at the cost of midrange; fix midrange in the mix.
- The low end disappears on a small speaker: the limiter squeezed low-end weight; check bus headroom.
- The reference never matches: its loudness or ensemble differs; use a same-genre reference with confirmed loudness.
- Two mastering plug-ins still sound wrong: the second is repairing the first; return to the mix and redo it.
- Meters pass but the client is unhappy: make the listening review an acceptance condition instead of trusting numbers alone.

## Exercise and acceptance criteria

Take one of your own mixes and run one automated-mastering comparison through the seven steps. Submit the unprocessed version, two or three candidates, a review table and a conclusion. Pass when the mix is finalised with headroom; the loudness target names its context and tolerance; each candidate changes one main variable; review covers phone, small speaker and transitions; true peak stays at or below -1 dBTP; a rejection names the specific remix action; and all parameters and versions can be recalculated. Then automated mastering is an assistant rather than the decision maker.
:::
