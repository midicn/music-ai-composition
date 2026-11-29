---
id: "reference-midi-protocols"
site: "ai"
cat: "C"
title: "MIDI 协议与格式对照"
title_en: "MIDI Protocols and Formats"
summary: "对照 MIDI 文件、实时协议与符号交换格式的判据、适用与不适用场景。"
summary_en: "Compare MIDI files, real-time protocols and symbolic exchange formats by criteria, fit and failure modes."
level: "core"
tags: ["MIDI", "协议", "格式", "可编辑", "符号交换"]
tags_en: ["MIDI", "protocol", "format", "editability", "symbolic exchange"]
alias: ["MIDI 格式对照", "MIDI 协议", "MIDI protocols formats"]
order: 321
links: []
instances: []
example_mode: "references"
example_basis: "本页依据 MIDI 1.0 规范文本、DAW 编辑流程与符号库文档横向对照各类格式，不用曲目试听或浏览器合成作为协议能力的证据；易变实现按核验日记录。"
sources:
  - https://www.midi.org/specifications/midi-1-0-detailed-specification/
  - https://www.music21.org/music21docs/
  - https://www.ableton.com/en/manual/editing-midi/
updated: "2026-11-29"
tool_verified: "2026-11-29"
---

::: zh
## 需求或问题

同样叫 MIDI，交付出去的效果可能完全不同：有的文件换台机器就打不开，有的能播放却改不了音符，有的能改音符却没有演奏记号。问题不在音质，而在把文件、实时协议、工程数据和符号数据混为一谈。本页把这四类放进同一张对照表，明确每一类的判据、适用与不适用场景。编辑流程可接[MIDI 后期编辑](../midi-post-editing/)。

## 前提与学习目标

本页面向要把音符、控制器或节奏数据交给他人继续编辑的人。前提是你已能打开一份 MIDI 或工程文件、能看懂事件列表、并能在另一台机器复核。读完应能按用途选格式，写出承载内容、可改性、时序、迁移与语义的判据，并说清为什么浏览器里合成的节奏不能当作协议能力的证据。

## 约束与证据边界

本页只讲可核查的规范与流程，不宣称任何入口当前具备某种功能，也不给永久价格。协议定义以 MIDI 1.0 规范文本为准，符号数据以所用符号库文档为准，编辑流程以宿主手册为准。浏览器实时合成的节奏只是事件网格示意，不是模型输出，也不能证明某入口支持某种协议。易变实现按核验日记录，过期重新核对。涉及输出权利时另看[AI 输出与版权](../copyright-of-ai-output/)。

## 对照维度与判据

先固定维度，再填判据。每一行都应落到一次打开、一次修改或一次解析，不能填的写 unknown 并指定补证据的人。

| 维度 | 判据 | 可核查的证据 |
|---|---|---|
| 承载内容 | 音符、控制器、节奏还是记谱信息 | 打开文件逐项查看事件 |
| 可改性 | 能否单独改一个音符或控制器 | 在 DAW 里实际改一次 |
| 时序 | 起点、时值与节拍网格是否对齐 | 导入后的网格核对 |
| 迁移 | 换宿主或换机器后是否仍可编辑 | 另一台机器打开结果 |
| 语义 | 是否保留演奏记号与结构 | 符号库解析结果 |

再按形态对照适用与不适用场景：

| 形态 | 适用 | 不适用 |
|---|---|---|
| 标准 MIDI 文件 | 跨宿主交换音符与控制器事件 | 需要保留排版与演奏记号 |
| 实时 MIDI 1.0 协议 | 演出中控制硬件或软件 | 需要长期保存的完整编曲 |
| DAW 工程内 MIDI | 逐音符编辑与自动化 | 只收音符数据的轻量收件方 |
| 符号交换格式 | 记谱、分析与结构标注 | 需要精确控制器连续变化 |

## 图示：事件网格与可编辑性

