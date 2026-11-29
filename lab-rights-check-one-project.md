---
id: "lab-rights-check-one-project"
site: "ai"
cat: "G"
title: "单项目权利核验"
title_en: "Rights Check for One Project"
summary: "用单项目样本跑一遍权利核验，记录证据、未知与阻断项。"
summary_en: "Run a rights check on one project sample, recording evidence, unknowns and blockers."
level: "core"
tags: ["权利核验", "实测", "交付", "证据", "阻断项"]
tags_en: ["rights check", "lab test", "delivery", "evidence", "blockers"]
alias: ["单项目权利核验", "权利核验实测", "rights check lab"]
order: 303
links: []
instances: []
sources:
  - https://www.copyright.gov/ai/
  - https://elevenlabs.io/use-policy
example_mode: "references"
example_basis: "本页用单一项目的可核查流程、条款快照与填写记录作证据，不靠曲目试听证明权利；每次结论都要回到原始素材、书面同意与核验日。"
updated: "2026-11-29"
---

::: zh
权利核验最容易犯的错，是把平台条款当成一张通用通行证：同一份音频在甲地可发、换到乙地就可能被拦；同一素材自己用没问题、交给客户就超范围。本页用一个固定项目做样本，示范怎样一次只改一项，把可交付与不可交付的边界测出来。

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 读者前提与学习目标

你需要一份真实或虚构项目的 brief、素材清单、平台条款快照和一张可填写的记录表。不需要法律背景，但要能区分看到了条款文字与条款覆盖我的用途。读完你应该能列出七项核验、为每项写清证据、找出阻断项，并在变量变化时重新核验而不是沿用旧结论。相关概念见[AI 输出与版权](../copyright-of-ai-output/)与[许可 AI 输出](../licensing-ai-output/)。

## 这个实测回答什么问题

本实测不回答这段音乐好不好听，只回答三件事：同一项目在某一用途下是否可放行；哪一项改变会让它从可放行变成阻断；记录是否足以让第二个人复核。它不是法律意见，也不能替代具体许可条款的逐字核对。

## 输入：固定一个项目样本

样本包含用途与交付清单、素材来源表、声音同意记录、模型与版本、账号档位与条款快照日期、拟发行地区与媒介。把样本只读保存，复制一份作为工作副本。七项核验对应 purpose、region、media、source、voice、commercial、disclosure；每项只填 yes、no 或 unknown，另附证据位置。

## 变量：一次只改一项

第一轮七项按真实情况填写，得到基线。之后每一轮只改一项，其余保持完全一致：第二轮只改地区，第三轮只改媒介，第四轮只换一条素材来源，第五轮只替换人声同意状态。每轮重跑同一张表，不把几项改动混在一起，否则无法判断是哪一项导致阻断。

## 记录字段与通过线

每轮记录轮次、改动项、七项状态、证据文件与位置、结论、复核人和核验日。通过线是七项全为 yes 且每项都有可定位证据，结论写可进入项目复核；任何一项为 no 即阻断；任何一项为 unknown 或证据空白也不可放行，只能进入待确认。音质分数或客户催稿都不能改变这条线。

```rights-check
{"title":"单项目权利核验记录","title_en":"One-project rights check record","description":"逐项记录用途、地区、媒介、来源、声音、商用与披露的 yes,no,unknown 和证据；未知与空白不可放行。","description_en":"Record yes,no,unknown and evidence for purpose, region, media, source, voice, commercial use and disclosure; unknowns and blanks cannot clear."}
```

## 具体案例：一次地域改写

基线是一个短视频 BGM 项目：素材自有、无真人声音、账号允许商用、拟在中国大陆投放，七项都有证据，结论为可进入项目复核。第二轮只把地区改为含欧盟的跨地区发行，来源与声音不变，但披露项从 yes 变为 unknown，因为尚未确认该地区的披露要求。结论立即变为不可放行；补上条款快照和披露文案后重跑，才恢复可复核。

## 失败案例与排查

常见失败有三种。一是把平台允许商用直接填成 commercial 的 yes，却没有账号档位与条款日期，应改为 unknown 并补条款快照。二是地区一改就沿用旧证据，正确做法是只保留未受影响的项，受影响的项重新取证。三是为了通过而把 unknown 写成 yes，这等于伪造记录；应保留 unknown，写清缺什么、谁去补、何时重跑。

## 练习：自己跑一遍

