---
id: "negative-prompts"
site: "ai"
cat: "B"
title: "反向提示"
title_en: "Negative Prompts"
summary: "说清不要什么，往往比反复强调要什么更有效。"
summary_en: "Saying what you do not want often works better than repeating what you do."
level: "core"
tags: ["反向提示", "排除项", "生成", "控制"]
tags_en: ["negative prompt", "exclusions", "generation", "control"]
alias: ["反向提示", "排除项", "negative prompt"]
order: 5
links: ["[[glossary:timbre]]", "[[glossary:tempo]]", "[[glossary:daw]]"]
instances:
  - abcmisc-000000 | 作为单声部参照素材，用它模拟目标编制的正向描述，在副本上做有无排除项的对照，检验排除是否误伤主旋律。
  - abcmisc-000001 | 含装饰与节奏变化，适合检查排除某项时是否连带损失想保留的质感或装饰音，作为流程对照而非模型输出。
  - abcmisc-000002 | 结构较完整，适合做多轮对照并记录排除项前后的差异，用来练习一次只改一项的归因方法。
sources:
  - https://arxiv.org/abs/1706.03825
  - https://huggingface.co/docs/diffusers/main/en/using-diffusers/conditional_image_generation
updated: "2026-11-28"
---

::: zh
有些生成器提供独立的排除项或 negative prompt，有些只提供普通文本描述。本页不把现有 MIDI 当作排除成功的证据：这些曲目没有在生成器里应用反向提示，只能作为流程对照素材；判断只取自同一任务的对照生成与下面这些可核查的步骤。

## 问题：先确认模型支持什么

先确认当前模型是否支持负面条件；在普通提示里写"不带鼓"不等于调用独立的负面条件通道。效果应通过同一任务的对照生成来检查，不能保证加了排除项就一定生效。本页的 C1 曲目只用于流程对照，不是 AI 模型输出，也不能证明排除电子鼓机或人声成功。

## 读者前提与学习目标

前提：你能登录一个生成平台，找到它是否有独立排除字段，并能固定随机条件或保留多次输出。学完后你应能做到四件事：分清普通描述与独立负面通道；先写正向目标再列排除项；一次只改一项并保留前后输出；在没有排除功能时用正向编制与筛选完成控制。

## 机制：正向描述与排除项

先把目标写成明确的正向描述，再列当前界面支持的排除项。一次改变一项，避免把音色、配器和空间要求同时混在一起。保留修改前后的提示与输出，检查排除鼓组时是否也损失了想保留的打击质感；不需要给所有模型规定固定的排除项数量。

## 可执行步骤

1. 查能力：确认平台是否有独立排除字段；没有就把它记为普通文本描述，不假设负面通道存在。
2. 写正向：先把目标写成明确的正向描述，例如编制与风格。
3. 加排除：只列当前界面支持的排除项，一次加一项。
4. 做对照：固定正向描述、模型和其他参数，分别生成无排除项与有排除项的候选。
5. 看误伤：记录目标元素是否减少、是否误伤其他声部；若平台不能固定随机过程，多取几次结果再判断。
6. 换路线：没有专门排除功能时，试写"独奏钢琴、无伴奏"等正向编制说明，剔除不合格候选；必要时用剪辑、分离或重新演奏完成控制，并验证音质与许可。

## 图示：提示排错四层法

