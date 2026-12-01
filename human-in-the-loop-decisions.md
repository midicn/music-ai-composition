---
id: "human-in-the-loop-decisions"
site: "ai"
cat: "A"
title: "人机协作决策点"
title_en: "Human-in-the-loop Decision Points"
summary: "把人工放在候选选择、边界案例和权利确认上，其余交给可复算检查。"
summary_en: "Place people at candidate choice, edge cases and rights confirmation; leave the rest to checkable steps."
level: "core"
tags: ["人机协作", "决策点", "盲听", "权利", "回退"]
tags_en: ["human in the loop", "decision points", "blind listening", "rights", "rollback"]
alias: ["人工审核点", "人工介入", "human in the loop"]
order: 281
links: []
instances: []
sources:
  - https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en
  - https://tech.ebu.ch/publications/r128
  - https://github.com/facebookresearch/demucs
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页用可核查的流程、盲听方法标准与版本记录说明人工决策点的位置；固定曲目试听只能呈现一次结果，不能证明某处必须有人判断，因此不用曲目试听作证据，而以官方文档和操作清单为依据。"
---

::: zh
自动化能跑完流程，却不能替你决定哪条候选能交付、哪处边界要停下、哪项权利还没有证据。人机协作不是在每个环节加一道人工审批，而是把人的时间放在真正不可外包的地方：选择、判断与担责。

## 读者前提与学习目标

前提是你手上已有一条从需求到导出的流程，能生成候选并保存文件与日志。目标是读完后能在流程图中标出三到五个必须有人决定的点，为每个点写清输入证据、输出、时限和失败动作。你不需要拒绝自动化，恰恰要让自动化接管可复算的部分，把人力留给判断。

## 图示：制作人六步路径中的人工点

