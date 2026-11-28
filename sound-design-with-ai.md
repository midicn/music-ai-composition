---
id: "sound-design-with-ai"
site: "ai"
cat: "E"
title: "AI 声音设计"
title_en: "Sound Design with AI"
summary: "生成纹理容易，能用难，先过单声道和电平这两关"
summary_en: "Generating texture is easy; making it usable means passing the mono and level checks first."
level: "core"
tags: ["声音设计", "纹理", "氛围", "电平"]
tags_en: ["sound design", "texture", "ambience", "levels"]
alias: ["音效生成", "氛围设计", "texture generation"]
order: 7
links: ["[[glossary:reverb]]", "[[glossary:phase-check]]", "[[glossary:monitoring]]"]
instances: []
sources:
  - https://stability.ai/guides/stable-audio-3-prompt-guide
  - https://elevenlabs.io/docs/eleven-api/guides/cookbooks/sound-effects
updated: "2026-11-28"
example_mode: "references"
example_basis: "声音设计要核对声音来源、动作、时长和生成参数，再检查所需素材；普通旋律播放缺少纹理或音效的目标约束，不能证明工具满足设计要求。"
---

::: zh
生成一段纹理只要一句话，能用它的时间却很长。本页不提供曲目试听，判断依据是功能定义、单层与单声道检查、电平余量和可复算的处理步骤；合成音只作示意，不作为纹理是否满足设计要求的证据。

## 症状与位置

多数结果不可编辑、电平不可控、一按单声道就消失。声音设计需要的是能放进时间线的材料，不是一段好听的音频。区别在于你能否只改它的尾巴、只留它的低频，或者把它缩到两秒。判断要落到十秒内能否找到起点和终点，而不是听感上「挺酷」。

## 读者前提与学习目标

前提：你能把音频放到时间线上，能做单声道折叠试听，并能设定峰值与高通。学完后你应能做到四件事：先写功能再生成；把纹理拆成可控层；做单声道与电平检查；把失败归到相位、低频冲突、尾巴不可控或余量不足中的一类。

## 为什么会这样

生成模型输出的是成品波形，里面已经混了空间、失真和动态。你没法把它拆回低频、主体和高频，也没法单独改尾音。可用的素材至少要能分层，或者能同时导出干声与湿声两版。生成时的提示只控制大致方向，具体频率分布要靠在 DAW 里补。另一个常被忽略的点是相位：宽立体声的纹理在单声道里常常塌掉一半，而游戏、手机和公共场所的播放大多是单声道。

## 可执行步骤

1. 先写功能：转场、底噪、空间还是冲击；一个素材只承担一个功能。
2. 长度留两倍余量再剪，riser 的终点对齐剪辑点，不要对齐小节线。
3. 生成时尽量要干声或分层版本，保留可单独修改尾巴和低频的余地。
4. 做单声道折叠检查，确认纹理没有塌陷或反相。
5. 低频用一百赫兹左右的高通切掉，避免和音乐低频打架。
6. 峰值留六分贝给对白和人声，按交付规格设定，不凭经验值。
7. 把成品和参考音效各放一轨，音量对齐后再比较，不在独奏状态下判断。
8. 保存原始生成、提示词、模型版本和处理链；循环类素材单独检查接缝电平。

## 图示：先修源头再做母带

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

声音设计对应图中的源头与单声道复核：不可编辑的纹理无法回到源层修复，母带也盖不住相位和电平问题。

## 具体案例：一次转场纹理的检查

取一段生成的 riser，按上面步骤逐项检查。下表为教学记录，实际余量按交付规格确定，数值不代表任何服务参数。

| 检查项 | 生成后 | 处理动作 | 验收 |
|---|---|---|---|
| 功能 | 说是转场但带固定尾音 | 重生成干声版 | 终点可对齐剪辑点 |
| 长度 | 刚好四秒 | 生成八秒再剪 | 留两倍余量 |
| 单声道 | 折叠后低频塌陷 | 检查相位并改成单声道兼容 | 不消失、不反相 |
| 低频 | 与音乐底鼓打架 | 100 Hz 高通 | 频段分开 |
| 峰值余量 | 差 1 dB 到顶 | 整体降 5 dB | 留 6 dB 给对白 |
| 接缝 | 循环处电平跳变 | 对齐并短淡化 | 无咔哒 |

工具能力按三类记录：官方声明取自服务文档，编辑实测取自本机按本页步骤复现的对照，编辑推断仅作流程建议；版本、价格、许可与隐私按 2026-11-28 核对，不写永久承诺。

## 失败案例与排查

- 单声道折叠后消失：宽立体声反相，改单声道兼容版本并核对相位。
- 和音乐低频打架：没有高通，在一百赫兹左右切掉多余低频。
- 对白被盖住：峰值没留余量，按规格降六分贝再复听。
- 尾巴改不了：生成的是成品波形，重生成干声或分层版本。
- riser 接错位置：终点对齐了小节线而不是剪辑点，回到时间线重对。
- 循环处有跳变：接缝电平不一致，做短淡化并单独复听循环。
- 越改越不像参考：没做音量对齐就比较，把成品与参考各放一轨对齐后再判断。

