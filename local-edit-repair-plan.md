---
id: "local-edit-repair-plan"
site: "ai"
cat: "C"
title: "局部返修单：把“不满意”变成可操作修改"
title_en: "A Local Revision Plan"
summary: "按时间段写清保留内容、修改目标和接缝检查，控制局部修补的影响范围。"
summary_en: "Specify the time range, preserved material, change and seam checks to contain a local repair."
level: "core"
tags: ["制作流程", "工作表"]
tags_en: ["production", "worksheet"]
alias: ["局部返修单：把“不满意”变成可操作修改", "A Local Revision Plan"]
order: 203
links: ["[[glossary:daw]]", "[[glossary:phrase]]"]
instances: []
sources:
  - https://help.suno.com/en/articles/6141505
  - https://www.ableton.com/en/live-manual/12/audio-clips-tempo-and-warping/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页说明实际制作流程与文件核验方法，工作表示例为虚拟教学项目；须以工具说明和自己的输出文件核对，曲目试听或合成音不能证明生成服务的局部修改效果，因此用可核查的返修单、操作步骤与自绘图说明。"
---

::: zh
把「副歌不够好」改成「00:24–00:28 的人声尾字模糊，保留旋律与前后节奏」，返修才有了可执行的对象。本页不提供曲目试听，而是把返修单字段、处理路线与接缝核对写成可复算的步骤，让每次「不满意」都能落到具体文件与时间点。

## 先给问题定位置

修改单需要记录源文件版本、选区、希望改变的内容、必须保留的内容和验收方式。各产品的替换、延长、音频条件功能不同，先确认当前工具是否支持所需选区与导出。判断不能靠「整体听着不对」，要靠时间段与保留范围。

## 读者前提与学习目标

前提：你能在 DAW 里定位到秒级时间点，能复制版本并保存实际参数，能带上下文试听接缝。学完后你应能做到四件事：把主观评价改写为时间段与动作；写全返修单六项字段；按工具能力选择最小干预；从切点前几秒开始核对接缝并给出通过或退回结论。

## 三种结果分别处理

若生成工具支持选区替换，先复制一份版本，再提交局部修改并保存实际参数。若只有整首生成，可从另一个候选剪取合适片段，或重新制作需要的声部。若问题只是音量或时间位置，应先尝试可逆的 DAW 编辑，避免用整段重生成替代一个简单调整。

## 可执行步骤

1. 把主观描述改成时间段与动作，标明起止时间。
2. 填返修单：源文件版本、选区、修改目标、保留区域、可用路线、验收方式。
3. 确认当前工具是否支持该选区与导出，不支持就换路线。
4. 复制当前版本，再提交局部修改，保存实际参数。
5. 先独听新片段，确认原问题是否解决。
6. 从切点前几秒开始听节奏推进、音高、空间和尾音。
7. 叠入对白或原素材复听完整段落，确认叙事重音未变。
8. 保留修改前参考与返修记录，写明改了哪里、为什么留下这一版。

## 图示：返修候选的评审与归档

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

返修候选同样要经过写明拒绝理由、单变量复测与四项证据线，才归档为可用版本。局部替换的具体边界处理见[局部重绘与编辑](../inpainting-and-editing/)。

## 具体案例：一张返修单

下表是虚拟教学项目的一张返修单，字段齐全即可复算与复核。

| 字段 | 虚拟教学案例 |
|---|---|
| 源文件与范围 | cue_v03.wav，00:24–00:28 |
| 问题 | 收尾旋律遮住最后一句口播 |
| 修改目标 | 降低该段旋律密度，保留节奏与完整尾音 |
| 保留区域 | 00:00–00:23 及原有整体结构 |
| 可用路线 | 局部替换；或在 DAW 中剪接、调整、重新演奏 |
| 验收 | 带上下文听接缝；叠入口播；比较修改前后 |

工具能力按三类记录：官方声明取自工具文档，编辑实测取自本机按本页步骤复现的结果，编辑推断仅作流程建议；版本、价格、许可与隐私条款按 2026-11-28 核对，不写永久承诺。

## 失败案例与排查

- 接缝只听切点：从切点前几秒开始听节奏推进、音高、空间和尾音，不能只听一刀。
- 交叉淡化越长越好：按素材选择，过长会产生相位变化或节奏重影。
- 直接整首重生成：问题可能只是音量或位置，先试可逆的 DAW 编辑。
- 没有保留原版本：无法比较前后，也无法回退，先复制再改。
- 返修改变了叙事重音：叠入对白复听完整段落，而不只是新片段。
- 描述仍是「不够好」：改写成时间段与动作，否则无法验收。
- 记录缺项：六项字段补齐后再提交；交付前可对照[质量清单](../quality-checklists/)。

