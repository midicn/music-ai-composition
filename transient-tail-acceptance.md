---
id: "transient-tail-acceptance"
site: "ai"
cat: "E"
title: "瞬态与尾音验收"
title_en: "Transient and Tail Acceptance"
summary: "用单变量对照测瞬态与尾音，定通过线再决定要不要返工。"
summary_en: "Measure transient and tail with a one-variable test, set a pass line, then decide whether to rework."
level: "core"
tags: ["瞬态", "尾音", "验收", "实测"]
tags_en: ["transient", "tail", "acceptance", "measurement"]
alias: ["瞬态验收", "尾音检查", "transient tail test"]
order: 292
links: []
sources:
  - https://www.izotope.com/en/products/rx.html
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
  - https://tech.ebu.ch/publications/r128
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页用可复现的瞬态与尾音测量流程作证据，给出输入、变量、记录字段与通过线；固定曲目试听和浏览器合成音都不冒充模型输出，也不作为能力证明。"
---

::: zh
## 读者前提与学习目标

瞬态决定一个音是否打得准，尾音决定它是否收得干净。这一页是实测条目，面向已经有一段有权使用的音效或分轨、并能在音频工程里对齐样本的人。读完应能固定输入、一次只改一个变量、记录可复核的字段，并按事先写好的通过线决定接受还是返工。目标不是证明某个工具更强，而是让同一段声音在不同处理下的差别可以被别人复算。

## 本页的证据边界

本页所有结论来自你自己的测量记录，不来自宣传页或示意图。浏览器里实时合成的波形只是讲解时序的示意，不是模型输出，也不能当作能力证据；曲库里的现成曲目只能用来练习流程，不能代替对你自己素材的验收。配图是混音检查流程示意，不是任何产品的界面。易变的功能与规格按 2026-11-29 核验日记录，过期重新核对。

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 输入与变量

固定输入写清五件事：素材来源与许可、文件名与校验值、采样率与位深、声道数、截取的时间范围。每次实验只改一个变量，候选变量包括起音处理、衰减时间、混响发送量、门限和淡出长度。变量取值写成离散档位，例如衰减时间只取三个档，其余条件保持不动。对照基线记为 A0，改动版本按变量与档位命名，例如 B1、B2。若两个变量必须同时改，就拆成两轮，不允许把混合结果当成单变量证据。

## 记录字段

每条记录至少写九项：版本名、改动变量与档位、输入校验值、起音时刻、峰值到达时刻、尾音衰减到阈值所需时间、噪声底、是否出现可闻残留、听感备注。起音与峰值用工程里的样本位置记录，尾音阈值写清是低于峰值多少分贝。噪声底记未播放时的本底电平。听感备注只写可观察现象，例如第二个字头被吃掉，不写更自然这类结论。记录表留在项目里，和音频文件一起归档。

## 可执行步骤

第一步，复制一份原始素材并计算文件校验值，确认输入未被改动。第二步，在唯一监听系统上设定固定电平，不做响度竞赛，先听 A0 并记录基线。第三步，只读波形与包络，标出起音点、峰值点和尾音结束点，不先播放处理链。第四步，只改第一个变量的一个档位，导出 B1，不改其他参数。第五步，用同一电平随机播放 A0 与 B1，先判断瞬态是否变清晰、尾音是否变干净，再看数值。第六步，换下一档做 B2，重复记录。第七步，把通过线逐项对照记录表，写下接受、返工或重录的决定。第八步，把 A0、B1、B2 与记录表一起归档。

## 具体案例：一个短促命中音的返工决定

虚构项目有一条 0.4 秒的界面命中音，A0 起音拖了约 12 毫秒，尾音在 0.38 秒处仍有可闻残留，需求是起音在 5 毫秒内成立、尾音在 0.25 秒前低于峰值 40 分贝。第一轮只改起音包络的攻击时间，B1 把起音压到 4 毫秒，尾音不变；记录显示瞬态达标但残留仍在。第二轮回到 A0，只改尾音淡出长度，B2 把淡出缩到 0.22 秒，起音回到原样；记录显示尾音达标但瞬态仍拖。第三轮在 B2 基础上只改起音包络，得到 B3，两项同时达标。结论不是某个插件有效，而是两轮单变量实验定位了两个独立问题，合并改动有据可查。

## 失败案例与排查

最常见的失败是同时改三四个参数后听到改善，却无法说清是哪一项起作用，下一批素材又复现不出来；排查方法是回到 A0，按变量逐项重做。第二种是拿更响的版本当更清楚，峰值被提高后瞬态看似更硬，实则改变了电平条件；排查方法是对照前先做电平匹配。第三种是用不同监听系统得出相反结论，耳机上干净的尾音在小音箱上变成突兀截断；排查方法是固定监听系统并把设备写进记录。第四种是把浏览器合成音或曲库曲目当模型能力证据；排查方法是只用有权素材的真实导出做验收。

## 通过线与验收

通过线在实验开始前写死，不在看到结果后补写。建议至少三条：瞬态在约定毫秒数内成立，尾音在约定时间前低于约定分贝，且随机对照中另一名听者能指出目标音的起音位置。任何一条不过就标返工，并写明改哪个变量；若原始素材本身起音缺失或尾音含不可修的噪声，就标重录而不是继续叠处理。验收时核对输入校验值未变、变量与档位一一对应、记录表无空缺。评分口径可对照[生成结果评估量表](../evaluation-rubric/)，分轨层面的核对见[分轨相加核对](../lab-stem-sum-check/)与[响度对齐实测](../lab-loudness-match/)。