```image
{"src":"assets/images/prompt-debugging.svg","alt":"提示排错按输入、约束、模型、随机四层排查，先检查输入有效性，再排查约束冲突，随后核对模型能力，最后用固定随机条件做对照。","alt_en":"Prompt debugging proceeds through input, constraints, model and randomness: validate inputs, resolve conflicting instructions, check model capability and run controlled comparisons.","caption":"自绘示意图：逐层定位问题，记录模型版本与参数，避免凭感觉反复修改。","caption_en":"Original diagram: isolate faults layer by layer and record model versions and parameters instead of revising by intuition.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

排除项失效时按输入、约束、模型、随机四层排查：先确认输入有效，再查排除项是否与正面词冲突，再核对模型是否支持负面条件，最后用固定随机条件做对照。

## 具体案例：一次对照

在 C1 曲目 abcmisc-000000 的正向描述上做对照，只改"有无排除项"这一件事，其余参数保持不动。下表是教学用的记录模板，结论以本人对照结果为准。

| 轮次 | 正向描述 | 排除项 | 观察点 |
|---|---|---|---|
| 1 | 保持相同 | 无 | 记录基线编制 |
| 2 | 保持相同 | 只排除鼓组 | 鼓组是否减少，旋律是否受损 |
| 3 | 保持相同 | 只排除人声 | 人声是否减少，伴奏是否受损 |

若第 2、3 轮都出现其他声部受损，说明排除项不精确或模型不支持，应改用正向编制与筛选，而不是继续加强否定句。

## 听辨素材

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","G4","E4","C4","G3"],"label":"单件乐器参照","label_en":"Single-instrument reference","hint":"这里只播放预设乐器，没有运行正向或反向提示。排除条件是否有效需要比较生成器的真实输出。","hint_en":"This plays a preset instrument without running positive or negative prompts. Evaluate exclusions using actual generator outputs."}
```

## 失败案例与排查

- 把"不要鼓组"写进普通描述就当排除项：先确认平台是否有独立的负面条件字段，普通文字里写否定不等于启用该通道。
- 一次改动多个条件：把配器、音色、空间一起改，无法判断是哪一项起了作用，回到一次只改一件事。
- 排除鼓组后连想要的打击质感也消失：缩小排除范围，或改用正向编制描述，不要继续加强否定句。
- 随机条件未固定就下结论：多生成几条再比较；只凭一条输出判断排除是否生效并不可靠。
- 用现成 MIDI 证明排除成功：这些曲目并非用负面提示生成，只能作流程对照，不能当模型能力证据。
- 平台不支持负面条件却反复试：改用正向描述（如独奏钢琴、无人声）并筛选候选，必要时编辑或分轨，同时核对素材权利。

## 练习与验收标准

选一个目标编制，先写清正向描述，再在支持排除项的平台上做"有无排除项"的对照，一次只改一项并保留前后输出。验收标准是：先确认了平台能力并如实记录；正向描述在两次生成中完全一致；只改一个排除项；记录了目标是否下降与其他声部是否受损；随机不可固定时用多条样本比较；无负面条件时改用正向编制与筛选并核对权利。把提示、输出与判定放在一起，交给另一位读者只凭记录复述你的结论；若对方需要追问哪一项起了作用，就说明对照还不够干净。
:::

::: en
Some generators offer a separate exclusion or negative-prompt field; others accept ordinary descriptive text only. This page does not treat the existing MIDI as proof of a successful exclusion: those tracks were not generated with negative prompts and serve only as workflow comparison material. The judgement rests on controlled generations of the same task and the checkable steps below.

## The problem: confirm what the model supports

Confirm what the current model supports. Writing no drums in a normal prompt is not the same as using a dedicated negative-conditioning channel. Test controlled generations rather than assuming exclusions must work. The C1 tracks here are workflow comparisons, not AI model outputs, and cannot demonstrate successful exclusion of drum machines or vocals.

## Prerequisites and learning goals

You can log into a generation platform, find out whether it has a separate exclusion field, and either fix the random condition or keep several outputs. By the end you should be able to tell ordinary description from a dedicated negative channel; write a positive target before listing exclusions; change one item at a time with before-and-after outputs; and fall back to positive instrumentation and filtering when no exclusion feature exists.

## The mechanism: positive targets and exclusions

Start with a clear positive target, then use exclusions supported by the interface. Change one condition at a time rather than mixing timbre, instrumentation and space at once. Keep prompts and outputs before and after, checking whether removing drums also removes a wanted percussive texture. One fixed exclusion count does not suit every model.

## Executable steps

