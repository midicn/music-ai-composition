---
id: "learn/producer-daw"
site: "ai"
cat: "C"
title: "AI 素材进 DAW"
title_en: "AI Stems in the DAW"
summary: "从候选、分轨验收到对齐、编辑、混音与交付，把 AI 音频变成可维护工程。"
summary_en: "Turn AI audio into a maintainable session through selection, stem checks, alignment, editing, mixing and delivery."
level: "core"
tags: ["学习路径", "制作人", "DAW", "分轨", "混音"]
tags_en: ["learning path", "producer", "DAW", "stems", "mixing"]
alias: ["AI 进 DAW", "制作人学习路径", "AI stems workflow"]
order: 2
links: ["[[glossary:daw]]", "[[glossary:stems]]", "[[glossary:gain-staging]]"]
instances: ["groove-000006 | 用于练习分轨节奏对齐与事件编辑", "groove-000007 | 用于比较微时序和人性化处理", "mutopia-000622 | 作为旋律与结构参照，不冒充 AI 输出"]
sources: ["https://help.suno.com/en/articles/13925249", "https://github.com/facebookresearch/demucs", "https://www.izotope.com/en/products/rx.html", "https://www.ableton.com/en/live-manual/"]
updated: "2026-11-28"
---

::: zh
## 这条路径解决什么

AI 生成一段音频并不等于完成一首作品。真正进入制作时，你要判断候选是否值得保留，分轨是否干净，起点和速度能否对齐，局部问题该修还是重生成，最后能否交出客户打得开、改得动、权利清楚的工程。

本路径面向已经能做简单录音或剪辑、想系统使用 AI 素材的制作人。你不需要先成为混音师，但要能听懂结构、掩蔽、串音和动态，并愿意保留版本与来源记录。建议每次学习 60–90 分钟，结课前完成一条 30–90 秒的 DAW 工程。

```image
{"src":"assets/images/producer-daw-path.svg","alt":"制作人学习路径从候选、分轨、DAW 对齐、编辑、混音到交付，每一步都有产出物和验收点。","alt_en":"A producer learning path runs from candidates and stems through DAW alignment, editing, mixing and delivery, with a checkable output at every step.","caption":"自绘示意图：先确认文件能用，再追求声音更好。","caption_en":"Original diagram: confirm the files work before pursuing better sound.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 开始前：建立工程与记录

准备一个能导入 WAV、MIDI 和分轨的 DAW、一套可靠耳机或音箱，以及项目文件夹。目录至少包括 `source`、`candidates`、`stems`、`session`、`exports`、`rights`。原始候选只读保存，所有编辑另存版本。

先写技术需求：目标时长、采样率、位深、声道、BPM、调性、是否需要分轨/MIDI、交付给谁。再写权利需求：输入是否有权上传、输出允许哪些用途、是否允许客户转交后期。技术规格与权利不确定时，先标“待确认”，不要靠猜。

## 第一步：筛选值得进工程的候选

不要因为第一秒惊艳就把整首导入工程。先完整听开头、转段和结尾，再检查结构、歌词或主题、音质、可编辑性和权利。把候选匿名为 A/B/C，对齐响度，随机顺序盲听；若只有一人判断，明确标注。

用[生成结果评估量表](../../evaluation-rubric/)分别打分。任何权利或文件否决项都不能被音质抵消。选中版本后保存原文件、提示、模型、日期、账号条件和评分理由。此阶段只决定“值不值得继续”，不决定“已经合格”。

## 第二步：验收分轨，不把 Stem 当录音

分轨可能来自生成、分离或两者混合。先核对文件数量、格式、采样率、位深、声道、共同起点和尾音，再逐轨 Solo，最后合听与原混音比较。检查串音、残响、缺失声部、相位和意外静音。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"分轨对齐练习","label_en":"Stem alignment exercise","hint":"浏览器合成节奏，只用于练习共同起点和事件对齐；它不是 AI 分轨。","hint_en":"A browser-synthesized grid for practising shared starts and event alignment; it is not an AI stem."}
```

如果某轨无法独立使用，记录限制：可以用原混音垫底、重新分离、局部重生成或人工补录。不要假装所有分轨都能无损重建原曲。详细方法见[分轨验收表](../../stem-acceptance-sheet/)。

## 第三步：导入 DAW 并对齐

新建工程时先设采样率与位深，再导入原混音和分轨。检查首拍偏移、速度、tempo map、调性、文件起点和尾音；不要一上来就量化全部音符。若显示速度与实际听感不同，以测量和完整演奏为依据。

把分轨按共同起点排列，先只听节奏组，再加入和声与旋律。需要锁画面时，先放画面或 cue 表，再移动音乐事件，而不是反复拉伸整段音频。每次拉伸、切片或变速后重听瞬态与尾部。操作清单见[DAW 导入检查](../../daw-import-checklist/)。

