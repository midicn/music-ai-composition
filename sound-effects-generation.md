---
id: "sound-effects-generation"
site: "ai"
cat: "F"
title: "音效生成"
title_en: "Sound Effects Generation"
summary: "生成的音效像不等于能用，瞬态、尾巴、单声道都要查"
summary_en: "A generated sound that seems right may still fail on transients, tails and mono"
level: "core"
tags: ["音效", "拟音", "品控", "单声道"]
tags_en: ["sound effects", "foley", "QC", "mono"]
alias: ["音效设计", "拟音", "sound design"]
order: 6
links: ["[[glossary:sample-rate]]", "[[glossary:timbre]]"]
instances: []
sources:
  - https://elevenlabs.io/docs/eleven-api/guides/cookbooks/sound-effects
  - https://stability.ai/guides/stable-audio-3-prompt-guide
updated: "2026-11-28"
example_mode: "references"
example_basis: "音效生成应对应具体动作、持续时间和输出格式，并检查生成结果与画面事件的关系；器乐曲播放不能作为拟音真实性或同步精度的证据。"
---

::: zh
生成音效听起来「像」，但常常不能用。本页不提供曲目试听，判断依据是动作类型、瞬态、尾巴、单声道与交付规格这些可核查的项目，以及一套逐条 QC 的步骤；合成音只作示意，不作为拟音真实性或同步精度的证据。

## 症状与位置

单声道折叠后变薄、尾巴太长盖住下一句、起音软、背景带一层生成噪声。放进游戏或片子，叠上对白就糊，最后还是要回头去录。问题要落到某个音效的某个字段，比如瞬态不清、尾巴超长或格式不对，而不是笼统说「不像」。

## 读者前提与学习目标

前提：你能把音效对齐到画面事件，能做单声道试听，并能检查采样率、电平与静音头。学完后你应能做到四件事：按动作分类决定录还是生成；检查瞬态、尾巴与单声道；做批量 QC；把失败归到瞬态、尾巴、相位或格式中的一类。

## 为什么会这样

音效的可用性由三件事决定：瞬态是否清楚、尾巴是否可控、频段是否留了位置。录音的 foley 有真实的房间和动作，起音带一个明确的接触点；生成音效是统计意义上的平均，起音往往偏软，尾音往往自带混响，折叠成单声道时相位问题明显。低频和高频也常超出需要，占了别的元素的位置。因此生成适合做层次，不适合直接当主体，尤其不适合有明确现实对应的动作。

## 可执行步骤

1. 先分类：脚步、衣物、门、机械这类有明确动作的优先录；爆炸、魔法、科幻这类没有现实对应的可以生成。
2. 给每条音效写动作、持续时间与输出格式，按事件对齐而不是按小节对齐。
3. 生成的素材一律检查单声道兼容、尾巴长度、直流偏移和峰值。
4. 需要贴画面时切掉生成混响，自己加房间，让空间由画面决定。
5. 批量交付前做 QC：命名、采样率、电平、静音头统一。
6. 每条都听开头三秒和结尾三秒，确认没有咔哒、噪声底和突兀收尾。
7. 同一动作录三遍，比生成十条更像同一个世界；生成结果只做层次。
8. 保存提示词、模型版本与处理链，版本、价格、许可与隐私按核验日记录。

## 图示：切点与响度按规格验收

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

音效对应图中的事件切点：声音要贴的是画面事件与口播避让，响度目标按客户与平台规格验收，不是按生成时的默认值。

## 具体案例：一组脚步音效的 QC

下面是一组三十秒片子里脚步音效的检查记录，数值为教学示例，实际规格按客户要求。先分出哪些该录、哪些可生成，再逐条过 QC。

| 检查项 | 生成结果 | 处理动作 | 验收 |
|---|---|---|---|
| 动作对应 | 脚步有明确现实动作 | 改用实录三遍 | 同一世界感 |
| 瞬态 | 起音偏软 | 保留实录接触点 | 清楚可辨 |
| 尾巴 | 自带 1.5 秒混响 | 切掉并另加房间 | 由画面决定 |
| 单声道 | 折叠后变薄 | 核对相位 | 不塌陷 |
| 静音头 | 开头有 20 ms 噪声 | 统一裁掉 | 开头干净 |
| 格式 | 采样率不一致 | 统一到交付规格 | 批量通过 |

工具能力按三类记录：官方声明取自服务文档，编辑实测取自本机按本页步骤复现的对照，编辑推断仅作流程建议；版本、价格、许可与隐私按 2026-11-28 核对，不写永久承诺。

## 失败案例与排查

- 单声道变薄：生成音效反相，核对相位或换单声道兼容版本。
- 尾巴盖住对白：生成混响未切，按画面重加房间并缩短尾巴。
- 起音发软：统计平均缺接触点，改实录或叠一层瞬态。
- 背景有噪声底：开头静音没裁，统一裁掉并复查末尾。
- 采样率不统一：导出前没定规格，按交付要求批量重导。
- 叠上对白就糊：频段占满，切掉多余低频与高频，给对白留位置。
- 十条听起来不像同一个世界：生成变体差异太大，同一动作改录三遍。

