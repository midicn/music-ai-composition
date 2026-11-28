---
id: "learn/film-video"
site: "ai"
cat: "F"
title: "影视与短视频配乐"
title_en: "Scoring Film and Short Video"
summary: "从 Brief、Cue 表到画面同步、口播避让、多版本剪裁与交付。"
summary_en: "Move from brief and cue sheet through picture sync, narration clearance, cutdowns and delivery."
level: "core"
tags: ["学习路径", "影视", "短视频", "Cue", "同步"]
tags_en: ["learning path", "film", "short video", "cue", "sync"]
alias: ["影视配乐路径", "短视频配乐", "film scoring path"]
order: 3
links: ["[[glossary:cue]]", "[[glossary:sync-license]]", "[[glossary:loudness-normalization]]"]
instances: ["groove-000006 | 用于练习节奏点与画面切换对齐", "groove-000007 | 用于比较律动和剪辑弹性", "mutopia-000622 | 作为主题动机与结构参照，不冒充生成输出"]
sources: ["https://helpx.adobe.com/premiere/desktop/add-audio-effects/apply-audio-effects/remix-in-premiere.html", "https://tech.ebu.ch/docs/r/r128s1.pdf", "https://help.suno.com/en/"]
updated: "2026-11-28"
---

::: zh
## 这条路径教你什么

影视与短视频配乐不是“生成一首好听的歌”，而是让音乐服务于画面、旁白、品牌和剪辑版本。你要先把时间线写清，再决定 AI 负责探索什么、DAW 负责锁定什么、交付必须包含哪些版本。

本路径适合能做简单视频剪辑或音频编辑的学习者。建议每次 60–90 分钟，结课前完成一条 30–60 秒短片配乐，并交付 30/15/6 秒或客户要求的版本。

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：先画时间线，再生成音乐；切点与响度按具体规格验收。","caption_en":"Original diagram: draw the timeline before generating; verify edit points and loudness against the actual specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 开始前：锁定画面与交付

先拿粗剪、帧率、画幅、旁白、品牌信息和投放渠道。写清总时长、是否需要 15/6 秒版本、是否保留无旁白版、是否需要分轨、谁能修改工程。任何未知项标为“待确认”，不要先生成再猜。

建立 `picture`、`brief`、`cues`、`candidates`、`session`、`exports`、`rights` 目录。画面版本用日期和版本号命名，音乐文件与画面版本对应，避免客户听到的音乐与实际成片不是同一版。

## 第一步：把画面写成 Cue 表

逐段记录时间码、画面动作、旁白、音乐进入与退出、能量、必须避让的频段和品牌落点。时间码同时是剪辑坐标和试听检查坐标，不能只写“开头热闹、中间柔和”。

练习：为 30 秒片写 6–10 条 cue，每条包含开始、结束、画面、声音动作和验收。完整方法见[配乐时间表](../../cue-sheet-template/)。

## 第二步：写音乐 Brief 与参考方向

Brief 写用途、受众、情绪、曲风、配器、速度、结构、人声有无、排除项和交付。参考曲只用于说明可借鉴特征，不直接上传无权使用的商业录音。把“像参考”拆成律动、音色、空间和段落密度。

用[项目需求单](../../music-brief-template/)把技术规格和权利范围一起固定。若客户要求“全网通用”，继续追问媒介、地区、期限、付费广告和转交后期权限。

## 第三步：生成候选，但先验证方向

先生成 12–15 秒草图，而不是完整成片。每个方向只改变一个主要变量，例如曲风、主奏或节奏；统一起点和响度，匿名为 A/B/C 盲听。选择理由必须指向画面：钩子是否在前两秒成立、是否给旁白留空间、品牌段是否能展开。

