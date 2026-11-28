---
id: "delivery-qc"
site: "ai"
cat: "H"
title: "交付前检查"
title_en: "Delivery QC"
summary: "以接收方确认的规格检查实际文件，记录分轨、响度和完整性限制。"
summary_en: "Check actual files against the agreed specification and document stem, loudness and integrity limitations."
level: "core"
tags: ["交付", "质检", "真峰值", "响度"]
tags_en: ["delivery", "QC", "true peak", "loudness"]
alias: ["交付检查", "交付质检", "delivery QC"]
order: 170
links: ["[[glossary:true-peak]]", "[[glossary:lufs]]", "[[glossary:stems]]"]
instances: ["groove-000006 | 用于练习共同起点、时长与文件命名检查", "groove-000007 | 用于比较交付版本与原始候选的差异", "mutopia-000622 | 作为第三方既有作品与 AI 输出分别归档的参照"]
sources: ["https://www.ableton.com/en/manual/managing-files-and-sets/", "https://tech.ebu.ch/publications/r128", "https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/"]
updated: "2026-11-28"
---

::: zh
## 客户说“可以发了”，不等于已经验收

常见的交付失败不是音乐不好听，而是制作人听了工程版本，客户却收到缺失分轨、截断尾音、错名或不合约定的响度。最后一次播放不能替代逐项检查。先冻结规格、版本和接收人，再检查实际文件；任何修改都产生新版本，不覆盖旧记录。

质量门按返工代价排序：先查文件缺失、用途和权利；再查时长、起点与版本；最后核验响度、真峰值和可听问题。每项记通过、失败、不适用或待确认，并附证据。“待确认”不是通过。客户接受限制时记录范围和日期。技术通过不等于法律清权。