## 练习与验收标准

生成一条转场纹理和一条循环氛围，交付功能说明、单声道与电平检查表、接缝记录各一份。验收标准是：每个素材先写功能再生成；长度留两倍余量；终点对齐剪辑点；单声道折叠不塌陷；低频按规格高通；峰值余量满足交付要求；成品与参考在对齐音量后比较；原始生成、提示词、模型版本与处理链齐全；失败能归到相位、低频冲突、尾巴不可控或余量不足中的一类。做到这些，你交付的是能进时间线的材料，而不是一段好听却改不动的音频。
:::

::: en
Generating a texture takes one sentence. Making it usable takes far longer. This page offers no track audition; the evidence is a function definition, layer and mono checks, level headroom and reproducible steps. Synthesis is illustrative only, never proof that a texture meets a design brief.

## Symptom and location

Most results cannot be edited, their level cannot be controlled, and they vanish in mono. Sound design needs material that drops into a timeline, not a pleasant audio file. The difference is whether you can change only the tail, keep only the low band, or shorten it to two seconds. Judge by whether you find the start and end within ten seconds, not by how cool it sounds.

## Prerequisites and learning goals

You need to place audio on a timeline, audition a mono fold-down and set peak level and a high-pass filter. By the end you should be able to define the function before generating; split a texture into controllable layers; run mono and level checks; and classify a failure as phase, low-end conflict, uncontrollable tail or insufficient headroom.

## Why it happens

A generative model returns a finished waveform with space, distortion and dynamics already baked in. You cannot split it back into low, mid and high layers, and you cannot revise the tail alone. Usable material is either layered or available as both dry and wet versions. The prompt controls only a broad direction; the actual frequency distribution is finished in the DAW. Phase is the other overlooked issue: a wide stereo texture often loses half of itself in mono, and games, phones and public playback are mostly mono.

## Executable steps

1. Define the function first: transition, room tone, space or impact; one material, one job.
2. Generate twice the length you need and cut it down; align the end of a riser to the edit point, not the bar line.
3. Ask for dry or layered versions so the tail and low band stay editable.
4. Run a mono fold-down check and confirm the texture does not collapse or invert.
5. High-pass the low end around 100 Hz so it does not fight the music.
6. Leave six decibels of peak headroom for dialogue and vocals, set from the delivery specification rather than habit.
7. Put the result and the reference on separate tracks, match loudness, then compare; never judge during a solo.
8. Keep the raw generation, prompt, model version and processing chain; check loop seams for level jumps separately.

## Diagram: repair the source before mastering

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Sound design maps to the source and mono-review stages of that chain: an uneditable texture cannot return to its source layers, and mastering cannot cover phase or level faults.

## Worked case: checking a transition texture

Take one generated riser and run the checks above. The table is a teaching record; actual headroom follows the delivery specification, and values represent no service's parameters.

| Check | After generation | Action | Acceptance |
|---|---|---|---|
| Function | Called a transition but with a fixed tail | Regenerate dry | End aligns to edit point |
| Length | Exactly four seconds | Generate eight, then cut | Twice the needed length |
| Mono | Low end collapses when folded | Check phase, make mono-compatible | Survives without inversion |
| Low end | Fights the kick | High-pass at 100 Hz | Bands separated |
| Headroom | 1 dB below ceiling | Drop the whole file 5 dB | 6 dB left for dialogue |
| Seam | Level jump on loop | Align and short fade | No click |

Record tool capability in three categories: official statements come from service documentation, editorial tests come from comparisons reproduced on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Failure cases and troubleshooting

- It disappears in mono: wide stereo is out of phase; use a mono-compatible version and check phase.
- It fights the music's low end: no high-pass; cut around 100 Hz.
- Dialogue gets buried: no headroom; drop the level by six decibels to the specification and listen again.
- The tail cannot be changed: the output is a finished waveform; regenerate dry or layered.
- The riser lands wrong: its end was aligned to the bar line; realign to the edit point on the timeline.
- The loop clicks: unequal seam levels; add a short fade and audition the loop alone.
- It drifts from the reference: comparison was made without matching loudness; align both tracks first.

## Exercise and acceptance criteria

Generate one transition texture and one looping ambience, and submit a function note, a mono and level check table, and a seam record. Pass when each material has a function before generation; length has double headroom; the riser ends on the edit point; the mono fold does not collapse; the low end is high-passed to specification; peak headroom meets the delivery requirement; the result and reference were compared at matched loudness; raw generation, prompt, model version and processing chain are kept; and each failure is classified as phase, low-end conflict, tail or headroom. Then you are delivering material that drops into a timeline, not a nice-sounding file you cannot change.
:::