## 第四步：编辑与局部返修

把问题写成“时间点 + 声部 + 症状 + 允许修改范围”。例如“00:42 贝斯与底鼓相撞，只调整 00:40–00:46，不动人声”。先复制版本，再一次只改一个主要变量。

局部伪影可以用交叉淡化、静音、修音或重新生成修复；结构问题可能需要移动整段或重写编排。不要用大量插件掩盖生成缺陷。修复后重听问题点及前后十秒，再完整听一遍，确认副歌、尾音和空间没有被打断。深入方法见[局部返修单](../../local-edit-repair-plan/)与[MIDI 后期编辑](../../midi-post-editing/)。

## 第五步：混音与母带

先检查增益结构，再处理平衡。AI 分轨常带不同响度和压缩状态，不能把每个轨都推到响亮。先确定主唱、节奏组和和声的关系，再处理频率冲突、动态、空间与宽度。

用[AI 分轨混音](../../mixing-ai-stems/)建立处理顺序：Solo 检查 → 合听 → 增益 → 平衡 → 动态 → 空间 → 母带。每一步保留处理前副本和 A/B 对照。单声道、手机外放和普通耳机都要检查；限制器不是修复结构问题的工具。

```cost-calculator
{"title":"项目成本估算","title_en":"Project cost estimate","description":"用交付工时、候选数和返工率估算一次项目；金额与积分分开，不含税。","description_en":"Estimate one project from delivery hours, candidates and rework. Cash and credits stay separate; tax is excluded.","duration":2,"candidates":3,"reworkRate":25,"unitPrice":0.5,"creditsPerUnit":10,"subscription":20,"hardware":0,"maintenance":0,"months":1}
```

## 第六步：交付、归档与退出

导出前确认客户规格：时长、采样率、位深、声道、命名、响度、真峰值、分轨和工程媒体。逐个打开实际文件，不只听工程播放。交付包包含成品、器乐版、必要分轨、工程、cue 表、来源与权利记录。

```rights-check
{"title":"交付前权利检查","title_en":"Pre-delivery rights check","description":"逐项选择是、否或未知，并填写证据；未知和没有证据都不能放行。","description_en":"Choose yes, no or unknown and record evidence. Unknown or missing evidence cannot clear delivery."}
```

记录 AI 参与了哪些环节、人工修改了什么、输入来源、模型与版本、账号与条款核验日。若客户要求可迁移，测试在另一台电脑或独立播放器打开。工具可以更换，工程不应被锁死。完整检查见[交付前检查](../../delivery-qc/)与[归档格式](../../archive-formats/)。

## 结课项目：一条可交付的 AI 歌曲工程

用一首 30–90 秒歌曲完成以下交付：

1. 至少两条候选与评分记录。
2. 分轨验收表与限制说明。
3. 可重新打开的 DAW 工程。
4. 立体声成品、器乐版和必要分轨。
5. Brief、提示、来源、权利与变更日志。

通过标准：另一台电脑能打开工程；分轨起点一致；选中版和修改版可追溯；人声与主要声部在三种播放条件下可懂；权利疑问被明确标记。做到这些，AI 素材才真正进入专业制作流程。
:::

::: en
## What this path solves

Generated audio is not a finished production. In a session you must decide which candidate is worth keeping, whether stems are usable, whether starts and tempo align, whether to repair or regenerate, and whether the client receives files they can open, edit and legally use.

This path is for producers who can already record or edit simply and want a systematic AI-stem workflow. You do not need to be a mix engineer, but you must hear form, masking, bleed and dynamics, and keep versions and provenance. Plan 60–90 minutes per session and finish with a 30–90-second DAW project.

