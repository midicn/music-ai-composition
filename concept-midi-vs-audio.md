---
id: "concept-midi-vs-audio"
site: "ai"
cat: "C"
title: "MIDI 与音频的差别"
title_en: "MIDI versus Audio"
summary: "差别不在听感，而在能改什么：按修改粒度选表示方式。"
summary_en: "The difference is not how it sounds but what you can edit; choose the representation by the granularity of change."
level: "core"
tags: ["MIDI", "音频", "可控性", "表示方式", "工作流"]
tags_en: ["MIDI", "audio", "control", "representation", "workflow"]
alias: ["MIDI 与音频", "符号与音频", "midi vs audio", "事件与波形"]
order: 324
links: []
instances: []
sources:
  - https://www.midi.org/specifications/midi-1-0-detailed-specification/
  - https://www.ableton.com/en/manual/editing-midi/
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
updated: "2026-11-29"
tool_verified: "2026-11-29"
example_mode: "references"
example_basis: "本页依据 MIDI 规范、宿主编辑手册与中间件文档解释两种表示方式的控制面差异，判别靠可核查的编辑测试与导出检查；固定曲目试听不能证明哪种表示更适合某项任务。"
---

::: zh
很多时候人们问哪种音质更好，真正的问题却是改不改得动。同一段旋律，MIDI 里改一个音符只需动一个事件，音频里改同一个音要处理时间轴、相位与接缝。本页讲的差别不是听感排名，而是可修改的原子单位：先判断任务需要改什么，再决定把作品放在哪种表示里。判别靠编辑测试与导出检查，不靠曲目试听。

## 问题与需求：同一个改一个音为什么难

需求往往写成一句话：再把这个音改短一点。落到文件上却有完全不同的成本。若交付物是事件序列，改一个音的时值可以只动一个起点和长度；若交付物是波形，同样的改动要在时间轴上剪接，处理相位、串音与房间残响，还可能影响前后素材。本页要回答的是：任务落到哪种表示上，修改才不会变成重做？把这个问题写清楚，才能避免在交付前才发现拿到的文件无法完成约定的修改。

## 前提与学习目标

前提是你见过音符事件列表与音频波形，知道一个宿主工程可以同时包含 MIDI 轨和音频轨，并且能导出两种文件做对照。学完本页你应能说出 MIDI 与音频各自存的是什么；能解释为什么 MIDI 转成音频容易、反过来只能近似；能用三个问题判断某项任务该以哪种表示为主；能设计一个十分钟内可完成的编辑测试来验证判断。这里不比较哪条曲目更好听，因为那条证据回答不了表示方式的问题。

## 定义与为什么重要：可修改的原子单位不同

MIDI 存的是事件指令：音符开关、音高、力度、控制器编号与值，以及它们的时间位置；它不存声音本身。音频存的是按时间排列的采样值，声音已经渲染完成。差别的核心是可修改的原子单位：前者的单位是事件，后者的单位是采样点。为什么重要：修改成本、可交付格式和验证方法都由这个单位决定。要求逐音修改时，只有事件级表示能把改动限制在一个音符上；要求保留一次真实演奏的细微语气时，只有采样级表示能把那些细节存下来。

## 机制：事件与采样各丢失什么

MIDI 的原子是事件，改一个音高或力度不会牵动邻居，因为每个事件独立寻址；但 MIDI 不含音色，最终声音由音源决定，同一个文件换音源就换听感。音频的原子是采样点，局部改动要落在时间轴上，剪接、变调或去噪都会改到邻近采样，带来相位和残响问题；但音频把音色、空间与演奏细节都固定在波形里。转换方向也不对称：MIDI 到音频是确定性的渲染，音频到 MIDI 是音高与起始点的估计，会把力度、微时序和音色信息丢掉。因此 MIDI 可以无损地保留编辑意图，音频更适合作为交付形态；两者不是同一种东西的两种质量档次。

## 约束：表示方式决定的交付边界

