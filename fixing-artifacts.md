---
id: "fixing-artifacts"
site: "ai"
cat: "C"
title: "修复伪影"
title_en: "Fixing Artefacts"
summary: "先分清是生成伪影还是演奏处理，再决定修还是重生成"
summary_en: "Tell a generation artefact from a performance choice, then decide whether to repair or regenerate."
level: "core"
tags: ["伪影", "音质", "修复", "判断"]
tags_en: ["artefacts", "audio quality", "repair", "judgement"]
alias: ["生成伪影", "音频伪影", "fixing artefacts"]
order: 7
links: ["[[glossary:reverb]]", "[[glossary:noise-floor]]", "[[glossary:stems]]"]
instances: []
sources:
  - https://podcast.adobe.com/en/guides/what-is-enhance-speech
  - https://github.com/facebookresearch/demucs
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论语音增强与分离伪影，需要对真实处理输入输出及相应工具限制核验；普通 MIDI 不包含原录音噪声或分离过程，不能证明伪影修复效果。"
---

::: zh
生成结果里出现咔哒声、尾音糊、音高飘、声部之间像隔着一层水，这些不一定是模型坏了，也可能是提示或参数把它逼到了边界。修之前先判断它是什么，再判断值不值得修。伪影不等于失败，它往往只是条件写得太满的证据。本页不提供曲目试听或合成音作证据，因为普通 MIDI 不含原录音噪声、分离残留或处理前后文件；判断只依据可核查的工具限制、分层排查步骤与自绘排错图。

## 问题：先定位再动手

最常见的错误是听到“声音不干净”就直接加修复插件。噪声削减会抹掉瞬态，去混响会留下金属尾音，音高修正会把自然的滑唱拉成阶梯。要先分清这是生成伪影、分离残留，还是本就属于演奏与录音特征。揉弦、滑音、踏板与房间声都会让声音不那么干净，这正是判断的难点。定位的方法是把问题拆到某一层、某一时刻、某一个频段，而不是笼统地处理整段。修之前还要问一句：这个值不值得修，还是重生成更便宜。

## 读者前提与学习目标

前提：你能拿到分轨或至少一份干声，能在 DAW 里静音、裁切与画包络，并能看频谱图。学完后你应能做到四件事：把伪影按来源分成几类；用关掉混响与压缩的干声定位到单层；判断就地修复还是重生成；用一张频谱图与一次整体复听确认修复没有牺牲乐句。

## 原因在哪：伪影的四类来源

伪影有几类典型来源。起音处的爆音多来自拼接与包络，长音糊成一片来自混响尾与延音处理，音高不稳常见于人声与持续弦乐，声部发虚、分离感像水一样来自分离算法残留的串音。演奏本身也有类似现象，这正是判断的难点。还有一类来自时长：一次生成过长的段落，模型在换气处拼接，接缝会以音量跳变的形式出现。第四类是条件冲突：把互相矛盾的风格与密度同时写进提示，模型在中间取模糊结果，听起来像“每层都不对”。定位时要按输入、约束、模型、随机四层顺序排查，先确认输入有效，再看约束是否打架，再核对模型能力，最后才用固定随机条件做对照。

## 可执行步骤

1. 关掉混响与压缩听干声，把问题定位到某一层、某一时刻；不要用母带掩盖分轨错误。
2. 按四类来源归类：拼接爆音、混响糊、音高飘、分离串音；记录出现的时间点。
3. 小问题就地修：剪掉起音前几毫秒、画一条短淡入、改掉个别音高。
4. 整段糊、声部互相渗透、节奏已经错位的，重生成比修便宜；保留旧版直到新版通过对照。
5. 重生成时只改一个条件，比如缩短时长、降低密度、换更简单的织体，不要一次改五个。
6. 修完放回整体，确认没有为了局部干净牺牲了乐句；再做一次整体复听。
7. 导出干声，用频谱看那几个可疑频段是否还有尖峰；耳朵会疲劳，图不会。
8. 把伪影类型、原因判断、处理参数与结果写进[过程记录](../documentation-of-process/)。

## 图示：四层排错顺序

