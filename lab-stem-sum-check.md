---
id: "lab-stem-sum-check"
site: "ai"
cat: "D"
title: "分轨相加核对"
title_en: "Stem Sum Check"
summary: "用相加残差检验分轨是否齐全、对齐且未被错误处理。"
summary_en: "Use the summation residual to check whether stems are complete, aligned and free of processing errors."
level: "core"
tags: ["实测", "分轨", "相加核对", "相位", "交付"]
tags_en: ["lab test", "stems", "sum check", "phase", "delivery"]
alias: ["分轨相加", "分轨核对实测", "stem sum check"]
order: 298
example_mode: "references"
example_basis: "本页不用曲目试听当作能力证据，而以同工程冻结清单、相加残差、逐项排查与可复核的通过线作为核查依据。"
instances: []
links: []
sources:
  - https://github.com/facebookresearch/demucs
  - https://www.izotope.com/en/products/rx.html
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
updated: "2026-11-29"
---

::: zh
## 前提、目标与适用边界
本页面向拿到分轨后要交付的制作者。目标不是评价分轨好不好听，而是回答一个可测的问题：把这些分轨按声称的方式相加，能否还原原始立体声成品，误差落在可接受范围内。先读[分轨与格式](../file-formats-and-stems/)了解不同用途的导出差别，再用[分轨验收表](../stem-acceptance-sheet/)记录命名与完整性。本页不声称任何工具当前能分离出什么，也不把示意工程当成模型输出。

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 相加核对要检验什么
相加核对检验三件事：分轨是否齐全，电平与处理链是否一致，相位与时间对齐是否破坏重建。最常见的误解是把“文件能播放”当成“相加正确”。先确认分轨来自同一次渲染、同一采样率与位深、同一时间起点；再确认没有静音轨、漏掉的返送轨或在导出时被旁路的母线处理。只有这些前置条件成立，相加的残差才有解释意义。

## 准备材料与固定项
准备原始立体声成品、全部分轨、导出设置截图与工程说明。冻结清单包含工程标识、采样率、位深、声道数、起点时间、总线处理状态和导出时间戳。若分轨来自外部工具，记录工具名称与版本，并说明它是分离结果还是生成时直接输出；两者证据含义不同。外部来源的核对方法见[分轨分离工具](../stem-separation-tools/)。

## 单变量流程：一次只改一个来源
第一轮把全部声称的分轨导入同一工程、对齐起点、全部设为 unity 增益并相加，导出一份求和文件。第二轮只改一个变量，例如把其中一轨换成另一来源，或把总线处理关掉重渲，其余字段不动。每次只改一个变量，才能把残差归因到那一项。用差分或相位翻转监听定位差异，混音处理顺序见[AI 分轨混音](../mixing-ai-stems/)。导入一致性按[DAW 导入检查](../daw-import-checklist/)核对。

## 记录字段与通过线
每轮记录采样率、位深、声道、分轨清单与文件哈希、对齐方式、母线处理开关、相加残差峰值和主观监听结论。通过线写成条件，例如“在相同采样率下，相加与成品的差值在两个指定时点均低于约定阈值，且相位翻转监听无显著残留”。阈值由项目规格决定，不在本页固定。未通过时记录具体是哪一轨或哪一处理链导致差异，不写“分轨不可用”这种笼统结论。相关增益概念见[增益结构](../gain-staging-ai/)。

## 具体案例：四轨相加对不上
一套鼓、贝斯、其他、人声的四轨在导出后相加，低频比成品薄，且人声有轻微梳状感。逐项排查发现贝斯轨导出时被旁路了一个高通处理，且人声轨比其他轨晚两个毫秒。修正后重新相加，残差落在约定阈值内。结论是导出设置问题，不是分轨内容缺失。若当时直接判断“模型分轨质量差”，就会错过可修复的流程错误。核对项可对照[分轨验收表](../stem-acceptance-sheet/)。

## 失败案例与排查
常见失败包括采样率不一致导致重采样误差、起点未对齐造成相位抵消、把已含母带处理的成品与未处理分轨相加、遗漏返送或效果轨、以及用有损格式反复保存引入额外差异。逐项对照冻结清单，一次只恢复一个变量。不要靠整体提升增益来掩盖残差；那只会改变掩蔽关系，不解决对齐或缺失问题。文件层面的差异还要在另一台机器上复验，步骤见[交付验收](../delivery-qc/)。

