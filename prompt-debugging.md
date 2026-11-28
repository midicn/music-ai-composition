---
id: "prompt-debugging"
site: "ai"
cat: "B"
title: "提示排错"
title_en: "Debugging a Prompt"
summary: "结果不对先分层定位，别急着往提示里加形容词。"
summary_en: "Locate the faulty layer before rewriting adjectives, whether input, constraint, model or randomness."
level: "core"
tags: ["提示词", "排错", "可复现", "调试"]
tags_en: ["prompting", "debugging", "reproducibility", "troubleshooting"]
alias: ["提示排错", "调试提示", "prompt debugging"]
order: 135
links: ["[[glossary:reference-track]]", "[[glossary:tempo]]", "[[glossary:texture]]"]
instances: []
sources: ["https://facebookresearch.github.io/audiocraft/api_docs/audiocraft/models/musicgen.html", "https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "提示排错需固定模型、输入与可控随机条件，再逐项改变参数；单个音乐结果无法区分提示冲突、采样波动与模型能力限制。"
---

::: zh
## 先把故障写成可测问题

“不像想要的”不是故障描述。改成“第 18 秒副歌没进”“第二句唱错”“没有鼓分轨”，才知道该测什么。先保存原提示、输入、输出和失败时间点，不覆盖唯一可回退的基线。

排错是用实验排除原因，不是堆形容词。输入、约束、模型和随机性会产生相似症状，修法却不同。文字不能补上不存在的控制接口、分轨导出或音符编辑；遇到能力缺口，应换工具、分段制作或回到 DAW。

```image
{"src":"assets/images/prompt-debugging.svg","alt":"提示排错按输入、约束、模型、随机四层排查，先检查输入有效性，再排查约束冲突，随后核对模型能力，最后用固定随机条件做对照。","alt_en":"Prompt debugging proceeds through input, constraints, model and randomness: validate inputs, resolve conflicting instructions, check model capability and run controlled comparisons.","caption":"自绘示意图：逐层定位问题，记录模型版本与参数，避免凭感觉反复修改。","caption_en":"Original diagram: isolate faults layer by layer and record model versions and parameters instead of revising by intuition.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 四层排错流程

按“冻结基线 → 输入 → 约束 → 模型 → 随机 → 单变量复测”走。每层只回答一个问题，并留下排除证据。

| 层 | 验证 | 最小动作 | 换层条件 |
|---|---|---|---|
| 输入层 | 模型实际收到什么 | 查编码、字段和上传；缩短参考 | 干净短输入仍失败 |
| 约束层 | 要求是否可测、冲突 | 只留速度、编制、结构，逐条加回 | 最简约束仍失败 |
| 模型层 | 当前版本支持什么 | 对照文档与实际导出，做最小任务 | 所需能力不存在 |
| 随机层 | 波动还是稳定缺陷 | 固定种子与参数，比较同条件候选 | 波动可接受就筛选，否则换控制方式 |

**输入层查“收到什么”。** 看粘贴是否丢字、歌词是否进错字段、参考是否上传成功。只保留一项输入并缩短到支持长度；错误消失，就回查原材料。不要同时改输入和提示。

**约束层先减法。** 把“悲伤但充满希望、复古却未来、极简又宏大”改成“96 BPM、钢琴与轻鼓、八小节主歌后进副歌”等可听目标。没有 BPM 字段时，数字只是描述，不是精确时钟。冲突时先留两条，恢复一条测一条。

**模型层列能力清单。** 分查文本条件、音频条件、长度、语言、结构、导出和分轨。整曲示例不证明任意长结构可控；别的模型有负向提示、种子或编辑功能，不代表当前模型也有。

**随机层最后控制。** 能固定种子就固定，同时记录版本、采样参数、候选数和时长。种子不保证跨版本得到同一波形；界面不暴露种子时，用同条件多样本估计波动，不把一次成功当稳定能力。见[可复现](../reproducibility/)。

## 五棵故障树

按“症状 → 分支 → 最小测试 → 修复”展开，先查最常见、最便宜的分支。证据换层就换层，不在原层反复抽卡。

### 速度漂移

- **全程偏移**：先测实际速度，再查变速参考和快慢矛盾；只把“中速”改成单一速度描述。
- **局部加快或减慢**：对照速度图，区分自由速度、拼接误差和生成漂移；在 DAW 标范围，不重写整首。
- **只在接缝跳变**：分别测片段和拼接后的速度图；对齐共同起点、保留交叉淡化、检查尾音，必要时重生成接缝。
- **写了数字仍不稳**：模型没有保证精确速度。换支持速度条件的路线，或后期量化、拉伸；详见[速度漂移修复](../tempo-drift-fix/)。

### 结构缺失

- **都缺副歌**：先测两段式短结构。仍失败是模型控制有限；成功就逐条加回歌词、配器和风格，找冲突。
- **要求越长越塌**：拆成可独立验收的段落，统一速度、调性和音色，再手工排序与接缝。
- **有段落名没事件**：名称不是结构。把“激烈的 bridge”改成进入时机、声部变化和时长；接口不支持就用 MIDI 或 DAW。
- **生成对、剪辑后缺**：查时间线是否裁掉转场或尾音。参见[分段生成](../section-by-section-generation/)与[段落结构控制](../structure-control/)。

### 歌词错

- **显示对、唱错**：逐句转写并标时间戳，区分咬字、漏唱、错唱和旋律挤压；不是所有模型都接受独立歌词条件。
- **某语言持续错**：缩到两句，查编码、标点和语言字段，用同一旋律比较干净输入；仍错就记为能力限制，换歌词与音高条件明确的歌声合成。
- **句子合并或截断**：删长说明，分开歌词行与段落标记；一次只改句长或换气。
- **只错一个音**：回到旋律、音高和节奏输入做音符级编辑。参见[为 AI 写词](../lyric-writing-for-ai/)与[咬字清晰度](../lyric-intelligibility/)。

### 音质浑浊

- **整段都糊**：先同响度盲听，排除“更大声更好”的误判，再查声部密度、低频堆积和浑浊参考。
- **几件乐器糊**：确有分轨就 solo、静音对比；只有混合文件就减少密度重生成，不假定能修不存在的轨道。
- **单听正常、合起来糊**：先调音区、声部和相对电平，再考虑 EQ、声场与动态。
- **金属声、爆音或洗碟声**：记时间点并看是否跨候选复现，换短输入或参数复测；后期只能缓解稳定伪影。参见[修复伪影](../fixing-artifacts/)与[平衡与遮蔽](../balance-and-masking-ai/)。

### 分轨缺失

- **没有导出按钮**：查入口、账号档位和版本；这是导出能力，不是提示问题。
- **文件打不开**：实际下载并导入 DAW，查格式、采样率、声道、共同起点和尾音。
- **只有混合音频**：确认无原生分轨后，换支持分轨的路线，或对有权处理的成品做分离；不要写“输出五条分轨”假定不存在的功能。
- **分离不像原曲或不能无损相加**：检查串音、残留和对齐，把结果当近似编辑素材。按[分轨验收表](../stem-acceptance-sheet/)验收，处理见[混 AI 分轨](../mixing-ai-stems/)。

## 单变量复测

一次测试只允许一个自变量：

1. 建基线 A：保存完整提示、输入、模型版本、参数、种子、输出和故障时间点。
2. 同条件复测：固定种子再跑一次；没有种子就跑两次，确认故障是否稳定。
3. 提一个假设，例如“长说明挤压了副歌要求”；“多试几次”不是假设。
4. 只改一项得到 B，例如只删风格说明，速度、输入、种子和候选数不动。
5. 在相同时间范围和听音电平下比较；多人听时隐藏版本，避免“新版更好”的偏好。
6. 同时记改善、恶化、新故障；修好目标却破坏歌词不算通过。
7. 回到最近的可接受基线，再测下一项，保留失败样本。

每条件至少两个候选，才能区分稳定修复与偶然抽中。同种子只在同模型版本内有可比性；跨模型相同数字不代表相同采样。日志见[提示模板](../prompt-templates/)，归档见[版本管理](../versioning-ai-projects/)。

## 止损与换路

练习可先用“同一假设最多六次生成或三十分钟”；同一假设连续三轮无可听改善就停。这是练习预算，不是模型性能指标，正式项目按交付成本调整。

以下情况立即停：需要精确音符却没有接口；目标语言在干净短输入下仍错；长结构在简化约束下持续塌；必需分轨无法导出；输入权利或隐私不满足。依次选择对应能力的工具、可控小任务、MIDI 或 DAW、调整交付范围。换路前保存已排除假设和最好候选。

## 练习

**一、速度归因。** 同一四小节输入生成 A，只把“中速”改为“96 BPM”得到 B。没有速度参数时，只能判断描述是否影响听感，不能宣称精确控速。测全程与接缝，记录偏移是否稳定，写明下一层查什么。

**二、结构减法。** 同歌词、同种子，A 放八条修饰，B 只留速度、编制和两段结构。比较副歌进入；B 仍失败就删结构描述再测。选择逐条恢复、分段或换路，并给测试编号。

**三、分轨边界。** 对同一成品比较两个实际导出入口。记录能否打开、对齐、solo、相加接近原曲；只给混合文件就判“不符合分轨交付”，停止用提示修复。

每次提交假设、唯一改动、对照条件、样本数、目标结果、意外结果、保留或回退、停止理由。能解释失败，比偶然得到好结果更有价值。

## 记录与交接

日志至少含运行编号、日期、入口、模型版本、完整提示、输入文件名或哈希、时长、种子、参数、候选数、费用、故障时间点和结论。客户素材只记必要定位信息，不复制敏感内容。参见[提示词结构](../prompt-anatomy/)与[评估生成结果](../evaluating-generations/)。

交付时保留可回退基线、测试记录、未解决限制和下一步。排错完成的标准是知道问题在哪、为什么这样修、何时必须停，而不是提示更长。
:::

::: en
## Turn the fault into a measurable question

“Not what I wanted” is not a fault description. Write “the chorus misses second 18”, “line two is wrong” or “there is no drum stem”. Save the original prompt, inputs, outputs and failure timestamps before changing anything.

Debugging eliminates causes; it does not pile on adjectives. Input, constraint, model and randomness faults can look alike but need different repairs. Words cannot add a missing control interface, stem export or note editor. Change tools, split the task or return to a DAW when the capability is absent.

```image
{"src":"assets/images/prompt-debugging.svg","alt":"提示排错按输入、约束、模型、随机四层排查，先检查输入有效性，再排查约束冲突，随后核对模型能力，最后用固定随机条件做对照。","alt_en":"Prompt debugging proceeds through input, constraints, model and randomness: validate inputs, resolve conflicting instructions, check model capability and run controlled comparisons.","caption":"自绘示意图：逐层定位问题，记录模型版本与参数，避免凭感觉反复修改。","caption_en":"Original diagram: isolate faults layer by layer and record model versions and parameters instead of revising by intuition.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The four-layer debugging flow

Follow “freeze baseline → input → constraints → model → randomness → single-variable retest”. Each layer answers one question and leaves elimination evidence.

| Layer | Verify | Minimal action | Move on when |
|---|---|---|---|
| Input | What actually reached the model | Check encoding, fields and upload; shorten references | A clean, short input still fails |
| Constraints | Whether requirements are measurable and compatible | Keep tempo, ensemble and form; restore one at a time | Minimal constraints still fail |
| Model | What this version supports | Compare documentation with real exports; test the smallest task | The capability is absent |
| Randomness | Variance or stable defect | Fix seed and settings; compare same-condition candidates | Select tolerable variance or change control method |

**Check what the input layer received.** Look for lost characters, lyrics in the wrong field and failed reference uploads. Keep one input and shorten it to the supported length. If the fault disappears, inspect the original material. Never change input and prompt together.

**Subtract at the constraint layer.** Turn “sad yet hopeful, retro yet futuristic, minimal yet grand” into audible targets such as “96 BPM, piano and light drums, eight-bar verse before chorus”. Without a BPM field, the number is descriptive, not an exact clock. Keep two conflicting rules, then restore and test one at a time.

**List model capabilities.** Check text conditioning, audio conditioning, duration, language, structure, exports and stems separately. A whole-song demo does not prove arbitrary long-form control. Another model's negative prompts, seeds or editor do not transfer.

**Control randomness last.** Fix the seed where possible and record version, sampling settings, candidate count and duration. Seeds do not guarantee the same waveform across versions. Without an exposed seed, estimate variance from repeated same-condition samples; one success is not a dependable capability. See [reproducibility](../reproducibility/).

## Five fault trees

Follow “symptom → branches → minimal test → repair”, taking the commonest, cheapest branch first. Switch layers when the evidence changes; do not keep drawing samples.

### Tempo drift

- **Offset throughout**: measure actual tempo, then inspect variable-tempo references and contradictory speed rules; change only “medium tempo” to one speed description.
- **Local acceleration or slowdown**: compare tempo maps to separate expressive timing, splice error and generation drift; mark the range in the DAW instead of rewriting everything.
- **Jump only at a seam**: test clips separately and after joining; align starts, retain crossfades and inspect tails, regenerating the seam if needed.
- **Unstable despite a number**: exact tempo is not guaranteed. Use tempo-conditioned control or quantise and stretch later. See [fixing tempo drift](../tempo-drift-fix/).

### Missing structure

- **No chorus in any candidate**: test a two-section short form. Continued failure indicates model limits; success means restore lyrics, instrumentation and style individually.
- **Longer requirements, weaker form**: split into acceptable sections, align tempo, key and timbre, then arrange order and seams manually.
- **Labels without events**: a label is not structure. Replace “intense bridge” with entry, instrumentation and duration; use MIDI or a DAW if the interface lacks event control.
- **Correct generation, damaged edit**: check whether transitions or tails were cut. See [section-by-section generation](../section-by-section-generation/) and [structure control](../structure-control/).

### Wrong lyrics

- **Correct display, wrong singing**: transcribe lines with timestamps; separate diction, omissions, wrong words and melodic crowding. Not every model accepts separate lyrics.
- **Persistent language errors**: shorten to two lines, check encoding, punctuation and language fields, and compare clean inputs over the same melody. Persistent failure is a capability limit; switch to singing synthesis with explicit lyric and pitch conditioning.
- **Merged or truncated lines**: remove long instructions and separate lyric lines from section labels; change line length or breath placement, not both.
- **One wrong pitch**: edit melody, pitch and rhythm at note level. See [writing lyrics for AI](../lyric-writing-for-ai/) and [lyric intelligibility](../lyric-intelligibility/).

### Muddy audio

- **Muddy throughout**: compare at matched loudness first, then inspect density, low-frequency accumulation and the reference.
- **A few muddy instruments**: solo and mute real stems; with only a mix, reduce density and regenerate rather than assuming an absent track can be fixed.
- **Clear solo, muddy together**: adjust register, roles and relative levels before EQ, width or dynamics.
- **Metallic noise, pops or watery artefacts**: log timestamps, check recurrence across candidates and retest a shorter input or changed settings. Post-processing only mitigates stable artefacts. See [fixing artefacts](../fixing-artifacts/) and [balance and masking](../balance-and-masking-ai/).

### Missing stems

- **No export button**: check entry point, account tier and version; this is export capability, not prompting.
- **Unreadable files**: download and import into a DAW; check format, sample rate, channels, common start and tails.
- **Only a mix**: once documentation confirms no native stems, change route or separate an authorised master. Do not request five stems and assume the function exists.
- **Separation differs or does not sum losslessly**: inspect bleed, residue and alignment; treat outputs as approximate editing material. Use the [stem acceptance sheet](../stem-acceptance-sheet/) and [mixing AI stems](../mixing-ai-stems/).

## Single-variable retesting

Only one independent variable may change:

1. Establish baseline A with the full prompt, inputs, model version, settings, seed, output and fault timestamp.
2. Repeat under identical conditions: rerun once with a fixed seed, or twice without one, to test stability.
3. State one hypothesis, such as “the long description crowded out the chorus”; “try more” is not one.
4. Change one item for B, keeping tempo, input, seed and candidate count fixed.
5. Compare the same time range at the same listening level; hide versions from multiple listeners to avoid novelty bias.
6. Record improvements, regressions and new faults. Fixing the target while breaking lyrics is not a pass.
7. Return to the latest acceptable baseline before testing another item; retain failed samples.

Use at least two candidates per condition to separate repair from luck. The same seed is comparable only within one model version; equal numbers across models do not imply equal sampling. See [prompt templates](../prompt-templates/) and [versioning AI projects](../versioning-ai-projects/).

## Stop-loss and route changes

For practice, start with “six generations or thirty minutes per hypothesis”; stop after three rounds without audible improvement on that hypothesis. This is an exercise budget, not a model-performance claim; adjust it to delivery costs.

Stop immediately when note-exact control lacks an interface, the target language still fails with clean short inputs, long form keeps collapsing under simplified constraints, required stems cannot be exported, or input rights and privacy fail. Try a capable tool, smaller tasks, MIDI or DAW editing, then revise the delivery scope. Save eliminated hypotheses and the best candidate first.

## Practice

**1. Attribute tempo drift.** Generate A from the same four-bar input, then change only “medium tempo” to “96 BPM” for B. Without a speed parameter, judge only the description's perceptual effect, not exact control. Measure the full clip and seams, record stable offsets and name the next layer.

**2. Subtract structural constraints.** Keep lyrics and seed fixed. Put eight modifiers in A; retain only tempo, ensemble and two-section form in B. Compare chorus entry. If B still fails, remove the structural description and retest. Choose restoration, segmentation or a new route, and number each test.

**3. Test the stem boundary.** Compare two actual export routes for one master. Record opening, alignment, soloing and approximate reconstruction; a mix-only route “fails stem delivery”, so stop trying to prompt-fix it.

Submit the hypothesis, sole change, controlled conditions, sample count, target result, unintended result, keep or revert, and stop reason. Explaining failure is more valuable than one lucky success.

## Record and hand over

Log run ID, date, entry point, model version, full prompt, input filename or hash, duration, seed, settings, candidate count, cost, fault timestamp and conclusion. Record only necessary locators for client material. See [prompt structure](../prompt-anatomy/) and [evaluating generations](../evaluating-generations/).

Retain a rollback baseline, test log, unresolved limits and next action. Debugging is complete when you know where the fault lies, why the repair works and when to stop—not when the prompt grows longer.
:::