1. Check capability: confirm whether the platform has a separate exclusion field; if not, record it as ordinary text and do not assume a negative channel exists.
2. Write positive: state the target clearly first, for example ensemble and style.
3. Add exclusions: list only exclusions the interface supports, one at a time.
4. Run a comparison: keep the positive description, model and settings fixed, then generate with and without exclusions.
5. Watch for collateral: record whether the target decreases and whether other parts suffer; if randomness cannot be fixed, compare several samples.
6. Change route: without a dedicated feature, try a positive arrangement description such as solo piano, unaccompanied, and reject unsuitable candidates; editing, separation or a new performance may help, but verify quality and permission.

## Diagram: four-layer prompt debugging

```image
{"src":"assets/images/prompt-debugging.svg","alt":"提示排错按输入、约束、模型、随机四层排查，先检查输入有效性，再排查约束冲突，随后核对模型能力，最后用固定随机条件做对照。","alt_en":"Prompt debugging proceeds through input, constraints, model and randomness: validate inputs, resolve conflicting instructions, check model capability and run controlled comparisons.","caption":"自绘示意图：逐层定位问题，记录模型版本与参数，避免凭感觉反复修改。","caption_en":"Original diagram: isolate faults layer by layer and record model versions and parameters instead of revising by intuition.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

When an exclusion fails, debug through input, constraints, model and randomness: validate the input, check exclusions against positive terms, confirm the model supports negative conditioning, then run a controlled comparison with fixed randomness.

## Worked case: one controlled comparison

Run a comparison on the positive description of C1 track abcmisc-000000, changing only the presence of exclusions and nothing else. The table below is a teaching record template; the verdict comes from your own comparison.

| Round | Positive description | Exclusion | Watch point |
|---|---|---|---|
| 1 | Unchanged | None | Record baseline arrangement |
| 2 | Unchanged | Drums only | Do drums drop, does melody suffer |
| 3 | Unchanged | Vocals only | Do vocals drop, does accompaniment suffer |

If rounds two and three both damage other parts, the exclusion is imprecise or the model lacks support; switch to positive instrumentation and filtering instead of intensifying the negative phrase.

## Listening material

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","G4","E4","C4","G3"],"label":"Single-instrument reference","label_en":"Single-instrument reference","hint":"This plays a preset instrument without running positive or negative prompts. Evaluate exclusions using actual generator outputs.","hint_en":"This plays a preset instrument without running positive or negative prompts. Evaluate exclusions using actual generator outputs."}
```

## Failure cases and checks

- "No drums" written into an ordinary prompt was treated as an exclusion: first confirm whether the platform has a dedicated negative-conditioning field; a negation in plain text is not that channel.
- Several conditions were changed at once: instrumentation, timbre and space together make it impossible to attribute the effect. Return to changing one item at a time.
- Removing drums also removed a wanted percussive texture: narrow the exclusion or switch to a positive arrangement description rather than strengthening the negation.
- A verdict was reached without fixing randomness: generate several samples before comparing; one output is not enough to judge an exclusion.
- Existing MIDI was used to prove a successful exclusion: those tracks were not generated with negative prompts and can only serve as workflow comparisons, not capability evidence.
- The platform has no negative feature but attempts continue: use a positive arrangement such as solo piano or no vocals, reject unsuitable candidates, and verify asset permissions where editing or separation is needed.

## Exercise and acceptance criteria

Pick a target ensemble, write the positive description first, then run a with-and-without-exclusion comparison on a platform that supports exclusions, changing one item at a time and keeping both outputs. Criteria: capability was confirmed and recorded honestly; the positive description is identical in both runs; only one exclusion changed; the record notes whether the target decreased and whether other parts suffered; several samples were compared where randomness could not be fixed; and without a negative feature a positive arrangement plus filtering was used with permissions checked. Keep prompts, outputs and the verdict together, and ask another reader to restate your conclusion from the record alone; if they must ask which item had the effect, the comparison is not clean enough.
:::
