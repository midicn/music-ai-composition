---
id: "reference-film-formats"
site: "ai"
cat: "F"
title: "影视音频交付格式"
title_en: "Film Audio Delivery Formats"
summary: "按用途对照成品、分轨、工程与归档格式，先问清对方要做什么再导出。"
summary_en: "Compare master, stems, session and archive formats by purpose; ask what the recipient will do before exporting."
level: "core"
tags: ["影视音频", "交付格式", "分轨", "归档", "验收"]
tags_en: ["film audio", "delivery formats", "stems", "archiving", "acceptance"]
alias: ["影视音频格式", "分轨交付", "film delivery formats"]
order: 319
links: []
instances: []
example_mode: "references"
example_basis: "本页依据交付清单、格式规格与可核查的验收流程横向对照各类格式，不用曲目试听或浏览器合成作为能力证据；易变规格按核验日记录并重新核对。"
sources:
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
  - https://tech.ebu.ch/publications/r128
  - https://studiopartner.netflix.net/studio/branded-sound-mix-spec-and-best-practices
  - https://www.ableton.com/en/manual/managing-files-and-sets/
updated: "2026-11-29"
tool_verified: "2026-11-29"
---

::: zh
## 需求或问题

影视音频交付最容易出错的地方不是音质，而是对方拿到文件后无法按约定使用。只给了立体声成品，客户却要改一句台词的位置；给了分轨，剪辑却只想要一条能直接放进时间线的文件。先定义交付物再谈格式，是这一类任务的基本顺序。本页把常见交付形态放进同一张对照表，给出可核查的判据与适用边界。完成后可接[交付与验收](../delivery-qc/)继续走验收流程。

## 前提与学习目标

本页面向要把音乐或声音交给剪辑、混音、平台或归档方的人。前提是你已能导出音频文件、能读文件属性、并能按一份书面清单核对。读完应能按对方用途选交付形态，写出每种形态的验收判据，并在对方改需求时说出哪些格式能局部修改、哪些必须重做。

## 约束与证据边界

本页只讲可核查的流程与规格，不宣称任何入口当前具备某种功能，也不给永久价格。响度、采样率、位深与声道以客户或平台当次规格为准，参考 ITU BS.1770 与 EBU R128 的公开文本以及 Netflix 的混音规范；这些标准规定测量与表述方式，不替你决定项目目标。格式能否打开要在另一台机器或独立播放器复核，文件后缀不等于内容正确。曲库试听可以练习判断，但不能证明你自己的素材合规。

## 对照维度与判据

先固定维度，再填判据。下表每一行都可落到一份文件、一份清单或一次实测，不能填的写 unknown 并指定补证据的人。

| 维度 | 判据 | 可核查的证据 |
|---|---|---|
| 用途 | 对方拿它去放映、再编辑还是长期归档 | 书面交付单或邮件确认 |
| 可改性 | 能否单独改某一声部或落点 | 在 DAW 打开并实际改动一次 |
| 规格 | 采样率、位深、声道与起点对齐 | 文件属性与另一台机器打开结果 |
| 响度 | 按客户或平台当次规格测量 | BS.1770 或 R128 的测量记录 |
| 权利 | 来源、许可、署名与地域期限齐全 | 权利清单与许可文本 |

再按形态对照适用与不适用场景：

| 交付形态 | 用途判据 | 适用 | 不适用 |
|---|---|---|---|
| 立体声成品 WAV | 只听、放映、随片发布 | 最终交片、播客、审听 | 客户要换和弦、替换声部或重录人声 |
| 分轨 stems | 再编辑、再混音 | 后期修改、局部重录 | 对方只要一条能直接播放的文件 |
| DAW 工程文件 | 完全可改、可协同 | 制作方继续加工 | 只听的收件方，或没有对应宿主的机器 |
| 无损归档件加来源记录 | 长期复用与审计 | 版本留存、后续重混 | 即时播映或临时审听 |

## 图示：格式决策

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

配图把三种用途对应到不同导出物，并列出交付前六项核对；它不代替你按当次规格逐项验收。

## 可执行步骤

第一步，写下用途、受众、时长、修改预期与验收方式，对方确认后再导出。第二步，按用途选形态：只听给成品，再编辑给分轨或工程，归档加无损文件与来源记录。第三步，统一规格，按当次要求设定采样率、位深、声道与起点，记录测量方法。第四步，导出后在另一台机器打开，核对时长、起点、尾音、文件命名与分轨顺序。第五步，把许可、署名、版本与生成参数写进交付清单。第六步，让对方按清单逐项验收，任何一项不通过就回到对应步骤重做。更多命名与清单做法见[文件格式与分轨](../file-formats-and-stems/)。

## 具体案例

一条三十秒的影视预告配乐，客户先要明确混音用于线上投放，后来又要求把鼓组单独拿出来重录。第一次交付只有立体声 WAV，重录意味着整段重做。改为同时交付立体声成品、鼓与其余分轨、以及可继续编辑的工程文件后，鼓组替换只影响一条分轨，其余声部保持原样。响度按当次投放规格测量并把测量记录一并交付，不写永久目标数值。这个案例说明：格式不是越多越好，而是按已经写明的修改预期来配。

## 失败案例与排查