```image
{"src":"assets/images/producer-daw-path.svg","alt":"制作人学习路径从候选、分轨、DAW 对齐、编辑、混音到交付，每一步都有产出物和验收点。","alt_en":"A producer learning path runs from candidates and stems through DAW alignment, editing, mixing and delivery, with a checkable output at every step.","caption":"自绘示意图：先确认文件能用，再追求声音更好。","caption_en":"Original diagram: confirm the files work before pursuing better sound.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Before you start: session and records

Prepare a DAW that imports WAV, MIDI and stems, reliable headphones or speakers, and a project folder. Use at least `source`, `candidates`, `stems`, `session`, `exports` and `rights`. Keep original candidates read-only and save every edit as a new version.

Write technical requirements first: duration, sample rate, bit depth, channels, BPM, key, required stems or MIDI, and recipient. Then write rights requirements: permission to upload inputs, allowed output uses and permission to pass material to post-production. Mark unknowns pending rather than guessing.

## Step 1: select candidates worth importing

Do not import a whole song because the first second sounds exciting. Hear the opening, transitions and ending, then check form, lyrics or theme, audio quality, editability and rights. Anonymise candidates as A/B/C, align loudness and randomise order. Label single-listener judgements honestly.

Use the [generation evaluation rubric](../../evaluation-rubric/) to score dimensions separately. Rights and file vetoes cannot be offset by sound. Save the selected source, prompt, model, date, account conditions and reasons. This stage decides whether to continue, not whether the work is finished.

## Step 2: accept stems without treating them as recordings

Stems may come from generation, separation or both. Check file count, format, sample rate, bit depth, channels, shared start and tail. Solo each stem, then compare the sum with the original mix. Listen for bleed, reverb tails, missing parts, phase and accidental silence.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"分轨对齐练习","label_en":"Stem alignment exercise","hint":"浏览器合成节奏，只用于练习共同起点和事件对齐；它不是 AI 分轨。","hint_en":"A browser-synthesized grid for practising shared starts and event alignment; it is not an AI stem."}
```

If a stem cannot work alone, record the limit: use the original mix underneath, separate again, regenerate locally or record a replacement. Do not claim every stem set reconstructs the original losslessly. See the [stem acceptance sheet](../../stem-acceptance-sheet/).

## Step 3: import and align in the DAW

Set sample rate and bit depth before importing the original mix and stems. Check downbeat offset, tempo, tempo map, key, file start and tail. Do not quantise every note immediately. When displayed tempo conflicts with the performance, rely on measurement and complete listening.

Arrange stems from a shared start. Hear the rhythm section first, then add harmony and melody. For picture work, place picture or the cue sheet first and move musical events rather than repeatedly stretching whole audio. Recheck transients and tails after every stretch, cut or time change. See the [DAW import checklist](../../daw-import-checklist/).

## Step 4: edit and repair locally

Write each problem as “timestamp + stem + symptom + permitted change.” For example: “bass and kick collide at 00:42; adjust only 00:40–00:46; do not touch vocals.” Duplicate the version and change one main variable at a time.

Local artefacts may need crossfades, mute, tuning or regeneration; structural problems may need moved sections or new arrangement. Do not hide generation defects under plug-ins. Replay the problem and ten seconds on either side, then hear the whole piece to ensure the chorus, ending and space survive. See [local edit and repair planning](../../local-edit-repair-plan/) and [MIDI post-editing](../../midi-post-editing/).

## Step 5: mix and master

Check gain staging before balance. AI stems often arrive with different loudness and compression states; do not make every track loud. Establish lead vocal, rhythm section and harmony first, then address frequency conflict, dynamics, space and width.

Use [mixing AI stems](../../mixing-ai-stems/) for the order: solo checks → combined listening → gain → balance → dynamics → space → master. Keep pre-processing copies and A/B comparisons. Check mono, phone speakers and ordinary headphones. A limiter is not a structural repair tool.

```cost-calculator
{"title":"项目成本估算","title_en":"Project cost estimate","description":"用交付工时、候选数和返工率估算一次项目；金额与积分分开，不含税。","description_en":"Estimate one project from delivery hours, candidates and rework. Cash and credits stay separate; tax is excluded.","duration":2,"candidates":3,"reworkRate":25,"unitPrice":0.5,"creditsPerUnit":10,"subscription":20,"hardware":0,"maintenance":0,"months":1}
```

## Step 6: deliver, archive and retain an exit

Confirm the client specification before export: duration, sample rate, bit depth, channels, naming, loudness, true peak, stems and session media. Open every actual file; do not rely on session playback. The package includes mixes, instrumental versions, required stems, session, cue sheet, provenance and rights records.

```rights-check
{"title":"交付前权利检查","title_en":"Pre-delivery rights check","description":"逐项选择是、否或未知，并填写证据；未知和没有证据都不能放行。","description_en":"Choose yes, no or unknown and record evidence. Unknown or missing evidence cannot clear delivery."}
```

Record which stages used AI, what people changed, input sources, model and version, account and terms check date. If migration matters, test the package on another computer or independent player. Tools may change; the session should not be locked in. See [delivery QC](../../delivery-qc/) and [archive formats](../../archive-formats/).

## Capstone: a deliverable AI song session

Complete a 30–90-second song with:

1. At least two candidates and scoring records.
2. A stem acceptance sheet with limitations.
3. A DAW session that reopens cleanly.
4. A stereo mix, instrumental and required stems.
5. Brief, prompts, provenance, rights and change log.

Pass when another computer opens the session, stems share a start, selected and revised versions trace to each other, vocals and main parts remain intelligible on three playback setups, and rights questions are explicit. Only then does AI audio become a professional production workflow.
:::