| 任务要求 | 更合适的表示 | 依据 |
|---|---|---|
| 逐音改音高、时值、力度 | MIDI 事件 | 改动局限在单个事件，不牵动邻音 |
| 改音色、空间或真实录音质感 | 音频 | 这些属性已渲染进波形 |
| 给乐手的可演奏谱面 | MIDI 加记谱 | 谱面需要事件级信息 |
| 可交互触发、随时静音与回退 | 预渲染音频加宿主逻辑 | 运行时要确定性响应 |
| 归档可复现的制作过程 | 两种都留 | 事件保留意图，音频保留结果 |

约束还体现在权利与来源上：表示方式改变不清除权利限制，音频素材的来源与许可要单独核对。宿主编辑与记谱操作可参照[编辑 MIDI](../midi-post-editing/)与[MIDI 协议与格式](../reference-midi-protocols/)。

## 与相邻概念的边界与常见误解

边界要划清三处。分轨是音频的组织方式，不等于事件级可编辑；[文件格式与分轨](../file-formats-and-stems/)讲的是交付容器，本页讲的是内容表示。[MIDI 生成工具](../midi-generation-tools/)讨论怎么得到事件序列，本页讨论什么时候必须以事件序列工作。音源与采样器把事件变成声音，属于渲染环节，不是表示方式本身。

常见误解有四类。一是把 MIDI 当成音质差的音频：它根本不是音频，而是触发声音的指令集，音质由音源决定。二是以为音频转 MIDI 可逆：转换只是估计音高与起始点，力度、微时序和音色都会丢失。三是以为有分轨就等于可编辑：分轨只是把波形分开，改一个音仍要动采样。四是以为 MIDI 不需要混音：MIDI 本身无声，渲染成音频后仍需平衡与空间处理，见[DAW 导入检查](../daw-import-checklist/)的验收项。

