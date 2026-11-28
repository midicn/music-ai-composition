---
id: "learn/song-demo"
site: "ai"
cat: "B"
title: "零基础 AI 歌曲 Demo"
title_en: "Your First AI Song Demo"
summary: "从需求、提示、生成、筛选到编辑交付，完成一首可复查的歌曲 Demo。"
summary_en: "Build a reviewable song demo from brief and prompt through generation, selection, editing and delivery."
level: "core"
tags: ["学习路径", "零基础", "歌曲", "Demo"]
tags_en: ["learning path", "beginner", "song", "demo"]
alias: ["AI 歌曲学习路径", "零基础做歌", "first AI song"]
order: 1
links: ["[[glossary:daw]]", "[[glossary:stems]]", "[[glossary:tempo]]"]
instances: ["groove-000006 | 用于练习节奏方向与候选筛选", "groove-000007 | 用于比较微时序和律动差异", "mutopia-000622 | 作为旋律与结构参照，不冒充模型输出"]
sources: ["https://help.suno.com/en/", "https://stability.ai/guides/stable-audio-3-prompt-guide", "https://facebookresearch.github.io/audiocraft/api_docs/audiocraft/models/musicgen.html"]
updated: "2026-11-28"
---

::: zh
## 这条路径教你什么

目标不是“按一次按钮得到一首歌”，而是完成一条可复查的链路：把需求写清，搭建提示，生成多个候选，盲听筛选，修正结构与歌词，最后导出 Demo 并留下来源记录。你不需要先学完整乐理或混音；遇到术语时从链接进入对应文章，再回到这里继续。

建议每次学习 45–60 分钟，至少留出两次生成与修改时间。最终成果是一首 30–90 秒歌曲 Demo、一份 Brief、两条以上候选记录、一张评分表和一份权利与版本清单。

```image
{"src":"assets/images/song-demo-path.svg","alt":"从需求、提示、生成、筛选到编辑和交付的六步学习路径，每一步都有产出物和验收点。","alt_en":"A six-step learning path from brief and prompt through generation, selection, editing and delivery, with a checkable output at every step.","caption":"自绘示意图：每一轮只改一个变量，先确认能用、能改、权利清楚。","caption_en":"Original diagram: change one variable at a time and confirm usability, editability and rights first.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 开始前：准备最小环境

准备一个能导出音频的 AI 音乐账号、一个能播放和简单剪辑音频的 DAW 或编辑器、一副耳机，以及一个项目文件夹。账号套餐、模型、下载额度和商用条件必须按当天页面核对；本文不指定唯一工具，也不承诺某个套餐永久可用。

项目文件夹建立 `brief`、`prompts`、`candidates`、`selected`、`exports`、`rights` 六个目录。文件名写日期、版本和用途，例如 `20261128_A01_verse-demo.wav`。不要覆盖旧候选，否则无法判断修改来自提示、模型还是导出。

## 第一步：把需求写成 Brief

先写用途、听众、时长、段落、人声语言、配器方向、必须避免的内容和交付格式。不要写“好听、高级、有感情”作为唯一要求；把它们拆成可听项，例如“主歌克制、副歌打开、尾音干净”。

练习：用 10 分钟写一份不超过 300 字的 Brief，再让另一人只读 Brief，指出三个仍然模糊的地方。完整方法见[项目需求单](../../music-brief-template/)。

**产出与验收：**Brief 中至少有一个明确时长、一个结构、一个排除项和一种交付文件；未知项标为“待确认”。

## 第二步：搭建第一条提示

提示由用途、曲风、配器、速度、结构、人声、制作质感和排除项组成。方括号是变量标记，不是模型通用语法；专用字段、负向条件和种子支持都要按实际界面确认。

用下面的构建器生成第一版提示，再根据模型字段手动粘贴。构建器只在本地组合文本，不会调用模型，也不会保存你的输入。

```prompt-builder
{"title":"歌曲 Demo 提示词构建器","title_en":"Song demo prompt builder","description":"先填用途和结构，再补声音方向；生成后替换所有方括号内容。","description_en":"Start with purpose and structure, then add sonic direction. Replace every bracketed value before use."}
```

如果结果不对，先分层排查：是输入字段不存在、描述太抽象，还是模型没有服从。详细方法见[提示词结构](../../prompt-anatomy/)与[提示模板](../../prompt-templates/)。

**产出与验收：**保留一条完整提示、模型显示名、日期和可见参数；能指出哪些字段是模型原生支持，哪些只是文字描述。

## 第三步：生成候选，不追求一次完美

同一提示至少生成两组，标为 A/B；每组再保留一条失败结果。每次只改变一个变量，例如先固定歌词和结构，只比较曲风；第二轮只比较人声方向。

不要同时改速度、调性、配器和段落，否则无法归因。生成后先听开头、每个转段和结尾，再对照歌词检查错词、吞字、重复和意外段落。把问题写成“时间点 + 症状 + 下一步动作”，不要只写“不好听”。

**产出与验收：**至少两条可播放候选、对应提示和参数记录；每条候选都有一个保留理由和一个具体问题。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"候选节奏网格练习","label_en":"Candidate rhythm-grid exercise","hint":"浏览器合成节奏，只用于比较网格上的事件变化；它不是模型输出。","hint_en":"A browser-synthesized grid for comparing event changes; it is not model output."}
```