```image
{"src":"assets/images/prompt-debugging.svg","alt":"提示排错按输入、约束、模型、随机四层排查，先检查输入有效性，再排查约束冲突，随后核对模型能力，最后用固定随机条件做对照。","alt_en":"Prompt debugging proceeds through input, constraints, model and randomness: validate inputs, resolve conflicting instructions, check model capability and run controlled comparisons.","caption":"自绘示意图：逐层定位问题，记录模型版本与参数，避免凭感觉反复修改。","caption_en":"Original diagram: isolate faults layer by layer and record model versions and parameters instead of revising by intuition.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次咔哒与一次糊尾

案例一，人声分轨每个乐句开头有咔哒声。关掉混响听干声，确认出现在第 12、27、41 秒的起音处，频谱显示单个瞬态尖峰，归类为拼接包络。处理是把起音前 5 毫秒剪掉并画 8 毫秒淡入，复听后尖峰消失，乐句起音仍未变软，判定就地修复成立。案例二，弦乐分轨从 0:38 起整片发糊，关掉混响仍糊，换个参考对齐后仍糊，说明不是混响尾。检查条件是“长音、高密度、加长混响”三项同时存在，判定为条件冲突。重生成时只把时长从 90 秒缩到 45 秒，其他条件不动，新版本糊尾消失。两例都保存了处理前后文件与频谱截图，作为下一轮判断依据。

| 症状 | 定位结果 | 处理 | 判定 |
|---|---|---|---|
| 起音咔哒 | 拼接包络，单点瞬态 | 剪 5 毫秒、画 8 毫秒淡入 | 就地修 |
| 弦乐糊尾 | 条件冲突，非混响 | 时长 90 秒改 45 秒重生成 | 重生成 |
| 分离发虚 | 分轨间串音 | 回源轨重分离 | 重生成 |
| 个别音高飘 | 单音偏移 | 改该音高 | 就地修 |

## 失败案例与排查

- 一上来就加降噪：瞬态被抹掉，先关掉处理听干声定位到单层。
- 用母带掩盖分轨错误：尾音与相位问题会在其他播放系统上暴露，回到源轨修复。
- 重生成一次改五个条件：无法知道哪个条件有效，改为一次只改一个。
- 修完没有放回整体：局部干净但乐句不呼吸，做一次整体复听再定稿。
- 只看频谱就下结论：图不会疲劳但也不懂音乐，图与耳朵都要用。
- 把演奏特征当伪影：揉弦与滑音是表达，不是错误；无法判断时先做[盲听测试](../blind-listening-tests/)。

## 练习与验收标准

取一份带伪影的分轨，完成一次定位、一次就地修复与一次重生成对照。交付干声定位记录、处理前后文件、频谱截图和整体复听结论。验收标准是：伪影按来源归类并写明时间点；干声在关掉混响与压缩后定位到单层；就地修复只动小范围；重生成只改一个条件；导出干声的频谱尖峰已消失或明确标注仍存；整体复听确认乐句未被牺牲。做到这些，你修复的是证据指向的问题，而不是凭感觉乱动。分轨来源核对见[分轨分离工具](../stem-separation-tools/)。
:::

::: en
A generation returns clicks, blurred tails, drifting pitch and parts that sit behind a sheet of water. None of this proves the model failed. The prompt, the length, the density or the reference may simply have pushed it to an edge. Identify what the fault is before deciding whether it deserves repair. An artefact is not the same as failure; it is often just evidence that the conditions were written too full. This page offers no track audition or synthesised sound as evidence, because ordinary MIDI carries no original noise, separation residue or before-and-after files; the evidence is limited to checkable tool limitations, layer-by-layer steps and an original debugging diagram.

## The problem: locate before acting

The common mistake is to reach for a repair plug-in as soon as something sounds unclean. Noise reduction erases transients, de-reverb leaves metallic tails and pitch correction turns natural portamento into steps. You must tell a generation artefact from separation residue from a performance or recording trait. Vibrato, portamento, pedal and room sound all reduce cleanliness, which is what makes the judgement hard. Location means breaking the problem down to one layer, one moment and one frequency band rather than treating the whole passage. Then ask whether the fault is worth repairing at all, or whether regeneration is cheaper.

## Prerequisites and learning goals

You need stems or at least a dry signal, the ability to mute, trim and draw envelopes in a DAW, and access to a spectrogram. By the end you should be able to classify artefacts by source; locate one on a dry signal with reverb and compression off; decide between local repair and regeneration; and confirm with a spectrogram plus a full listen that the fix did not sacrifice the phrase.

## Where the cause is: four sources

Artefacts have recognisable sources. A click at an attack usually comes from a splice, a short envelope or a cut sample. A blurred sustain comes from reverb tails, release handling or too much overlap between notes. Unstable pitch appears in voice and sustained strings, where the model has to invent vibrato and portamento. Watery separation comes from a separation model leaving bleed between parts. Performance produces similar effects, which is what makes the judgement hard. Another source is length: a long generation splices at a breath, and the seam shows up as a level jump. A fourth is conflicting conditions: contradictory style and density words make the model settle somewhere vague, so every layer sounds slightly wrong. Work through input, constraints, model and randomness in that order: validate the input, resolve conflicting instructions, check model capability, then compare under fixed random conditions.

## Executable steps

1. Mute reverb and compression and listen dry, then locate the fault in a single layer at a single moment; never hide a stem error under mastering.
2. Classify by the four sources: splice click, reverb blur, pitch drift, separation bleed; note the timestamps.
3. Small faults yield to trimming a few milliseconds before an attack, drawing a short fade or correcting one note.
4. When a whole passage is blurred, parts bleed into each other, or the timing has slipped, regeneration is cheaper than repair; keep the old version until the new one passes comparison.
5. Change one condition per regeneration, such as a shorter clip, lower density or a simpler texture, never five at once.
6. Put the fix back into the whole and check that the phrase still breathes; then do one full listen.
7. Export the dry signal and check the suspect bands on a spectrogram; ears tire, a plot does not.
8. Log the artefact type, cause judgement, settings and result in the [process log](../documentation-of-process/).

## Diagram: four-layer debugging order

```image
{"src":"assets/images/prompt-debugging.svg","alt":"提示排错按输入、约束、模型、随机四层排查，先检查输入有效性，再排查约束冲突，随后核对模型能力，最后用固定随机条件做对照。","alt_en":"Prompt debugging proceeds through input, constraints, model and randomness: validate inputs, resolve conflicting instructions, check model capability and run controlled comparisons.","caption":"自绘示意图：逐层定位问题，记录模型版本与参数，避免凭感觉反复修改。","caption_en":"Original diagram: isolate faults layer by layer and record model versions and parameters instead of revising by intuition.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one click and one blurred tail

Case one: a vocal stem clicks at the start of every phrase. With reverb off, the clicks sit at 0:12, 0:27 and 0:41 on the attacks, and the spectrogram shows a single transient spike, classified as a splice-envelope fault. Trim 5 ms before the attack and draw an 8 ms fade; the spike is gone on re-listen and the attacks stay firm, so a local repair is justified. Case two: a string stem turns blurred from 0:38 onward. It stays blurred with reverb off and after a fresh reference alignment, so it is not a reverb tail. The conditions contained “long notes, high density, extended reverb” all at once, judged as conflicting conditions. Regenerate with only the duration changed from 90 to 45 seconds, leaving everything else; the blur disappears. Both cases keep before-and-after files and spectrograms as evidence for the next round.

| Symptom | Location | Action | Verdict |
|---|---|---|---|
| Attack click | Splice envelope, single transient | Trim 5 ms, 8 ms fade | Local repair |
| Blurred strings | Conflicting conditions, not reverb | 90 s to 45 s regeneration | Regenerate |
| Watery separation | Bleed between stems | Re-separate from source | Regenerate |
| One drifting pitch | Single-note offset | Correct that note | Local repair |

## Failure cases and troubleshooting

- Reaching for noise reduction first: transients are erased; listen dry and locate one layer first.
- Hiding stem errors under mastering: tails and phase faults appear on other playback systems; repair at the source.
- Five conditions changed in one regeneration: you cannot tell which helped; change one at a time.
- Fix never auditioned in context: locally clean but the phrase no longer breathes; do a full listen before finalising.
- Conclusion from a spectrogram alone: a plot does not tire but does not understand music either; use both.
- Performance mistaken for artefact: vibrato and portamento are expression, not errors; when unsure, run a [blind listening test](../blind-listening-tests/).

## Exercise and acceptance criteria

Take a stem with an artefact and complete one location pass, one local repair and one regeneration comparison. Submit a dry-signal location record, before-and-after files, a spectrogram and a full-listen conclusion. Pass when the artefact is classified by source with timestamps; the dry signal was located with reverb and compression off; the local repair touched a small region; regeneration changed one condition; spectrogram spikes are gone or explicitly marked as remaining; and the full listen confirms the phrase was not sacrificed. Then you are fixing what the evidence points to rather than guessing. For stem provenance checks see [stem separation tools](../stem-separation-tools/).
:::
