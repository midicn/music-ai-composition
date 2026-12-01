---
id: "project-portfolio-maintenance"
site: "ai"
cat: "H"
title: "作品集长期维护"
title_en: "Long-term Portfolio Maintenance"
summary: "作品集不是陈列柜，是一套能持续核验权利与可重开性的档案"
summary_en: "A portfolio is not a gallery: it is an archive whose rights and reopenability stay verifiable."
level: "core"
tags: ["作品集", "维护", "权利", "归档"]
tags_en: ["portfolio", "maintenance", "rights", "archive"]
alias: ["作品集", "长期维护", "portfolio upkeep"]
order: 312
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["归档", "权利复核", "版本核对", "发布维护"]
tool_verified: "2026-11-29"
links: ["[[glossary:master-rights]]", "[[glossary:licensing]]", "[[glossary:work-for-hire]]", "[[glossary:termination-right]]"]
instances: []
sources:
  - https://www.copyright.gov/ai/
  - https://elevenlabs.io/use-policy
  - https://replicate.com/docs/topics/predictions/data-retention
  - https://www.ableton.com/en/manual/managing-files-and-sets/
updated: "2026-11-29"
example_mode: "references"
example_basis: "作品集维护要靠权利状态表、可重开的工程与可复核的归档来证明；一段能播放的样片不能说明授权仍有效、工程依赖齐全或条款已更新，因此本页用可核查的维护流程与清单作依据。"
---

::: zh
作品集最容易在两年后失效：链接还在，样片还能播，但授权早已到期，工程用的是停服软件，公开的那条还带着客户没同意公开的人声。长期维护不是挑好看的曲子排成一页，而是让每个项目在未来某个具体用途上仍可用。本页把维护写成一张状态表、一轮权利复核、一次重开测试和一套发布核对，每项都能被第三方复查。

## 需求长什么样

一个具体的维护需求是这样：自由声音设计师要维护十二个已交付项目，每个项目保留标准包九件，其中母版、伴奏、四条分轨、十五秒短版共七个音频，另加 readme 与授权说明；统一 48 kHz、24 bit，母版按 -16 LUFS 积分响度、真峰值不高于 -1 dBTP 归档。公开作品集展示十二条三十秒样片，但只放签收版。验收人是接手的同事或客户方对接人，不是维护者自己。需求要写清维护周期、公开范围、授权到期提醒与重开抽检比例，否则维护会退化成偶尔整理文件夹。

## 读者前提与学习目标

前提：你能列出每个项目的交付包、知道每项授权的范围与期限、并能打开当前工程的原生格式。学完后你应能做到四件事：为每个项目建一张含用途、地域、期限、署名与到期日的状态表；按季度触发到期提醒并留下执行记录；按年抽样重开工程并核对导出结果；在发布前发现旧版占位、未授权素材与规格漂移三类问题。

## 边界与约束

平台条款不等于著作权转让，也不等于不侵权；授权范围以合同和书面许可为准。公开样片与人声素材要分别确认，客户未同意公开的部分即使项目已签收也不能放。保留期按合同与适用法律走，本页只给操作清单，不构成法律保证。不写价格永久承诺，易变事实以核验日 2026-11-29 的服务条款为准。规格数值是项目约定，不是所有平台的通用建议。

## 作品集清单结构

每个项目一行状态记录，字段固定为项目号、交付日期、版本键、文件数、用途、地域、期限、到期日、署名要求、公开状态、重开结果、复核日期与执行人。十二个项目对应十二行，任一项留空就进入待确认，不用猜测填补。状态表与归档目录用同一项目号关联，发布目录只引用签收版版本键。到期日按季度汇总，临近到期的项目提前进入续期流程。

## 可执行步骤

1. 盘点全部已交付项目，按项目号建立状态表，逐行补齐版本键与文件数。
2. 核对每个项目归档包是否含七个音频加 readme 与授权说明共九件，缺项登记并回补。
3. 逐项填写用途、地域、期限、到期日与署名要求，把平台条款与书面许可分开记录。
4. 每季度做一次权利复核，按到期日排序，提前发起续期并写入执行记录。
5. 每年抽样重开工程，在当前软件中打开并导出，核对分轨相加与母版的关系。
6. 遇到停服格式，迁移到当前软件并保留原始工程只读副本，附迁移说明与日期。
7. 发布前逐条核对公开样片的版本键、人声授权与规格，下架未授权条目并记录原因。
8. 每次复核、迁移、下架与续期都写日期与执行人，状态表随归档目录一起只读保存。