## 练习与验收标准

选一段带瑕疵的素材，写一张完整的返修单并执行一次局部修补，交付返修单、修改前后对照与接缝结论。验收标准是：主观描述已改写为时间段与动作；六项字段齐全；确认过工具是否支持选区与导出；复制了版本并保存实际参数；从切点前几秒开始核对接缝；叠入对白复听完整段落；保留修改前参考与返修记录；失败能归到选区、路线、接缝或记录中的一类。做到这些，「不满意」就变成了一次可验收的修改。
:::

::: en
Turning "the chorus is not good enough" into "unclear final syllables at 00:24–00:28, retaining melody and surrounding rhythm" gives the repair something to act on. This page offers no track audition. It turns the repair form, the route choices and the seam checks into reproducible steps, so every dissatisfaction lands on a specific file and time range.

## Locate the problem

Record source version, selection, requested change, protected material and acceptance check. Replacement, extension and audio-conditioning features vary by product; verify the actual selection and export capability first. Judge by a time range and a protected area, not by "the whole thing sounds wrong".

## Prerequisites and learning goals

You need to locate second-level time points in a DAW, duplicate versions with their actual settings, and audition seams with context. By the end you should be able to rewrite a subjective comment as a time range and an action; fill all six fields of a repair form; choose the smallest useful intervention for the tool's capability; and judge a seam from seconds before the cut with a clear pass-or-return verdict.

## Choose the smallest useful intervention

For a service with region replacement, duplicate the version first and save the actual settings with the result. If only whole-piece generation is available, another candidate may provide an editable section, or the part may need to be recreated. Gain and placement problems often deserve reversible DAW edits before another generation round.

## Executable steps

1. Rewrite the subjective comment as a time range and an action with start and end times.
2. Fill the form: source version, selection, requested change, protected area, route, acceptance check.
3. Confirm the tool supports the selection and export; if not, change route.
4. Duplicate the current version, submit the local change and save the actual settings.
5. Listen to the new fragment alone to confirm the original problem is solved.
6. Start several seconds before the cut and check rhythmic motion, pitch, space and tails.
7. Add the dialogue or original material and hear the whole section to confirm narrative accents survived.
8. Keep the pre-edit reference and a revision log explaining what changed and why the version was accepted.

## Diagram: review and archive of repair candidates

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Repair candidates also need written rejection reasons, single-variable retests and a four-part evidence gate before they are archived as usable versions. For the exact boundary treatment of a local replacement see [inpainting and editing](../inpainting-and-editing/).

## Worked case: one repair form

The table is a fictional teaching project. With all fields filled, the repair can be recalculated and reviewed.

| Field | Fictional teaching example |
|---|---|
| Source and range | cue_v03.wav, 00:24–00:28 |
| Problem | The ending melody masks the final narration |
| Change | Reduce melodic density, retain rhythm and a full tail |
| Preserve | 00:00–00:23 and the overall form |
| Route | Local replacement, DAW edit or replaying a part |
| Accept | Listen with context, narration and the previous version |

Record tool capability in three categories: official statements come from tool documentation, editorial tests come from reproducing the steps on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Failure cases and troubleshooting

- Only the cut point was auditioned: start several seconds earlier and check rhythm, pitch, space and tails.
- A longer crossfade assumed better: choose it to suit the material; too long produces phase changes or doubled rhythm.
- Whole-piece regeneration used immediately: the problem may be only gain or placement; try a reversible DAW edit first.
- No original version kept: no before-and-after comparison and no rollback; duplicate before editing.
- Narrative accents changed: add the dialogue and hear the whole section, not just the new fragment.
- The description is still "not good enough": rewrite it as a time range and action or it cannot be accepted.
- Missing fields: complete all six before submitting; check against the [quality checklist](../quality-checklists/) before delivery.

## Exercise and acceptance criteria

Take a flawed passage, write a complete repair form and perform one local repair. Submit the form, a before-and-after comparison and a seam verdict. Pass when the subjective comment is rewritten as a time range and action; all six fields are filled; the tool's selection and export support was confirmed; a version was duplicated with actual settings saved; the seam was checked from seconds before the cut; the whole section was heard with dialogue; the pre-edit reference and log are kept; and each failure is classified as selection, route, seam or record. Then "not satisfied" has become a change you can accept.
:::
