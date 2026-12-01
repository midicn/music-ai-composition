---
id: "project-evaluation-gate"
site: "ai"
cat: "H"
title: "候选验收闸门"
title_en: "Candidate Acceptance Gate"
summary: "把四维打分变成可复核的交付闸门"
summary_en: "Turn four-dimension scoring into a reproducible delivery gate."
level: "core"
tags: ["验收", "评估", "盲听", "权利"]
tags_en: ["acceptance", "evaluation", "blind review", "rights"]
alias: ["候选验收", "验收闸门", "acceptance gate"]
order: 313
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["验收", "评分", "盲听复核"]
tool_verified: "2026-11-29"
links: ["[[glossary:lufs]]", "[[glossary:true-peak]]", "[[glossary:stems]]"]
instances: []
sources:
  - https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en
  - https://www.copyright.gov/ai/
  - https://studiopartner.netflix.net/studio/branded-sound-mix-spec-and-best-practices
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页依据固定听辨条件、四维评分门槛与双人盲听复核流程，以及可核查的权利核对记录，不依赖任何曲目试听或模型输出示范。"
---

::: zh
一个候选能不能交付，不取决于它听起来抓不抓人，而取决于它能不能通过同一套可复核的闸门。本页把候选验收做成一个有输入、有流程、有记录、有退回路径的项目：四份候选，三次听辨，四个维度，两名复核人，最后只留一份通过记录。

另外两条项目型案例分别处理[MIDI 编曲交付](../project-midi-arrangement/)与[提示词版本管理](../project-prompt-versioning/)，三者共用同一套闸门思路。

## 项目需求与交付目标

客户要一条三十秒广告配乐，需要在四份候选里选出一份可交付版本，并交出能证明这个选择的记录。验收不是把一句主观好感写进结论，而是让第三方拿同样的文件按同一套规则重做一遍，还能得到同样的判定。交付物共五件：四维评分表、忽略清单、盲听复核记录、权利核对记录、最终版本与版本号。

## 输入清单与读者前提

输入包括四份三十秒候选音频（48 kHz、24 bit）、一份冻结的需求单（用途、时长、段落、响度口径）、一份来源与授权说明、两名未参与生成的复核人、一套固定监听环境。前提是你能在同一系统、同一音量下反复播放候选，并能写明每次听辨的版本、参数与日期。学完后你应能：把需求单拆成硬门与可选项；按四遍顺序听辨；用一分、三分、五分给四个维度打分并写理由；在一分出现时启动双人盲听；产出一份别人能复核的闸门记录。

## 约束、工具与权利边界

硬门先于听感：用途、媒介、地区、期限、素材来源、声音同意、模型条款、署名披露，任一为否就阻断，任一未知就待确认。分数是筛子，不是法律意见，也不是作品排名。响度与真峰值按投放规格测量，不拿流媒体目标套广播投放。平台条款不等于著作权转让，清单也不构成法律保证；权利维度出现一分时必须暂停交付并单独核对，不能与其他维度平均加权。

## 可执行流程

1. 冻结需求单，写清用途、时长、段落、响度口径与修改轮次。
2. 收齐四份候选与来源说明，核对采样率与位深一致，编号 C1 至 C4。
3. 固定监听条件：同一系统、同一音量、同一时间段，每份候选听三遍。
4. 第一遍听形式，第二遍听和声，第三遍听演奏与音色，第四遍听混音，按层记录。
5. 用四维量表给每份候选打分：可用性、可改性、一致性、权利，只取一分、三分或五分，每项写一句理由。
6. 写忽略清单：响度、单声道兼容、个别错音、混响量、立体声宽度列为后期项，不参与取舍。
7. 任一维度得一分就暂停交付，启动两名复核人的盲听；复核确认后退回重做，不做平均。
8. 权利维度必须核对到五分才放行；未知项补齐证据后再判，不靠推测填分。
9. 填闸门记录，归档四份候选与全部评分，给通过版本写版本号与校验值。

## 图示：四维评分与闸门

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 贯穿案例：四份候选的数值账

