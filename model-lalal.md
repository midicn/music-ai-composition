---
id: "model-lalal"
site: "ai"
cat: "I"
title: "LALAL.AI 在线分轨"
title_en: "LALAL.AI Online Stem Separation"
summary: "上传即拆的在线分轨服务，人声、伴奏与多种乐器分开。"
summary_en: "A web separation service that splits a track into vocals, backing and individual instruments after upload."
level: "core"
tags: ["模型档案", "分轨", "在线服务", "人声分离", "翻唱"]
tags_en: ["model profile", "stem separation", "web service", "vocal isolation", "cover"]
alias: ["LALAL", "LALAL.AI", "在线分轨", "人声分离服务", "lalal ai"]
order: 12
model_vendor: "LALAL.AI"
model_form: "网页服务"
model_input: ["音频", "视频"]
model_output: ["分轨", "人声"]
model_licence: "上传内容的保留与使用、产出商用、各档位差异需按官方条款核对，训练数据未公开"
model_verified: "2026-10-30"
links: ["[[glossary:stems]]", "[[glossary:sample-clearance]]", "[[instrument:popular-voice]]"]
instances: []
sources:
  - https://www.lalal.ai/guides/faq/
  - https://www.lalal.ai/terms-of-service/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍在线分离服务，证据来自官方常见问题、服务条款与可复算的上传导出核对；普通贝斯 MIDI 不是从混音分离的音频，不能证明分离效果或上传政策，故用流程图与清单而非曲目试听。"
---

::: zh
把一首成品歌拆成人声与伴奏，再按需分出鼓、贝斯、钢琴等声部；给翻唱做无人声伴奏；给采样找一段干净的鼓或贝斯；把现场录像里的对白或演唱单独拎出来；在不装软件的情况下处理客户急件。本页核对官方说明与条款，用可复算的上传导出流程说明边界，不把 MIDI 当分离结果。

## 读者前提与学习目标

前提：你有一段可上传的音频或视频，知道目标用途与交付对象，并能读服务条款。学完你应能做到四件事：一次性选对要拆的声部；判断上传是否适合保密素材；识别残渣与转码损失；按条款核对保留、训练与商用问题。

## 定位与能力边界

【官方声明】官方常见问题与服务条款说明上传音频或视频、选择声部、返回可试听与下载的分轨，并列出保留与使用的条款。【编辑推断】它适合零安装、临时与非技术岗位的需求；服务端模型会更新，同一素材隔一段时间再处理结果可能不同，工程复现要保留当次分轨。

| 任务 | 实际核对什么 | 什么该换路线 |
|---|---|---|
| 翻唱伴奏 | 人声残留与伴奏干净度 | 需要可编辑工程 |
| 采样取材 | 鼓或贝斯瞬态是否变圆 | 需要离线可复现 |
| 现场视频 | 对白或演唱是否可单独取出 | 素材不能离开本机 |
| 客户急件 | 排队时长与下载格式 | 交付时间不可控 |

## 输入与产出

输入是音频或视频文件，上传后选择要拆的声部，服务返回可试听、可下载的分轨，格式与位深在下载时选。视频会先取音轨再处理。免费档能处理多长、能下载什么以官方页面为准；付费按分钟或按文件计。上传文件保留多久、是否用于改进模型写在条款里，用前要读。要确认的问题包括：上传内容的所有权是否仍归你、服务是否拿上传素材训练模型、文件保留多久且能否手动删除、产出商用是否要额外授权、分轨能否再分发给第三方。

## 可执行步骤

1. 定用途：先写清要哪几轨、交付给谁、是否商用，避免反复上传试参数。
2. 查条款：读保留、训练、商用与删除条款，未发行作品与保密对白不上传。
3. 选源：用最高质量的源文件，别上传压缩格式后再拆，避免第二次损失。
4. 一次处理：按用途一次选齐声部，下载时选好格式与位深，保存当次结果。
5. 逐轨试听：对齐整体响度后检查人声残留、低频被削、鼓瞬态变圆与尾音接缝。
6. 归档留证：记录套餐、日期、上传条款版本与产出用途，便于后续复现与授权核对。