## 图示：按任务找表示

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","width":1200,"height":720,"credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","loading":"lazy"}
```

图中的四段流程不预设你必须以哪种表示开始，而是先定位任务：要改事件就回到 MIDI 层，要改音色与空间就进入音频层，两者都要就并行保留。权利核验贯穿全程，表示方式的选择不替你完成来源与用途的核对。图是自绘示意，不推荐任何具体工具，也不以某条曲目作为证据。

## 可执行步骤与可核查判据

1. 写清要改什么：把修改请求拆成音高、时值、力度、音色、空间或整体结构。判据是每项都能指明改动的原子单位。
2. 三问定主表示：要不要单独改一个事件；要不要改渲染后的音色与空间；要不要运行时确定性触发。判据是三问各有是或否，不用好听来回答。
3. 选择工作层：需要事件级改动就以 MIDI 为主，需要采样级质感就以音频为主，两者都要就保留事件源加渲染成品。判据是交付清单里写清主文件与附文件。
4. 做十分钟编辑测试：在两种文件上各完成一次约定的小修改。判据是改动范围不超出目标，且不产生相位或接缝问题。
5. 检查导出：确认宿主能打开、参数能保留、音源或效果链有记录。判据是换一台机器复现同一结果。
6. 记录表示决定：写清主表示、转换方向、丢失了什么、权利核对结果。判据是换一位同事按记录能继续修改。

## 具体案例与失败排查

一条三十秒广告曲要先给乐手写谱，再交付成片，最后剪出十五秒版本。工作顺序是：以 MIDI 事件为源，改音高与落点时只动事件；渲染成音频后做平衡与空间；剪版在音频上做切点，并把切点时间写回事件工程，保证谱面与成片一致。交付时同时提供事件工程、分轨音频与成品立体声，附上音源与效果链记录。若只交一条成品音频，写谱和剪版两项都会返工。

| 症状 | 常见原因 | 排查与修正 |
|---|---|---|
| 改一个音牵动全曲 | 在波形上做事件级修改，或分轨仍含串音 | 回到 MIDI 源改事件，再重新渲染 |
| 同一 MIDI 在别人机器上听起来不同 | 音源或效果链没记录 | 附音源版本与效果链，或交付渲染成品 |
| 音频转 MIDI 后力度平了 | 把估计结果当成原始事件 | 标明转换为近似，关键力度回到事件源编辑 |
| 有分轨却仍改不动 | 把分轨当成事件级可编辑 | 在导出清单里要求 MIDI 或工程文件 |
| 剪版后谱面对不上 | 切点只改了音频，没写回事件工程 | 切点时间同步写回，保留可回退版本 |

选 MIDI 还是音频，结论会影响后面每一步。若选了 MIDI 这条表示，接着要解决的是"数据正确但听起来平"的问题：[SoundFont 音色选择](../tool-soundfont-timbre/)把 MIDI 接到可核查的音色目录，[MIDI 交付检查](../midi-delivery-checklist/)则核对时值、调性与控制器。两页分别处理音色与数据，不与本页的表示选择重复。

## 练习与验收标准

拿一小段同时含 MIDI 与音频的工程，写清三项修改请求并判断各自的主表示，然后在两种文件上各做一次十分钟编辑测试，最后交付决定记录与导出检查表。验收标准是：三项请求都标明了原子单位；三问各有是或否，没有用好听作答；主文件与附文件写进交付清单；编辑测试改动范围不越界且无相位或接缝问题；导出在另一台机器上复现；记录写明转换方向与丢失的信息；权利核对结果单列；全程没有用曲目试听代替编辑测试。做到这些，表示方式的选择才有可核查的依据。
:::

::: en
People often ask which sounds better when the real question is whether it can be changed. In a MIDI sequence, shortening one note means editing one event; in audio, the same change means working on the timeline with phase, seams and room tails. This page is not a sound-quality ranking but an account of the editable atom: decide what needs changing first, then choose the representation. The judgment rests on editing tests and export checks, not on track audition.

## The problem: why changing one note is hard

A request often arrives as one sentence: make that note a little shorter. On disk the cost differs completely. If the deliverable is a sequence of events, changing one duration touches a start point and a length; if it is a waveform, the same change requires cutting the timeline, managing phase, bleed and room tails, and possibly disturbing neighbouring material. The question this page answers is which representation makes a change a change rather than a rebuild. Written down early, it prevents the discovery at delivery that the supplied file cannot support the agreed edits.

## Prerequisites and learning goals

You should have seen a note-event list and an audio waveform, know that one session can hold both MIDI and audio tracks, and be able to export both for comparison. By the end you should state what MIDI and audio each store; explain why MIDI to audio is deterministic while the reverse is an approximation; use three questions to decide the primary representation for a task; and design a ten-minute editing test that verifies the decision. No track is judged here, because audition cannot answer a representation question.

## Definition and why it matters: different editable atoms

MIDI stores event instructions: note on and off, pitch, velocity, controller numbers and values, and their time positions; it does not store sound. Audio stores samples ordered in time, with the sound already rendered. The core difference is the editable atom: events in one case, samples in the other. This matters because modification cost, deliverable formats and verification methods all follow from that atom. When every note must be edited individually, only an event-level representation confines a change to one note; when a real performance's subtle phrasing must survive, only a sample-level representation retains those details.

## Mechanism: what events and samples each lose

The MIDI atom is an event, so changing a pitch or velocity does not disturb neighbours because each event is individually addressable; but MIDI carries no timbre, so the sound changes with the sound source. The audio atom is a sample, so a local edit lands on the timeline; cutting, pitching or denoising touches neighbouring samples and introduces phase and tail problems, yet audio fixes timbre, space and performance detail into the waveform. Conversion is asymmetric: MIDI to audio is a deterministic render, while audio to MIDI estimates pitches and onsets and discards velocity, microtiming and timbre. MIDI therefore preserves editing intent without loss, while audio is better as a delivery form. They are not quality grades of the same thing.

## Constraints: the delivery boundaries a representation sets

| Task requirement | Better representation | Basis |
|---|---|---|
| Change pitch, timing or velocity note by note | MIDI events | The change stays inside one event |
| Change timbre, space or a real recording's character | Audio | Those properties are rendered into the waveform |
| A playable score for a musician | MIDI plus notation | A score needs event-level information |
| Interactive triggering with mute and rollback | Pre-rendered audio plus host logic | Runtime requires deterministic response |
| Archive a reproducible production process | Keep both | Events keep intent, audio keeps the result |

The constraints also touch rights and provenance: changing representation does not remove rights restrictions, and the source and licence of audio material need separate checks. Host editing and notation operations can be compared in [MIDI post-editing](../midi-post-editing/) and [MIDI protocols and formats](../reference-midi-protocols/).

## Boundary with adjacent concepts and common misconceptions

Draw three boundaries. Stems are a way of organising audio, not event-level editability; [file formats and stems](../file-formats-and-stems/) covers delivery containers, while this page covers content representation. [MIDI generation tools](../midi-generation-tools/) discuss how to obtain a sequence; this page discusses when a sequence must be the working format. Sound sources and samplers turn events into sound, which is a rendering stage, not a representation.

Four misconceptions recur. First, MIDI is low-quality audio: it is not audio at all but instructions that trigger sound, and quality comes from the source. Second, audio to MIDI is reversible: the conversion only estimates pitch and onsets, losing velocity, microtiming and timbre. Third, stems mean editable: stems only separate waveforms, and changing one note still means editing samples. Fourth, MIDI needs no mixing: MIDI is silent until rendered, and the render still needs balance and space, as covered by the [DAW import checklist](../daw-import-checklist/).

## Diagram: find the representation by the task

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","width":1200,"height":720,"credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","loading":"lazy"}
```

