---
id: "midi-delivery-checklist"
site: "ai"
cat: "C"
level: "core"
order: 210
tags: ["MIDI", "交付", "工作表"]
tags_en: ["MIDI", "delivery", "worksheet"]
alias: ["MIDI交付检查单", "MIDI delivery checklist", "MIDI 验收"]
title: "MIDI 交付检查单：让数据能被重新演奏"
title_en: "MIDI Delivery Checklist"
summary: "核对时值、调性、力度、控制器、命名与许可，让 MIDI 在别人的工程里照样成立。"
summary_en: "Check timing, key, velocity, controllers, naming and licence so MIDI still works in someone else's project."
instances: []
sources:
  - https://www.midi.org/specifications/midi-1-0-detailed-specification/
  - https://www.music21.org/music21docs/
  - https://www.ableton.com/en/manual/editing-midi/
updated: "2026-12-01"
example_mode: "references"
example_basis: "本页是可逐项核对的交付工作表，判据来自 MIDI 规范与官方手册，不以曲目试听或合成器示意代替数据层检查。"
---

::: zh
MIDI 不是声音，而是一份演奏指令。它能被重新配器、改速、换音源，前提是把数据本身写干净。这张清单按"打开文件就会出问题的项"往前排，适合在导出前逐条核对。

## 读者前提与学习目标

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"交付前一页说明，把意图、规格与许可写成对方能核对的表。","caption_en":"A one-page note before delivery turns intent, specs and licence into a checkable sheet.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

前提：手边有一份或一组生成的 MIDI 文件，能在任意 DAW 或记谱软件里打开。学完能独立做一次可复核的 MIDI 数据验收，并说明每个不合格项影响的是哪一个下游环节。

## 一、文件与结构

确认格式（.mid / MusicXML / 工程内片段）、轨道划分、每条轨的用途和时间起点。多轨文件要能一眼看出哪轨是主旋律、哪轨是伴奏；空白轨与未命名轨在交付前清掉。

## 二、时值与速度

核对速度标记、拍号、小节数、是否有隐藏的速度漂移，以及音符起止是否落在预期网格。生成结果常见的问题是前几小节对、后面逐渐错开，必须整段听或逐小节看，不要只看开头。

## 三、调性与音高

确认调号、临时记号与音符实际音高一致，转调段落有明确标记。把音符移调时别忘了同步改调号，否则谱面和数据会互相矛盾。

## 四、力度与演奏信息

检查力度分布是否只有几个固定值、有没有不自然的齐奏、踏板与控制器事件是否落在合理位置。力度全是 100 的 MIDI 能用但不好用，接受方一旦换音源就会听出机械感。

## 五、控制器与兼容性

核对 CC 编号、通道分配与 Program Change；删掉目标环境不认识的私有控制器。标准 MIDI 之外的内容要写进说明，不要假设对方用同一款软件。

## 六、命名、许可与说明

文件名与曲目表逐条对应，附一份简短说明：速度、调性、小节数、推荐音色类型、来源与许可。生成内容的可主张部分要写清人的改动，不要把平台输出直接当成权利证明。

## 七、失败排查

| 症状 | 先查什么 | 常见根因 |
|---|---|---|
| 换音源后节奏散 | 速度与节拍网格 | 隐藏速度事件或浮动起拍 |
| 谱面与声音不符 | 调号与临时记号 | 移调未同步调号 |
| 所有音一样响 | 力度与通道 | 生成时力度被压平 |
| 对方打不开 | 格式与私有控制器 | 用了工程专有片段 |
| 权利被质疑 | 来源与人的改动记录 | 无说明或只有平台输出 |

## 练习与验收标准

取同一段 MIDI 生成三个变体，按上面六组逐项核对并找出至少三处数据层问题（而非音色好听与否）；能说明每处问题会让下游哪一步失败，并给出修正后的文件与说明表，才算通过。
:::

::: en
MIDI is not sound; it is a performance instruction. It can be re-orchestrated, retimed and re-voiced only if the data itself is clean. This checklist puts the items that break on open first and suits a pass right before export.

## Who this is for and what you will learn

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"交付前一页说明，把意图、规格与许可写成对方能核对的表。","caption_en":"A one-page note before delivery turns intent, specs and licence into a checkable sheet.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

You have one or more generated MIDI files that open in any DAW or notation tool. By the end you can run one reviewable data acceptance pass and say which downstream step each failure would break.

## 1. File and structure

Confirm the format (.mid, MusicXML or a project clip), track layout, each track's role and the start time. In a multi-track file you should see at a glance which track is the lead and which are accompaniment; remove empty and unnamed tracks before delivery.

## 2. Timing and tempo

Check tempo marks, time signature, bar count, hidden tempo drift and whether note boundaries land on the intended grid. A common generation failure is that the first bars align and the rest slowly drift; check the whole span, not only the opening.

## 3. Key and pitch

Make sure the key signature and accidentals agree with the actual notes, and that modulations are marked. When transposing, update the key signature too, or the score and the data contradict each other.

## 4. Velocity and performance

Look for velocities collapsed to a few fixed values, unnaturally tight unisons and pedal or controller events in odd places. All-velocity-100 MIDI works but does not perform well; the mechanical feel shows as soon as the receiver changes sound source.

## 5. Controllers and compatibility

Verify CC numbers, channel assignment and Program Change; remove private controllers the target environment will not recognise. Anything beyond standard MIDI belongs in the notes, not in an assumption that everyone uses the same software.

## 6. Naming, licence and notes

Match every filename to the track sheet and attach a short note: tempo, key, bar count, recommended sound type, provenance and licence. State the human edits you can claim; do not present a raw platform output as proof of rights.

## 7. Failure triage

| Symptom | Check first | Typical cause |
|---|---|---|
| Rhythm falls apart after a sound swap | Tempo and grid | Hidden tempo events or floating downbeat |
| Score disagrees with sound | Key and accidentals | Transpose without key change |
| Every note is equally loud | Velocity and channels | Velocity flattened at generation |
| Recipient cannot open it | Format and private CCs | Project-specific clip used |
| Rights questioned | Provenance and edit log | No notes, raw output only |

## Exercise and acceptance

Take one MIDI passage and generate three variants; check each against the six groups and find at least three data-layer problems, not matters of taste. You pass when you can say which downstream step each problem breaks and deliver the corrected file plus a note sheet.
:::