## 第四步：盲听、评分与选中

把候选匿名为 X/Y，对齐响度，随机顺序播放。先判断结构、歌词准确度、旋律记忆点、人声自然度和可修改性，再讨论音色。若只有一人评分，明确标注单人结果，不冒充盲听复核。

使用[生成结果评估量表](../../evaluation-rubric/)给四个维度分别打分。权利或文件打不开属于否决项，不能被“更好听”抵消。选中版本后保存评分表、时间点和修改单。

**产出与验收：**两条候选都有可定位理由；选中版本通过否决检查；每个低分都对应一个修改动作。

## 第五步：编辑、接回工程与复查

把选中版本导入 DAW，先检查首拍偏移、速度、调性、尾音和文件格式，再处理结构、歌词、接缝或局部伪影。若工具提供分轨或 MIDI，先实际下载并导入，不能把“有按钮”当成“可编辑”。

每次修改前复制版本，一次只改一个主要问题。修改后重听该时间点及前后十秒，再完整听一遍，确认没有破坏副歌、尾音或口播空间。操作清单见[DAW 导入检查](../../daw-import-checklist/)。

**产出与验收：**工程能重新打开且无缺失媒体；选中版与修改版可对应；最终 Demo 没有意外截断、爆音或明显结构断裂。

## 第六步：交付、披露与归档

导出客户或练习约定的格式，实际打开每个文件，核对时长、采样率、位深、声道和版本。交付包包含 Demo、Brief、提示、候选记录、评分、修改记录和权利清单。

记录 AI 参与了哪些环节、人工修改了什么、输入素材来源、账号与条款核验日。平台允许商用不等于输出必然受版权保护，也不替代歌词、声音和采样授权。详细检查见[交付前检查](../../delivery-qc/)与[AI 输出与版权](../../copyright-of-ai-output/)。

**产出与验收：**交付目录无临时文件；每个文件能追溯到一个版本；权利疑问被标记并升级，而不是写成“已清权”。

## 结课项目：30–90 秒歌曲 Demo

用下面四项完成结课作业：

1. 一份 Brief 与最终提示。
2. 至少两条候选和一条失败记录。
3. 一份盲听评分与修改单。
4. 一个可打开 Demo 和一份来源/权利清单。

通过标准：别人能根据你的记录理解“为什么选这版、改了什么、还能不能改、权利边界在哪里”。做到这一点，你完成的不只是一次生成，而是一套可重复的 AI 歌曲制作流程。
:::

::: en
## What this path teaches

The goal is not “press a button and receive a song.” It is to complete a reviewable chain: define the job, build a prompt, generate several candidates, blind-listen and select, repair structure and lyrics, then export a demo with provenance. You do not need a complete theory or mixing course first; follow term links when needed and return here.

Plan 45–60 minutes per session and at least two generation/revision cycles. The final outputs are a 30–90-second demo, a brief, records for at least two candidates, a score sheet and a rights/version inventory.