```image
{"src":"assets/images/producer-daw-path.svg","alt":"制作人从候选和分轨进入 DAW，经过对齐、编辑、混音和交付，每步保留可回退版本，交付前回到实际文件与声音核验。","alt_en":"A producer moves from candidates and stems into a DAW for alignment, editing, mixing and delivery, retaining reversible versions and returning to actual-file and sound checks before handoff.","caption":"自绘示意图：交付 QC 把对齐、编辑和混音的检查落到实际文件，并保留可回退版本。","caption_en":"Original diagram: delivery QC carries alignment, editing and mixing checks into the actual files while retaining reversible versions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 先冻结一张验收卡

不要把“高清 WAV”“正常响度”当作规格。验收卡写明项目版本、用途、接收人、格式、采样率、位深、声道、起点、时长、尾音、响度口径、真峰值上限、分轨、工程、命名、来源与披露要求及截止日期。没有客户或平台依据的数值标为待确认，不自行补默认值。参见[响度目标](../loudness-targets-ai/)和[交付清单](../delivery-manifest-template/)。

## 完整 QC 表：逐项留证据

下表是虚构项目的执行示例，不是通用规格。表中“通过”只表示该技术条件已核验。

| 类别 | 检查项 | 通过与证据 | 失败处理 |
|---|---|---|---|
| 文件 | 格式与可打开性 | 约定格式；独立播放器和 DAW 均可解码 | 重导；禁用文件不得冒充成品 |
| 文件 | 采样率与位深 | 文件头实测符合；24-bit 与 32-bit float 分开记录 | 从正确源头重导，不靠升采样掩盖 |
| 文件 | 声道与布局 | 单声道、立体声或多声道顺序与约定一致 | 检查路由后重导 |
| 时间 | 起点与时间码 | 零点、前置滚、BWF 时间戳或画面标记可对应 | 统一起点，附偏移说明并重测 |
| 时间 | 时长与尾音 | 达到约定精度；无意外开头静音或结尾截断 | 修正选区或自动化，不用淡出掩盖 |
| 声音 | 完整试听 | 全曲听完并记时间戳；无爆音、click、失真或异常伪影 | 修源头，重导整版复测 |
| 声音 | 响度 | 按指定口径记录整合响度及测量范围 | 调整重测；短 cue 不套整曲目标 |
| 声音 | 真峰值 | 最大 dBTP 低于约定上限并留所需余量 | 处理超限，不能只看样本峰值 |
| 声音 | 播放兼容 | 客户设备、耳机与单声道折叠无不可接受损失 | 调整相位或宽度并记录 |
| 分轨 | 齐全与命名 | 清单对应；鼓、贝斯、和声、主奏、人声、效果齐全 | 补齐或取得书面删减确认 |
| 分轨 | 对齐与可编辑性 | 共同起点、长度、采样率一致；Solo 可听 | 重新对齐，注明分离残留限制 |
| 工程 | 工程与依赖 | 可打开；采样、MIDI、插件和版本需求有清单 | 收集媒体或冻结音频，不隐藏缺项 |
| 版本 | 选中版与修订链 | 文件名、工程、参考混音和日志指向同一版 | 重建对应关系，撤回含混版本 |
| 来源 | 输入与生成记录 | 工具、模型、日期、提示、参数及人工编辑可追溯 | 补记录，单列无法确认的材料 |
| 披露 | AI 与署名说明 | 按合同、平台和客户要求披露，署名位置确认 | 改说明与元数据，未确认不放行 |
| 权利 | 许可与授权证据 | 记录证据、范围、期限、地区、媒介及未决事项 | 暂停用途，交负责人或法律顾问 |
| 验收 | 客户确认 | 指定人员确认版本、规格、限制和接收方式 | 沉默或播放成功不等于确认 |
| 归档 | 包完整性与保留 | 清单、校验值、QC、批准记录和工程可恢复 | 补包，在新位置恢复测试 |

## 文件、时长与声音怎样测

文件轮不能只看扩展名。用文件属性或 ffprobe 读取实际编码、采样率、位深、声道和时长，再解码播放。44.1 kHz 与 48 kHz 服务不同工作流，96 kHz 不会自动改善音质；升采样不能恢复丢失信息。24-bit 整数与 32-bit float 用途不同，不写成同一种“高清”。多声道要确认布局，不只确认数量。

时间轮从约定的首个样本或时间码开始。比较工程选区、文件显示时长和客户画面，不把三位小数显示值当作逐样本精度。检查意外空白、切点的乐句位置、混响和延迟尾。循环素材另测循环点、接缝和重复播放；影视、广告或游戏版本分别验收，不能由主版推断所有 cutdown。

声音轮先完整听，再量。注明测量对象是整曲、指定段落还是 gated programme，避免混淆静音段和计量模式。LUFS 是响度描述，dBTP 是真峰值上限，不能互换；样本峰值不超过零，也不保证重建波形不超限。EBU R128 与 ITU-R BS.1770 提供计量依据，目标仍由用途和接收方决定。流媒体、广播、影视和现场要求不同，不能套用一个平台数字。修改后重新导出、重新测量，不复用旧报告。

## 分轨、工程、命名和版本

分轨不是越多越好，而是让对方能完成约定的修改。检查共同起点、长度、采样率、位深、声道布局、淡入淡出、干湿处理和总线效果归属。把分轨在零点静音对齐后相加，与参考混音做电平匹配比较。分离分轨可能串音、残留或改变动态，非线性母线处理后也可能无法精确重建。记录差异和推荐增益，不承诺无损还原。详见[分轨验收表](../stem-acceptance-sheet/)。

工程轮要区分“附工程”和“只附音频”。在新位置打开工程，检查外部采样、失效链接、采样率、插件版本、授权状态和缺失媒体。不能交付的专有插件可附冻结音频，但要说明哪些部分不能再编辑。MIDI、音频和工程不能互相替代：有 MIDI 不等于有原始录音，有音频分轨也不等于有完整工程。

命名采用项目、曲名或 cue、版本、用途、分轨、采样率、位深、声道的固定顺序，例如 `northstar_cueA_v03_stereo_mix_48k24.wav`。避免空格、`final_final` 和含糊的“新版”。版本号补零，选中版、客户修改版和替代版可追踪。日志写明改动、原因、影响文件和批准人。客户反馈只落到新版本，不覆盖已批准文件。

## 来源、披露与权利是另一道门

来源记录回答声音从哪里来：客户输入、采样包、录音、参考音频、模型版本、日期、导出设置和人工编辑。披露回答谁需要知道 AI 参与：客户、发行方、平台或听众。署名回答如何标注贡献者。三者不能互相替代，来源凭证也不自动证明所有权或授权。

```rights-check
{"title":"交付前来源与权利核验","title_en":"Delivery provenance and rights check","description":"逐项核对输入、声音、采样、词曲、商用范围、地区、媒介、期限、署名、披露与证据；未知项不能放行，技术通过不等于法律清权。","description_en":"Check inputs, voices, samples, composition and recording scope, commercial use, territory, media, term, credit, disclosure and evidence. Unknown items block release; technical acceptance is not legal clearance."}
```

把证据关联到具体版本：许可正文及版本、购买或订阅记录、声音同意、客户授权、合同附件、条款核验日期和未决问题。只描述实际取得的权利，不保证“拥有全部版权”或“绝不侵权”。公开可下载不等于允许商用或再分发；客户提供素材也不等于有权授权。不确定时缩小用途、暂停发行或请当地法律顾问审查。技术 QC 可以全部通过，权利门仍须独立决定。延伸阅读：[署名与披露](../attribution-and-disclosure/)、[授权 AI 输出](../licensing-ai-output/)、[来源凭证与 C2PA](../provenance-c2pa/)。

## 客户验收与交付目录

发出前把包复制到没有原工程依赖的新位置，按清单打开、播放和测量，再让指定接收人确认版本、规格、分轨范围、限制、披露材料和修订入口。重要项目保留书面确认；口头确认补记日期和人员。验收后锁住批准版，保留未压缩母版和可恢复工程，不以聊天里的压缩试听作为唯一母版。

下面是一套可改的目录；`approved` 放客户确认版本，内部工作版本另存。校验值用于发现传输损坏，不证明音乐质量或权利。

```
project_delivery/
  01_mixes/
  02_stems/
  03_project/
  04_docs/
    specification.txt
    file-list.csv
    qc-report.pdf
    change-log.txt
    provenance.txt
    rights-evidence/
    client-approval.txt
  SHA256SUMS.txt
