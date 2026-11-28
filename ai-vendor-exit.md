---
id: "ai-vendor-exit"
site: "ai"
cat: "A"
title: "退出与迁移"
title_en: "Leaving a Vendor"
summary: "能不能走，取决于手里有没有可重建的素材、提示与记录"
summary_en: "Whether you can leave depends on owning rebuildable assets, prompts and records."
level: "core"
tags: ["迁移", "导出", "供应商锁定", "归档"]
tags_en: ["migration", "export", "vendor lock-in", "archiving"]
alias: ["退出供应商", "迁移", "vendor exit"]
order: 127
links: ["[[glossary:stems]]", "[[glossary:midi-protocol]]", "[[glossary:termination-right]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/
  - https://replicate.com/docs/
updated: "2026-11-28"
example_mode: "references"
example_basis: "退出能力取决于实际导出、保存媒体并离开原平台重开的结果，需要导出清单、抽样校验与新服务重建记录作证据；MIDI 试听不能验证服务保留期、许可随订阅终止的条款或工程是否迁移成功。"
---

::: zh
账号还能登录时，没人会检查导出。真正要搬的那天，才发现历史作品只有混合音频，提示散在聊天记录里，分轨从未导出。退出能力要在签约时评估，不是在涨价时补救。本页把可带走的资产、迁移步骤与红旗列成清单，依据来自平台文档、实际导出校验与自绘图，不把语法判断寄托在一次试听上。

## 问题：账号还在时没人检查导出

把导出按钮当成可取回性，是最常见的误判。按钮存在不等于导出可用：分轨是不是干声、MIDI 有没有丢速度信息、文件名是否带版本，都要抽样验证。平台条款与保留期以官方文档为准，核验日 2026-11-28；关于哪类资产最难迁移的判断来自编辑实测与推断，不构成法律意见。

## 读者前提与学习目标

前提：你能登录现有账号并导出至少一份成品、分轨与 MIDI。学完应做到：列一份资产清单并判断哪些可重建；区分提示、种子与歌词各自能带走多少；按六步做一次迁移试跑；在看到两条以上红旗时把服务降为临时工具。

## 能带走什么

| 资产 | 常见导出 | 迁移后的状态 | 要提前做 |
|---|---|---|---|
| 成品音频 | WAV、MP3 | 可用，但难再改 | 保留无损版本与母带 |
| 分轨 | WAV，有时限 | 可重混 | 每月导出一次全部分轨 |
| MIDI 与乐谱 | MIDI、MusicXML | 可换音源重建 | 核对速度、调号、音高 |
| 歌词与提示 | 文本、CSV | 可改写，不能直接复用 | 自建提示库与版本号 |
| 种子与参数 | 少见于导出 | 通常绑定模型版本 | 记录模型名、版本、日期 |
| 工程元数据 | 项目文件、JSON | 常缺失 | 截图与字段清单 |

提示是自然语言，换模型后要重写，但结构、约束顺序和排除项可以照搬。种子只在同一模型同一版本内可复现，升级或换供应商后基本失效。歌词、段落标记与和弦进行比种子更耐迁移，应优先保存。

## 可执行步骤：迁移六步

1. 清点资产：成品、分轨、MIDI、歌词、提示、工程元数据。
2. 批量导出，保留无损格式与原始命名，附一份导出清单。
3. 校验：抽样对比时长、采样率、声道、峰值，并记录结果。
4. 在新服务重建三条代表性任务，比较返工量而非只比音质。
5. 双轨运行一个项目周期，再停旧账号。
6. 归档旧账号的条款版本与删除确认，写明核验日。

## 图示：何时该换路线

当精确事件控制、权利、隐私、实时稳定或真人表达优先时，传统工具或人工流程往往更可控。不用 AI 是一种生产决策，不是能力不足；迁移前先确认目标路线能满足硬门。

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次三条任务的重建试跑

某项目用一家在线服务生成了三十条候选。导出后抽样发现分轨只有限时链接，MIDI 丢了速度标记，提示只在聊天记录里。团队把提示与歌词整理成文本，按六步在新服务重建三条代表性任务：一条纯音乐、一条带人声、一条带分轨。结果纯音乐一条两轮通过，带人声一条需重录，分轨一条无法对齐。

| 任务 | 导出的资产 | 重建结果 | 结论 |
|---|---|---|---|
| 纯音乐 | WAV 加提示文本 | 两轮通过 | 可迁移 |
| 带人声 | WAV，无分轨 | 需重录人声 | 部分可迁移 |
| 带分轨 | 限时链接已失效 | 无法对齐 | 不可迁移 |
| 条款快照 | 截图加日期 | 可核对历史条款 | 必须保留 |

## 失败案例与排查

- 导出只给混合音频：把该服务当临时工具，按周期导出并保留无损母带。
- 分轨链接过期：改为每月导出一次本地副本，并记录导出日期。
- 种子换版本后失效：把歌词、和弦与段落标记作为主要可迁移资产保存。
- 许可随订阅终止：在停账号前核对条款并留档，必要时咨询专业人士；清单不构成法律保证。
- 迁移只比音质：改比返工量、可改性、文件完整性与导出权限。
- 没有删除确认：归档旧账号的条款版本与删除回执，写明核验日。

## 练习与验收标准

为一个已完成的小项目做一次退出试跑：清点、导出、校验、重建三条任务，交付资产清单、抽样校验表、重建记录与一封条款快照。验收标准是：六类资产逐项写明有无；成品保留无损版本；分轨有本地副本与日期；MIDI 的速度、调号、音高已核对；提示与歌词是可编辑文本；三条任务都有返工量结论；红旗两条以上时明确写"降为临时工具"；未判断的条款交给专业意见。迁移后的包装见[存档](../archiving-ai-work/)，格式选择见[归档格式](../archive-formats/)。做到这些，你判断的是能否离开，而不是导出按钮是否存在。
:::

::: en
Nobody checks exports while the login still works. On moving day the archive turns out to hold only mixed audio, prompts are buried in chat history and stems were never downloaded. Exit capability is a signing-time question, not a reaction to a price rise. This page turns portable assets, migration steps and red flags into a checklist, grounded in platform documentation, actual export checks and an original diagram rather than a single audition.

## The problem: nobody checks exports while the login works

Treating an export button as retrievability is the common mistake. A button is not usable export: whether stems are dry, whether MIDI kept tempo, and whether filenames carry versions all need sampling checks. Platform terms and retention follow official documentation verified on 2026-11-28; which assets are hardest to move is editorial testing and inference, not legal advice.

## Prerequisites and learning goals

You can log in and export at least a master, stems and MIDI. By the end you should be able to inventory assets and tell which are rebuildable; distinguish how far prompts, seeds and lyrics travel; run a six-step migration trial; and demote a service to a temporary tool when two or more red flags appear.

## What actually travels

| Asset | Usual export | State after migration | Do this early |
|---|---|---|---|
| Finished audio | WAV, MP3 | Usable, hard to revise | Keep lossless masters |
| Stems | WAV, sometimes time-limited | Remixable | Export all stems monthly |
| MIDI and scores | MIDI, MusicXML | Rebuildable with new sounds | Verify tempo, key, pitches |
| Lyrics and prompts | Text, CSV | Rewritable, not reusable as-is | Keep a versioned prompt library |
| Seeds and settings | Rarely exported | Tied to a model version | Record model, version, date |
| Project metadata | Project files, JSON | Often missing | Screenshots and a field list |

Prompts are natural language, so they need rewriting for another model, but structure, constraint order and exclusions carry over. A seed reproduces only within one model version and usually dies on upgrade or migration. Lyrics, section tags and chord progressions survive better than seeds and deserve priority.

## Executable steps: six migration steps

1. Inventory: masters, stems, MIDI, lyrics, prompts and project metadata.
2. Export in bulk, keeping lossless formats and original names, with an export list.
3. Verify by sampling duration, sample rate, channels and peaks, and record the result.
4. Rebuild three representative jobs in the new service and compare rework, not just sound.
5. Run both systems for one project cycle before closing the old account.
6. Archive the old terms version and deletion confirmation, with a verification date.

## Diagram: when to change route

When precise event control, rights, privacy, real-time stability or human expression takes priority, conventional tools or human workflows are usually more controllable. Choosing not to use AI is a production decision, not a lack of capability; confirm the target route passes the hard gates before moving.

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: rebuilding three representative jobs

A project generated thirty candidates in an online service. Sampling after export found stems behind time-limited links, MIDI missing tempo marks and prompts only in chat history. The team turned prompts and lyrics into text and rebuilt three representative jobs: one instrumental, one with vocals and one with stems. The instrumental passed in two rounds, the vocal job needed a re-record, and the stem job could not be aligned.

| Job | Exported assets | Rebuild result | Conclusion |
|---|---|---|---|
| Instrumental | WAV plus prompt text | Passed in two rounds | Migratable |
| With vocals | WAV, no stems | Vocal re-record needed | Partly migratable |
| With stems | Expired links | Could not align | Not migratable |
| Terms snapshot | Screenshot plus date | Historical terms checkable | Must retain |

## Failure cases and troubleshooting

- Mixed audio is the only export: treat the service as temporary and keep periodic lossless exports.
- Stem links expired: keep a local copy exported monthly and record the date.
- Seeds died after a version change: preserve lyrics, chords and section tags as the main portable assets.
- The licence ended with the subscription: check terms and archive before closing, and consult a professional where needed; this checklist is not legal advice.
- Migration compared only sound quality: compare rework, editability, file completeness and export access instead.
- No deletion confirmation: archive the old terms version and deletion receipt with a verification date.

## Exercise and acceptance criteria

Run an exit trial for a small finished project: inventory, export, verify and rebuild three jobs. Submit an asset list, a sampling check, a rebuild record and a terms snapshot. Pass when all six asset classes are marked present or absent; masters are lossless; stems have local copies with dates; MIDI tempo, key and pitches are checked; prompts and lyrics are editable text; each job has a rework conclusion; two or more red flags produce an explicit "temporary tool" decision; and unresolved terms are referred to professional advice. See [archiving the work](../archiving-ai-work/) for packaging and [archiving formats](../archive-formats/) for format choice. Then you are judging whether you can leave, not whether an export button exists.
:::