## 图示：维护先定位任务，再比较工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：十二个项目的年度维护

维护者管着 P01 到 P12 共十二个项目，每包九件，合计一百零八个文件，全部按 48 kHz、24 bit 归档，母版 -16 LUFS 积分响度、真峰值不高于 -1 dBTP。年度复核从 2026-11-29 起算，一年做四次季度权利复核。复核发现 P04 与 P09 的授权在 2026-12-31 到期，于 2026-12-01 提前三十天发起续期并把执行人写进状态表。重开测试从十二个项目中抽三个，占百分之二十五；其中 P07 是 2019 年的老项目，工程用已停服的软件打不开，维护者把它迁移到当前软件，同时保留原始工程只读副本和一份日期为 2026-11-29 的迁移说明。公开作品集原本有十二条三十秒样片，核对时发现 P02 的样片含客户未授权公开的人声，当天将其下架并换上纯音乐版，下架原因与日期留档。其余十一条样片的版本键逐一与签收版对齐，没有出现旧版占位。

## 失败案例与排查

- 输入类：新项目没填授权到期日，两年后无法判断能否继续公开展示。建表时把到期日设为必填字段，缺失即进入待确认，不靠记忆补写。
- 工具类：老项目工程用停服软件，打不开也无法导出分轨。迁移到当前软件并保留只读原始副本，附迁移说明与日期，不用重新生成代替原始工程。
- 权利类：样片含客户未同意公开的人声，项目虽已签收仍不能公开。立即下架，换纯音乐版，记录下架原因、日期与执行人，等书面授权到位再恢复。
- 交付类：公开目录放的是旧版 v1.0，而签收版是 v1.2。发布目录只引用签收版版本键，与归档逐字一致，旧版留在只读归档并标注非签收。
- 流程类：只做看起来没问题的目视检查，三年没重开任何工程。按年抽样重开并记录结果，打不开即触发迁移，不以目录整齐作为通过依据。
- 权利类：把平台服务条款当成永久许可，条款变更后授权失效。以合同与书面许可为准，单独记录每次核验日期 2026-11-29，条款变化后重新确认。

## 练习与验收标准

从你手上挑十二个项目，按本页建立状态表并完成一轮复核与一次重开抽检。交给一位没参与维护的人，让对方只凭状态表与归档回答三件事：哪些项目授权即将到期、哪一条样片被下架及原因、如何取回某个项目的签收版。验收标准是十二行记录字段齐全，每行对应九件文件，合计一百零八个文件且命名与清单逐项对上；规格为 48 kHz、24 bit，母版 -16 LUFS 正负 0.5、真峰值不高于 -1 dBTP；四项权利复核与两次到期续期（P04、P09）有日期与执行人；抽样重开三个项目，其中 P07 有迁移说明与只读原始副本；十二条样片中十一条与签收版版本键一致，一条下架有原因与日期；全部记录随归档只读保存且可复核。对方若需要问你才能回答，说明作品集维护还没通过。
:::

::: en
A portfolio often expires quietly after two years: the links still work and the demo still plays, but the licence has lapsed, the session opens only in retired software, and the public clip still carries a voice the client never cleared. Long-term maintenance is not choosing flattering tracks for a page; it is keeping every project usable for a concrete future purpose. This page turns maintenance into a status sheet, a rights review, a reopen test and a release check, each verifiable by a third party.

## What the brief looks like

A concrete maintenance brief reads like this: a freelance sound designer maintains twelve delivered projects, each with a standard package of nine items, of which seven are audio (a master, a backing, four stems and a fifteen-second cut) plus a readme and a rights note; everything is archived at 48 kHz and 24 bit, the master at -16 LUFS integrated with true peak no higher than -1 dBTP. The public portfolio shows twelve thirty-second demos, signed versions only. The acceptor is a colleague taking over or the client's contact, not the maintainer. The brief must state the maintenance cycle, public scope, expiry reminders and the reopen sampling ratio, or maintenance degenerates into occasional folder tidying.

## Prerequisites and learning goals

You can list each project's delivery package, you know each licence's scope and term, and you can open the current native session format. By the end you should be able to build a status sheet per project covering use, territory, term, credit and expiry date; trigger expiry reminders quarterly with an execution record; sample and reopen sessions annually and verify the export; and catch old-version placeholders, uncleared material and format drift before publishing.

## Boundaries and constraints

