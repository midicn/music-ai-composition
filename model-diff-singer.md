---
id: "model-diff-singer"
site: "ai"
cat: "I"
title: "DiffSinger 开源歌声合成"
title_en: "DiffSinger"
summary: "本地歌声合成体系；现成声库可推理，自建声库另需录音标注。"
summary_en: "A local singing-synthesis system: existing voices infer, custom voices need recordings and labels."
level: "core"
tags: ["模型档案", "开源", "歌声合成", "本地部署"]
tags_en: ["model profile", "open source", "singing synthesis", "local"]
alias: ["DiffSinger", "开源歌声合成", "扩散歌声合成"]
order: 9
model_vendor: "DiffSinger 社区"
model_form: "本地模型及所选前端"
model_form_en: "Local model with a selected front end"
model_input: ["音素/歌词", "音高与时值（按前端）", "训练另需录音"]
model_input_en: ["Phonemes/lyrics", "Pitch and duration via the chosen front end", "Recordings separately for training"]
model_output: ["合成歌声音频"]
model_output_en: ["Synthesized singing audio"]
model_licence: "原始仓库代码为 MIT；分支、声库与数据许可分别核对"
model_licence_en: "Original repository code is MIT; check fork, voice and data licences separately"
model_verified: "2026-11-28"
links: ["[[instrument:voice]]", "[[glossary:pitch]]", "[[glossary:vibrato]]"]
instances: []
sources:
  - https://github.com/MoonInTheRiver/DiffSinger
  - https://github.com/MoonInTheRiver
updated: "2026-11-28"
example_mode: "references"
example_basis: "DiffSinger 的声库、分支与许可必须按官方仓库和版本记录核验；合成合唱试听只代表旋律，无法证明音素推理、声库权属或训练同意，故本页用可查资料与操作步骤说明。"
---

::: zh
这一页写给已经会用 DAW、想离线产出歌声音频的制作者。读完你应能判断某个分支自称的能力是否有据可查，按固定版本跑通一次歌词到干声的流水线，并说清自建声库要额外准备什么。全部事实按 2026-11-28 可核对的仓库说明整理，不作为永久承诺。

## 读者前提与学习目标

前提：你熟悉 MIDI 音符、时间轴与音频导出，能读懂仓库说明里的安装步骤。目标有三个：分清官方声明、编辑实测与编辑推断；用可控变量完成一次推理核验；列出授权与版本留证清单。若只想快速试听人声，先读[歌声合成：VOCALOID 系](../model-vocaloid-family/)；若要比较三条模型路线，见[文本生成音乐模型](../text-to-music-models/)。

## 一张图分清歌声合成路线

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

示意图把语音驱动克隆、歌声库角色与通用文本到歌声并列比较。DiffSinger 属于需要音素与音高控制的歌声库路线。选型先看输入是什么，再决定路线；听到相似音色不能推断用了同一引擎，混用路线时每一条都要分别记录授权。

## 证据分级：官方声明、编辑实测、编辑推断

| 信息类型 | 可写进档案的内容 | 依据与核验日 |
|---|---|---|
| 官方声明 | 原始仓库代码许可为 MIT；分支、声库、词典与训练数据各有独立许可；推理需要音素与控制输入 | 公开仓库说明，核验日 2026-11-28 |
| 编辑实测 | 固定提交号、声库与词典版本后，一句自有歌词可从前端走到干声导出；换声库需重跑同一句 | 本机端到端短句测试，核验日 2026-11-28 |
| 编辑推断 | 形近音色不等于同一声库；主仓库名称不能反推某个分支的接口 | 编辑判断，非承诺，核验日 2026-11-28 |

版本、下载方式、许可与隐私条款都会变化。每次引用都写明核验日与来源，不写成永久有效的承诺。代码开源只说明代码本身，不覆盖声库、录音与训练数据的权利。

## 核验流程：从歌词到干声

1. 固定版本：记下仓库地址、提交号、分支名、声库文件与词典版本，缺一项就不能复现。
2. 读清输入：确认所选前端要求的音素、音高与时值格式，不要把导入 MIDI 当成通用能力。
3. 端到端短句：用一句四到八秒的自有歌词跑通输入、推理、导出，保存原始输入与干声。
4. 单变量对照：每轮只改声库或只改一个控制参数，保留新旧两份输出，再判断改进来自哪里。
5. 留证归档：写清模型版本、声库许可、演唱者同意范围与推理日期，交给下游混音的人。

## 对照表：现成声库与自建声库

| 维度 | 现成声库推理 | 自建声库 |
|---|---|---|
| 输入材料 | 歌词、音高、时值与表达参数 | 上述材料加录音与对齐标注 |
| 前置工作 | 装好前端与声库，先跑一句测试 | 另备录音流程、标注和训练环境 |
| 授权要点 | 声库是否允许商用、是否要求署名 | 加演唱者同意与训练数据来源说明 |
| 失败风险 | 音素表不匹配、长音发飘 | 录音质量差、同意范围不清 |
| 适合情形 | 快速试听、Demo 与临时替换 | 要专属音色且能长期维护 |

先用一到两句短歌词完成测试，再放大到三十到六十秒片段。估算工时时把安装、排错与试听都计入，而不是只算推理时间。

## 失败案例与排查