四份候选编号 C1 至 C4，每份听三遍，共十二次听辨；每份打四个维度，共十六条评分。闸门规则只有两条：任一维度得一分就暂停并做双人盲听；权利维度不到五分不得放行。C1 得五、三、三、三，权利证据未齐，判待确认。C2 得五、一、一、五，可改性与一致性都是一分，暂停，两名复核人独立听后确认断点在第二十四秒的音色切换，退回重做。C3 得五、三、五、五，可改性三分是因为没有分轨，客户书面确认不再修改后放行。C4 得三、三、五、三，可用性三分因为段落进入点偏晚，权利三分因为来源未核清，判待确认。最后通过的是 C3。四份候选的结果是一份通过、两份待确认、一份退回，数字对得上：十二次听辨、十六条评分、两名复核人、一次退回、一处权利核对。

## 评分表与闸门记录

| 候选 | 可用性 | 可改性 | 一致性 | 权利 | 判定 |
|---|---|---|---|---|---|
| C1 | 5 | 3 | 3 | 3 | 待确认：权利证据未齐 |
| C2 | 5 | 1 | 1 | 5 | 暂停，双人盲听后退回 |
| C3 | 5 | 3 | 5 | 5 | 通过，客户确认无需再改 |
| C4 | 3 | 3 | 5 | 3 | 待确认：形式与权利 |

每条分数后面都要有一句理由和一处证据位置。记录里还要写明十二次听辨的时间、监听系统与复核人签名；没有证据的分数不算数。

## 失败案例与排查

- 输入未冻结，客户中途改时长：回到需求单，改动另起版本，四份候选重新编号，不在旧版本上叠加。
- 候选采样率不一致，听感被重采样带偏：导出前统一 48 kHz 与 24 bit，重新编号再听。
- 只凭第一遍好感定案：按四遍顺序重听，第一遍禁止评价响度与立体声宽度。
- 想用混音盖结构断点：前四层出现一分就退回，后期项只进忽略清单。
- 把权利当加权项平均：权利是硬门，一分暂停、三分待确认、五分放行，不与其他维度求平均。
- 只发最终文件，没有评分与理由：把评分表、忽略清单、盲听记录、权利记录与版本包一起归档，第三方才能复核。

## 练习与第三方复核验收

选四份你手上的候选，按流程完成十二次听辨、十六条评分，交给一位没参与的人。对方只凭归档材料要能复述四件事：每份候选的判定、C2 为什么退回、C3 为什么能放行、权利证据放在哪里。验收标准是文件与编号齐全；每项分数只取一分、三分或五分且各带一句理由；每个一分都有双人盲听记录；权利维度到五分才放行；忽略清单至少五项；版本与校验值可复核；第三方结论与你一致。对方若需要问你才能复述，这份闸门记录就没有通过。
:::

::: en
Whether a candidate can ship does not depend on how catchy it sounds, but on whether it passes a reproducible gate. This page treats candidate acceptance as a project with inputs, a workflow, records and a rejection path: four candidates, three listening passes, four dimensions, two reviewers, and one pass record at the end.

Two other project cases cover [MIDI arrangement delivery](../project-midi-arrangement/) and [prompt versioning](../project-prompt-versioning/); all three share the same gate discipline.

## Project need and delivery goal

A client orders a thirty-second advertising cue and needs one deliverable version chosen from four candidates, plus a record that proves the choice. Acceptance is not a subjective sentence in a conclusion; a third party using the same files and the same rules should reach the same verdict. Five deliverables are required: a four-dimension score sheet, an ignore list, a blind-review record, a rights-check record, and the final version with its version number.

## Input checklist and prerequisites

Inputs are four thirty-second candidate files at 48 kHz and 24 bit, a frozen brief covering use, duration, sections and loudness target, a source and licence note, two reviewers who did not generate the candidates, and one fixed monitoring setup. You need to replay candidates at the same system and volume and record the version, settings and date of each listen. By the end you should split a brief into hard gates and options, listen in four ordered passes, score four dimensions using only one, three or five with written reasons, start a two-person blind review when a one appears, and produce a record someone else can check.

## Constraints, tools and rights boundary