## 权利、格式与证据边界
分轨能相加说明工程一致，不说明输入素材已获准使用，也不说明分离结果可商用。导出时保留原始文件、设置清单和来源记录；外部工具生成的分轨按其条款单独核验，核验日写 2026-11-29。本页的残差数字来自你自己的工程，是流程证据，不是某模型的分离能力指标，也不是音质排名。

## 练习与验收标准
取一套四轨样本与对应成品，按冻结清单完成两轮相加，其中第二轮只改一个变量。提交成品、分轨、两轮求和文件、差分截图、记录表和结论。验收要求是：第三方按你的清单能复现同一残差方向；每一个未通过项都对应到一个明确的变量；结论写成带日期、工程标识与版本的一句话。做到这些，分轨才从“能听”变成“能交付”。
:::

::: en
## Prerequisites, goal and scope
This page is for producers who receive stems and must deliver them. The goal is not to judge whether stems sound good, but to answer a measurable question: when summed as claimed, do the stems reconstruct the original stereo master within an agreed tolerance? Read [stems and formats](../file-formats-and-stems/) for export choices and use the [stem acceptance sheet](../stem-acceptance-sheet/) to log completeness. No claim is made about what any tool currently separates, and a sketch session is not model-output evidence.

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What the sum check tests
The check tests three things: whether stems are complete, whether levels and processing chains match, and whether phase or timing alignment breaks reconstruction. The common mistake is treating "the file plays" as "the sum is correct". Confirm that all stems come from the same render, share sample rate and bit depth, and start at the same time. Then confirm there are no muted tracks, missing send tracks, or bus processing bypassed at export. Only when these hold does the residual mean anything.

## Prepare material and frozen fields
Prepare the original stereo master, every stem, export-setting screenshots and a session description. Freeze a checklist with session ID, sample rate, bit depth, channel count, start time, bus-processing state and export timestamp. If stems came from an external tool, record its name and version and state whether they are separation results or direct generation outputs; the two carry different evidence. See [stem separation tools](../stem-separation-tools/) for outside sources.

## One-variable flow: change one source at a time
In round one, import every claimed stem into one session, align start points, set unity gain and sum them, then export a summed file. In round two, change exactly one variable, such as swapping one stem for another source or disabling bus processing for a new render, leaving everything else untouched. Changing one thing at a time lets you attribute the residual. Use difference or phase-invert monitoring to locate the discrepancy; see [mixing AI stems](../mixing-ai-stems/) for processing order and [DAW import checklist](../daw-import-checklist/) for import consistency.

## Record fields and pass line
Log per round: sample rate, bit depth, channels, stem list with hashes, alignment method, bus-processing switches, residual peak and listening conclusion. Write the pass line as a condition, for example "at the same sample rate, the difference from the master stays below the agreed threshold at two named time points and phase-invert monitoring shows no significant residue". The threshold comes from the project specification, not from this page. When a round fails, name the exact stem or processing chain responsible instead of writing "stems are unusable". See [gain staging](../gain-staging-ai/).

## Worked case: four stems do not sum
A four-stem set of drums, bass, other and vocal sums thinner in the low end than the master, with a slight comb effect on the vocal. Step-by-step checks find that a high-pass filter was bypassed on the bass export and the vocal stem starts two milliseconds late. After correction, the residual falls inside the agreed threshold. The fault was export settings, not missing stem content. Blaming "bad model separation" at that point would have missed a fixable workflow error. Compare against the [stem acceptance sheet](../stem-acceptance-sheet/).

## Failure cases and troubleshooting
Common failures include mismatched sample rates causing resampling error, unaligned start points causing phase cancellation, summing a mastered stereo file with unprocessed stems, missing sends or effect tracks, and repeated lossy saves adding fresh artefacts. Check the frozen checklist item by item and restore one variable at a time. Do not lift overall gain to hide a residual; that only changes masking, not alignment or missing material. Verify file-level differences on a second machine as in [delivery acceptance](../delivery-qc/).

## Rights, format and evidence boundary
Stems that sum correctly show session consistency; they do not show that inputs are cleared or that separation output is commercially usable. Keep originals, setting lists and source records, and check external tool terms separately with the verification date 2026-11-29. Residuals in this exercise come from your own session: process evidence, not a model separation benchmark or a sound-quality ranking.

## Exercise and acceptance criteria
Take a four-stem set and its master, run two sum checks under the frozen checklist, changing one variable in round two. Submit the master, stems, both summed files, difference captures, record sheet and conclusion. Acceptance requires that a third party following your checklist reproduces the same direction of residual, that every failure maps to one named variable, and that the conclusion is one dated, session-ID-bound sentence. Only then are stems ready to deliver.
:::
