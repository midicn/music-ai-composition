---
id: "blind-listening-tests"
site: "ai"
cat: "H"
title: "盲听测试"
title_en: "Blind Listening Tests"
summary: "盲听要做的只有三件事，去标签、对电平、随机顺序"
summary_en: "A blind test needs three things, no labels, matched levels, random order."
level: "core"
tags: ["盲听", "电平匹配", "偏差", "测试"]
tags_en: ["blind test", "level matching", "bias", "testing"]
alias: ["盲听", "A/B 测试", "blind A/B"]
order: 2
links: ["[[glossary:loudness-normalization]]", "[[glossary:reference-track]]", "[[glossary:timbre]]"]
instances: []
sources:
  - https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en
  - https://www.itu.int/rec/r-rec-bs.1534/en
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页证据来自主观听测方法标准与可复算的操作步骤；固定播放某条 MIDI 无法随机化、等电平或去标识，不能证明盲听是否成立。"
---

::: zh
盲听失败，多数不是听不出来，而是测试本身不成立。你知道哪条是 AI、哪条是自己做的、哪条是第二版，判断就已经偏了；再加上电平差一两个 dB，更响的那条几乎总被选为好。本页用可核查的方法和可复算的步骤，把偏好从差异里分离出来。

## 问题：为什么测试不成立

一次只对比一对、听一遍就下结论，得到的多半是偏好，不是差异。偏差主要有三个来源：看见标签会去找证据支持已知答案，这是确认偏差；响一点显得更清楚、更有细节，电平差伪装成音质差；固定播放顺序让第一条占先。本页不提供任何曲目试听，因为固定播放某条 MIDI 无法随机化、等电平或去标识，不能作为盲听是否成立的证据。判断依据只取自主观听测方法标准与下面这些可核查的操作步骤。

## 读者前提与学习目标

前提：你能导出两条以上、起点与长度相同的音频片段，并有一位可帮忙打乱文件名的合作者。学完后你应能做到四件事：写出一个可复算的盲听流程；用整体响度而非峰值对齐电平；用十次试验判断差异是否可听；把失败原因归到标签、电平或顺序中的一类。

## 为什么要盲听

人判断声音时依赖上下文，看见标签就会去找证据支持已知答案。电平差也会伪装成音质差，响一点显得更清楚、更有细节。盲听要做的只有三件事，去掉标签、对齐电平、随机顺序。这样得到的答案才关于声音，而不是关于你希望谁赢。方法框架参考 ITU-R BS.1116-3 与 ITU-R BS.1534 两份主观听测标准，本页只讲可操作的部分，不代替标准全文。

## 可执行步骤

1. 取样：从同一段落截十五到三十秒，起点相同、长度相同。
2. 对齐：用整体响度对齐，不要用峰值；试听增益只用于比较，不写回原文件。
3. 去标识：文件改成 A、B 这类中性名，清除元数据中的作者、版本与生成来源。
4. 随机：由别人打乱顺序；出题者不担任听者，否则再随机也白费。
5. 定题：事先声明是辨别测试（必须二选一）还是偏好测试（允许都不选），两者不能混。
6. 试验：每对至少听十次；十次里赢不到八次，就当作听不出。
7. 对照：先用一个明显差异做对照，例如把高频砍掉三 dB，确认这套流程能测出来。
8. 记录与停止：答案先写在纸上再讨论；整场控制在二十分钟内，耳朵累了就停。

## 图示：盲听流程

