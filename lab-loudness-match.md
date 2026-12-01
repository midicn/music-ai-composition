---
id: "lab-loudness-match"
site: "ai"
cat: "D"
title: "响度对齐实测"
title_en: "Loudness Matching Test"
summary: "先对齐综合响度与真峰值，再判断剩余差异是否来自响度。"
summary_en: "Match integrated loudness and true peak first, then judge whether any remaining difference is still about level."
level: "core"
tags: ["实测", "响度", "盲听", "母带", "对照"]
tags_en: ["lab test", "loudness", "blind listening", "mastering", "A/B test"]
alias: ["响度实测", "响度对齐对照", "loudness matching"]
order: 299
example_mode: "references"
example_basis: "本页不用曲目试听当作能力证据，而以测量窗口、增益与动态变量分离、盲听记录与数值通过线作为核查依据。"
instances: []
links: []
sources:
  - https://tech.ebu.ch/publications/r128
  - https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
updated: "2026-11-29"
---

::: zh
## 前提、目标与适用边界
本页面向要把 AI 生成片段与参考曲或同一批候选放在一起比较的人。目标是检验一件可测的事：把两个文件的响度对齐到同一指标后，听感差异是否还来自响度，还是来自音色、动态或结构。先读[响度目标](../loudness-targets-ai/)了解按投放规格确定目标值的方法，再用[参考响度](../reference-loudness/)确认参考文件本身可信。本页不固定任何平台的目标值，也不把示意波形当模型输出。

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 先把响度问题写成指标
比较前先选定指标与窗口：综合响度用 LUFS，真峰值用 dBTP，短时与瞬时窗口只在需要观察局部起伏时记录。目标值按客户或投放规格写进清单，核验日写 2026-11-29。只调增益而不做压缩或限幅时，波形形状不变；一旦改了动态处理，比较的就不只是响度。因此把“响度对齐”和“母带处理”分成两步，不让它们互相污染。评测维度见[生成结果评估量表](../evaluation-rubric/)。

## 准备样本与固定项
准备参考文件和候选文件各一份，记录采样率、位深、声道、时长、来源与文件哈希。冻结清单包含目标响度、真峰值上限、测量窗口、播放系统校准音量、以及是否允许动态处理。盲听前去标识并随机排序，具体做法见[盲听测试](../blind-listening-tests/)。若参考本身来自生成结果，先确认它不是被过度限幅的版本；母带层面的检查见[AI 生成母带](../mastering-ai-generated/)。

## 单变量流程：先归一再比较
第一轮只改一个变量：对候选施加纯增益，使综合响度与参考一致，不改任何动态处理，然后导出对齐版。第二轮只把真峰值约束改成目标上限，观察是否触发限幅并重新测量。每轮都从原始候选重新开始，不叠加上一轮的处理。对齐后在固定监听音量下比较，必要时做单声道检查，步骤见[单声道检查](../mono-check-ai/)。一次只动一个变量，才能说清差异来自响度还是动态。

## 记录字段与通过线
每轮记录：文件标识与哈希、测量窗口、对齐前综合响度与真峰值、施加的增益量、对齐后测量值、是否触发限幅、监听系统与校准音量。通过线写成条件，例如“对齐后两者综合响度差在约定容差内，真峰值不高于目标上限，且独立听者不再把响度列为首要差异”。未达标就写具体数值，不写“差不多”。量表分数只是筛子，不是法律意见或作品排名。

## 具体案例：参考曲比候选响四 LU
一段三十秒候选的综合响度比参考低四 LU。第一轮只加四 dB 增益，真峰值仍在目标上限以下，盲听中响度不再被列为差异，听者转向指出高频更亮。第二轮另取一份候选，先压缩再提升同量增益，结果响度数值相同但听感变闷。两轮对照说明：数值对齐只能排除响度这一变量，动态处理会引入新变量，必须单独记录。结论按核验日标明，见[可复现性](../reproducibility/)。

## 失败案例与排查
常见失败有五类：只看峰值不看综合响度，导致短片段误判；用瞬时窗口当最终结论；在已限幅的参考上继续对齐；播放系统音量中途被改动；文件名泄露让听者预期偏向某一方。逐项回到冻结清单，一次只恢复一个变量。若对齐后差异仍明显，先查动态和频率，不要继续加大增益；那只会带来削波或畸变。等响度是盲听的前提，不是评分的高低。参见[参考匹配](../reference-matching/)。

## 权利、平台与证据边界
响度合规只说明测量值满足某规格，不说明素材授权、输出商用或平台条款已获准。目标值、上限和测量方法按具体投放规格与核验日 2026-11-29 记录，不写永久承诺。你测得的数值来自自己的样本与设备，是流程证据，不是对某模型的音质判决，也不能替代正式母带交付前的全项检查。

