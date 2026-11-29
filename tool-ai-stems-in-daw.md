---
id: "tool-ai-stems-in-daw"
site: "ai"
cat: "J"
title: "DAW 内分轨"
title_en: "Stem Separation Inside the DAW"
summary: "在工程里把成品拆成可单独处理的轨，先问分离痕迹会不会毁掉这一版。"
summary_en: "Splitting a finished mix into separately treatable tracks inside the session starts with whether the artefacts ruin this version."
level: "core"
tags: ["分轨", "分离", "混音", "采样"]
tags_en: ["stems", "separation", "mixing", "sampling"]
alias: ["工程内分轨", "实时分离"]
order: 4
links: ["[[glossary:stems]]", "[[glossary:phase]]", "[[glossary:mixdown]]"]
tool_kind: "plugin"
tool_vendor: "分轨插件厂商"
tool_form: "插件"
tool_platforms: ["macOS", "Windows"]
tool_price: "买断"
tool_jobs: ["混音", "剪辑", "声音设计"]
tool_verified: "2026-11-29"
instances: []
sources:
  - https://support.apple.com/en-lamr/guide/logicpro/lgcp61bae908/12.3/mac/15.6
  - https://github.com/facebookresearch/demucs/blob/main/README.md?plain=1
updated: "2026-11-28"
example_mode: "references"
example_basis: "DAW 内分轨需要实际宿主版本、硬件与分离轨结果的核对；未经分离的音乐播放无法证明串音、伪影或轨道重组后的相位关系。"
---

::: zh
DAW 内分轨把工程里的成品拆成可单独处理的轨，先问分离痕迹会不会毁掉这一版。本页以宿主版本实测、原曲 A/B 与自绘流程图作证据，不拿未经分离的音乐播放去证明串音、伪影或相位关系。

## 问题与适用边界
它能在工程里把成品拆成人声、鼓、贝斯与其他，让人声加混响、鼓换采样、贝斯抽掉做伴奏版；能把参考曲里的鼓 loop 单独取出做采样；能给练习者做去人声伴奏轨。分离结果直接落在时间线上与原曲对齐，省去导出再导入。重建时原曲的相位关系被打破，各轨相加不一定还原原曲。

| 用途 | 可行性 | 注意 |
|---|---|---|
| 伴奏版 | 中 | 手机喇叭上复核相位 |
| 参考分层 | 高 | 保留原曲 A/B |
| 采样提取 | 中 | 需清权 |
| 替换主轨 | 低 | 伪影与串音明显 |
| 替代多轨 | 不可 | 分离只能改处理 |

## 读者前提与学习目标
前提：你有支持分轨的宿主版本、一段可合法处理的音频，以及能做单声道检查的监听。学完后你应能用原曲做 A/B；检查单声道与梳状滤波；确认素材授权边界；判断分离轨该当音色层还是主轨。宿主与 Demucs 类模型的说明按核验日核对，具体结果要在自己的机器上实测。

## 可执行步骤
1. 确认授权：别人的成品拆开后仍是别人的录音。
2. 留原曲：工程里保留一条原曲做对照。
3. 分离：按四轨或细分模型导出，记录模型与版本。
4. A/B：同电平比较原曲与分离轨，标出伪影。
5. 相位检查：各轨相加后听单声道，查梳状滤波。
6. 使用策略：当音色层用，和原曲叠一点或只取一段。
7. 交付前复核：伴奏版在手机喇叭上再听一次。

## 图示：按任务找工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例
从一段参考曲里分离出鼓 loop 用于节奏替换，solo 时听到残留的人声串音；改为只取军鼓的一小节并叠回原曲 10%，伪影被掩盖。伴奏版在监听耳机上正常，手机喇叭上出现梳状滤波，于是回到分离轨调整相位后重导。

## 失败案例与排查
- 人声带金属味与齿音毛刺：改用独立服务，或只取局部。
- 镲片变成沙沙噪声：降低分离强度或换模型。
- 单声道梳状滤波：调整相位，回听手机喇叭。
- 各轨相加还原不了原曲：相位已被打破，保留原曲对照。
- 以为拆开就成新素材：采样仍需清权。
- 拿分离轨当多轨改演奏：分离只能改处理，不能改演奏。

## 练习与验收标准
对一段你有权处理的音频做分轨并交付原曲对照、A/B 记录、相位与单声道检查记录、使用说明。验收标准是：授权已确认；原曲保留；伪影与串音有记录；相加后相位已检查；分离轨作为音色层使用；伴奏版在手机喇叭复核。相关条目见 [盲听测试](../blind-listening-tests/) 与 [调用成本与配额](../ai-api-cost-map/)。
:::

::: en
Separation inside the DAW splits a finished song into separately treatable tracks, and the first question is whether artefacts will ruin this version. This page relies on testing a real host version, A/B against the original and an original diagram; playing unseparated music cannot prove anything about bleed, artefacts or phase after recombination.

## Problem and fit
Inside the session it can split a finished song into vocals, drums, bass and other, so you can add reverb to the voice, replace the drums or drop the bass for a backing version. It can pull a drum loop out of a reference for a rhythm swap or a sample, and make a minus-one for practice. Results land on the timeline aligned with the original. Reconstruction breaks the original phase relationships, so the stems do not necessarily sum back to the source.

| Use | Feasibility | Note |
|---|---|---|
| Backing track | Medium | Check phase on a phone speaker |
| Layered reference | High | Keep the original for A/B |
| Sample extraction | Medium | Needs clearance |
| Replacing a lead part | Low | Artefacts and bleed are obvious |
| Replacing multitrack | Impossible | Separation only changes processing |

## Prerequisites and learning goals
You need a host version that supports separation, audio you may lawfully process and monitoring that allows a mono check. By the end you should be able to A/B against the original, check mono and comb filtering, confirm the source material's rights boundary, and decide whether a stem is a texture layer or a lead. Host and Demucs-style model notes are checked on the verification date, and results must be measured on your own machine.

## Executable steps
1. Confirm rights: separating someone else's release still leaves it their recording.
2. Keep the original: leave one copy in the session for comparison.
3. Separate: export four or finer stems and record the model and version.
4. A/B: compare original and stems at matched level and mark artefacts.
5. Check phase: listen to the summed stems in mono for comb filtering.
6. Use as texture: blend a little with the original or take one section only.
7. Recheck before delivery: listen to the backing track on a phone speaker once more.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case
A drum loop separated from a reference still carries residual vocal bleed when soloed. Only one bar of snare is kept and blended with 10% of the original, which hides the artefact. The backing track sounds fine on monitors but comb-filters on a phone speaker, so the stems are phase-adjusted and re-exported.

## Failure cases and troubleshooting
- Metallic residue and harsh sibilance on vocals: use a standalone service or take only a section.
- Cymbals turn to hiss: reduce separation strength or change model.
- Comb filtering in mono: adjust phase and listen again on a phone speaker.
- The stems do not sum to the source: phase was broken, so keep the original for comparison.
- Assuming a split makes new material: sampling still needs clearance.
- Using a stem as a multitrack to change the performance: separation only changes processing.

## Exercise and acceptance criteria
Separate a piece of audio you are allowed to process and submit the original comparison, an A/B record, a phase and mono check record, and a usage note. Pass when rights were confirmed, the original was kept, artefacts and bleed were documented, phase was checked after summing, stems were used as a texture layer, and the backing track was rechecked on a phone speaker. See [blind listening tests](../blind-listening-tests/) and [API cost and quotas](../ai-api-cost-map/).
:::
