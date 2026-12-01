---
id: "learn/midi-arrangement"
site: "ai"
cat: "A"
title: "MIDI 编曲路径"
title_en: "MIDI Arrangement Path"
summary: "从编曲意图到 MIDI 候选、声部节奏与音色，交付可改可演奏的工程。"
summary_en: "Turn an arrangement brief into editable MIDI candidates, voices, groove and sound choices, then deliver a playable session."
level: "core"
tags: ["学习路径", "MIDI", "编曲", "和声", "DAW"]
tags_en: ["learning path", "MIDI", "arrangement", "harmony", "DAW"]
alias: ["MIDI 编曲学习路径", "MIDI 编排", "符号编曲", "midi arrangement path"]
order: 328
links: []
instances: []
sources:
  - https://www.midi.org/specifications/midi-1-0-detailed-specification/
  - https://www.music21.org/music21docs/
  - https://www.ableton.com/en/manual/editing-midi/
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
example_mode: "references"
example_basis: "本页依据 MIDI 规范、音乐分析工具与宿主编辑手册梳理可核查的编曲工作流，以事件编辑、音色映射与导出检查为验证手段，不把某条 MIDI 的试听当成方法有效性的证据。"
updated: "2026-12-01"
---

::: zh
## 符号与音频两条路的分工

编曲可以把结果存成 MIDI 事件，也可以存成音频波形。MIDI 记录音高、起止、力度与控制器，改动的最小单位是一个音符事件；音频记录采样，改动的最小单位是一条时间轴上的波形。前者适合反复改结构、和声、声部与速度，后者适合交给不再编辑的听感成品。两条路不是高低之分，而是按交付后还要改什么来选择。

本路径面向会一点 DAW、想把 AI 生成的 MIDI 整理成可演奏、可修改编曲的创作者。建议每次 60–90 分钟，结课时交出一条 16 小节、含四个声部、带音色与导出清单的短编曲。先读[符号与音频的差别](../../concept-midi-vs-audio/)建立修改粒度的判断，再用[MIDI 协议与格式](../../reference-midi-protocols/)核对事件与文件能否被目标宿主接受。

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 写清编曲意图

先把意图写成可核对的 brief：用途与投放、总时长与小节数、速度与拍号、调性与调式、段落顺序与能量曲线、声部数量与音域、哪些部分必须手工修改、交付格式与验收人。冻结之后再去生成，否则每次候选都按新标准评判，无法判断改动来自哪里。

意图里还要写明不交给 AI 的部分：要求真人演奏的细微呼吸、指定硬件的音色、必须逐帧对齐的画面事件，都从 MIDI 路线里划出去。段落如何进入与过渡，参考[段落结构控制](../../structure-control/)；把意图转成可执行控制项的思路，见[编曲控制](../../arrangement-control/)。

## 生成 MIDI 候选

用[MIDI 生成模型](../../model-midi-ai/)或[Magenta](../../model-magenta/)这类工具，围绕冻结的 brief 生成三到五条候选，再用[生成变体](../../generation-variants/)的方法小步改动同一个变量。原始候选只读保存，不直接在上面改：记录模型名称、版本、随机种子、参数、时间与文件哈希，让每条候选都能解释。

候选只是草稿。按结构、和声、节奏与可编辑性比较，不凭一次试听定胜负。先看段落是否齐全、事件能否被宿主识别、声部是否分离；商用前核对模型条款，条款未知的候选不进入交付目录。

## 和声与声部

先定和弦进行，再定各声部的走向与音域，最后才补细节。逐项检查低音与和弦是否一致、声部是否交叉或越界、平行五八度、和弦音缺失、主旋律是否被内声部盖住。生成的和声常听起来顺，却不适合演奏或无法在指定音域内完成，因此必须同时看钢琴卷帘与总谱并实际播放。

处理顺序是由骨架到装饰：先用[和声控制](../../harmony-control/)定功能与色彩，用[和弦锁定](../../chord-lock/)固定不可改的落点，再用[旋律控制](../../melody-control/)校正主线的轮廓与呼吸。一处和声改动要连带检查所有声部，不能只改一个轨。

## 节奏与律动

先建立稳定网格与重音层级，再考虑微时序与力度人性化。顺序是先对齐、再重音、再微调、最后轻度人性化；数值只作示意，最终靠听感确认。速度、拍号与 swing 在导入之前就要定死，否则后面每条轨都要重做对齐。

节奏控制的方法见[节奏控制](../../rhythm-control/)；对生成事件做定量整理见[生成结果的量化](../../quantization-of-generated-parts/)；如果听到整体越走越快或越慢，按[速度漂移修复](../../tempo-drift-fix/)处理而不是逐音符挪动。不要把所有事件量化到网格，那样会抹掉律动。

## 在 DAW 里修

