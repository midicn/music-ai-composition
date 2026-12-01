---
id: "sound-fx-acceptance-checklist"
site: "ai"
cat: "C"
level: "core"
order: 209
tags: ["音效", "验收", "工作表"]
tags_en: ["sound effects", "acceptance", "worksheet"]
alias: ["音效验收清单", "SFX acceptance checklist", "音效交付检查"]
title: "音效验收清单：从能听到能用"
title_en: "Sound FX Acceptance Checklist"
summary: "按触发、时长、电平、循环与权利逐项核对，让音效从'能听到'变成'能进项目'。"
summary_en: "Check triggers, duration, level, looping and rights so a sound goes from audible to usable in a project."
instances: []
sources:
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
  - https://tech.ebu.ch/publications/r128
  - https://www.fmod.com/docs/2.04/studio/glossary.html
updated: "2026-12-01"
example_mode: "references"
example_basis: "本页给出可逐项核对的验收工作表，判据来自响度标准与中间件术语，不以曲目试听或合成器示意代替交付检查。"
---

::: zh
生成一段像样的音效只是起点。真正让音效能被程序、剪辑或客户直接用的，是它在不同触发条件下都稳定、电平对得上、循环不露馅、权利说得清。这张清单按修改成本从低到高排列，越靠前的项越该早查。

## 读者前提与学习目标

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"先按维度筛，再听细节：音效验收的次序与生成结果评估同理。","caption_en":"Screen by dimension before fine listening: the order mirrors generation review.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

前提：手边有一段或一组候选音效，知道它要用在什么事件上（撞击、界面提示、转场、环境层均可）。学完能独立完成一次可复核的音效验收，并把不合格项定位到具体环节，而不是笼统说"感觉不对"。

## 一、触发与命名

先确认每个文件对应哪个事件、能否被重复触发、连续触发时会不会叠成刺耳的堆。命名要能让程序或剪辑不用来问：事件名、变体号、时长、采样率。缺一项就退回重命名，不要靠口头约定。

## 二、时长与起点

量出文件实际时长、第一个瞬态在第几毫秒、尾部留了多少空白。转场音效要求起点干净，界面提示要求短且没有多余尾巴；把尾音裁掉的代价远低于进工程后再逐个修。

## 三、电平与响度

用同一套标准核对峰值与 Integrated 响度，不要让一段提示音比背景音乐还响。响度按项目规范确认，不写死单一目标；同一组音效内部先做相对平衡，再谈绝对值。

## 四、循环与渐变

环境类音效要在开头、中间和长时间重复处检查接缝：听瞬态、底噪、相位和尾音。不能无缝循环的就不要标成循环素材，宁可做成一次性事件并补淡出。

## 五、格式与交付

确认采样率、位深、声道与客户或引擎约定一致，文件名与清单表逐条对应，交付包里附一份来源与权利记录。格式错一项，整个包都可能被退回。

## 六、权利与边界

核对生成平台条款、采样来源与是否包含可识别人声或第三方素材。客户合同若禁止生成素材，整组音效不进入交付，不用"应该没问题"糊过去。

## 七、失败排查

| 症状 | 先查什么 | 常见根因 |
|---|---|---|
| 连续触发变刺耳 | 同一事件的叠加与限幅 | 未设最大并发与淡出 |
| 首尾有爆音 | 起点瞬态与尾部截断 | 没留零交叉 |
| 总听到底噪 | 增益结构与降噪 | 先把噪声抬起来再压 |
| 进引擎后音量跳变 | 采样率与响度处理 | 导入时重采样或归一化 |
| 客户退回整包 | 命名与清单不符 | 文件名与事件表对不上 |

## 练习与验收标准

给同一事件准备三个候选，按上面六组逐项打勾或写不合格原因；至少找出一个在连续触发、一个在循环接缝、一个在权利记录上的问题并说明处理方式。能对着一张表把三个候选分出可用/返工/弃用，才算通过。
:::

::: en
Generating a decent sound effect is only the start. What makes it usable by an engine, an editor or a client is that it stays stable under repeated triggers, matches the level, hides no loop seam and has clear rights. This checklist runs from cheap fixes to expensive ones, so check the early rows first.

## Who this is for and what you will learn

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"先按维度筛，再听细节：音效验收的次序与生成结果评估同理。","caption_en":"Screen by dimension before fine listening: the order mirrors generation review.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

You have one or more candidate effects and know which event each belongs to (impact, UI cue, transition or ambience). By the end you can run one reviewable acceptance pass and trace a failure to a specific stage instead of saying it just sounds wrong.

## 1. Triggers and naming

Confirm which event each file maps to, whether it can retrigger and whether stacked triggers turn harsh. Naming should answer the programmer or editor's questions up front: event, variant, duration, sample rate. Missing any of these means rename before moving on, not relying on verbal agreement.

## 2. Duration and start

Measure actual duration, where the first transient starts in milliseconds and how much silence sits at the tail. Transitions need a clean start; interface cues need short length and no extra tail. Trimming a tail now is far cheaper than fixing each file inside a session later.

## 3. Level and loudness

Check peak and integrated loudness against one shared standard; a cue should not be louder than the music bed. Confirm the target from the project spec rather than hard-coding one number; balance the set internally before chasing absolute values.

## 4. Loops and fades

For ambient material, check the seam at the start, middle and after long repetition: transients, noise floor, phase and tail. If it cannot loop cleanly, do not label it as loopable — make it a one-shot with a fade instead.

## 5. Format and delivery

Confirm sample rate, bit depth and channel layout against the client or engine contract, match every filename to the manifest and include a source-and-rights record in the package. One format mismatch can get the whole bundle rejected.

## 6. Rights and boundaries

Check generator terms, sample provenance and whether identifiable voices or third-party material appear. If the client contract forbids generated material, the whole set stays out of delivery — do not wave it through with probably fine.

## 7. Failure triage

| Symptom | Check first | Typical cause |
|---|---|---|
| Retriggers turn harsh | Stacking and limiting per event | No max voices or fade |
| Clicks at start or end | Start transient and tail cut | No zero crossing |
| Audible noise floor | Gain staging and noise reduction | Noise raised before it was cut |
| Level jumps in engine | Sample-rate and loudness handling | Resampling or normalisation on import |
| Whole package rejected | Naming versus manifest | Filenames do not match the event sheet |

## Exercise and acceptance

Prepare three candidates for one event and tick or annotate every row above; find at least one problem with retriggering, one with a loop seam and one with the rights record, and state how you would handle each. You pass when you can sort the three into usable / rework / reject using one sheet.
:::
