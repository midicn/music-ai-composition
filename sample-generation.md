---
id: "sample-generation"
site: "ai"
cat: "E"
title: "样本生成"
title_en: "Sample Generation"
summary: "生成 one-shot 和 loop 之后，长度、音高、尾巴和权利都要重新核对"
summary_en: "After generating one-shots and loops, recheck length, tuning, tail and rights."
level: "core"
tags: ["采样", "循环", "one-shot", "权利"]
tags_en: ["sampling", "loops", "one-shots", "rights"]
alias: ["采样生成", "循环生成", "sample making"]
order: 8
links: ["[[glossary:sampler]]", "[[glossary:sample-clearance]]", "[[glossary:velocity]]"]
instances: []
sources:
  - https://stability.ai/guides/stable-audio-3-prompt-guide
  - https://support.image-line.com/action/knowledgebase?ans=717
updated: "2026-11-28"
example_mode: "references"
example_basis: "样本生成要核对模型输入、输出用途与采样素材再分发限制；播放任意采样既不能证明它由指定模型生成，也不能证明许可范围，只用可核查步骤与自绘图。"
---

::: zh
生成 one-shot 和 loop 很容易，难的是采进 sampler 之后。本页不提供采样试听，判断依据是长度、根音、尾巴、循环点与权利记录这些可核查的项目，以及一套能把声音变成可演奏材料的步骤。

## 症状与位置

三十秒生成，三小时整理：长度不对、根音不明、尾巴被切、循环点咔哒、权利没写清。问题都出在按音频而不是按采样的标准验收。采样不是把声音存下来，而是把它变成在不同音高和力度下还能用的材料，判断要落到可演奏性，而不是某一次是否好听。

## 读者前提与学习目标

前提：你能把音频导入 sampler，能设定根音与循环区，并能查到所用服务的当前条款。学完后你应能做到四件事：生成时关掉空间效果；给 one-shot 与 loop 分别设验收字段；测根音并做十二半音移调检查；把生成日期、提示词与账号写进权利记录。

## 为什么会这样

one-shot 要的是单音、干净起音、可控尾巴，它会被移调、拉伸、叠层，任何混响和延迟都会被重复放大。loop 要的是整数小节、明确速度与调性，首尾能无缝接上。生成模型习惯给出完整的声音，带空间、带氛围、带收尾，这恰好和采样的要求相反。采样的价值在于可重复使用，不在于一次好听；因此源头上的空间、收尾和长度必须在生成阶段就控制，不能指望后期全补回来。

## 可执行步骤

1. 生成前关掉混响和延迟，只留干声；需要空间时在 DAW 里另加，便于改。
2. one-shot 前面留五十毫秒静音，尾巴让它自然衰减，不要硬切。
3. loop 做一、二或四小节，文件名写清速度、调性与小节数，命名用这三个字段，不要用日期。
4. 采进 sampler 后先测根音，再上下各移调十二个半音，听有没有共振峰偏移。
5. 打击类检查每一击的相位，同一轨不要放两个相位相反的底鼓。
6. 循环区两端各留一小段余量，用零交叉点对齐，试听一分钟内不出现咔哒。
7. 按速度、调性、力度分层建立元数据，命名与 DAW 轨道名保持一致。
8. 权利上确认服务的当前商用条款，保存生成日期、提示词与账号，不要把有版权的录音处理后说成自己生成的。

## 图示：源素材决定后续一切

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

采样整理对应图中的源头检查这一段：长度、调音和尾巴没过关，后面的平衡、空间与母带都只是掩盖问题。

## 具体案例：一条 one-shot 的整理记录

取一段 AI 生成的短音色，按上面步骤整理成可演奏的 one-shot。下表为教学记录，不代表任何服务条款，实际数值以你的试听为准。

| 检查项 | 生成后 | 整理动作 | 验收 |
|---|---|---|---|
| 前置静音 | 几乎为零 | 补 50 ms | 起音不咔哒 |
| 尾巴 | 带 2 秒房间 | 重生成干声 | 可自然衰减 |
| 根音 | 听感约 D4 | sampler 内设 D4 | 键盘对齐 |
| 移调 | 升八度后发尖 | 上下各 12 半音试听 | 共振峰无明显偏移 |
| 循环点 | 两端有爆音 | 对齐零交叉点 | 连续听一分钟无声 |
| 权利 | 条款未记录 | 写日期、提示词、账号 | 可追溯 |

工具能力按三类记录：官方声明取自服务文档，编辑实测取自本机按本页步骤复现的对照，编辑推断仅作流程建议；版本、价格、许可与隐私按 2026-11-28 核对，不写永久承诺。平台条款不等于著作权，也不等于不侵权。

## 失败案例与排查

- 起音咔哒：前面没有留静音，或循环点没对齐零交叉，补齐后重听。
- 升调后发尖：共振峰随移调漂移，缩小移调范围或换分层采样。
- 尾巴被硬切：生成时带空间又在剪辑时截断，重生成干声并保留自然衰减。
- 循环处有咔哒：两端电平不一致，做短交叉淡化并对齐零交叉点。
- 同一轨两个底鼓打架：相位相反，核对相位后只留一个或统一极性。
- 权利说不清：没存日期、提示词与账号，回到生成当天补记录，补不齐就不要交付。