## 图示：分轨混音检查流程

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：给翻唱做一条伴奏

一首三分钟流行歌要做翻唱伴奏。先确认歌曲权利与用途，再上传无损源文件，一次选择人声、伴奏、鼓与贝斯四轨。下载后按整体响度对齐逐轨试听：人声轨留有少量混响，伴奏里还有齿音残留；鼓轨瞬态略圆但可用；贝斯轨低频被削，不适合单独采样。于是用伴奏轨做翻唱底，用原曲另取一段干净鼓点，贝斯不采用。四轨原文件、套餐、日期与条款版本一并归档；若需要离线可复现的批量重跑，改用 [Demucs 系分轨模型](../model-demucs/)。

| 声部 | 核对结果 | 判定 |
|---|---|---|
| 人声 | 少量混响残留 | 仅作参考 |
| 伴奏 | 有齿音残留 | 用作翻唱底 |
| 鼓 | 瞬态略圆 | 可用 |
| 贝斯 | 低频被削 | 不采用 |

## 失败案例与排查

- 排队与时长限制导致反复上传：先想清要哪几轨再一次选齐，长节目或批量改走离线路线。
- 隐私风险：上传意味着素材离开本机，未发行作品与保密对白不要走这条路径。
- 混响重的人声带空间感、密集混音低频被削、鼓瞬态变圆：逐轨试听后决定用哪轨，不把残渣当干净素材。
- 服务端模型更新导致不可复现：保留当次分轨与版本记录，工程重建时不再依赖服务端一致。
- 上传压缩格式带来第二次损失：改用无损源文件，齿音与高频最先坏这一点不可逆。
- 按分钟计费下反复试参数增加成本：先定用途再一次处理，额度按分钟预估并留余量。

## 练习与验收标准

选一首你有权处理的三分钟歌曲，按上面六步完成一次分离与逐轨筛选。交付四轨原文件、一份条款与套餐记录、一张对照表和一段结论。验收标准是：用途与交付对象写明；条款涉及保留、训练、商用与删除逐项记录；使用无损源文件；一次选齐声部；逐轨写出残渣判断；当次分轨已归档；价格、许可与隐私状态写明核验日 2026-11-28，不作永久承诺。做到这些，你判断的是分轨能否用，而不是服务名是否好听。

## 版本、许可与替代

证据口径：官方声明只取官方常见问题与条款当前文字，编辑推断只给使用建议，本页不声称已对当前版本做实测；价格、许可与隐私状态核验日 2026-11-28。上传内容的所有权、保留与删除、是否用于训练、产出商用与再分发都要按官方条款核对，训练数据未公开；平台许可不等于著作权，也不等于不侵权。替代：要离线、批量、可复现换 [Demucs 系分轨模型](../model-demucs/)；要把分离与修复放在一个工程里换 [iZotope 的 AI 助手](../model-izotope-ai/)；只修对白不拆音乐换 Adobe Enhance。
:::

::: en
Split a finished song into vocals and backing, then take drums, bass or piano separately; make an instrumental for a cover; pull a clean drum or bass fragment for sampling; lift dialogue or a vocal out of a live video; handle a client's rush job without installing anything. This page checks official notes and terms, describes boundaries through a reproducible upload-and-export flow, and never presents MIDI as a separation result.

## Prerequisites and learning goals

You need an audio or video file you may upload, a known use and recipient, and access to the terms of service. By the end you should be able to choose the right parts in one pass; judge whether upload suits confidential material; recognise residue and transcoding loss; and check retention, training and commercial use against the terms.

## Position and capability boundary

[Official statement] The FAQ and terms describe uploading audio or video, choosing parts and receiving previewable, downloadable stems, with clauses on retention and use. [Editorial inference] It suits no-install, one-off and non-technical work; the server-side model changes, so the same material processed months apart may differ, and the stems from the run you used must be kept.