```image
{"src":"assets/images/rhythm-control.svg","alt":"节奏控制从四拍网格、重音层级、事件微时序和力度人性化四方面展开，按照先对齐、再重音、再微调、最后轻度人性化的顺序处理。","alt_en":"Rhythm control uses a four-beat grid, accent hierarchy, event microtiming and humanized velocity, in that order from alignment and accents to fine adjustment and light humanization.","caption":"自绘示意图：先建立稳定的网格与律动，微偏移数值只作示意，最终必须靠听感确认。","caption_en":"Original diagram: establish a stable grid and groove first; illustrative timing offsets must be confirmed by listening.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

配图强调先有稳定网格再谈微时序；偏移数值只作示意，最终靠听感与事件核对确认。

## 可执行步骤

第一步，写下用途、收件方、要传什么数据与验收方式，对方确认后再导出。第二步，按用途选形态：交换事件用标准 MIDI 文件，演出控制用实时协议，继续编辑用工程，记谱分析用符号格式。第三步，统一时序，记录节拍、起点与网格，导出后在另一台机器核对。第四步，实际改一个音符或一条控制器，确认可改性而不是只看能否播放。第五步，把音色、样本、许可与版本写进交付说明，因为 MIDI 本身不携带声音。第六步，让对方按判据逐项验收，任何一项不通过就回到对应步骤重做。更多编排做法见[编排控制](../arrangement-control/)。

## 具体案例

一段节奏素材先在浏览器合成里试听，网格整齐但没有可编辑的事件；导出为标准 MIDI 文件后，每个音符的起点、时值与力度都能单独修改；再导入 DAW 工程加入自动化，换一台机器打开仍可编辑。若对方要的是带演奏记号的谱面，则改走符号交换格式，而不是把 MIDI 文件当成记谱成品。这个案例说明：先问对方要事件、要声音还是要谱面，再决定用哪种格式。

## 失败案例与排查

文件能播放却改不了音符，说明拿到的是音频而非事件，回到导出设置找 MIDI 或工程格式。导入后节拍错位，先核对节拍网格与起点，不要直接在事件上手动补偿。控制器连续变化丢失，检查目标格式是否只传音符，必要时分两条数据交付。换机器后音色不同，说明 MIDI 不携带声音，需要连同样本或工程一起交付。把浏览器合成节奏当作模型输出，会得出错误的能力结论，回到可核查的证据。凡影响交付的空白都记为 unknown，并指定补证据的人。

## 练习与验收标准

选一段简短节奏，分别导出为标准 MIDI 文件、DAW 工程与符号交换格式，在另一台机器打开并逐项对照承载内容、可改性、时序、迁移与语义。只改一个变量，例如把量化网格从一种改为另一种，记录事件起点的变化。验收标准是能单独改一个音符、能说清每种格式承载什么、迁移后仍可编辑、并写出不适用情形。最后写一段说明，讲清哪种格式在需求变化时只需改事件、哪种必须重做整段数据。

::: en
## The brief and the problem

The same word MIDI can describe very different deliverables: one file fails to open on another machine, another plays but cannot be edited note by note, and a third carries no performance marks. The problem is not sound quality but treating files, real-time protocols, session data and symbolic data as one thing. This page places the four classes in one comparison table with criteria, fit and unfit cases for each. For the editing workflow, continue with [MIDI post-editing](../midi-post-editing/).

## Prerequisites and learning goals

This page is for anyone handing notes, controllers or rhythm data to someone who will keep editing it. You should already be able to open a MIDI or session file, read an event list and verify on a second machine. Afterwards you should be able to pick a format by purpose, write criteria for content, editability, timing, migration and semantics, and explain why browser-synthesised rhythm is not evidence of protocol capability.

## Constraints and evidence boundary

This page covers only checkable specifications and process. It claims no current product capability and fixes no permanent price. Protocol definitions follow the MIDI 1.0 detailed specification, symbolic data follows the documentation of the symbolic library you use, and editing follows the host manual. Browser-synthesised rhythm is only an event-grid illustration, not model output, and proves no product supports a given protocol. Volatile implementation facts are dated to the verification day and rechecked when stale. For output rights, see [copyright of AI output](../copyright-of-ai-output/).

## Comparison dimensions and criteria

Fix the dimensions first, then fill in the criteria. Every row should land on an open, an edit or a parse; anything you cannot fill stays unknown with a named owner for evidence.

| Dimension | Criterion | Checkable evidence |
|---|---|---|
| Content | Notes, controllers, rhythm or notation carried | Open the file and inspect events one by one |
| Editability | Whether one note or controller can be changed alone | One real edit made in a DAW |
| Timing | Start, duration and grid alignment | Grid check after import |
| Migration | Whether editing survives a host or machine change | Open result on a second machine |
| Semantics | Whether performance marks and structure survive | Symbolic library parse result |

Then compare forms by fit and unfit cases:

| Form | Fits | Does not fit |
|---|---|---|
| Standard MIDI file | Exchanging note and controller events across hosts | Cases needing layout and performance marks |
| Real-time MIDI 1.0 protocol | Controlling hardware or software in a performance | Long-term storage of a complete arrangement |
| MIDI inside a DAW session | Note-by-note editing and automation | A lightweight recipient wanting note data only |
| Symbolic exchange format | Notation, analysis and structural marking | Precise continuous controller change |

## Diagram: event grid and editability

```image
{"src":"assets/images/rhythm-control.svg","alt":"节奏控制从四拍网格、重音层级、事件微时序和力度人性化四方面展开，按照先对齐、再重音、再微调、最后轻度人性化的顺序处理。","alt_en":"Rhythm control uses a four-beat grid, accent hierarchy, event microtiming and humanized velocity, in that order from alignment and accents to fine adjustment and light humanization.","caption":"自绘示意图：先建立稳定的网格与律动，微偏移数值只作示意，最终必须靠听感确认。","caption_en":"Original diagram: establish a stable grid and groove first; illustrative timing offsets must be confirmed by listening.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The diagram stresses a stable grid before microtiming; the offset values are illustrative and must be confirmed by listening and event inspection.

## Executable steps

Step one, write purpose, recipient, data to carry and acceptance method, and get confirmation before exporting. Step two, pick a form by purpose: a standard MIDI file for event exchange, a real-time protocol for performance control, a session for continued editing, and a symbolic format for notation and analysis. Step three, align timing, record tempo, start point and grid, then check on a second machine after export. Step four, actually change one note or one controller to confirm editability rather than mere playback. Step five, write timbres, samples, licences and versions into the delivery note, because MIDI carries no sound by itself. Step six, have the recipient check each criterion; any failure returns to the matching step. See [arrangement control](../arrangement-control/) for further arranging practice.

## Concrete case

A rhythm idea was first heard in a browser synth with a tidy grid but no editable events; exported as a standard MIDI file, each note's start, duration and velocity could be changed individually; imported into a DAW session with automation added, it stayed editable on another machine. When the recipient wanted a score with performance marks, the route changed to a symbolic exchange format instead of treating the MIDI file as a finished score. The point is to ask whether the other side needs events, sound or notation before choosing a format.

## Failure cases and troubleshooting

A file that plays but cannot be edited means audio was delivered instead of events; return to export settings and look for MIDI or session formats. Grid misalignment after import calls for a check of tempo grid and start point before any manual event compensation. Lost continuous controller change means the target format carries notes only; deliver two data streams if needed. Different timbres on another machine show that MIDI carries no sound, so ship the sample or session along with it. Treating browser-synthesised rhythm as model output yields a false capability claim; return to checkable evidence. Any blank that affects delivery stays unknown with an owner assigned.

## Exercise and acceptance criteria

Choose a short rhythm and export it as a standard MIDI file, a DAW session and a symbolic exchange format, then open each on a second machine and compare content, editability, timing, migration and semantics one by one. Change only one variable, for example the quantise grid, and record how note starts shift. Acceptance means one note can be edited alone, each format's content can be explained, editing survives migration and unfit cases are written down. Finish with a short note stating which format needs only an event change when the brief changes and which requires redoing the whole dataset.

:::