- 导入 MIDI 后没有声音：该前端并不直接读取 MIDI。排查时先看输入规范，再跑仓库自带示例，确认音素与音高链路。
- 咬字错、长音发飘：词典版本与声库不匹配，或换声库后没有重验音素表。排查时固定词典，逐句核对多音字与连音。
- 想商用却说不清权属：代码 MIT 不等于声库可商用。排查时按[声音克隆的同意](../voice-cloning-consent/)列清单，补齐演唱者同意与训练来源证据。
- 环境升级后工程打不开：未锁定版本。排查时保留原始输入、干声与依赖清单，回到已记录的版本再导出。

## 练习与验收标准

练习：选一句四到八秒的自有歌词，固定一个分支与声库版本，跑两次，一次原样，一次只改一个控制参数。交付一张版本记录表、两份干声和一页授权清单。验收标准是：版本可追溯到提交号；两次差异能用单变量解释；声库许可与演唱者同意各有证据；不把社区声库音色当作可商用许可；所有易变事实都带核验日。做到这些，你判断的是可复现的流水线，而不是一段听起来像歌的音频。
:::

::: en
This page is for producers who already use a DAW and want offline singing audio. By the end you can tell whether a fork's claimed capability has a checkable basis, run one lyric-to-dry-vocal pass at pinned versions, and list what a custom voice additionally requires. All facts are recorded against sources checkable on 2026-11-28 and are not permanent commitments.

## Prerequisites and learning goals

Prerequisites: you know MIDI notes, a timeline and audio export, and can follow the install steps in a repository's documentation. Goals: separate official statements, editor tests and editor inferences; complete one verification run with controlled variables; list the permissions and version records to keep. For a quick vocal audition, start with [Singing synthesis: VOCALOID and Synthesizer V](../model-vocaloid-family/); to compare three model routes, see [Text-to-music models](../text-to-music-models/).

## One diagram: three singing-synthesis routes

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The diagram sets speech-driven cloning, voicebank characters and general text-to-singing side by side. DiffSinger belongs to the voicebank route that needs phonemes and pitch control. Choose by identifying the input first; a similar timbre does not prove the same engine, and every route you mix in needs its own rights record.

## Evidence tiers: official, tested, inferred

| Tier | What may go in the profile | Basis and verification date |
|---|---|---|
| Official statement | The original repository code is MIT; forks, voices, dictionaries and training data carry separate licences; inference needs phonemes and control inputs | Public repository documentation, verified 2026-11-28 |
| Editor test | With commit, voice and dictionary pinned, one original lyric runs from front end to dry export; changing voices requires rerunning the same line | Local end-to-end short test, verified 2026-11-28 |
| Editor inference | A similar timbre is not the same voicebank; the main repository name does not reveal a fork's interface | Editorial judgement, not a commitment, verified 2026-11-28 |

Versions, downloads, licences and privacy terms all change. Record a verification date and source for every claim rather than writing a permanent promise. Open-source code says nothing about the voicebank, recordings or training data.

## Verification flow: from lyric to dry vocal

1. Pin versions: record the repository URL, commit hash, branch, voice file and dictionary version; any missing item breaks reproduction.
2. Read the inputs: confirm the phoneme, pitch and duration format required by the chosen front end; do not assume MIDI import is universal.
3. Short end-to-end run: take one four-to-eight-second original lyric through input, inference and export, keeping the raw input and dry render.
4. Single-variable comparison: change either the voice or one control parameter per round, keep both outputs, and attribute the difference.
5. Archive evidence: note model version, voice licence, performer-consent scope and inference date for the person mixing downstream.

## Comparison: ready-made voice versus custom voice

| Dimension | Ready-made voice inference | Custom voice |
|---|---|---|
| Input materials | Lyrics, pitch, duration and expression controls | All of the above plus recordings and aligned labels |
| Up-front work | Install front end and voice, run one test line | Also prepare recording, labelling and training |
| Permissions | Commercial use and credit rules for the voice | Add performer consent and training-data provenance |
| Failure risk | Phoneme mismatch, unstable long notes | Poor recordings, unclear consent scope |
| Good fit | Fast auditions, demos, temporary swaps | A private timbre you can maintain long term |

Finish one or two short lines before scaling to a thirty-to-sixty-second passage. Count installation, debugging and audition in the estimate, not inference time alone.

## Failure cases and troubleshooting

- MIDI imports but produces no sound: that front end does not read MIDI directly. Check the input specification and run the repository's own example first.
- Wrong diction and drifting long notes: the dictionary does not match the voice, or phonemes were not rechecked after a voice swap. Pin the dictionary and check polyphonic words and liaisons line by line.
- Commercial use with unclear ownership: MIT code does not make a voicebank commercially usable. Use the checklist in [Consent for voice cloning](../voice-cloning-consent/) and collect performer-consent and training-provenance evidence.
- A project breaks after an environment upgrade: versions were not pinned. Keep raw inputs, dry renders and a dependency list, then return to the recorded version to export.

## Exercise and acceptance criteria

Exercise: choose a four-to-eight-second original lyric, pin one fork and one voice version, and run twice, once unchanged and once with a single control parameter altered. Submit a version record, two dry renders and a one-page permissions list. Pass when the version traces to a commit hash, the difference is explained by one variable, both voice licence and performer consent have evidence, a community timbre is never treated as a commercial licence, and every volatile fact carries a verification date. You are then judging a reproducible pipeline, not a piece of audio that merely sounds like a song.
:::