## 练习与验收标准

选一段三十秒画面，交付一组音效的分类表、逐条 QC 记录和一次对白叠放检查。验收标准是：有明确动作的音效优先实录；每条写清动作、时长与输出格式；瞬态、尾巴、单声道、直流偏移与峰值逐项检查；尾巴按画面另加房间而非沿用生成混响；命名、采样率、电平与静音头统一；每条听过开头和结尾三秒；失败能归到瞬态、尾巴、相位或格式中的一类。做到这些，你交付的是贴画面的音效，而不是听起来像但用不上的文件。
:::

::: en
A generated sound effect can seem right and still be unusable. This page offers no track audition; the evidence is checkable items such as action type, transient, tail, mono compatibility and delivery specification, plus a per-file QC workflow. Synthesis is illustrative only, never proof of foley realism or sync accuracy.

## Symptom and location

It thins out in mono, its tail covers the next line, the attack is soft, and a layer of generation noise sits underneath. Drop it into a game or a cut, put dialogue over it, and the mix turns to mud. The fault belongs to a specific field of a specific effect, such as an unclear transient, an overlong tail or a wrong format, rather than a vague verdict of unrealistic.

## Prerequisites and learning goals

You need to align effects to picture events, audition a mono fold and check sample rate, level and leading silence. By the end you should be able to classify actions as record or generate; check transient, tail and mono; run batch QC; and classify a failure as transient, tail, phase or format.

## Why it happens

Usability comes down to three things: how clear the transient is, how controllable the tail is, and whether the spectrum leaves room for anything else. Recorded foley has a real room and a real action, so its attack carries a definite point of contact. A generated effect is a statistical average, with a soft attack, built-in reverb, and phase problems that show up when folded to mono. Low and high end often exceed what is needed and take space from other elements. Generation suits layers rather than the main event, especially for actions with a clear real-world counterpart.

## Executable steps

1. Sort by type: footsteps, cloth, doors and machinery have a clear action, so record them; explosions, magic and science fiction can be generated.
2. Write action, duration and output format for each effect, and align to the event rather than the bar.
3. Check every generated file for mono compatibility, tail length, DC offset and peak.
4. When it has to sit on picture, cut the generated reverb and add your own room so the picture decides the space.
5. Before batch delivery, run QC on naming, sample rate, level and silence at the head.
6. Listen to the first and last three seconds of each file for clicks, noise floor and abrupt endings.
7. Three takes of one action sound more like one world than ten generated variants; use generation for layers.
8. Keep the prompt, model version and processing chain, with versions, prices, licences and privacy recorded at the verification date.

## Diagram: edit points and loudness follow the specification

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Effects map to the event edit points in that diagram: a sound follows the picture event and the dialogue gap, and loudness is accepted against the client and platform specification, not the generation default.

## Worked case: QC on a set of footsteps

Below is a QC record for footsteps in a thirty-second cut. Values are teaching examples; the actual specification follows the client. Sort record-versus-generate first, then run each line through QC.

| Check | Generated result | Action | Acceptance |
|---|---|---|---|
| Action match | Footsteps have a clear real action | Use three recorded takes | One-world feel |
| Transient | Soft attack | Keep the recorded contact point | Clearly audible |
| Tail | Built-in 1.5 s reverb | Cut and add own room | Driven by picture |
| Mono | Thins when folded | Check phase | No collapse |
| Leading silence | 20 ms noise at head | Trim uniformly | Clean start |
| Format | Sample rates differ | Re-export to spec | Batch passes |

Record tool capability in three categories: official statements come from service documentation, editorial tests come from comparisons reproduced on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Failure cases and troubleshooting

- It thins in mono: the generated effect is out of phase; check phase or use a mono-compatible version.
- The tail covers dialogue: generated reverb was not cut; add a room from the picture and shorten the tail.
- Soft attack: the statistical average lacks a contact point; record it or layer a transient.
- Noise floor underneath: leading silence was not trimmed; cut it uniformly and check the end too.
- Sample rates differ: the export spec was not fixed; re-export the batch to the delivery requirement.
- Mud under dialogue: the spectrum is full; cut excess low and high end to leave room.
- Ten variants do not feel like one world: generation varies too much; record three takes of the same action.

## Exercise and acceptance criteria

Take thirty seconds of picture and submit a classification table for a set of effects, a per-file QC record and a dialogue-layering check. Pass when actions with a clear counterpart were recorded first; each effect states action, duration and output format; transient, tail, mono, DC offset and peak were checked one by one; the tail was replaced by a room chosen from the picture; naming, sample rate, level and leading silence are uniform; each file was heard at the start and end for three seconds; and each failure is classified as transient, tail, phase or format. Then you are delivering effects that sit on picture, not files that merely sound right.
:::