只给成品却要改声部，说明用途没写清，回到交付单补修改预期。分轨顺序或命名与工程不一致，导入后对不上，按清单统一命名并重新导出。文件后缀正确但打不开，先在另一台机器和独立播放器复核，确认是编码问题还是宿主缺失。响度测量与客户规格不符，核对测量方法与当次规格，不要拿旧标准当新要求。归档件缺少来源记录，后续无法证明素材权利，补许可与版本信息再归档。凡影响交付的空白都记为 unknown，并指定补证据的人。

## 练习与验收标准

选一个真实任务，先写清用途与修改预期，再为只听、再编辑、归档三种用途各列一份导出清单，每份写明格式、规格、证据与不适用情形。把同一段素材按三份清单各导出一次，在另一台机器打开并逐项核对。验收标准是：对方能按清单独立复现文件，第几秒的落点可对齐，分轨可单独修改，权利与版本记录齐全，任一 unknown 都有负责人。最后写一段说明，讲清哪种格式在需求变化时无需重做、哪种必须重做。

::: en
## The brief and the problem

Film audio delivery usually fails not on sound quality but on the recipient being unable to use the file as agreed. A stereo master alone is useless when the client needs to move a line of dialogue; stems alone are awkward when the editor just wants one file for the timeline. Define the deliverable before discussing formats. This page places the common delivery forms in one comparison table with checkable criteria and fit boundaries. Continue with [delivery and acceptance](../delivery-qc/) for the review flow.

## Prerequisites and learning goals

This page is for anyone handing music or sound to an editor, mixer, platform or archive. You should already be able to export audio, read file properties and check a written list. Afterwards you should be able to pick a delivery form by purpose, write acceptance criteria for each form, and explain which formats allow local changes when the brief changes and which require a full redo.

## Constraints and evidence boundary

This page covers only checkable process and specifications. It claims no current product capability and fixes no permanent price. Loudness, sample rate, bit depth and channel count follow the client or platform specification for that job; see the public texts of ITU BS.1770 and EBU R128 and Netflix's mixing specification for measurement and wording, not for project targets. Whether a file opens must be confirmed on another machine or in an independent player; an extension does not prove correct contents. Library listening can practise judgement but cannot prove your own material is compliant.

## Comparison dimensions and criteria

Fix the dimensions first, then fill in the criteria. Each row below lands on a file, a list or a hands-on check; anything you cannot fill stays unknown with a named owner for evidence.

| Dimension | Criterion | Checkable evidence |
|---|---|---|
| Purpose | Whether the recipient screens, re-edits or archives | Signed brief or written confirmation |
| Editability | Whether one part or one hit can be changed alone | Open in a DAW and make one real edit |
| Specifications | Sample rate, bit depth, channels and start alignment | File properties and a second-machine open |
| Loudness | Measured to the client or platform specification for this job | BS.1770 or R128 measurement record |
| Rights | Source, licence, credit, territory and term complete | Rights list and licence text |

Then compare forms by fit and unfit cases:

| Delivery form | Purpose criterion | Fits | Does not fit |
|---|---|---|---|
| Stereo master WAV | Listen, screen, publish with picture | Final delivery, podcast, review | Client changes harmony, replaces a part or re-records a vocal |
| Stems | Re-edit, re-mix | Late changes, partial re-recording | Recipient wants one directly playable file |
| DAW session | Fully editable, collaborative | Production team continues work | Listen-only recipient, or a machine without the host |
| Lossless archive plus source record | Long-term reuse and audit | Version retention, future remix | Immediate screening or quick review |

## Diagram: format decisions

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The diagram maps three purposes to different exports and lists six pre-delivery checks; it does not replace checking against the actual specification.

## Executable steps

Step one, write purpose, audience, duration, expected edits and acceptance method, and get confirmation before exporting. Step two, pick the form by purpose: a master for listening only, stems or a session for further editing, plus lossless files and source records for archiving. Step three, align specifications to the current brief and record the measurement method. Step four, open the exports on another machine and check duration, start point, tail, naming and stem order. Step five, write licences, credits, versions and generation settings into the delivery list. Step six, have the recipient check each item; any failure returns to the matching step. See [file formats and stems](../file-formats-and-stems/) for naming and list practice.

## Concrete case

A thirty-second trailer cue was first delivered as a stereo WAV for online placement, then the client asked to re-record the drums. With only a master, that meant redoing the whole cue. Delivering a master, drum and remainder stems, and an editable session meant the drum replacement touched one stem while the others stayed intact. Loudness was measured to the current placement specification and the measurement record was delivered with the files, with no permanent target value stated. The point is not to export more formats but to match the formats to the stated expectation for edits.

## Failure cases and troubleshooting

A master delivered when parts must change means the purpose was never written down; return to the brief and add the edit expectation. Stem order or names that disagree with the session cause mismatches on import; unify names against the list and re-export. A correct extension that will not open should be checked on another machine and in an independent player to separate encoding faults from a missing host. Loudness measurements that disagree with the client specification call for a check of the measurement method and the current specification, not an old standard. An archive without source records cannot prove rights later; add licences and version information before archiving. Any blank that affects delivery stays unknown with an owner assigned.

## Exercise and acceptance criteria

Choose a real job, write the purpose and edit expectation, then list one export set each for listening, further editing and archiving, with format, specifications, evidence and unfit cases for each. Export the same material three ways, open everything on another machine and check item by item. Acceptance means the recipient can reproduce the files from the list, a hit at a given second can be aligned, stems can be edited individually, rights and version records are complete, and every unknown has an owner. Finish with a short note stating which format survives a change of brief and which must be redone.

:::