## 练习与交付

选一段有权使用的短音效，写出你自己的通过线，然后做两轮单变量实验：第一轮只改起音，第二轮只改尾音。每轮保留 A0 与至少一个 B 版本，填完整记录表，并另请一人不知道版本名地做随机对照。交付原始文件与校验值、两轮记录表、版本音频各一份、以及一页写明接受或返工的决定。通过标准是：他人仅凭记录表就能复现你的实验顺序，通过线未被事后修改，决定能落到具体变量。把分类需求接进来可先读[音效分类与任务单](../sound-design-taxonomy/)。
:::

::: en
## Prerequisites and learning goals

A transient decides whether a hit lands; a tail decides whether it cleans up. This is a measurement entry for readers who already have an authorised effect or stem and can align samples in an audio session. By the end you should be able to fix the input, change one variable at a time, record checkable fields and decide accept or rework against a pass line written in advance. The goal is not to prove one tool is stronger, but to make the difference between treatments recalculable by someone else.

## Evidence boundary of this page

Every conclusion here comes from your own measurement record, not from a marketing page or a diagram. A waveform synthesised in the browser only illustrates timing; it is not model output and cannot serve as capability evidence. Library tracks can practise the procedure but cannot replace acceptance of your own material. The diagram shows a mixing check flow, not any product interface. Volatile features and specifications are recorded with a verification date of 2026-11-29 and must be rechecked when that date passes.

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Input and variable

The fixed input records five things: source and licence of the material, file name and checksum, sample rate and bit depth, channel count, and the extracted time range. Each run changes exactly one variable. Candidate variables are attack shaping, decay time, reverb send, gate threshold and fade-out length. Write variable values as discrete steps, for example three decay settings only, and leave everything else untouched. Label the baseline A0 and name changed versions after the variable and step, such as B1 or B2. If two variables must change together, split them into two rounds; a mixed result is not one-variable evidence.

## Fields to record

Each record holds at least nine items: version name, changed variable and step, input checksum, attack time, time to peak, tail decay time to threshold, noise floor, presence of audible residue, and a listening note. Record attack and peak as sample positions in the session. State the tail threshold as decibels below peak. Record the noise floor as the level with nothing playing. Write listening notes as observable events, such as the second consonant is swallowed, never as a verdict such as more natural. Keep the record table in the project and archive it with the audio files.

## Executable steps

Step one, copy the original material and compute its checksum to confirm the input is untouched. Step two, set a fixed level on a single monitoring system, avoid loudness racing, hear A0 and log the baseline. Step three, read the waveform and envelope only, mark attack, peak and tail end, and do not audition the processing chain yet. Step four, change one step of one variable only, export B1 and change nothing else. Step five, play A0 and B1 at the same level in random order, judge transient clarity and tail cleanliness before looking at numbers. Step six, move to the next step as B2 and repeat the record. Step seven, compare the record table against the pass line and write accept, rework or re-record. Step eight, archive A0, B1, B2 and the record table together.

## Concrete case: a rework decision for a short hit

A fictional project has a 0.4-second interface hit. In A0 the attack smears for about 12 milliseconds and the tail stays audible at 0.38 seconds; the brief requires an attack within 5 milliseconds and a tail below 40 dB from peak before 0.25 seconds. Round one changes only the attack envelope: B1 reaches 4 milliseconds while the tail stays. The record shows the transient passes but residue remains. Round two returns to A0 and changes only fade-out length: B2 shortens the fade to 0.22 seconds with the attack left alone; the record shows the tail passes but the transient still smears. Round three takes B2 and changes only the attack envelope to produce B3, where both pass. The conclusion is not that one plug-in works, but that two rounds of one-variable testing located two independent problems and made the combined change traceable.

## Failure cases and troubleshooting

The most common failure is changing three or four parameters at once, hearing an improvement and being unable to say which one mattered, so the next batch cannot be reproduced; fix it by returning to A0 and redoing variables one by one. The second is treating a louder version as clearer, where a raised peak makes the transient seem harder but changes the level condition; fix it by matching level before comparison. The third is reaching opposite conclusions on different monitoring systems, where a tail clean on headphones becomes an abrupt cut on a small speaker; fix it by fixing the monitoring system and recording the device. The fourth is treating browser-synthesised sound or a library track as model capability evidence; fix it by accepting only real exports of authorised material.

## Pass line and acceptance

Write the pass line before the experiment, not after seeing results. Suggest at least three conditions: the transient is established within an agreed number of milliseconds, the tail falls below an agreed decibel level before an agreed time, and in a randomised comparison a second listener can identify the target hit’s attack point. Any failure is marked rework with the responsible variable named; if the source itself lacks an attack or contains an unrepairable noisy tail, mark re-record rather than stacking more processing. At acceptance, check that the input checksum is unchanged, variables and steps map one to one, and the record table has no blanks. For scoring, see the [generation evaluation rubric](../evaluation-rubric/); for stem-level checks see [stem sum check](../lab-stem-sum-check/) and [loudness matching test](../lab-loudness-match/).

## Exercise and deliverable

Choose a short authorised effect and write your own pass line, then run two one-variable experiments: one changing only attack, the other only tail. Keep A0 and at least one B version per round, fill the complete record table, and ask another person who does not know version names to run a randomised comparison. Deliver the original file and checksum, both record tables, the version audio and a one-page accept-or-rework decision. Pass when another person can reproduce your experiment order from the record table alone, the pass line was not edited after the fact, and the decision names a specific variable. To connect the brief first, read [sound design taxonomy and brief](../sound-design-taxonomy/).
:::