```image
{"src":"assets/images/blind-listening-protocol.svg","alt":"盲听流程依次经过等电平样本、去标识随机排序、独立打分、揭盲核对和归档，旁边标出响度差、文件名泄露和自评三种常见失效。","alt_en":"A blind-listening flow moves through level-matched samples, de-identification, random ordering, independent scoring, unblinding and archiving, with three common failures marked.","caption":"自绘示意图：先去掉名字和预期，再讨论哪一条更好。","caption_en":"Original diagram: remove names and expectations before judging which take is better.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次十次对照

比较两条三十秒候选时，先按积分响度对齐到同一目标，重命名成 A 与 B，由合作者打乱顺序。十次试验里 A 胜七次、B 胜三次，按八次门槛判为听不出差异，此时不应宣称 A 更好。再做对照：把 A 的高频砍掉三 dB 重测十次，若仍然只有七次，说明样本或流程不足以分辨，需要回头检查电平与样本长度，而不是继续执行正式测试。

| 环节 | 记录值 | 判定 |
|---|---|---|
| 样本 | 同一段落 30 秒，起点一致 | 成立 |
| 电平 | 积分响度对齐，不用峰值 | 成立 |
| 标识 | A / B，元数据已清除 | 成立 |
| 顺序 | 由合作者随机 | 成立 |
| 正式试验 | A 胜 7 / 10 | 听不出 |
| 对照试验 | 高频砍 3 dB 后胜 7 / 10 | 流程需复查 |

## 失败案例与排查

- 更响的那条总赢：用积分响度重新对齐，检查是否误用了峰值电平。
- 文件名泄露，例如 v2_final.wav：统一改为 A / B，并清除元数据。
- 出题者自己听：换一位不知情的听者，或让出题者只负责准备文件。
- 一次就下结论：补到十次，并先用明显差异做对照，确认流程有效。
- 把偏好当差异：先声明问题类型；辨别必须二选一，偏好允许都不选。
- 越听越不确定：整场超过二十分钟，休息后再测，不靠疲劳状态下结论。

## 练习与验收标准

选两条同一段落的候选，按上面八个步骤做一次盲听，交付一份流程记录、一张十次试验表和一段对照结论。验收标准是：样本起点与长度一致；写明积分响度目标值；文件名中性且元数据已清除；顺序由他人随机；每对十次且有对照；结论只在听得出与听不出之间二选一，不掺入偏好；全程不超过二十分钟。做到这些，你得到的答案才关于声音本身。
:::

::: en
Blind tests usually fail because the test is invalid, not because the listener cannot hear. You know which file is AI, which is yours, which is version two, and the judgement is already bent. Add a one or two dB level difference and the louder file wins almost every time. This page uses verifiable methods and reproducible steps to separate preference from difference.

## The problem: why the test fails

One pair, one listen, one conclusion produces preference, not difference. Bias comes from three main sources: a visible label sends you looking for evidence supporting the answer you already hold; louder seems clearer and more detailed, so a level gap masquerades as a quality gap; a fixed play order gives the first file an advantage. This page offers no track audition, because fixed playback of one MIDI cannot randomise, level-match or de-identify anything, and therefore cannot prove whether a blind test is valid. The evidence is limited to subjective-testing standards and the checkable steps below.

## Prerequisites and learning goals

You need two or more clips with the same start point and length, plus a collaborator who can shuffle filenames. By the end you should be able to write a reproducible blind-test protocol; align level by integrated loudness rather than peak; decide with ten trials whether a difference is audible; and classify a failure as a label, level or order problem.

## Why blind

Listening depends on context. A visible label sends you looking for evidence of the answer you already hold. Level differences also masquerade as quality, since louder seems clearer and more detailed. A blind test only has to do three things, remove labels, match level, randomise order. Then the answer is about sound rather than about who you want to win. The framework follows ITU-R BS.1116-3 and ITU-R BS.1534, two subjective-testing standards; this page covers the operational part and does not replace the full texts.

## Executable steps

1. Sample: cut fifteen to thirty seconds from the same section, with the same start point and length.
2. Align: match integrated loudness, not peak; use listening gain for comparison only and never write it back to the files.
3. De-identify: rename files A and B, and strip author, version and generation source from metadata.
4. Randomise: let someone else shuffle the order; the test setter must not be the listener.
5. Fix the question: state in advance whether this is discrimination (a forced choice) or preference (no preference allowed), and never mix the two.
6. Run trials: at least ten per pair; fewer than eight wins out of ten counts as no audible difference.
7. Add a control: first introduce an obvious difference, such as a three dB high cut, to prove the setup can detect it.
8. Record and stop: write answers down before discussing them; keep the session under twenty minutes and stop when ears tire.

## Diagram: the blind-listening flow

```image
{"src":"assets/images/blind-listening-protocol.svg","alt":"盲听流程依次经过等电平样本、去标识随机排序、独立打分、揭盲核对和归档，旁边标出响度差、文件名泄露和自评三种常见失效。","alt_en":"A blind-listening flow moves through level-matched samples, de-identification, random ordering, independent scoring, unblinding and archiving, with three common failures marked.","caption":"自绘示意图：先去掉名字和预期，再讨论哪一条更好。","caption_en":"Original diagram: remove names and expectations before judging which take is better.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: ten trials

Compare two thirty-second candidates. First match them to one integrated-loudness target, rename them A and B, and let a collaborator shuffle the order. If A wins seven of ten trials and B wins three, the eight-win threshold says the difference is inaudible; do not claim A is better. Then run a control: cut A's high frequencies by three dB and repeat ten trials. If it still wins only seven, the sample or the setup cannot resolve the difference, so recheck level and sample length before running the real test.

| Stage | Recorded value | Verdict |
|---|---|---|
| Sample | Same 30-second section, identical start | Valid |
| Level | Integrated loudness matched, no peak matching | Valid |
| Labels | A / B, metadata stripped | Valid |
| Order | Shuffled by collaborator | Valid |
| Main trials | A wins 7 / 10 | No difference |
| Control trials | 7 / 10 after a 3 dB high cut | Setup needs review |

## Failure cases and troubleshooting

- The louder file always wins: re-align by integrated loudness and check that peak level was not used.
- Filenames leak, for example v2_final.wav: rename to A / B and strip metadata.
- The setter also listens: use a naïve listener, or let the setter only prepare files.
- A conclusion after one listen: run ten trials and prove the setup with an obvious control first.
- Preference treated as difference: declare the question type first; discrimination forces a choice, preference allows none.
- Confidence drops as the session goes on: the session has passed twenty minutes; rest and retest instead of deciding while fatigued.

## Exercise and acceptance criteria

Pick two candidates from the same section and run one blind test through the eight steps. Submit a protocol record, a ten-trial table and a control conclusion. Pass when the sample start and length match; the integrated-loudness target is written down; filenames are neutral and metadata is stripped; order was shuffled by someone else; ten trials and a control exist; the conclusion chooses only between audible and inaudible, with no preference mixed in; and the whole session stayed under twenty minutes. Then your answer is about the sound itself.
:::
