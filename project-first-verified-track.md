---
id: "project-first-verified-track"
site: "ai"
cat: "A"
title: "第一段可验证曲"
title_en: "A First Verifiable Track"
summary: "从需求到第一段可交付曲：冻结验收、生成候选、盲听筛选、导出归档"
summary_en: "Turn a brief into a first verifiable track: freeze acceptance, generate candidates, screen by listening and archive a checkable package."
level: "core"
tags: ["项目", "验收", "交付", "候选"]
tags_en: ["project", "acceptance", "delivery", "candidates"]
alias: ["第一段曲", "首个项目", "可验证曲", "first track"]
order: 307
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["需求分析", "候选筛选", "导出归档"]
tool_verified: "2026-11-29"
links: ["[[glossary:stems]]", "[[glossary:lufs]]", "[[glossary:true-peak]]"]
instances: []
sources:
  - https://help.suno.com/en/
  - https://www.copyright.gov/ai/
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
  - https://studiopartner.netflix.net/studio/branded-sound-mix-spec-and-best-practices
updated: "2026-11-29"
example_mode: "references"
example_basis: "第一段曲子要能交付而不是自我欣赏：本页用冻结的需求、候选记录、测量值和文件清单作证据，说明每一步都能被第三方复核，而不是靠试听的主观印象判断完成。"
---

::: zh
第一段可验证曲不是先做出来再听，而是先把验收写清楚再动手。新手最容易把试听满意当成完成，结果交付时说不清改了什么、用了什么参数、权利范围多大。本页把整个过程拆成规格、候选、筛选、导出、归档五段，每段都有可勾选的产出与通过判据。

## 需求长什么样

典型需求是一段三十秒的片头曲：立体声 WAV，48 kHz、24 bit；要一条母版、一条伴奏、三条分轨、一条十五秒短版，加一份说明与一份权利记录，共八个文件；响度按 -16 LUFS 整合、真峰值不高于 -1 dBTP。验收人是不参与制作的一方，只凭清单和说明就能打开文件、重放分轨、说出权利范围。需求里每个数字都要写进同一张规格表，后面所有步骤都引用这张表，口头需求不算数。

## 读者前提与学习目标

前提：你能写一段风格描述与歌词，能把 WAV 导入任意编辑软件，知道从哪里看采样率与响度。学完后你应做到四件事：把口头需求抄成可勾选的规格表；用同一份提示生成四个候选并留下参数记录；按固定规则盲听选出一条并只改一个变量复测；导出八个文件并让陌生人凭说明完成验收。

## 输入清单与前置条件

开工前需要齐备六项：一份冻结的规格表（时长、采样率、位深、文件清单、响度、验收人）；一段风格描述与结构标注；一份权利说明（用途、地域、期限、是否商用）；一份固定的随机种子列表；一台能播放和导出 WAV 的机器；一个能测 LUFS 与真峰值的工具。缺规格表会边做边改需求；缺权利说明会让交付卡在最后一步；缺种子列表则无法复现同一候选。任何一项缺失时先补齐再生成，不要带着缺口开工。

## 边界与约束

生成工具只产出候选，不替你做验收；平台条款不等于著作权转让，清单也不构成法律意见。分轨从工程内部按总线导出，不用分离工具从成品里再拆一次，后者得到的不是原始分轨。响度目标按投放媒介确定，易变的平台规格以 2026-11-29 核验为准，不写永久承诺。每轮只改一个变量，否则无法判断是哪一项起作用。本页不讨论声音原理与乐理，只讨论从需求到可复核交付的闭环。

## 可执行步骤

1. 把需求抄成规格表，逐行确认时长、采样率、位深、文件数量与响度目标。
2. 写风格描述与结构标注，准备固定种子列表，记录工具版本与核验日。
3. 用同一份提示生成四个候选，每个候选单独存目录，记录种子与参数。
4. 把四个候选等电平、去标识、随机排序，请一位不参与制作的人独立打分。
5. 选最高分的一条，只改一个变量复测一次，确认改动有效后冻结版本。
6. 从同一工程导出母版、伴奏、三条分轨与十五秒短版，统一 48 kHz、24 bit。
7. 测量响度与真峰值，填元数据、权利说明与 readme，生成校验值并归档。

## 图示：先写验收再生成

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"自绘示意图：先把共同验收的标准写清楚，再开始生成音乐。","caption_en":"Original diagram: define shared acceptance criteria before generating music.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一条三十秒片头曲

某片头项目规格表写：三十秒、48 kHz、24 bit 立体声、四个候选、一条选中、一次单变量复测、八个交付文件、响度 -16 LUFS、真峰值不高于 -1 dBTP。生成四个候选后等电平盲听，选出编号 C3 的一条；把速度从 100 BPM 改到 110 BPM 复测一次，确认更贴合画面后冻结。导出八件：母版、伴奏、鼓、贝斯、其他分轨各一条（每条三十秒，约 8.64 MB）、十五秒短版一条（约 4.32 MB）、readme 一份、权利说明一份。母版测得 -16.1 LUFS、真峰值 -1.0 dBTP；三条分轨相加与母版差 0.1 dB 以内；单声道不塌陷。全包连同校验值归档，三个月后要求改短版时从同一版本继续，而不是重新找文件。

## 失败案例与排查

- 输入：规格表没写投放媒介，按流媒体做响度却拿去广播：开工前核对媒介，不同媒介分别出版。
- 输入：种子没记录，同一提示再也抽不到同一条：每个候选记录种子、工具版本与核验日。
- 工具：从成品用分离工具再拆分轨，串音且无法重混：回到工程按总线导出原始分轨。
- 工具：响度靠整体增益硬凑，真峰值超限：用限幅把真峰值压到 -1 dBTP 以下再测一次。
- 权利：权利说明没写地域与期限，法务卡住：在规格表里把用途、地域、期限、是否商用逐项写全。
- 交付：readme 没写改了哪个变量，客户要求复现时说不清：每次改动记录变量名与前后值。