```

## 四个失败案例

| 现象 | 真正原因 | 处理 |
|---|---|---|
| 客户听到断尾，制作人正常 | 选区短于自动化尾音 | 修正工程范围，重导并比较尾部 |
| 分轨相加比参考响 | 参考过母线，分轨未含相同处理 | 电平匹配后记录差异，不强行逐样本对齐 |
| 文件名 v05，参考却是 v04 | 版本链断裂 | 停止发送，重建选中版与批准记录 |
| 指标通过，采样许可未知 | 技术验收被误当清权 | 暂停用途，补证据或换素材 |

## 练习：做一次可复核的交付

选一个 30–90 秒项目，先写验收卡，再做至少三条候选并选一条编辑。交付立体声混音、器乐版、四条以上分轨和说明；工程仅在可安全提供时附上。故意保留一次截断尾音、错命名或漏人声分轨，记录发现、修复和重测。把包移到新位置，让另一人仅凭清单回答：版本是什么、哪些可编辑、哪些限制已知。

通过标准：文件可解码；时长、采样率、位深、声道和起点有实测；响度与真峰值有口径和数值；分轨对齐且差异已说明；工程依赖不隐藏；版本、来源、披露和客户确认可追溯；权利未知项阻断。保存 QC 表、失败记录、清单、校验值和验收回复。下面的浏览器节奏只用于练习共同起点计数，不是交付文件或测量证据。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q q q q q q q q q","bpm":120,"label":"共同起点计数练习","label_en":"Common-origin counting exercise","hint":"浏览器合成节奏，只用于练习共同起点与事件对齐；它不是模型输出或 QC 证据。","hint_en":"A browser-synthesized grid for practising a common origin and event alignment; it is not model output or QC evidence."}
```

<div data-instances></div>
:::

::: en
## “Ready to send” is not acceptance

The most common delivery failure is not bad music. It is hearing one version in the session while the client receives a missing stem, a cut tail, mismatched names or loudness that differs from the agreement. A final playback cannot replace itemised checks. Freeze the specification, version and recipient, then inspect the actual files. Every change creates a new version; never overwrite the previous record.

Order quality gates by rework cost. Missing files and unresolved purpose or rights block the whole package and come first. Timing, origin and version errors multiply during editing or replacement. Loudness, true peak and audible problems follow. Record pass, fail, not applicable or pending for every item, with evidence. Pending is not a pass. If the client accepts a limitation, record its scope and date. Technical acceptance is not legal clearance.