不要用艺人名字或受保护采样作为提示。若结果结构好但局部不可用，保留可用段落，进入 DAW 重新编排，而不是无限重抽整首。生成记录见[候选试听记录表](../../generation-review-sheet/)。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"画面对齐节奏练习","label_en":"Picture-alignment rhythm exercise","hint":"浏览器合成节奏，只用于练习切换点与重音对齐；它不是模型输出。","hint_en":"A browser-synthesized grid for practising cut points and accents; it is not model output."}
```

## 第四步：进 DAW 对点与口播避让

把画面放进时间线，先放旁白，再铺音乐。标记辅音、句尾、品牌词和切换点；音乐自动化从旁白前约 150 毫秒开始，具体曲线以听感为准。不要机械地给所有口播削同一个 dB 数。

频率冲突先通过声部、音区和相对电平解决，再考虑窄幅 EQ。检查手机外放和单声道，避免宽度在折叠后消失。每次画面变更都更新 cue 表与音乐版本。

## 第五步：做 30/15/6 秒版本

从同一母版派生短版，不重新生成另一首“相似”歌曲。短版要重新安排钩子、产品信息、旁白和品牌落点，不是机械截取。记录每个短版事件来自母版的哪个区间。

修改品牌位置时只移动一个事件，并同步更新所有版本。若客户改旁白，先重做避让，再检查响度和切点。详细案例见[三十秒广告](../../work-30s-ad/)。

## 第六步：混音、母带与文件级 QC

先确认测量对象是完整成片还是音乐单独，再设响度与真峰值。EBU R128 s1 等规范只在客户或播送方明确采用时执行；网络投放不能凭经验写死。保留规格原文、版本、日期和联系人。

逐个打开 WAV 与 MP4，核对时长、帧、采样率、位深、声道、声画同步、压缩后响度和尾音。分轨必须同起点、同长度，并包含完整尾音。检查表见[交付前检查](../../delivery-qc/)。

```cost-calculator
{"title":"配乐项目成本估算","title_en":"Score project cost estimate","description":"把候选、返工、剪辑与母带时间计入一次交付；金额与积分分开。","description_en":"Include candidates, rework, editing and mastering in one delivery estimate. Cash and credits stay separate.","duration":3,"candidates":3,"reworkRate":30,"unitPrice":0.5,"creditsPerUnit":10,"subscription":20,"hardware":0,"maintenance":0,"months":1}
```

## 第七步：交付、权利与归档

交付包按 `01_mixes`、`02_stems`、`03_cues`、`04_rights`、`05_project` 整理。包含成片混音、无旁白版、必要分轨、cue 表、规格、QC、变更日志、工程与权利记录。

```rights-check
{"title":"影视配乐权利检查","title_en":"Film-score rights check","description":"核对词曲、录音、声音、采样、投放媒介、地区、期限与披露；未知项不能放行。","description_en":"Check composition, recording, voice, samples, media, territory, term and disclosure. Unknown items cannot clear delivery."}
```

平台许可不等于法定版权必然存在，也不替代客户对品牌、旁白和素材的授权。记录 AI 参与环节与人工修改，按发行方要求披露。工具变化后，工程仍应能独立打开。

## 结课项目：30–60 秒短片配乐

交付一条 30–60 秒短片配乐，包含：

1. Brief 与 cue 表。
2. 至少三条候选和选中理由。
3. 30/15/6 秒或客户指定版本。
4. 无旁白版、必要分轨和工程。
5. 规格、QC、来源与权利记录。

通过标准：每个版本与画面版本对应；口播在手机与单声道下可懂；品牌落点可定位；所有文件实际打开；权利疑问被明确标记。做到这些，AI 才成为可交付的配乐工作流，而不是一次灵感来源。
:::

::: en
## What this path teaches

Scoring film or short video is not “generate a pleasant song.” Music must serve picture, narration, brand and edit versions. Decide what AI explores, what the DAW locks and what the delivery contains before generating.

This path suits learners who can already edit simple video or audio. Plan 60–90 minutes per session and finish with a 30–60-second score plus the client's required cutdowns.

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：先画时间线，再生成音乐；切点与响度按具体规格验收。","caption_en":"Original diagram: draw the timeline before generating; verify edit points and loudness against the actual specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Before you start: lock picture and delivery

Obtain the rough cut, frame rate, aspect ratio, narration, brand information and placement. Write total duration, required cutdowns, instrumental version, stems, who may edit the session and delivery format. Mark unknowns pending instead of generating first and guessing later.

Create `picture`, `brief`, `cues`, `candidates`, `session`, `exports` and `rights` folders. Name picture versions with date and version, and map every music file to the picture version it serves.

## Step 1: turn picture into a cue sheet

Record timecode, picture action, narration, music entry and exit, energy, frequencies to protect and brand hit. Timecodes are both edit coordinates and listening checkpoints; “lively opening, softer middle” is not enough.

Exercise: write 6–10 cues for a 30-second film, each with start, end, picture, sound action and acceptance. See the [cue sheet template](../../cue-sheet-template/).

## Step 2: write the music brief and reference direction

State use, audience, emotion, genre, instrumentation, tempo, structure, vocals, exclusions and delivery. References describe transferable traits; do not upload commercial recordings without permission. Split “like the reference” into groove, timbre, space and density.

Use the [music brief template](../../music-brief-template/) to freeze technical and rights requirements. If the client says “worldwide, all media,” ask about media, territory, term, paid advertising and permission to pass material to post-production.

## Step 3: generate candidates but test direction first

Make 12–15-second sketches, not full films. Change one main variable per direction, such as genre, lead or rhythm. Align starts and loudness, anonymise A/B/C and blind-listen. Reasons must point to picture: does the hook work in two seconds, leave narration space and allow the brand section to open?

Do not prompt with artist names or protected samples. If form works but a local passage fails, keep the useful section and rearrange it in the DAW instead of regenerating indefinitely. Log candidates with the [generation review sheet](../../generation-review-sheet/).

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"画面对齐节奏练习","label_en":"Picture-alignment rhythm exercise","hint":"浏览器合成节奏，只用于练习切换点与重音对齐；它不是模型输出。","hint_en":"A browser-synthesized grid for practising cut points and accents; it is not model output."}
```