## 练习与验收标准

选一段三十秒素材，按上面的规格表走完整流程，交给一位没参与制作的人。验收标准是八个文件数量与命名逐项对上；采样率 48 kHz、位深 24 bit；母版整合响度在 -16 LUFS 上下 0.5 LU 内、真峰值不高于 -1 dBTP；分轨相加与母版差不超过 0.1 dB；单声道不塌陷；候选记录含四个种子与工具版本；改动记录写明唯一变量；权利说明含用途、地域、期限；校验值可复核。对方若需要问你才能打开工程或复现改动，就不算通过。
:::

::: en
A first verifiable track is not something you make and then listen to; it is something whose acceptance you write down before you start. The common mistake is treating a satisfying audition as completion, then discovering at delivery that nobody can say what changed, which parameters were used, or how wide the rights are. This page splits the work into specification, candidates, screening, export and archive, each with a checkable output and a pass criterion.

## What the brief looks like

A typical brief is a thirty-second opener: stereo WAV at 48 kHz and 24 bit; one master, one backing, three stems and a fifteen-second cut, plus a readme and a rights note, eight files in all; loudness of -16 LUFS integrated with true peak no higher than -1 dBTP. The acceptor is someone who did not make the track and can open the session, replay the stems and state the rights scope using only the list and readme. Every number goes into one specification table that all later steps reference; a verbal request does not count.

## Prerequisites and learning goals

You can write a style description and lyrics, import a WAV into any editor, and find sample rate and loudness readings. By the end you should be able to turn a verbal request into a checkable specification table; generate four candidates from one prompt with parameter records; screen them blind under a fixed rule and change one variable on the retest; and export eight files so that a stranger can complete the acceptance from the readme alone.

## Input checklist and prerequisites

Six inputs must be ready: a frozen specification table (duration, sample rate, bit depth, file list, loudness, acceptor); a style description with section marks; a rights note (use, territory, term, commercial status); a fixed list of random seeds; a machine that can play and export WAV; and a tool that measures LUFS and true peak. Without the table the brief keeps changing; without the rights note delivery stalls at the last step; without seeds the same candidate cannot be reproduced. Fill any gap before generating rather than starting with one.

## Boundaries and constraints

The generator produces candidates, not acceptance; platform terms are not a copyright assignment, and a checklist is not legal advice. Stems come from session buses, not from a separation tool run on the finished mix, because that output is not the original stem. Loudness targets follow the intended medium, and volatile platform specifications are checked on 2026-11-29 rather than promised permanently. Change only one variable per round, or you cannot tell which one mattered. This page does not cover sound theory or music theory, only the closed loop from brief to reproducible delivery.

## Executable steps

1. Copy the request into a specification table and confirm duration, sample rate, bit depth, file count and loudness line by line.
2. Write the style description and section marks, prepare fixed seeds, and record tool version and verification date.
3. Generate four candidates from one prompt, store each in its own folder, and record seed and parameters.
4. Level-match, de-identify and randomise the four candidates, then ask one person outside production for an independent score.
5. Take the highest score, change one variable for a single retest, confirm the change helped, and freeze the version.
6. Export the master, backing, three stems and fifteen-second cut from the same session at 48 kHz and 24 bit.
7. Measure loudness and true peak, fill metadata, rights note and readme, generate a checksum and archive.

## Diagram: define acceptance before generating

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"自绘示意图：先把共同验收的标准写清楚，再开始生成音乐。","caption_en":"Original diagram: define shared acceptance criteria before generating music.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a thirty-second opener

The specification table states thirty seconds, 48 kHz, 24 bit stereo, four candidates, one selected, one single-variable retest, eight delivered files, -16 LUFS and true peak no higher than -1 dBTP. After level-matched blind listening, candidate C3 wins; tempo changes from 100 BPM to 110 BPM for one retest, and it fits the picture better, so the version is frozen. Eight items are exported: master, backing, drums, bass and other stems, each thirty seconds and about 8.64 MB; one fifteen-second cut of about 4.32 MB; one readme; one rights note. The master measures -16.1 LUFS and -1.0 dBTP true peak; the three stems sum to the master within 0.1 dB; mono does not collapse. The whole package and its checksum are archived, so a later request to revise the short cut continues from the same version instead of restarting the search for files.

## Failure cases and troubleshooting

- Input: the medium is not in the table and a streaming loudness target is used for a broadcast placement: confirm the medium before starting and master separately for each one.
- Input: seeds are not recorded and the same prompt never yields the same take again: record the seed, tool version and verification date for every candidate.
- Tool: stems are split again from the finished mix, causing bleed and no usable remix: return to the session and export the original stems from their buses.
- Tool: loudness is forced with overall gain and the true peak exceeds the limit: apply limiting until true peak is below -1 dBTP, then measure again.
- Rights: the note omits territory and term and legal review blocks release: state use, territory, term and commercial status in the specification table.
- Delivery: the readme does not say which variable changed and the client cannot reproduce it: record the variable name and before and after values for every revision.

## Exercise and acceptance criteria

Take a thirty-second piece and run the whole flow against the specification above, then hand it to someone outside production. Pass when eight files match the list in count and name; sample rate is 48 kHz and bit depth 24 bit; the master is within 0.5 LU of -16 LUFS integrated with true peak no higher than -1 dBTP; stems sum to the master within 0.1 dB; mono does not collapse; candidate records contain four seeds and the tool version; the change record names a single variable; the rights note states use, territory and term; and the checksum verifies. If that person must ask you to open the session or reproduce the change, the package has not passed.
:::