Hard gates come before listening: use, medium, territory, term, source material, voice consent, model terms and credit disclosure. Any no blocks release and any unknown waits for confirmation. Scores are a screen, not legal advice and not a ranking of artworks. Loudness and true peak follow the placement specification, not a streaming target borrowed for broadcast. Platform terms are not a copyright assignment, and a checklist is not legal advice; a one in the rights dimension pauses delivery for separate checking and is never averaged with other dimensions.

## Executable workflow

1. Freeze the brief with use, duration, sections, loudness target and revision rounds.
2. Collect the four candidates and source note, confirm matching sample rate and bit depth, and label them C1 through C4.
3. Fix monitoring conditions: same system, volume and time window, with three listens per candidate.
4. Pass one for form, pass two for harmony, pass three for performance and timbre, pass four for mix, recording each layer.
5. Score four dimensions: usability, editability, consistency and rights; use only one, three or five, with one sentence of justification each.
6. Write the ignore list: loudness, mono compatibility, isolated wrong notes, reverb amount and stereo width are post items and do not affect the decision.
7. Any one-point score pauses delivery and starts a blind review by two reviewers; a confirmed one sends the version back, with no averaging.
8. The rights dimension must reach five before release; fill unknown items with evidence before scoring, never by guesswork.
9. Complete the gate record, archive all four candidates and every score, and write a version number and checksum for the passing version.

## Diagram: scoring and the gate

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: the numbers behind four candidates

Four candidates are labelled C1 through C4, each heard three times for twelve listens in total; each receives four dimension scores for sixteen scores in total. Only two gate rules apply: any one-point score pauses delivery and starts a two-person blind review, and the rights dimension cannot release below five. C1 scores five, three, three and three; rights evidence is incomplete, so it waits. C2 scores five, one, one and five; editability and consistency are both one, so delivery pauses, two reviewers independently confirm a timbre switch at second twenty-four, and the version goes back. C3 scores five, three, five and five; editability is three because there are no stems, and release follows a written client confirmation that no further edits are needed. C4 scores three, three, five and three; usability is three because section entrances arrive late, and rights is three because the source is unclear, so it waits. C3 is the one that passes. The four outcomes are one pass, two pending and one rejection, and the numbers agree: twelve listens, sixteen scores, two reviewers, one rejection and one rights check.

## Score sheet and gate record

| Candidate | Usability | Editability | Consistency | Rights | Verdict |
|---|---|---|---|---|---|
| C1 | 5 | 3 | 3 | 3 | Pending: rights evidence incomplete |
| C2 | 5 | 1 | 1 | 5 | Paused, rejected after blind review |
| C3 | 5 | 3 | 5 | 5 | Pass, client confirms no further edits |
| C4 | 3 | 3 | 5 | 3 | Pending: form and rights |

Every score needs one reason and one evidence location. The record also lists the time, monitoring system and reviewer signatures for all twelve listens; a score without evidence does not count.

## Failure cases and troubleshooting

- The brief was not frozen and the client changes the duration midway: return to the brief, start a new version for the change, renumber all four candidates, and never stack changes on the old version.
- Candidate sample rates differ and playback resampling colours the comparison: export at one 48 kHz, 24 bit setting and renumber before listening again.
- A decision is made on the first impression: replay in the four-pass order and suspend judgement of loudness and stereo width on pass one.
- Mix is used to hide a structural break: reject any of the first four layers scoring one and keep post items in the ignore list.
- Rights is averaged like a weighted term: rights is a hard gate, one pauses, three waits, five releases, and it is never averaged with other dimensions.
- Only the final file is sent without scores or reasons: archive the score sheet, ignore list, blind-review record, rights record and version package together so a third party can check it.

## Exercise and third-party acceptance

Choose four candidates of your own, complete twelve listens and sixteen scores, and hand the archive to someone who was not involved. Using only the archive, that person should restate four things: the verdict for each candidate, why C2 was rejected, why C3 could release, and where the rights evidence sits. Pass when files and labels are complete; every score uses only one, three or five with one written reason; every one has a two-person blind-review record; rights reaches five before release; the ignore list has at least five items; the version and checksum verify; and the third party reaches the same verdict. If that person has to ask you before restating the result, the gate record has not passed.
:::