## 练习与验收标准

生成一条 one-shot 和一条两小节 loop，交付参数记录、sampler 设置表和一次权利核对结论。验收标准是：生成时已关掉混响与延迟；one-shot 有五十毫秒前置静音且自然衰减；loop 为整数小节且命名含速度、调性与小节数；根音已测并做过上下十二半音检查；循环点对齐零交叉；日期、提示词与账号齐全且条款按核验日记录；每条失败能归到长度、调音、尾巴、循环点或权利中的一类。做到这些，你交付的才是可演奏的采样，而不是一段好听的音频。
:::

::: en
Generating one-shots and loops is easy. What comes after sampling them is not. This page offers no sample audition; the evidence is checkable items such as length, root note, tail, loop points and rights records, plus a workflow that turns sound into playable material.

## Symptom and location

Thirty seconds of generation can become three hours of housekeeping: wrong length, unclear root, cut tail, clicking loop point and undocumented rights. The material was judged as audio rather than as a sample. A sample is not a sound stored on disk; it is material that still works at other pitches and velocities, so acceptance is about playability rather than how good one playback sounds.

## Prerequisites and learning goals

You need to import audio into a sampler, set the root note and loop region, and find the current terms of the service you used. By the end you should be able to switch off spatial effects at generation time; write separate acceptance fields for one-shots and loops; find the root and check a twelve-semitone transpose; and record generation date, prompt and account in a rights log.

## Why it happens

A one-shot needs a single note, a clean attack and a controllable tail, because it will be transposed, stretched and layered; any reverb or delay gets multiplied. A loop needs whole bars, a stated tempo and key, and ends that join without a seam. Generative models tend to deliver a complete sound with space, atmosphere and an ending, the opposite of what a sampler wants. A sample earns its place by being reusable, not by sounding good once, so space, ending and length must be controlled at generation rather than repaired later.

## Executable steps

1. Turn off reverb and delay before generating and keep the signal dry; add space in the DAW later so it stays editable.
2. Leave fifty milliseconds of silence before a one-shot and let the tail decay naturally instead of cutting it.
3. Make loops one, two or four bars long, and put tempo, key and bar count in the filename rather than a date.
4. After sampling, find the root note, then transpose up and down twelve semitones and listen for formant drift.
5. For percussion, check the phase of each hit and never stack two kicks that oppose each other.
6. Leave a little overlap at each loop end, align zero crossings, and listen for a full minute without clicks.
7. Build metadata for tempo, key and velocity layers, and keep stem names identical to DAW track names.
8. Confirm the current commercial terms, save the generation date, prompt and account, and never present a processed copyrighted recording as generated.

## Diagram: the source decides everything downstream

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Sample preparation is the source-check stage of that chain: if length, tuning and tail fail, balance, space and mastering only conceal the problem.

## Worked case: preparing one one-shot

Take one short AI-generated tone and turn it into a playable one-shot using the steps above. The table is a teaching record, not any service's terms; your listening is the authority.

| Check | After generation | Action | Acceptance |
|---|---|---|---|
| Leading silence | Nearly none | Add 50 ms | No click on attack |
| Tail | Two-second room | Regenerate dry | Natural decay |
| Root note | Around D4 by ear | Set D4 in sampler | Keyboard aligns |
| Transpose | Sharp up an octave | Try 12 semitones each way | No obvious formant shift |
| Loop point | Clicks at both ends | Align zero crossings | Clean for one minute |
| Rights | Terms not recorded | Log date, prompt, account | Traceable |

Record tool capability in three categories: official statements come from service documentation, editorial tests come from comparisons reproduced on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made. Platform terms are not copyright ownership and not a guarantee of non-infringement.

## Failure cases and troubleshooting

- Clicking attack: no leading silence or unaligned loop point; add silence and re-align.
- Sharp when pitched up: formants shift with transpose; narrow the range or use layered samples.
- Tail cut short: space was generated and then trimmed; regenerate dry and keep the natural decay.
- Click at the loop seam: unequal end levels; use a short crossfade aligned to zero crossings.
- Two kicks fight on one track: opposite phase; check and unify polarity or keep only one.
- Rights unclear: no date, prompt or account; rebuild the record from the generation day, and withhold delivery if it cannot be completed.

## Exercise and acceptance criteria

Generate one one-shot and a two-bar loop, and submit a parameter record, a sampler setup table and a rights check. Pass when spatial effects were off at generation; the one-shot has fifty milliseconds of leading silence and a natural decay; the loop uses whole bars and its filename carries tempo, key and bar count; the root was found and transposed twelve semitones each way; loop points are aligned to zero crossings; date, prompt and account are complete with terms recorded at the verification date; and each failure is classified as length, tuning, tail, loop point or rights. Then you are delivering playable samples, not a nice-sounding audio file.
:::