取一个你熟悉的项目，按上述协议跑五轮：基线、改地区、改媒介、换素材来源、改声音同意状态。每轮只保留一张记录表和一个结论，不要事后合并。把五张表并排，指出哪一轮首次出现阻断，并写出该轮改动项与证据缺口。

## 验收标准与归档

通过标准是五轮记录齐全、每轮七项状态与证据一一对应、改动项与结论变化能对应、unknown 没有被写成 yes、至少有一轮因单项改动而阻断并能指出是哪一项。归档时保存样本、五张记录、条款快照日期、复核人和核验日 2026-11-29。后续可接[成本与返工估算](../lab-cost-rework/)与[评测与验收路径](../learn/evaluation/)。
:::

::: en
The most common mistake in a rights check is treating platform terms as a universal pass: one audio file may clear in territory A and be blocked in territory B; a source you may use yourself may exceed scope once handed to a client. This page uses one fixed project as a sample and shows how to change one item at a time, so the line between deliverable and blocked becomes measurable.

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a brief for a real or fictional project, an asset inventory, a snapshot of platform terms and a blank record sheet. No legal background is required, but you must separate reading a clause from knowing that the clause covers your use. By the end you should be able to list seven checks, attach evidence to each, identify blockers and re-run the check when a variable changes instead of reusing an old conclusion. See [AI output and copyright](../copyright-of-ai-output/) and [licensing AI output](../licensing-ai-output/).

## What this test answers

This test does not answer whether the music sounds good. It answers three questions: whether one project clears for a given use; which single change moves it from clear to blocked; and whether the record lets a second person reproduce the decision. It is not legal advice and does not replace a word-by-word reading of the applicable terms.

## Input: one fixed project sample

The sample contains the use and delivery list, source inventory, voice consent record, model and version, account tier with terms snapshot date, and intended territory and media. Keep the sample read-only and work on a copy. The seven checks are purpose, region, media, source, voice, commercial and disclosure. Each takes only yes, no or unknown, plus an evidence location.

## Variable: change one item at a time

Round one fills all seven items truthfully and forms the baseline. Each later round changes exactly one item and holds everything else fixed: round two changes only territory, round three only media, round four only one source, round five only the voice consent status. Re-run the same sheet every round. Never bundle several changes, or you cannot tell which one caused the block.

## Record fields and pass line

Each round records the round number, changed item, seven statuses, evidence file and location, conclusion, reviewer and check date. The pass line is all seven yes with locatable evidence for each, written as ready for project review. Any no blocks; any unknown or blank evidence also cannot clear and moves to pending confirmation. A quality score or a client deadline does not move this line.

```rights-check
{"title":"单项目权利核验记录","title_en":"One-project rights check record","description":"逐项记录用途、地区、媒介、来源、声音、商用与披露的 yes,no,unknown 和证据；未知与空白不可放行。","description_en":"Record yes,no,unknown and evidence for purpose, region, media, source, voice, commercial use and disclosure; unknowns and blanks cannot clear."}
```

## Worked case: a territory change

The baseline is a short-video BGM project: self-owned material, no human voice, an account permitting commercial use and an intended release in mainland China. All seven items have evidence and the conclusion is ready for project review. Round two changes only the territory to a cross-region release including the EU. Source and voice stay the same, but disclosure moves from yes to unknown because the disclosure wording for that territory is not yet confirmed. The conclusion immediately becomes not clear; only after adding the terms snapshot and disclosure copy does a new run restore ready for review.

## Failure cases and troubleshooting

Three failures are common. First, writing yes for commercial because the platform allows commercial use, with no account tier or terms date; change it to unknown and attach a terms snapshot. Second, reusing old evidence after a territory change; keep only unaffected items and re-source the affected ones. Third, rewriting unknown as yes to force a pass, which fabricates the record; keep the unknown and state what is missing, who supplies it and when to re-run.

## Exercise: run it yourself

Take a project you know and run five rounds: baseline, territory change, media change, source swap and voice consent change. Keep one record sheet and one conclusion per round, with no after-the-fact merging. Line the five sheets up and identify the first round that produced a blocker, then name the changed item and the evidence gap in that round.

## Acceptance and archiving

Pass when all five rounds are recorded, each round maps seven statuses to evidence, the changed item matches the conclusion change, no unknown was rewritten as yes, and at least one round blocks because of a single change you can name. Archive the sample, five sheets, terms snapshot date, reviewer and the check date 2026-11-29. Continue with [cost and rework estimation](../lab-cost-rework/) and the [evaluation and acceptance path](../learn/evaluation/).
:::