```image
{"src":"assets/images/producer-daw-path.svg","alt":"制作人六步学习路径从候选和分轨开始，经过 DAW 对齐、编辑、混音到交付，每一步都有明确产出，验收不通过时回到对应步骤并保留可回退版本。","alt_en":"A six-step producer path runs from candidates and stems through DAW alignment, editing, mixing and delivery, with a clear output at each checkpoint and reversible versions when review fails.","caption":"自绘示意图：先备份再对齐，先编辑再混音，先验收再交付。","caption_en":"Original diagram: back up before alignment, edit before mixing and verify before delivery.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：标出人工决策点

1. 画出当前流程的每一步，从需求冻结到导出与归档，先不区分人机。
2. 对每步问三个问题：结果能否量化核对？出错后能否一键回退？是否涉及授权、署名或对外承诺？三个都否的步才进入人工候选。
3. 为候选决策点写清输入证据、输出形式、谁签字、最长等待时间和失败动作，不写由团队自行决定。
4. 把可复算检查自动化：文件存在、格式正确、响度范围、峰值、命名、版本一致。自动检查只报告事实，不代替放行。
5. 在每个决策点保存回退版本，记录当时的模型版本、种子、参数、证据和决定时间。

## 决策点清单：谁来做、凭什么做

| 环节 | 决定者 | 必需证据 | 输出与失败动作 |
|---|---|---|---|
| 需求冻结 | 项目负责人 | 交付物、时长、格式、用途、修订次数 | 签字的需求单；范围变动先重新估价 |
| 候选选择 | 盲听评审 | 等电平、去标识的候选与评分表 | 中选与拒绝理由；不合格则回到生成 |
| 局部编辑 | 制作人 | 分轨、MIDI 或工程，以及备份版本 | 可回退的编辑工程；无法局部改则换路线 |
| 权利确认 | 权利负责人 | 用途、素材来源、声音同意、模型条款 | 书面结论；任一未知暂停交付 |
| 技术验收 | 自动检查加人工抽查 | 格式、响度、相位、尾音与文件清单 | 通过记录；失败退回对应步骤 |
| 交付放行 | 项目负责人 | 以上全部通过的存档记录 | 交付包与快照；缺证据不发文件 |

盲听与响度方法参考本页 sources 中的主观听测标准与响度建议；分轨与可编辑性判断见[模型横向对照](../ai-model-matrix/)。清单中的人不是盖章机器：没有证据就不能签字。

## 具体案例：一次客户修改的往返

三十秒器乐已交付，客户要求把第 18 秒的和弦换掉并保留原落点。自动流程无法判断这属于局部编辑还是整首重做，这是人工决策点。制作人先复制工程作为回退版本，再检查是否有分轨或 MIDI；若只有立体声，记录为需要重新制作并重新报价，而不是承诺随时能改。

有分轨时，制作人只改目标声部，保持落点不变，然后做一次等电平盲听对比，确认改动没有破坏尾音与整体平衡；权利负责人核对修改版仍在原授权范围内；自动检查确认导出规格与命名。三步都留下时间戳和版本号，通过后才放行。任一步失败，回到对应步骤而不是覆盖原文件。

## 失败案例与排查

| 症状 | 常见原因 | 排查与修正 |
|---|---|---|
| 人工审批只是点通过 | 没写必需证据，审批者没有判断依据 | 为每个决策点列出证据清单，缺证据则不可点通过 |
| 制作人花大量时间做格式和命名检查 | 可复算工作没有自动化 | 把格式、响度、命名与版本一致性交给脚本，人工只抽查 |
| 用试听好听代替权利结论 | 把审美判断与授权核对混为一谈 | 权利项单独由负责人签字，未知项暂停交付 |
| 修改覆盖了原版本，无法回退 | 决策点没有备份版本 | 先复制工程再编辑，记录版本号与时间戳 |

## 记录、回退与核验日

每个决策点留下五项记录：输入证据、决定、决定人、时间、回退版本标识。记录与音频分开存放，客户交付只包含获准文件，不把内部候选与调试素材带出去。这样出问题时能定位到具体步骤，而不是整包重做。

条款、处理地区和导出能力属于易变事实，按核验日 2026-11-29 记录，并附条款链接与导出样本。核验日过久、文档与实测冲突或关键能力停止维护时，重新核对并把旧结论标为历史，不覆盖原记录。

## 相邻主题与互链

[AI 音乐能力边界](../ai-music-capability-boundary/)决定是否需要进入生成流程；[概率生成基础](../probabilistic-generation-basics/)解释为什么候选选择必须由人完成；[API 任务单](../api-task-schema/)把决策点写成可追踪字段；[生成结果评估量表](../evaluation-rubric/)提供统一评分口径。按这条链读，人工才会用在刀刃上。

## 练习与验收标准

拿一条现有流程，画出六个步骤，标出至少三个必须有人决定的点，并为每个点写清证据、签字人、时限和失败动作。然后故意制造一次失败：让一条候选缺分轨、或让一项权利结论为未知，按清单走回退路径。验收标准是：每个决策点都有证据要求；自动化检查不输出放行结论；失败时回到具体步骤且有可回退版本；记录含时间与版本标识；易变事实标注核验日。做到这些，人机协作就从口号变成可审计的流程。
:::

::: en
Automation can run a workflow end to end, but it cannot decide which candidate ships, where the process must stop, or which right still lacks evidence. Human-in-the-loop is not an approval stamp on every step; it is spending human time where judgement and accountability cannot be outsourced: choice, evaluation and sign-off.

## Reader prerequisites and learning goals

The prerequisite is a workflow from brief to export that produces candidates with saved files and logs. The goal is to mark three to five points that require a human decision, and to specify for each the evidence in, the output, a time limit and the failure action. You need not reject automation; in fact, automation should take the checkable work so people can spend their time judging.

## Diagram: human points on a six-step producer path

```image
{"src":"assets/images/producer-daw-path.svg","alt":"制作人六步学习路径从候选和分轨开始，经过 DAW 对齐、编辑、混音到交付，每一步都有明确产出，验收不通过时回到对应步骤并保留可回退版本。","alt_en":"A six-step producer path runs from candidates and stems through DAW alignment, editing, mixing and delivery, with a clear output at each checkpoint and reversible versions when review fails.","caption":"自绘示意图：先备份再对齐，先编辑再混音，先验收再交付。","caption_en":"Original diagram: back up before alignment, edit before mixing and verify before delivery.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Actionable steps: mark the human decision points

1. Draw every current step from frozen brief to export and archive, without yet labelling who or what performs it.
2. Ask three questions at each step: can the result be checked numerically, can an error be rolled back in one action, and does it involve permissions, credits or external commitments? Steps failing all three become human candidates.
3. For each candidate, write the evidence in, the output format, who signs, the maximum waiting time and the failure action. Never leave it as decided by the team.
4. Automate the checkable parts: file presence, format, loudness range, peaks, naming and version consistency. Automated checks report facts; they never grant release.
5. Keep a rollback version at every decision point, recording the model version, seed, settings, evidence and decision time.

## Checklist: who decides and on what evidence

| Stage | Decider | Required evidence | Output and failure action |
|---|---|---|---|
| Brief freeze | Project lead | Deliverable, duration, format, use, revision count | Signed brief; re-estimate before scope changes |
| Candidate choice | Blind panel | Level-matched, de-identified candidates and a score sheet | Winner and rejection reasons; return to generation if none passes |
| Local editing | Producer | Stems, MIDI or session, plus a backup version | Reversible edit session; change route if local editing is impossible |
| Rights confirmation | Rights owner | Use, source, voice consent, model terms | Written conclusion; unknown pauses delivery |
| Technical acceptance | Automated checks plus human spot check | Format, loudness, phase, tails and file manifest | Pass record; failure returns to the matching stage |
| Delivery release | Project lead | Archived record of all passes above | Delivery package and snapshot; no files without evidence |

Listening and loudness methods follow the subjective listening standard and the loudness recommendation listed in this page's sources; stem and editability judgements are covered by the [model comparison matrix](../ai-model-matrix/). The person in this table is not a rubber stamp: without evidence, there is no signature.

## Concrete case: one client revision round

A thirty-second instrumental was delivered and the client asks to change the chord at second 18 while keeping the original hit point. Automation cannot tell whether this is a local edit or a full rebuild, so it is a human decision point. The producer copies the session as a rollback version, then checks for stems or MIDI; with stereo only, the change is recorded as a new production and re-quoted rather than promised as always editable.

With stems, the producer edits only the target part, keeps the hit point fixed, then runs a level-matched blind comparison to confirm the tail and overall balance survive. The rights owner checks that the revised version stays inside the original permission, and automated checks confirm export specifications and names. Only after all three records carry timestamps and version numbers is the file released. Any failure returns to its stage instead of overwriting the original.

## Failure case and troubleshooting

| Symptom | Common cause | Check and fix |
|---|---|---|
| Human approval is just a click on pass | No required evidence, so the approver has nothing to judge | List evidence at every decision point; no evidence, no pass |
| The producer spends hours on format and naming | Checkable work was never automated | Hand format, loudness, naming and version consistency to scripts; people spot-check |
| A good-sounding preview replaces a rights conclusion | Aesthetic judgement confused with permission checks | Rights are signed separately by the rights owner; unknown pauses delivery |
| A revision overwrote the original with no rollback | No backup version at the decision point | Copy the session before editing and record version and timestamp |

## Records, rollback and verification date

Each decision point keeps five records: evidence in, decision, decider, time and rollback identifier. Records stay separate from audio; client delivery contains only cleared files, not internal candidates or debug material. A problem then points to one step instead of forcing a full rebuild.

Terms, processing regions and export capabilities are volatile and are recorded against verification date 2026-11-29 with terms links and export samples. If the date is stale, documentation conflicts with measurement, or a capability is unmaintained, recheck and mark the old conclusion as historical without overwriting it.

## Related topics and cross-links

[Capability boundaries of AI music](../ai-music-capability-boundary/) decides whether to enter generation; [probabilistic generation basics](../probabilistic-generation-basics/) explains why candidate choice needs a person; [API task schema](../api-task-schema/) turns decision points into tracked fields; the [generation evaluation rubric](../evaluation-rubric/) provides a shared scoring basis. Follow this chain and human effort lands where it matters.

## Exercise and acceptance criteria

Take an existing workflow, draw six steps and mark at least three that require a human decision. Write evidence, signer, time limit and failure action for each. Then force one failure: a candidate without stems, or a rights conclusion marked unknown, and walk the rollback path. Pass when every decision point names its evidence, automated checks never grant release, failures return to a specific step with a rollback version, records carry time and version identifiers, and volatile facts show a verification date. Then human-in-the-loop is an auditable process rather than a slogan.
:::