```image
{"src":"assets/images/producer-daw-path.svg","alt":"制作人从候选和分轨进入 DAW，经过对齐、编辑、混音和交付，每步保留可回退版本，交付前回到实际文件与声音核验。","alt_en":"A producer moves from candidates and stems into a DAW for alignment, editing, mixing and delivery, retaining reversible versions and returning to actual-file and sound checks before handoff.","caption":"自绘示意图：交付 QC 把对齐、编辑和混音的检查落到实际文件，并保留可回退版本。","caption_en":"Original diagram: delivery QC carries alignment, editing and mixing checks into the actual files while retaining reversible versions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Freeze an acceptance card

“High-resolution WAV” and “normal loudness” are not specifications. The card should identify the project and version, purpose, recipient, format, sample rate, bit depth, channels, origin, duration, tail, loudness method, true-peak ceiling, stem list, project scope, naming, provenance and disclosure requirements, and deadline. Mark a value pending when no client or platform basis exists; do not invent an industry default. See [loudness targets](../loudness-targets-ai/) and the [delivery manifest](../delivery-manifest-template/).

## The complete QC table

This is a fictional execution example, not a universal specification. A pass below means only that the stated technical condition was verified.

| Area | Check | Pass and evidence | Failure action |
|---|---|---|---|
| Files | Format and decoding | Agreed format; opens in an independent player and DAW | Re-export; never label a disabled file final |
| Files | Sample rate and bit depth | Header measurements match; 24-bit integer and 32-bit float stay distinct | Re-export from the right source; upsampling is not a remedy |
| Files | Channels and layout | Mono, stereo or multichannel order and placement match | Repair routing and re-export; check L/R and surrounds |
| Timing | Origin and timecode | Zero, pre-roll, BWF timestamp or picture reference can be aligned | Unify origin, document offset and retest |
| Timing | Duration and tail | Meets agreed precision; no accidental opening silence or cut ending | Fix selection or automation; do not hide it with a fade |
| Sound | Full audition | Whole file heard; timestamped issues; no clicks, distortion or abnormal artefacts | Repair the source, export the whole version and retest |
| Sound | Loudness | Integrated value and measurement range recorded with the agreed method | Adjust and remeasure; do not apply an album target to a short cue |
| Sound | True peak | Maximum dBTP recorded and below the agreed ceiling | Treat the excess; sample peak alone is insufficient |
| Sound | Playback compatibility | No unacceptable loss on client devices, headphones or mono fold-down | Revise phase or width and log the change |
| Stems | Completeness and names | Every listed part matches; drums, bass, harmony, lead, vocals and effects accounted for | Supply missing parts or obtain written client approval for omissions |
| Stems | Alignment and editability | Common origin, length and rate; useful solo checks; origin disclosed | Realign; disclose bleed and separation limitations |
| Project | Session and dependencies | Reopens; samples, MIDI, plug-ins and version needs listed | Collect media or deliver frozen audio with limits stated |
| Version | Selection and revision chain | Names, session, reference mix and log identify the same version | Rebuild the mapping; withdraw ambiguous files |
| Provenance | Input and generation record | Tool, model, date, prompt, settings and human edits traceable | Complete records; isolate unverifiable material |
| Disclosure | AI and credit notes | Contract, platform and client requirements met; credit placement confirmed | Revise notes and metadata; pending blocks release |
| Rights | Permission evidence | Scope, term, territory, media, evidence and unresolved points recorded | Suspend the affected use; escalate to the responsible reviewer |
| Acceptance | Client approval | Named person confirms version, specification, limits and receipt method | Silence or successful playback is not approval |
| Archive | Integrity and retention | Manifest, checksums, QC, approval and session are recoverable | Complete the package and test restoration elsewhere |

## How to check files, timing and sound

Do not trust an extension in a file browser. Read actual codec, sample rate, bit depth, channels and duration with file properties or a tool such as ffprobe, then decode and play the file. A 44.1 kHz and a 48 kHz workflow serve different needs; 96 kHz does not automatically improve sound. Upsampling 44.1 kHz to 96 kHz cannot restore lost information. Twenty-four-bit integer and thirty-two-bit float have different uses and should not share one vague “HD” label. For multichannel files, verify layout as well as channel count.

Start timing at the agreed first sample or timecode. Compare the session selection, displayed file duration and client picture; a three-decimal display is not sample-accurate evidence. Check accidental opening silence, cut points against musical phrasing, and complete reverb or delay tails. Test loops, seams and repeated playback separately for looping material. Accept film, advertising and game versions independently; one master does not prove every cutdown.

Listen all the way through before measuring. State whether the measurement covers the whole piece, a specified section or a gated programme so silence and metering modes are not mixed. LUFS describes loudness; dBTP sets a true-peak ceiling. They are not interchangeable, and sample peaks at or below zero do not guarantee that reconstructed waveforms stay below the limit. EBU R128 and ITU-R BS.1770 provide measurement methods, while the actual target comes from the use and recipient. Streaming, broadcast, picture and live requirements differ; one platform number is not every client's answer. After changing loudness, export and measure again rather than reusing an old report.

## Stems, sessions, names and versions

More stems are not automatically better. They must support the agreed edits. Check common origin, equal length, rate, depth, stereo or mono layout, fades, dry or wet processing, and which bus effects are included. Align stems silently at zero and compare their level-matched sum with the reference mix. Separated stems may contain bleed, residue or changed dynamics, and nonlinear bus processing can prevent exact reconstruction. Document differences and suggested gain offsets instead of promising a lossless null.

Distinguish “session included” from “audio only.” Open the project in a new location and check external samples, broken links, project rate, plug-in versions, licences and missing media. If a proprietary plug-in cannot be delivered, frozen audio is a valid fallback only when the lost editability is stated. MIDI, audio and sessions are not substitutes: MIDI does not imply an original recording, and audio stems do not imply a complete session.

Use a fixed name order such as project, cue, version, purpose, stem, rate and depth: `northstar_cueA_v03_stereo_mix_48k24.wav`. Use agreed characters and avoid spaces, `final_final` and vague “new” labels. Zero-pad versions. Keep the selected, client-revised and alternate versions traceable. The change log should state what changed, why, which files are affected and who approved it. Apply feedback to a new version, never directly over an approved file.

## Provenance, disclosure and rights are separate gates

Provenance answers where the sound came from: client input, sample pack, recording, reference audio, model and version, generation date, export settings and human editing. Disclosure answers who must know that AI participated: the client, distributor, platform or audience. Credit answers how contributors are identified. They overlap but do not replace one another. A provenance credential records process; it does not automatically establish ownership or permission.

```rights-check
{"title":"交付前来源与权利核验","title_en":"Delivery provenance and rights check","description":"逐项核对输入、声音、采样、词曲、商用范围、地区、媒介、期限、署名、披露与证据；未知项不能放行，技术通过不等于法律清权。","description_en":"Check inputs, voices, samples, composition and recording scope, commercial use, territory, media, term, credit, disclosure and evidence. Unknown items block release; technical acceptance is not legal clearance."}
```

Link every piece of evidence to a specific file version: licence text and version, purchase or subscription record, voice consent, client authorisation, contract schedule, terms-check date and unresolved issues. Describe only rights actually obtained; do not promise blanket copyright ownership or non-infringement. Public download does not imply commercial use or redistribution permission, and client-supplied material does not prove the client can license it. When uncertain, narrow the use, suspend the affected release or consult local counsel. Every technical row can pass while the rights gate remains undecided. Continue with [attribution and disclosure](../attribution-and-disclosure/), [licensing AI output](../licensing-ai-output/) and [provenance credentials and C2PA](../provenance-c2pa/).

## Client acceptance and delivery folders

Copy the package to a new location without the original dependencies, then open, play and measure each item against the manifest. Ask the named recipient to confirm the version, specification, stem scope, known limits, disclosure materials and route for later revisions. Retain written confirmation for important projects; add the date and participant after a verbal approval. Lock the approved version after acceptance while retaining an uncompressed master and recoverable session. A compressed chat attachment must not become the only master.

The folder below is a template. Keep client-approved files in `approved` and internal work elsewhere. Checksums help detect transfer damage; they prove neither musical quality nor rights.

```
project_delivery/
  01_mixes/
  02_stems/
  03_project/
  04_docs/
    specification.txt
    file-list.csv
    qc-report.pdf
    change-log.txt
    provenance.txt
    rights-evidence/
    client-approval.txt
  SHA256SUMS.txt