导入先做检查：速度映射、轨道命名、通道与程序号、控制器事件、起始偏移，逐项确认后再编辑，步骤见[DAW 导入检查单](../../daw-import-checklist/)。修改时保留原始轨与工作轨两份，每次改动留下可回退版本。

常规修整走[MIDI 后期编辑](../../midi-post-editing/)：拆分、删除、量化局部、修正力度与控制器。遇到明显伪影按[修复伪影](../../fixing-artifacts/)处理，需要小范围重做时走[局部重绘与编辑](../../inpainting-and-editing/)；把不满意翻译成可执行修改，用[局部返修单](../../local-edit-repair-plan/)写清位置、现状、目标与验收，避免整段重新生成。

## 选音色

每个 MIDI 轨都要落到具体音色。用[SF 音色库](https://sf.midicn.com/)按乐器类别、音域、许可与文件大小筛选，记录音色标识、版本与是否允许再分发；用[曲库](https://lib.midicn.com/)找同编制的参考 MIDI，比较配器密度与声部厚度，但只借鉴写法，不照搬内容。音色的商业许可与模型条款分开核对，任一未知都不能放行。

换音色后重听音域边界、力度映射、程序切换与延迟：同一个事件在不同音色上可能变成破音或丢失。配器决策可参照[配器辅助模型](../../model-orchestration-ai/)给出的候选，但它给的是建议，落点仍需按本段能量曲线人工确认。

## 导出与交付

按用途导出三套文件：可播放的音频成品、可继续编辑的 MIDI 与工程、供归档的无损文件与清单。MIDI 写清格式类型、速度、拍号与轨名；音频写清采样率、位深与响度目标；清单写清模型、版本、参数、音色许可与改动记录。命名统一到曲目、版本与日期，客户只拿到获准交付的文件。

交付后的小修改按[续写与接续](../../extending-and-continuing/)做增量版本，不覆盖已交付文件。完整的导出、命名、复听与归档流程见[MIDI 编曲交付](../../project-midi-arrangement/)。

## 验收

验收按硬项逐条过，不按平均分：工程能在干净的宿主打开；每条轨的事件数与声部安排和意图一致；段落接缝的尾音、情绪与音色连续；MIDI 能映射到选定音色并正常发声；模型与音色的许可状态清楚；导出文件的格式、命名与清单齐全。任一项不过，退回对应步骤而不是在母带上补救。

再用[符号与音频的差别](../../concept-midi-vs-audio/)复核修改粒度是否选对，用[MIDI 协议与格式](../../reference-midi-protocols/)复核目标宿主能否正确解析事件与控制器。判定靠可重复打开的工程与导出检查，不靠一次试听的印象。

## 结课项目

做一条 16 小节、四个声部、含两段对比的短编曲。先冻结 brief，再生成三到五条 MIDI 候选，选定一条后各做一次和声修改、一次节奏调整与一次音色替换；每一步保留原始版本与修改理由。交出 MIDI、音频成品、工程文件、清单与改动记录。

通过在另一台机器或干净宿主中重新打开工程来验收：事件可编辑、音色可复现、段落接缝无断裂、清单能追溯到模型与参数、许可状态明确。做到这些，AI 才从随机出谱变成可维护的编曲工作流。
:::

::: en
## Dividing the symbolic and audio routes

An arrangement can be stored as MIDI events or as an audio waveform. MIDI records pitch, onset, duration, velocity and controllers, and the smallest unit of change is one note event. Audio records samples, and the smallest unit of change is a stretch of waveform on a timeline. The first route suits repeated changes to structure, harmony, voices and tempo; the second suits a finished listening copy that nobody will edit. Neither is better: choose by what still needs to change after delivery.

This path is for creators who know a little DAW work and want to turn AI-generated MIDI into a playable, editable arrangement. Plan 60–90 minutes per session and finish with a sixteen-bar piece in four voices, with sounds and an export manifest. Start with [MIDI versus audio](../../concept-midi-vs-audio/) to judge edit granularity, then use [MIDI protocols and formats](../../reference-midi-protocols/) to confirm that events and files will load in the target host.

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Write the arrangement intent

Write the intent as a checkable brief: purpose and placement, total length and bar count, tempo and time signature, key and mode, section order and energy curve, voice count and ranges, which parts must be edited by hand, delivery formats and the reviewer. Freeze it before generating. Otherwise every candidate is judged by a new standard and no change can be traced to its cause.

The brief must also mark what stays outside AI: subtle human phrasing, a specified hardware sound, and picture events that must lock to the frame all leave the MIDI route. For how sections enter and transition, see [structure control](../../structure-control/); for turning intent into executable controls, see [arrangement control](../../arrangement-control/).

## Generate MIDI candidates

Use a [MIDI generation model](../../model-midi-ai/) or a tool such as [Magenta](../../model-magenta/) to produce three to five candidates around the frozen brief, then use [generation variants](../../generation-variants/) to change one variable at a time. Keep raw candidates read-only: record model name, version, seed, settings, time and file hash so every candidate can be explained.

A candidate is a draft. Compare by structure, harmony, rhythm and editability rather than deciding on one listen. Check that sections are complete, events load in the host and voices stay separate. Clear the model terms before commercial use, and keep candidates with unknown terms out of the delivery folder.

## Harmony and voices

Fix the chord progression first, then voice leading and ranges, and only then the detail. Check that the bass agrees with the chord, that voices do not cross or leave their range, that parallel fifths and octaves are avoided, that chord tones are present, and that the lead is not buried. Generated harmony often sounds smooth but is unplayable or outside the required range, so inspect the piano roll and score together and play it back.

Work from skeleton to decoration: set function and colour with [harmony control](../../harmony-control/), pin the immovable landing points with [chord lock](../../chord-lock/), then correct the lead's contour and breath with [melody control](../../melody-control/). One harmonic change requires checking every voice, not just one track.

## Rhythm and groove

Build a stable grid and accent hierarchy first, then microtiming and velocity humanization. The order is align, accent, fine-tune, then light humanization; numbers are illustrative and must be confirmed by listening. Settle tempo, time signature and swing before import, or every track will need re-alignment later.

For the method see [rhythm control](../../rhythm-control/); for quantitative cleanup of generated events see [quantization of generated parts](../../quantization-of-generated-parts/). If the piece speeds up or drags, follow [tempo drift repair](../../tempo-drift-fix/) instead of nudging notes one by one. Do not quantize everything, because that erases the groove.

## Fix it in the DAW

Check on import: tempo map, track names, channels and program numbers, controller events and start offsets. Confirm each item before editing, following the [DAW import checklist](../../daw-import-checklist/). Keep an original track and a working track, and leave a reversible version after every change.

Routine work goes through [MIDI post-editing](../../midi-post-editing/): splitting, deleting, local quantization, and fixing velocity and controllers. Handle obvious faults with [fixing artifacts](../../fixing-artifacts/); for a small local redo use [inpainting and editing](../../inpainting-and-editing/). Turn dissatisfaction into an actionable note with the [local edit and repair plan](../../local-edit-repair-plan/) stating location, current state, target and acceptance, instead of regenerating the whole passage.

## Choose sounds

Every MIDI track must land on a concrete sound. Use the [SF sound library](https://sf.midicn.com/) to filter by instrument family, range, licence and file size, and record the sound ID, version and whether redistribution is allowed. Use the [MIDI library](https://lib.midicn.com/) to find reference MIDI in the same instrumentation and compare density and thickness, borrowing the writing style but not the content. Check sound licences separately from model terms; any unknown item blocks release.

After changing sounds, re-listen for range limits, velocity mapping, program changes and latency: the same event can clip or disappear on a different sound. Orchestration suggestions from [orchestration assistant models](../../model-orchestration-ai/) are candidates only, and the final placement must follow the energy curve of the section.

## Export and delivery

Export three sets by purpose: a playable audio master, editable MIDI and session files, and lossless files with a manifest for archiving. State the MIDI format type, tempo, time signature and track names; for audio state sample rate, bit depth and loudness target; in the manifest record model, version, settings, sound licences and changes. Use one naming scheme for title, version and date, and give the client only the cleared files.

Handle later small changes as incremental versions under [extending and continuing](../../extending-and-continuing/) rather than overwriting a delivered file. The full export, naming, review and archive flow is in [MIDI arrangement delivery](../../project-midi-arrangement/).

## Acceptance

Check hard items one by one, not by an average score: the session opens in a clean host; event counts and voice layout match the brief; tails, mood and timbre stay continuous at section seams; MIDI maps to the chosen sounds and plays; model and sound licences are clear; export formats, names and manifest are complete. Anything that fails goes back to its own step instead of being masked at the master.

Recheck edit granularity with [MIDI versus audio](../../concept-midi-vs-audio/) and event and controller parsing with [MIDI protocols and formats](../../reference-midi-protocols/). Judge by a session that reopens repeatably and by export checks, not by the impression of a single listen.

## Capstone project

Write a sixteen-bar piece in four voices with two contrasting sections. Freeze the brief, generate three to five MIDI candidates, pick one, then make one harmonic change, one rhythm adjustment and one sound replacement, keeping the original version and a reason for each change. Deliver the MIDI, audio master, session, manifest and change log.

Accept it by reopening the session on another machine or in a clean host: events remain editable, sounds reproduce, section seams hold, the manifest traces back to models and settings, and licence status is explicit. At that point AI has moved from random score generation to a maintainable arrangement workflow.
:::
