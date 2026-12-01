---
id: "project-client-revision-system"
site: "ai"
cat: "H"
title: "客户改稿与版本管理"
title_en: "Client Revisions and Version Control"
summary: "每轮改稿锁定为可回退版本，确认只认书面签收"
summary_en: "Lock each revision into a reversible version; only written sign-off closes a round."
level: "core"
tags: ["改稿", "版本", "客户", "签收"]
tags_en: ["revision", "version", "client", "sign-off"]
alias: ["客户改稿", "版本管理", "revision control"]
order: 311
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["版本管理", "反馈整理", "交付复听"]
tool_verified: "2026-11-29"
links: ["[[glossary:stems]]", "[[glossary:lufs]]", "[[glossary:true-peak]]", "[[glossary:master-rights]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/managing-files-and-sets/
  - https://replicate.com/docs/topics/predictions/data-retention
  - https://studiopartner.netflix.net/studio/branded-sound-mix-spec-and-best-practices
updated: "2026-11-29"
example_mode: "references"
example_basis: "改稿要靠版本键、签收记录与可回退工程来证明哪一轮被接受；重复播放同一条成品无法说明改动范围、确认归属或回退路径，因此本页用可核查的版本流程与清单作依据。"
---

::: zh
客户说再暖一点，三天后又说还是上一版好，这时如果工程被覆盖、意见只在聊天里，项目就失控了。改稿系统要解决的是可追溯和可回退：每一轮意见有原文、有时间码、有对应的版本键，签收之后旧版仍可原样取回。本页把这件事拆成需求、输入、流程、案例与验收，每一步都能独立核对。

## 需求长什么样

一个具体的改稿需求通常写成这样：品牌方要一条三十秒广告曲，交付母版、伴奏、四条分轨和一条十五秒短版，合同含两轮修改，第三轮按新版本另计。每条意见要带段落或时间码、期望方向、是否影响结构，并指定一位有签收权的人。验收人不是制作方自己，而是品牌方指定的对接人，签收以书面回复为准。范围、轮次、格式与签收人四件事在开工前写死，后面的争议才有据可查。

## 读者前提与学习目标

前提：你能从工程导出母版与分轨，知道项目约定的采样率与响度目标，并有一份写明修改轮次的合同。学完后你应能做到四件事：把口头意见改写成带时间码的可执行条目；用统一版本键命名每一轮产出；在不覆盖旧版的前提下完成一轮修改；在交付前用一张清单核对轮次、测量值与回退路径。

## 边界与约束

修改轮次按合同计，不按制作方感觉计；超出轮次的请求另起版本并先确认费用。平台条款不等于著作权转让，参考曲的使用授权要单独核验。本页不写价格永久承诺，易变事实以核验日 2026-11-29 的服务条款与合同为准。响度与真峰值按客户与投放媒介的规格定，不把广播建议值直接套到网络投放。记录与清单是操作依据，不构成法律保证。

## 版本命名与记录

版本键由项目、主版本、轮次、用途和日期五段组成，形如 `项目_v1.2_master_20261110`。主版本 v1 表示同一合同范围内；跨出范围另起 v2。每轮记录至少写六项：意见原文、时间码、实际改动、版本键、执行人、签收人与日期。旧版目录设为只读，新轮次另存，不覆盖。签收版单独复制一份并标注签收日期，发布目录只放签收版。

## 可执行步骤

1. 开工前把交付物、格式、修改轮次、签收人抄成清单，逐项与客户确认。
2. 冻结初版 v1.0，导出母版、伴奏、四条分轨与短版，记录采样率、位深、响度与真峰值。
3. 收到意见后改写成带时间码的条目，按范围判断是否计入合同轮次。
4. 在副本上只改本轮涉及的轨，另存为新版本键，旧版保持只读。
5. 核对改动是否落在目标段落，测量响度与真峰值，检查分轨相加与母版的关系。
6. 把新版本交给签收人确认，书面回复写入记录；未确认则回到步骤 3。
7. 签收后复制签收版到发布目录，归档整包与校验值，并记录本轮次已用掉。
8. 超出轮次的请求先确认费用与新版本键，再作为 v2 重新走流程。

## 图示：改稿不是覆盖文件

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一条三十秒广告曲的两轮改稿

初版 v1.0 于 2026-11-03 交付：三十秒母版、一条伴奏、四条分轨、一条十五秒短版，共七个音频文件，加一份 readme 和一份授权说明共九个文件。全部导出为 48 kHz、24 bit，网络版目标 -16 LUFS 积分响度、真峰值不高于 -1 dBTP，分轨相加与母版差不超过 0.1 dB。第一轮意见写的是鼓组在 0:12 到 0:20 推进不足，执行人把鼓总线提高 1.5 dB，2026-11-06 另存为 v1.1，客户书面确认。第二轮意见写的是副歌 0:08 到 0:14 情绪偏冷，执行人加一层 pad，2026-11-10 另存为 v1.2 并签收，两轮合同修改至此用完。2026-11-18 客户要求换人声，属于超范围，先确认费用再另起 v2.0。整个过程中 v1.0 与 v1.1 目录只读保留，签收版 v1.2 单独复制到发布目录，每个版本都能原样重开。

## 失败案例与排查

- 输入类：客户只说再暖一点，没有时间码和段落，无法定位。把意见退回去，要求写明段落或时间码、期望方向和是否改结构，补齐前不进入修改队列。
- 工具类：导出时和声总线被静音，分轨缺层，客户重混时补不回来。回到工程检查总线路由与旁通状态，从同一工程重导，不用成品二次分离代替原始分轨。
- 权利类：客户要求照着某首商用曲做，却拿不出该曲的参考授权。权利核验阻断，要求书面授权或改用客户自有素材，并把核验日期写进记录。
- 交付类：签收的是 v1.2，客户却拿 v1.0 去投放。发布目录只放签收版，旧版加非签收标注并留在只读归档，版本键与清单逐字一致。
- 流程类：改到第三轮仍按修改处理，没人计费也没人确认。把合同轮次与版本号绑定，超出即暂停，先确认费用与新版本键再继续。
- 回退类：直接覆盖保存导致 v1.0 丢失，客户反悔时无法回退。每次改稿另存新版本键，归档目录只读，校验值与版本一起留存。

## 练习与验收标准

选一段你做过的三十秒素材，设一个两轮修改的练习范围，按本页流程从 v1.0 走到 v1.2，再人为提出一个第三轮请求。交给一位没参与的人，让对方只凭记录回答三件事：每一轮改了什么、哪一轮被签收、如何取回 v1.0。验收标准是每轮目录含七个音频加 readme 与授权说明共九个文件，命名与清单逐项对上；采样率为 48 kHz、24 bit，响度为 -16 LUFS 正负 0.5、真峰值不高于 -1 dBTP，分轨相加与母版差不超过 0.1 dB；每轮记录含意见原文、时间码、改动、版本键、执行人、签收人与日期；签收版与归档版本键一致；旧版可原样重开且校验值可复核。对方若需要问你才能回答，说明版本系统还没通过。
:::

::: en
A client says make it warmer, then three days later prefers the previous take. If the session was overwritten and the notes live only in chat, the project is out of control. A revision system makes work traceable and reversible: every round has its original note, a time code, a version key, and the old version can still be retrieved exactly. This page breaks the job into brief, inputs, workflow, case and acceptance, with each step checkable on its own.

## What the brief looks like

A concrete revision brief reads like this: a brand orders a thirty-second advertising cue, delivered as a master, a backing, four stems and a fifteen-second cut; the contract includes two revision rounds and charges the third as a new version. Every note carries a section or time code, a direction, and whether structure changes, plus one person with sign-off authority. The acceptor is not the producer but the brand's named contact, and sign-off means a written reply. Scope, rounds, format and sign-off person are fixed before work starts, so later disputes have a reference.

## Prerequisites and learning goals

You can export a master and stems from a session, you know the project's sample rate and loudness target, and you have a contract stating the revision rounds. By the end you should be able to rewrite a verbal note into a time-coded actionable item; name every round with one consistent version key; complete a revision without overwriting the old version; and use one checklist to verify rounds, measurements and the rollback path before delivery.

## Boundaries and constraints

Rounds are counted by the contract, not by the producer's judgement; a request beyond the rounds starts a new version and is priced before work continues. Platform terms are not a copyright assignment, and reference-track use needs its own clearance. This page makes no permanent price promise; volatile facts follow the terms and contract as of the verification date 2026-11-29. Loudness and true peak follow the client's medium rather than reusing broadcast advice for an online placement. Records and checklists are operational evidence, not legal advice.

## Version naming and records

A version key has five parts: project, major version, round, use and date, written as project_v1.2_master_20261110. Major version v1 stays inside one contract; work outside scope starts v2. Each round's record holds at least six fields: original note, time code, actual change, version key, executor, and sign-off person with date. Old-version directories are read-only and each round is saved separately, never overwritten. The signed version is copied once more, marked with the sign-off date, and the release folder holds only that copy.

## Executable steps

1. Before work, copy deliverables, format, revision rounds and the sign-off person into a list and confirm each item with the client.
2. Freeze v1.0, export the master, backing, four stems and short cut, and record sample rate, bit depth, loudness and true peak.
3. After a note arrives, rewrite it as a time-coded item and decide by scope whether it consumes a contract round.
4. Change only the tracks named in that round on a copy, save under a new version key, and leave the old version read-only.
5. Confirm the change landed in the target section, measure loudness and true peak, and check how stems sum to the master.
6. Send the new version to the sign-off person and record the written reply; if unconfirmed, return to step 3.
7. After sign-off, copy the signed version to the release folder, archive the package with a checksum, and mark the round as used.
8. For a request beyond the rounds, confirm price and a new version key first, then restart as v2.

## Diagram: revision is not overwriting files

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: two revision rounds for a thirty-second cue

Version v1.0 was delivered on 2026-11-03: a thirty-second master, a backing, four stems and a fifteen-second cut, seven audio files, plus a readme and a rights note for nine files. Everything was exported at 48 kHz and 24 bit, the online target was -16 LUFS integrated with true peak no higher than -1 dBTP, and stems summed to the master within 0.1 dB. Round one asked for more drive in the drums from 0:12 to 0:20; the executor raised the drum bus by 1.5 dB, saved as v1.1 on 2026-11-06, and the client confirmed in writing. Round two asked for a warmer chorus from 0:08 to 0:14; the executor added one pad layer, saved and signed off as v1.2 on 2026-11-10, exhausting the two contract rounds. On 2026-11-18 the client asked for a new vocal, which is out of scope, so price was confirmed before starting v2.0. Directories for v1.0 and v1.1 stayed read-only throughout, the signed v1.2 was copied to the release folder, and every version could be reopened exactly.

## Failure cases and troubleshooting

- Input: the client only said warmer, with no time code or section, so nothing can be located. Send the note back and require a section or time code, a direction and whether structure changes; do not queue it until complete.
- Tool: the harmony bus was muted at export, leaving a stem layer missing that the client cannot rebuild. Check bus routing and bypass in the session and re-export from the same source, never substitute a separation of the finished mix for an original stem.
- Rights: the client asked to copy a commercial track without producing a reference licence. Block at rights review and require written clearance or client-owned material, recording the verification date.
- Delivery: v1.2 was signed but the client placed v1.0. Keep only the signed version in the release folder, mark old versions as not signed in the read-only archive, and match version keys to the manifest exactly.
- Process: a third round was still treated as a revision, with no price and no confirmation. Tie contract rounds to version numbers and pause beyond them until price and the new key are agreed.
- Rollback: overwriting destroyed v1.0, so a change of mind cannot be honoured. Save each round under a new key, keep the archive read-only, and store the checksum with the version.

## Exercise and acceptance criteria

Pick a thirty-second piece you made, set a two-round scope, and follow this page from v1.0 to v1.2, then introduce a third-round request deliberately. Hand it to someone who did not make it and ask them to answer, using only the records, what changed in each round, which round was signed, and how to retrieve v1.0. Pass when each round's directory holds seven audio files plus a readme and a rights note for nine files, names match the list item by item, sample rate is 48 kHz at 24 bit, loudness is -16 LUFS plus or minus 0.5 with true peak no higher than -1 dBTP, stems sum to the master within 0.1 dB, every record holds the original note, time code, change, version key, executor, sign-off person and date, the signed version matches the archive key, and old versions reopen with a verifiable checksum. Any question back to you means the revision system has not passed.
:::