## Step 4: align in the DAW and clear narration

Place picture first, then narration, then music. Mark consonants, phrase endings, brand words and cuts. Begin automation roughly 150 milliseconds before narration, but follow the performance rather than applying one fixed dB cut.

Resolve frequency conflict through parts, register and relative level before narrow EQ. Check phone speakers and mono so width does not disappear. Update cue sheet and music version after every picture change.

## Step 5: derive 30/15/6-second versions

Cut short versions from one master instead of generating another similar song. Rearrange hook, product information, narration and brand hit; do not simply trim. Record which master interval supplies each short-version event.

When the brand moves, move one event and update every version. When narration changes, redo clearance before loudness and edit-point checks. See the [thirty-second ad](../../work-30s-ad/).

## Step 6: mix, master and run file-level QC

Confirm whether measurement covers the complete film or music alone before setting loudness and true peak. Standards such as EBU R128 s1 apply only when the client or broadcaster specifies them; online targets cannot be fixed from habit. Keep the specification text, version, date and contact.

Open every WAV and MP4. Check duration, frames, sample rate, bit depth, channels, sync, compressed loudness and tails. Stems must share start and length and include full tails. See [delivery QC](../../delivery-qc/).

```cost-calculator
{"title":"配乐项目成本估算","title_en":"Score project cost estimate","description":"把候选、返工、剪辑与母带时间计入一次交付；金额与积分分开。","description_en":"Include candidates, rework, editing and mastering in one delivery estimate. Cash and credits stay separate.","duration":3,"candidates":3,"reworkRate":30,"unitPrice":0.5,"creditsPerUnit":10,"subscription":20,"hardware":0,"maintenance":0,"months":1}
```

## Step 7: deliver, clear rights and archive

Organise the package as `01_mixes`, `02_stems`, `03_cues`, `04_rights` and `05_project`. Include film mixes, instrumental versions, required stems, cue sheet, specifications, QC, change log, session and rights records.

```rights-check
{"title":"影视配乐权利检查","title_en":"Film-score rights check","description":"核对词曲、录音、声音、采样、投放媒介、地区、期限与披露；未知项不能放行。","description_en":"Check composition, recording, voice, samples, media, territory, term and disclosure. Unknown items cannot clear delivery."}
```

Platform permission does not guarantee statutory copyright or replace client clearance for brand, narration and assets. Record AI involvement and human edits, and disclose as required by the distributor. The session should remain independently usable when tools change.

## Capstone: a 30–60-second short-film score

Deliver one 30–60-second score with:

1. A brief and cue sheet.
2. At least three candidates and selection reasons.
3. 30/15/6-second or client-specified versions.
4. Instrumental, required stems and session.
5. Specifications, QC, provenance and rights records.

Pass when every version maps to a picture version, narration remains intelligible on phone and mono, the brand hit is locatable, every file opens and rights questions are explicit. Then AI becomes a deliverable scoring workflow rather than a source of one-off inspiration.
:::