Platform terms are not a copyright assignment and not a guarantee of non-infringement; scope follows the contract and written licence. Public demos and voice material are cleared separately, and a client's unapproved part cannot be published even when the project is signed off. Retention follows the contract and applicable law; this page gives operational steps only and is not legal advice. No permanent price promise is made, and volatile facts follow the terms as of the verification date 2026-11-29. The numeric specifications are project conventions, not universal advice for every platform.

## Portfolio sheet structure

Each project gets one status row with fixed fields: project id, delivery date, version key, file count, use, territory, term, expiry date, credit requirement, public status, reopen result, review date and executor. Twelve projects mean twelve rows, and any blank field enters a pending state rather than being filled by guesswork. The sheet and the archive directory share the same project id, and the release folder references only signed version keys. Expiry dates are aggregated by quarter so nearing projects enter renewal early.

## Executable steps

1. Inventory all delivered projects and build the status sheet by project id, filling in version keys and file counts row by row.
2. Check that each archived package holds seven audio files plus a readme and a rights note for nine items; register and backfill any gap.
3. Fill use, territory, term, expiry date and credit requirement for each row, keeping platform terms separate from written licences.
4. Run a rights review each quarter, sort by expiry date, start renewals early and write an execution record.
5. Sample and reopen sessions annually in the current software and export, checking how stems sum to the master.
6. When a format is retired, migrate to current software and keep the original session read-only with a dated migration note.
7. Before publishing, check each public demo's version key, voice clearance and format, and take down uncleared entries with a recorded reason.
8. Date and attribute every review, migration, takedown and renewal, and keep the sheet read-only beside the archive.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a year of maintaining twelve projects

A maintainer holds twelve projects, P01 through P12, nine items each for one hundred and eight files, all archived at 48 kHz and 24 bit with masters at -16 LUFS integrated and true peak no higher than -1 dBTP. The annual cycle starts on 2026-11-29 with four quarterly rights reviews. Review found that P04 and P09 expire on 2026-12-31, so renewal was started thirty days early on 2026-12-01 and the executor was recorded in the sheet. Reopen testing sampled three of twelve projects, twenty-five percent; P07 was a 2019 project whose session opened only in retired software, so it was migrated to current software while the original session stayed read-only with a migration note dated 2026-11-29. The public portfolio held twelve thirty-second demos, and a check found that the P02 demo carried a voice the client had not cleared for publication; it was taken down that day and replaced with an instrumental version, with the reason and date archived. The remaining eleven demos had their version keys matched to signed versions one by one, with no old-version placeholder left.

## Failure cases and troubleshooting

- Input: a new project has no expiry date, so two years later nobody can tell whether public display is still allowed. Make expiry date mandatory at sheet creation and move blanks to pending rather than reconstructing from memory.
- Tool: a legacy session opens only in retired software and stems cannot be exported. Migrate to current software and keep a read-only original copy with a dated migration note; do not regenerate audio in place of the original session.
- Rights: a demo carries a voice the client never approved for publication, and a signed project still cannot be shown. Take it down immediately, use the instrumental version, and record reason, date and executor; restore only after written clearance.
- Delivery: the public folder holds v1.0 while the signed version is v1.2. Reference only the signed version key in the release folder and match it exactly to the archive; keep the old version read-only and marked not signed.
- Process: checks were only visual, and no session was reopened for three years. Sample and reopen annually with a recorded result; a failure to open triggers migration, and a tidy folder is not evidence of pass.
- Rights: platform terms were treated as a permanent licence and lapsed when terms changed. Follow the contract and written licence, record each verification date including 2026-11-29, and reconfirm after any term change.

## Exercise and acceptance criteria

Choose twelve projects of your own, build the status sheet, and complete one rights review plus one reopen sample. Hand it to someone who did not maintain the work and ask them to answer, using only the sheet and archive, which licences are nearing expiry, which demo was taken down and why, and how to retrieve a project's signed version. Pass when twelve rows are complete, each maps to nine items for one hundred and eight files whose names match the list, the format is 48 kHz at 24 bit with masters at -16 LUFS plus or minus 0.5 and true peak no higher than -1 dBTP, four quarterly reviews and two renewals (P04 and P09) carry dates and executors, three sampled projects reopen with P07 holding a migration note and a read-only original, eleven of twelve demos match signed version keys with one takedown recording a reason and date, and all records are read-only and verifiable beside the archive. Any question back to you means the portfolio maintenance has not passed.
:::