| Task | What to check in practice | When to change route |
|---|---|---|
| Cover instrumental | Vocal residue and backing cleanliness | You need an editable session |
| Sampling source | Whether drum or bass transients round off | You need offline reproducibility |
| Live video | Whether dialogue or vocal can be lifted | Material cannot leave the machine |
| Rush job | Queue time and download formats | Delivery time is not controllable |

## Input and output

You upload audio or video, choose the parts to take, and download stems with format and bit depth chosen at download. Video is stripped to its audio first. What the free tier accepts and lets you download follows the official pages, and paid use is metered by minute or by file. How long uploads are kept and whether they feed model improvement are stated in the terms and should be read before use. Questions to check include ownership of uploads, whether material trains models, retention and manual deletion, extra permission for commercial release, and whether stems may be redistributed to third parties.

## Executable steps

1. Fix the use: write down which parts you need, who receives them and whether commercial use applies, so you avoid repeated trial uploads.
2. Read the terms: check retention, training, commercial use and deletion; do not upload unreleased work or confidential dialogue.
3. Choose the source: use the highest-quality source and never upload a lossy file to be separated twice.
4. Process once: select all needed parts in one pass, choose format and bit depth at download, and keep that run's stems.
5. Audition each stem: align integrated loudness, then check vocal residue, lost low end, rounded drum transients and tail seams.
6. Archive evidence: record plan, date, terms version and intended use for reproducibility and rights checks.

## Diagram: stem mixing check flow

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: an instrumental for a cover

A three-minute pop song needs a cover backing. Confirm rights and use first, then upload a lossless source and select vocals, backing, drums and bass in one pass. After download, align by integrated loudness and audition: the vocal stem keeps some room, the backing still has sibilance, the drum stem is slightly rounded but usable, and the bass stem has lost low end and is unsuitable for sampling. Use the backing for the cover, take a clean drum passage from the original, and reject the bass. Archive the four stems, plan, date and terms version; for offline reproducible batches switch to [Demucs separation models](../model-demucs/).

| Stem | Check | Verdict |
|---|---|---|
| Vocals | Slight reverb residue | Reference only |
| Backing | Some sibilance left | Cover bed |
| Drums | Slightly rounded transients | Usable |
| Bass | Low end cut | Reject |

## Failure cases and troubleshooting

- Queues and limits cause repeated uploads: decide all parts in one pass, and move long programmes or batches to an offline route.
- Privacy: uploading sends material off the machine, so unreleased work and confidential dialogue should not go there.
- Wet vocals keep their space, dense mixes lose low end and drum transients round off: audition each stem and choose usable ones instead of treating residue as clean material.
- Server-side model changes break reproducibility: keep the stems and version record from the run you used rather than trusting the service to match later.
- Uploading a lossy file adds a second pass of loss: use a lossless source, since sibilance and highs suffer first and do not recover.
- Minute-based metering makes repeated trials expensive: fix the use and process once, estimating minutes with headroom.

## Exercise and acceptance criteria

Take a three-minute song you are allowed to process and complete one separation and stem-by-stem selection through the six steps. Submit four stems, a terms and plan record, a comparison table and a conclusion. Pass when use and recipient are written down; retention, training, commercial use and deletion are recorded item by item; a lossless source was used; all parts were selected in one pass; residue is judged stem by stem; that run's stems were archived; and price, licence and privacy states carry the verification date 2026-11-28 with no permanent promise. Then you are judging whether stems work, not whether a service name sounds good.

## Version, licence and alternatives

Evidence key: official statements here are limited to current FAQ and terms text, editorial inferences are advice only, and no fresh hands-on test of the current version is claimed; price, licence and privacy states were verified on 2026-11-28. Ownership of uploads, retention and deletion, model training, commercial output and redistribution must all be checked against official terms, and training data is not disclosed; a platform licence is not copyright ownership and not a guarantee of non-infringement. Alternatives: [Demucs separation models](../model-demucs/) for offline, batch and reproducible runs; [iZotope Assistants](../model-izotope-ai/) when separation and repair belong in one project; Adobe Enhance when you only need dialogue cleaned.
:::
