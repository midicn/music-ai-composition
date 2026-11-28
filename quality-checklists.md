---
id: "quality-checklists"
site: "ai"
cat: "H"
title: "质量清单"
title_en: "The Quality Gate"
summary: "交付前的清单按修改成本排序，不靠再听一遍"
summary_en: "A pre-delivery gate sorted by cost to fix, not by another listen."
level: "core"
tags: ["清单", "交付", "质检", "验收"]
tags_en: ["checklist", "delivery", "QC", "acceptance"]
alias: ["质量清单", "交付检查", "delivery checklist"]
order: 3
links: ["[[glossary:true-peak]]", "[[glossary:headroom]]", "[[glossary:stems]]"]
instances: []
sources:
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
  - https://tech.ebu.ch/publications/r128
updated: "2026-11-28"
example_mode: "references"
example_basis: "质量清单中的响度、真峰值和交付口径需要文件测量与目标规范核对；普通播放受播放器音量影响，不能代替对完整成品的技术验收，故用可核查的测量结果与自绘流程作证据。"
---

::: zh
交付前最容易出的错都很无聊：结尾多了两秒静音，剪切点有一声咔哒，真峰值超了零点几 dB，单声道一叠人声就没了，元数据没写，权利来源说不清。本页不提供曲目试听，因为普通播放受播放器音量影响，无法代替对完整成品的技术验收；判断只取自文件测量结果、目标规范与下面这些可核查的步骤。

## 问题：再听一遍发现不了这些错

这些问题靠再听一遍发现不了，因为听的时候注意力在音乐上。清单的作用不是显得专业，而是把注意力从音乐挪到可验证的项目上，并为每一项留下通过或不通过的证据。

## 读者前提与学习目标

前提：你有响度表与真峰值测量工具，知道本次交付的目标规范（平台或客户给定），并能找到工程里的元数据与授权记录。学完后你应能做到四件事：按修改成本给检查项排序；用测量而非耳朵核对响度与真峰值；做单声道与伪影检查；把清单与记录随交付一起归档。

## 背后的机制：按修改成本排序

清单从结构开始，因为结构错了要返工；然后听伪影，因为修伪影要回到编辑；再测响度，用表不用耳朵；再做单声道检查；最后查元数据与权利。越靠前的问题越贵，越靠后的越便宜。清单尽量短，超过二十项就会有人跳着看。

## 可执行步骤

1. 结构：核对时长、开头结尾是否干净、循环点能否接上、淡入淡出是否到位。
2. 伪影：检查剪切点咔哒、直流偏移、降噪水声、立体声相位感、削波与尾部噪声。
3. 响度：用表测整体响度并按平台目标对齐，真峰值留一 dB 余量，短时响度不要忽大忽小。
4. 单声道：把成品折叠为单声道，确认低频与主唱仍在，相位抵消不严重。
5. 元数据与权利：核对曲名、作者、ISRC、版本号、模型条款、样本授权与人声同意书。
6. 记录：逐项写通过或不通过，写下检查人与时间；任何一项无法验证就算不通过，改完任何一处整张表重跑。

## 图示：交付与验收流程

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

交付不是把文件发出去，而是让对方能复现；清单与测量记录要随成品一起归档，便于下一版对照。

## 具体案例：一张十六项清单

下面是一张教学用的清单骨架，分为五组共十六项，每项都要记录通过或不通过。目标值按本次交付规范填写，不要照抄别的项目。

| 组 | 检查项 | 目标值 |
|---|---|---|
| 结构（3） | 时长、首尾干净、循环点 | 按 brief |
| 伪影（4） | 咔哒、直流偏移、降噪水声、削波 | 无可闻伪影 |
| 响度（3） | 整体响度、真峰值、短时稳定 | 按平台规范，真峰留 1 dB |
| 单声道（2） | 低频保留、主唱保留 | 折叠后仍清晰 |
| 元数据权利（4） | 曲名作者、ISRC、版本、授权同意 | 逐项有记录 |

第 3 组必须用测量值填写，例如整体响度按目标规范、真峰值不高于阈值；第 5 组任何一项为空即整张表不通过。

## 失败案例与排查

- 结尾多两秒静音：回到结构组，裁切并重新核对时长与淡出。
- 剪切点咔哒：回到伪影组，在编辑处加短交叉淡化，再从第一组重跑。
- 更响就以为更好：用响度表对齐后再比较，别靠播放器音量判断。
- 单声道主唱消失：检查立体声宽度与相位，回到编配或处理源头修复。
- 授权记录缺失：第 5 组算不通过，补齐模型条款、样本授权与人声同意书再交付。
- 修一处就交付：改完任何一处整张表重跑，因为修咔哒可能引入新的淡出问题。