```image
{"src":"assets/images/song-demo-path.svg","alt":"从需求、提示、生成、筛选到编辑和交付的六步学习路径，每一步都有产出物和验收点。","alt_en":"A six-step learning path from brief and prompt through generation, selection, editing and delivery, with a checkable output at every step.","caption":"自绘示意图：每一轮只改一个变量，先确认能用、能改、权利清楚。","caption_en":"Original diagram: change one variable at a time and confirm usability, editability and rights first.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Before you start: the minimum setup

Prepare an AI music account that exports audio, a DAW or editor for playback and simple cuts, headphones and a project folder. Verify the current plan, model, download allocation and commercial terms on that day. This path names no mandatory tool and promises no permanent plan feature.

Create six folders: `brief`, `prompts`, `candidates`, `selected`, `exports` and `rights`. Name files with date, version and purpose, such as `20261128_A01_verse-demo.wav`. Never overwrite an earlier candidate, or you will lose the evidence needed to attribute a change.

## Step 1: turn the job into a brief

Write purpose, audience, duration, form, vocal language, instrumentation, exclusions and delivery format. “Good, premium, emotional” is not enough. Translate it into audible targets such as “restrained verse, open chorus, clean ending.”

Exercise: spend ten minutes on a brief under 300 words, then ask someone to name three remaining ambiguities. See the [project brief template](../../music-brief-template/) for the full method.

**Output and acceptance:** the brief contains at least one duration, one structure, one exclusion and one deliverable format. Unknowns are marked pending.

## Step 2: build the first prompt

A prompt combines purpose, genre, instrumentation, tempo, structure, vocals, production character and exclusions. Brackets mark variables; they are not universal model syntax. Dedicated fields, negative conditions and seed support depend on the actual interface.

Use the builder below to assemble a first version, then paste it into the model's real fields. The builder only combines text locally; it calls no model and saves no input.

```prompt-builder
{"title":"歌曲 Demo 提示词构建器","title_en":"Song demo prompt builder","description":"先填用途和结构，再补声音方向；生成后替换所有方括号内容。","description_en":"Start with purpose and structure, then add sonic direction. Replace every bracketed value before use."}
```

When the result misses, locate the layer first: missing field, abstract wording or model non-compliance. Continue with [prompt structure](../../prompt-anatomy/) and [prompt templates](../../prompt-templates/).

**Output and acceptance:** keep the complete prompt, displayed model name, date and visible settings. Identify native fields versus descriptive text.

## Step 3: generate candidates, not perfection

Generate at least two groups from one prompt and label them A/B. Keep one failure from each group. Change one variable at a time: fix lyric and structure while comparing genre, then compare vocal direction in the next round.

Do not change tempo, key, instrumentation and form together. Listen to the opening, every transition and the ending before checking the lyric for wrong words, swallowed syllables, repetition and accidental sections. Write “timestamp + symptom + next action,” not “sounds bad.”

**Output and acceptance:** at least two playable candidates with prompt/settings records; each has one reason to keep and one specific problem.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"候选节奏网格练习","label_en":"Candidate rhythm-grid exercise","hint":"浏览器合成节奏，只用于比较网格上的事件变化；它不是模型输出。","hint_en":"A browser-synthesized grid for comparing event changes; it is not model output."}
```

## Step 4: blind-listen, score and select

Anonymise candidates as X/Y, align loudness and randomise order. Judge structure, lyric accuracy, melodic recall, vocal naturalness and editability before timbre. If only one person scores, label it single-rater.

Use the [generation evaluation rubric](../../evaluation-rubric/) to score four dimensions separately. Rights or unreadable files are vetoes that a pleasing sound cannot offset. Save the sheet, timestamps and revision tickets.

**Output and acceptance:** both candidates have locatable reasons; the selection passes vetoes; every low score maps to an action.

## Step 5: edit, return to the session and recheck

Import the selection into a DAW. Check downbeat offset, tempo, key, tails and file format before repairing structure, lyrics, seams or local artefacts. If stems or MIDI are offered, download and import them; a visible button is not proof of editability.

Duplicate the version before each edit and change one main problem at a time. Replay the timestamp and ten seconds on either side, then hear the whole demo to ensure the chorus, ending or narration space survived. See the [DAW import checklist](../../daw-import-checklist/).

**Output and acceptance:** the session reopens without missing media; selected and revised versions map to each other; the final demo has no accidental truncation, click or obvious structural break.

## Step 6: deliver, disclose and archive

Export the agreed format and open every file. Check duration, sample rate, bit depth, channels and version. The package contains the demo, brief, prompts, candidate records, scores, revision log and rights inventory.

Record which stages used AI, what people changed, input sources, account and terms check date. Platform commercial permission does not guarantee statutory copyright or replace lyric, voice and sample clearance. See [delivery QC](../../delivery-qc/) and [copyright of AI output](../../copyright-of-ai-output/).

**Output and acceptance:** no temporary files in the delivery folder; every file traces to a version; rights questions are marked and escalated rather than declared cleared.

## Capstone: a 30–90-second song demo

Submit four things:

1. A brief and final prompt.
2. At least two candidates and one failure record.
3. A blind score sheet and revision tickets.
4. An openable demo and provenance/rights inventory.

Pass when someone else can understand why this version was selected, what changed, whether it remains editable and where the rights boundary lies. That is a repeatable AI song workflow, not just one generation.
:::