```

## Four failure cases

| Symptom | Actual cause | Response |
|---|---|---|
| Client hears a cut tail; producer does not | Export selection ends before the automation tail | Correct the session range, re-export and compare the ending |
| Stem sum is louder than the reference | Reference passed through the bus; stems did not | Level-match and document the difference; do not force sample alignment |
| File says v05; reference mix is v04 | Broken version chain | Stop sending, then rebuild selection and approval records |
| Every metric passes, but a sample licence is unknown | Technical acceptance was mistaken for clearance | Suspend the use, obtain evidence or replace the material |

## Exercise: make a reviewable delivery

Choose a 30–90-second project, write the acceptance card, make at least three candidates and select one for editing. Deliver a stereo mix, instrumental, at least four stems and notes; include a session only when it can be shared safely. Preserve one deliberate failure, such as a cut tail, wrong name or omitted vocal stem, and record how it was found, repaired and retested. Move the package to a new location and ask someone else to use only the manifest: What version is this, what remains editable, and which limitations are known?

Pass when every file decodes; duration, rate, depth, channels and origin have measured records; loudness and true peak have a method and values; stems align and differences are explained; project dependencies are not hidden; version, provenance, disclosure and client approval are traceable; and unknown rights explicitly block release. Keep the QC table, failure record, manifest, checksums and acceptance reply. The browser rhythm below practises counting events from a common origin. It is not a delivery file or evidence for any measurement.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q q q q q q q q q","bpm":120,"label":"共同起点计数练习","label_en":"Common-origin counting exercise","hint":"浏览器合成节奏，只用于练习共同起点与事件对齐；它不是模型输出或 QC 证据。","hint_en":"A browser-synthesized grid for practising a common origin and event alignment; it is not model output or QC evidence."}
```

<div data-instances></div>
:::