## 练习与验收标准

选一条自己做的成品，按十六项清单逐项检查并填写目标值与测量值，写下检查人与时间，再故意引入一处伪影并重跑整张表验证清单能发现它。验收标准是：五组十六项齐全且顺序按修改成本排列；响度与真峰值用测量值填写；单声道折叠后低频与主唱仍在；元数据与授权逐项有记录；做的人不是唯一检查人；任一处修改后整表重跑；交付包含清单与记录。做到这些，你交付的才是一份别人能复现、能验收的文件。
:::

::: en
The most common delivery failures are boring: two extra seconds of silence, a click at the edit, true peak a fraction over, the vocal vanishing in mono, empty metadata, an unclear rights chain. This page offers no track audition, because ordinary playback depends on player volume and cannot replace technical acceptance of the finished file; the judgement rests on file measurements, target specifications and the checkable steps below.

## The problem: another listen will not catch these

Re-listening does not catch these failures because attention is on the music. A checklist is not a badge of professionalism; it moves attention from the music to verifiable items and leaves a pass or fail record for each one.

## Prerequisites and learning goals

You need a loudness meter and true-peak measurement, the delivery target from the platform or client, and access to the session's metadata and licence records. By the end you should be able to order checks by cost to fix; verify loudness and true peak by measurement rather than ears; run mono and artifact checks; and archive the checklist and records with the delivery.

## The mechanism: sort by cost to fix

Start with structure, because structural errors force a rebuild; then artifacts, because fixing them returns you to editing; then loudness, with a meter rather than ears; then mono; finally metadata and rights. Earlier problems cost more, later ones less. Keep the list short; past twenty items people start skipping.

## Executable steps

1. Structure: check duration, clean head and tail, whether the loop point joins, and whether fades are complete.
2. Artifacts: check edit clicks, DC offset, denoiser gurgle, stereo phase, clipping and tail noise.
3. Loudness: measure integrated loudness and match the platform target, keep one dB of true-peak reserve, and keep short-term level steady.
4. Mono: fold the mix to mono and confirm bass and lead survive without serious phase cancellation.
5. Metadata and rights: check title, creator, ISRC, version, model terms, sample licences and voice consent.
6. Records: mark pass or fail per item and record who checked and when; anything unverifiable is a fail, and rerun the whole list after any change.

## Diagram: the delivery flow

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Delivery means reproducibility, not just sending files; keep the checklist and measurement records with the master so the next version can be compared.

## Worked case: a sixteen-item checklist

Below is a teaching skeleton of sixteen items in five groups, each needing a pass or fail record. Fill target values from the current delivery specification, not from another project.

| Group | Check | Target |
|---|---|---|
| Structure (3) | Duration, clean head and tail, loop point | Per brief |
| Artifacts (4) | Clicks, DC offset, denoise gurgle, clipping | No audible artifact |
| Loudness (3) | Integrated, true peak, short-term steadiness | Per platform, 1 dB peak reserve |
| Mono (2) | Bass retained, lead retained | Clear after folding |
| Metadata and rights (4) | Title and creator, ISRC, version, licence and consent | Recorded for each |

Group 3 must be filled with measured values, for example integrated loudness to the target and true peak below the threshold; any blank in group 5 fails the whole list.

## Failure cases and troubleshooting

- Two extra seconds of silence: return to structure, trim and recheck duration and fade.
- A click at the edit: return to artifacts, add a short crossfade at the edit, then rerun from group one.
- Louder assumed better: align with a loudness meter before comparing instead of using player volume.
- Lead vanishes in mono: check stereo width and phase, then repair at the source arrangement or processing.
- Missing licence record: group 5 fails; add model terms, sample licences and voice consent before delivery.
- Fixing one item and shipping: rerun the whole list after any change, since fixing a click can introduce a new fade problem.

## Exercise and acceptance criteria

Take one finished track, run the sixteen-item checklist with target and measured values, record who checked and when, then deliberately introduce an artifact and rerun the whole list to prove the checklist catches it. Pass when all five groups and sixteen items are present in cost order; loudness and true peak use measured values; bass and lead survive the mono fold; metadata and licences are recorded item by item; the maker is not the only checker; the whole list is rerun after any change; and the delivery package contains the checklist and records. Then you are delivering a file someone else can reproduce and accept.
:::