The four workflow stages in the figure do not dictate where you start; they locate the task. Event changes return you to the MIDI layer, timbre and space changes move you to the audio layer, and when both apply you keep both in parallel. Rights checks run through the whole path, and choosing a representation does not complete the provenance and use checks. The figure is an original illustration, recommends no specific tool, and uses no track as evidence.

## Actionable steps and verifiable criteria

1. Write down what must change: split the request into pitch, timing, velocity, timbre, space or overall structure. Pass when each item names its atomic unit.
2. Ask three questions to set the primary representation: must one event change alone; must rendered timbre and space change; must runtime triggering be deterministic. Pass when each has a yes or no answer, not a judgment about pleasantness.
3. Choose the working layer: events first for event-level changes, audio first for sample-level character, both when both are needed. Pass when the delivery list names the master file and the companion files.
4. Run a ten-minute editing test: make the agreed small change in both files. Pass when the change stays within its target and creates no phase or seam problem.
5. Check the export: confirm the host opens it, parameters survive, and the source and effect chain are recorded. Pass when another machine reproduces the same result.
6. Record the representation decision: primary form, conversion direction, what was lost and the rights result. Pass when a colleague can continue editing from the record.

## Concrete case and troubleshooting

A thirty-second ad cue first needs a score for a musician, then a finished track, then a fifteen-second cut. The work order is: keep MIDI events as the source and change pitches and hit points only as events; render to audio for balance and space; make the cut points in audio and write their times back into the event session so the score and the track agree. Deliver the event session, stem audio and stereo master together, with the sound-source and effect-chain record. Shipping only one stereo file makes both the score and the cut return as rework.

| Symptom | Likely cause | Check and fix |
|---|---|---|
| One note edit disturbs the whole piece | Event-level change made on a waveform, or bleed inside a stem | Return to the MIDI source, edit the event and re-render |
| The same MIDI sounds different on another machine | Sound source or effect chain not recorded | Attach source versions and the chain, or deliver the rendered track |
| Velocity flattened after audio to MIDI | The estimate was treated as original events | Mark the conversion as approximate and re-edit key velocities at the source |
| Stems still cannot be edited | Stems mistaken for event-level material | Require MIDI or a session in the export list |
| Score diverges after the cut | Cut points changed only in audio, not in the event session | Write cut times back and keep a reversible version |

Choosing MIDI or audio sets the direction for every later step. If you choose MIDI, the next problem is data that is correct but sounds flat: [choosing timbre with SoundFonts](../tool-soundfont-timbre/) connects MIDI to a checkable instrument catalogue, and the [MIDI delivery checklist](../midi-delivery-checklist/) checks timing, key and controllers. Each handles timbre or data separately rather than repeating this page's representation choice.

## Exercise and acceptance criteria

Take a short session containing both MIDI and audio, write three edit requests and decide the primary representation for each, then run a ten-minute editing test in both files and submit the decision record and an export checklist. Pass when each request names its atomic unit; each of the three questions has a yes or no answer without an appeal to pleasantness; the master and companion files are in the delivery list; the edits stay in range with no phase or seam problem; the export reproduces on another machine; the record states the conversion direction and what was lost; the rights result is listed separately; and no track audition replaced the editing test. Then the choice of representation has a checkable basis.
:::