## 练习与验收标准
选一份有权使用的参考和一份候选，按协议完成两轮：第一轮纯增益，第二轮加入一个动态变量。提交原始文件、对齐文件、测量截图、记录表与结论。验收要求：另一人按同一清单能复现测量方向；响度差、真峰值与容差都有数值；结论写成带日期、目标值与测量窗口的一句话。做到这些，响度对齐才从“凭耳朵调”变成可复核的证据。
:::

::: en
## Prerequisites, goal and scope
This page is for readers comparing an AI-generated clip with a reference or with other candidates. The goal is a measurable question: after the two files are matched on the same metric, is the remaining difference still about loudness, or is it about timbre, dynamics or structure? Read [loudness targets](../loudness-targets-ai/) for target setting by placement specification and [reference loudness](../reference-loudness/) to confirm the reference itself is trustworthy. No platform target is fixed here, and a waveform sketch is never model-output evidence.

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Turn the loudness question into a metric
Choose the metric and windows before comparing: integrated loudness in LUFS, true peak in dBTP, and short-term or momentary windows only when local movement needs watching. Put the target into the checklist with the verification date 2026-11-29. Pure gain preserves the waveform shape; once dynamics processing changes, the comparison is no longer only about loudness. Keep level matching and mastering as separate steps so they do not contaminate each other. Dimensions come from the [generation evaluation rubric](../evaluation-rubric/).

## Prepare samples and frozen fields
Prepare one reference and one candidate, logging sample rate, bit depth, channels, duration, source and hash. Freeze a checklist with target loudness, true-peak ceiling, measurement window, calibrated monitoring level and whether dynamics processing is allowed. De-identify and randomise before blind listening, following [blind listening tests](../blind-listening-tests/). If the reference is itself generated, confirm it is not an over-limited version; for mastering-level checks see [mastering AI-generated material](../mastering-ai-generated/).

## One-variable flow: normalise, then compare
In round one, change one variable only: apply pure gain to the candidate so integrated loudness matches the reference, with no dynamics processing, then export the matched version. In round two, change only the true-peak constraint to the target ceiling, observe whether limiting is triggered and measure again. Start every round from the original candidate so processing never stacks. Compare at a fixed monitoring level and add a mono check where needed, following [mono check](../mono-check-ai/). One variable at a time tells you whether the difference came from level or dynamics.

## Record fields and pass line
Log per round: file identifier and hash, measurement window, pre-match integrated loudness and true peak, applied gain, post-match readings, whether limiting occurred, monitoring system and calibrated level. Write the pass line as a condition, for example "the integrated loudness difference stays inside the agreed tolerance, true peak does not exceed the ceiling, and independent listeners no longer name loudness as a primary difference". If it fails, write the numbers, not "close enough". A rubric is a screening tool, not legal advice or a ranking of artworks.

## Worked case: the reference is four LU louder
A thirty-second candidate measures four LU below the reference. In round one, four dB of pure gain leaves true peak below the ceiling; listeners stop naming loudness and start pointing out brighter highs. In round two, a different candidate is compressed before the same gain lift: the loudness number matches but the result feels duller. The two rounds show that numeric matching removes only the loudness variable; dynamics processing adds a new one and must be logged separately. State the conclusion with its verification date; see [reproducibility](../reproducibility/).

## Failure cases and troubleshooting
Five failures are common: judging a short clip by peak alone, treating the momentary window as the final result, matching to an already-limited reference, changing the monitoring level mid-test, and letting filenames bias listener expectation. Return to the frozen checklist and restore one variable at a time. If differences remain after matching, examine dynamics and frequency before adding more gain; that only brings clipping or distortion. Level matching is the precondition for blind listening, not a score. See [reference matching](../reference-matching/).

## Rights, platform and evidence boundary
Loudness compliance only means the measurement meets a specification; it does not clear materials, commercial output or platform terms. Record targets, ceilings and measurement methods against the specific placement and verification date 2026-11-29, and make no permanent promise. Your numbers come from your own samples and monitoring chain: process evidence, not a model sound-quality verdict, and not a substitute for the full pre-master check.

## Exercise and acceptance criteria
Pick one reference and one candidate you are cleared to use, and run two rounds: pure gain first, then one dynamics variable. Submit original and matched files, measurement captures, the record sheet and a conclusion. Acceptance requires that another person following the same checklist reproduces the direction of measurement, that loudness difference, true peak and tolerance are all numeric, and that the conclusion is one dated sentence with target and window. Level matching then becomes reviewable evidence.
:::
