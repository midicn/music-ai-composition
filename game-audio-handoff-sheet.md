---
id: "game-audio-handoff-sheet"
site: "ai"
cat: "F"
title: "游戏音频交付表"
title_en: "Game Audio Handoff Sheet"
summary: "用字段化交付表，让引擎侧能复现、验收并追溯每批音频资产。"
summary_en: "Use a field-based handoff sheet so the engine team can reproduce, review and trace every audio asset."
level: "core"
tags: ["游戏音频", "交付", "清单", "命名", "验收"]
tags_en: ["game audio", "handoff", "checklist", "naming", "acceptance"]
alias: ["音频交付表", "引擎交付", "game audio handoff"]
order: 290
links: []
example_mode: "references"
instances: []
example_basis: "本页交付对象是字段表与复现流程，不用曲目试听作证据，改用文件清单、命名规则、版本与权利记录及自绘交付验收流程图支撑结论。"
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.audiokinetic.com/
  - https://tech.ebu.ch/publications/r128
updated: "2026-11-29"
---

::: zh
## 读者前提与学习目标

游戏音频交付不是把音频文件发给程序就结束。引擎侧需要知道哪个文件对应哪个事件、循环点在哪、响度按什么规格、分轨是否齐全、素材来自哪里、版本是哪一版。缺这些信息，对方只能靠猜，返工便从集成阶段开始。

本页面向音频设计师、技术音频和集成工程师，学完应能填出一份让对方按表就能验收的交付表。前提是你已有可导出的资产、事件命名规则和权利记录；背景见[交付与验收](../delivery-qc/)与[交付清单模板](../delivery-manifest-template/)。本文只讲可核查流程，不提供法律保证，不写永久价格或永久功能承诺，易变事实按 2026-11-29 核验。

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 交付表的作用

交付表有三种用途。第一，作为契约：写清本次交什么、不交什么，避免把内部调试素材误当正式资产。第二，作为验收单：对方按表逐项检查，结果用通过或退回记录，不靠口头确认。第三，作为追溯链：半年后仍能回答某个文件由谁、在哪一版、用什么输入生成。

表要覆盖四类对象：音频文件本身、事件与参数映射、技术规格、权利与来源。少任何一类，交付就不完整。表和文件一起归档，不单独放在聊天记录里。

交付表不是法律文件。它记录证据与状态，不替代具体许可条款核验；平台许可不等于著作权，也不等于不侵权。

## 可执行步骤：填写交付表

第一步，确定交付范围。列出本次交付的资产清单和不交付项，例如正式音频交、占位音不交，分轨交、原始候选不交。范围写清可避免把内部素材带进对方工程。

第二步，逐文件填字段。每个文件一条记录：文件名、类别、时长、采样率、位深、声道、响度目标、循环点、尾音处理、文件哈希、生成版本、权利状态。字段不允许留空；无该项时写不适用并说明原因。

第三步，填映射。每个音频文件对应哪个事件名、参数名、总线、状态切换条件，写进映射区。映射与状态表保持一致；若两者冲突，先解决冲突再交付。相关方法见[游戏状态切换表](../game-state-transition-map/)。

第四步，填技术规格。响度目标按客户或平台规格确定并记录核验日，不写通用永久值。格式要求写明编码、起点对齐、是否要求无损。若采用广播响度标准，按当前版本核对，不把旧版数值当默认。

第五步，做自检。按表逐项检查：文件能否在另一台机器打开、命名是否与映射一致、循环点是否落在约定位置、分轨是否齐全、响度是否落在目标区间、权利状态是否齐全。自检未过的条目先退回自己，不交给对方。

第六步，交付与验收。把表、文件、映射、权利记录一起交付。对方按表逐项签收，退回项写明原因与重交期限，修好后重新走一遍自检。

## 字段清单与命名

文件名要能自解释，不用序号代替语义。建议结构是项目缩写、资产类别、状态或玩法段落、版本、序号，例如：项目_环境_探索_v03_01。命名一旦确定就写进规则，交付表按规则核对，不按个人习惯判断。

事件名与文件名分开记录。文件名给人看，事件名给引擎用；两者不要求相同，但必须在映射表里一一对应。事件名用小写与下划线，避免空格和特殊字符。

版本字段至少包含生成工具或模型版本、检查点、参数快照和导出日期。提示词或任务单另存文件并在表中引用路径与哈希，不把长文本塞进表格。文件哈希用于确认对方收到的就是被验收的那一份。

权利字段记录输入来源、声音同意、输出商用、地区、期限、披露要求和证据位置。任何一项未知就标为阻断，不进入正式交付；这项记录不是法律意见。

## 具体案例：一次引擎交付

设定一个可核查的练习：交付一个关卡的音频包，包含三条状态音乐、八条环境音、十二条界面音和两组分轨，总时长约四分钟。响度目标由项目方给定并在表中写明核验日，不在此设定具体永久数值。

填表时，三条音乐各自记录循环点、进入状态与淡出时长；八条环境音标注是否流式加载；界面音按事件名映射；两组分轨列出轨数与对齐检查结论。每个文件附哈希，映射区与状态表逐行对照。自检发现一条环境音的命名少了状态字段，退回重命名并重新生成映射表后再交。

对方验收时按表抽查：随机抽三个文件核对哈希，抽两个事件做引擎触发，抽一组分轨检查对齐，再查权利字段是否齐全。发现一组分轨缺少低通检查记录，退回并写明补测要求。重交时只替换被退回项，其余文件哈希不变；若哈希大面积变化，说明交付过程混入了未记录改动，需要重新自检整包。

## 失败案例与排查

失败一，缺分轨。表现为对方要改一个声部却发现只有立体声成品。排查方法是在自检时按表核对分轨数量；正确做法是在交付范围里写明哪些资产必须带分轨，缺项直接退回。

失败二，命名含糊。表现为事件名与文件名对不上，集成时找不到资源。排查方法是用命名规则逐项校验；正确做法是映射表一一对应，命名规则写进交付说明。

失败三，无许可记录。表现为权利字段空白或只写已获授权而无证据位置。排查方法是搜索证据路径是否存在；正确做法是未知项标阻断，证据缺失视为未通过。

失败四，复听不通过但照交。表现为表上写待确认却仍发出。排查方法是检查验收栏是否有退回标记；正确做法是先退回自己，修好后再走完整自检。相关流程见[交付与验收](../delivery-qc/)。

## 权利与复现

交付表要能支撑复现。对方拿到包之后，应能用任务单、模型版本、参数快照、输入哈希和导出日期解释每个文件是怎么来的。若半年后只能靠文件名回忆，说明记录不足。

权利记录分层写：输入来源、声音同意、模型或平台条款、输出商用范围、署名披露、地区与期限。每层写状态与证据位置，未知项阻断。表格不提供法律保证，权利判断仍需核对具体条款；一般边界见[AI 输出与版权](../copyright-of-ai-output/)与[归属与披露](../attribution-and-disclosure/)。

复现不等于交付全部内部材料。客户包只含获准文件；原始候选、调试日志和未授权素材留在内部归档，表中只引用其存在与哈希，不随包发出。

## 练习：完成一份交付表

选一个小资产包，含至少两条状态音乐、四条环境音和六个界面音，按字段清单逐文件填表，再填映射区与权利区。自行按命名规则校验，制造一次命名错误、一次缺分轨和一次权利字段未知，确认自检能把它们挡下来。

接着请同事按表验收：抽查三个文件哈希、触发两个事件、核对一组分轨、检查权利证据。把退回项写成带原因和期限的记录，重交后只替换被退回项并核对其余哈希未变。

## 验收标准

通过标准是：交付范围写明交与不交；每个文件字段齐全，不留空白；命名规则可执行且映射一一对应；版本记录含模型、参数与导出日期；文件哈希齐全；响度目标写明规格与核验日；权利每项有状态与证据位置；未知项阻断；自检在交付前完成；退回项有原因与期限；重交后未改动文件哈希不变。达到这些，交付才从发出文件变成对方能复现的资产包。相关预算约束见[游戏音频运行时预算](../game-audio-runtime-budget/)。
:::

::: en
## Reader prerequisites and learning goals

Game audio handoff is not finished when the files are sent to programmers. The engine side needs to know which file maps to which event, where the loop point sits, which loudness specification applies, whether stems are complete, where the material came from and which version it is. Without this, the other side has to guess and rework begins at integration.

This page is for audio designers, technical audio staff and integration engineers. By the end you should be able to fill a sheet that lets the recipient review the delivery item by item. You need exportable assets, a naming convention and rights records; see [delivery and acceptance](../delivery-qc/) and [delivery manifest template](../delivery-manifest-template/). This page covers checkable process only, offers no legal guarantee and fixes no permanent price or feature promise. Volatile facts are dated 2026-11-29.

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Purpose of the handoff sheet

The sheet has three uses. First, it is a contract: it states what is and is not delivered, so internal debug material is not mistaken for final assets. Second, it is an acceptance form: the recipient checks each item and records pass or return instead of confirming verbally. Third, it is a traceability chain: months later you can still say who produced a file, in which version and from which input.

It must cover four object types: the audio files themselves, event and parameter mapping, technical specifications, and rights and provenance. Missing any one makes the delivery incomplete. The sheet is archived with the files, not left in a chat thread.

The sheet is not a legal document. It records evidence and status and does not replace review of specific licence terms. A platform licence is not copyright ownership and is not a guarantee of non-infringement.

## Executable steps: fill the sheet

Step one, fix the scope. List the assets in this delivery and the exclusions, for example final audio delivered while placeholder sound and original candidates are not. A clear scope prevents internal material from entering the recipient's project.

Step two, fill fields per file. One record per file: name, category, duration, sample rate, bit depth, channels, loudness target, loop point, tail handling, file hash, generation version and rights status. No field stays blank; when an item does not apply, write not applicable with a reason.

Step three, fill the mapping. For each file state its event name, parameter name, bus and state-change condition in the mapping section. Keep the mapping consistent with the state map; resolve any conflict before handoff. See [game state transition map](../game-state-transition-map/).

Step four, fill technical specifications. Set the loudness target from the client or platform specification and record the verification date, not a permanent universal figure. State encoding, start alignment and whether lossless is required. If a broadcast loudness standard applies, check its current version rather than carrying an old number forward.

Step five, self-check. Walk the sheet: open each file on another machine, check naming against mapping, confirm loop points at agreed positions, confirm stems are complete, check loudness against target and verify rights fields. Return failing items to yourself before involving the recipient.

Step six, deliver and accept. Send the sheet together with files, mapping and rights records. The recipient signs off item by item; returns state a reason and a deadline, and the corrected items repeat the full self-check.

## Field list and naming

A file name should explain itself; do not use a bare number. A workable structure is project abbreviation, asset category, state or gameplay section, version and index, for example project_amb_explore_v03_01. Once set, the convention is written down and the sheet is checked against it, not against personal habit.

Record event names separately from file names. A file name is for people, an event name is for the engine; they need not match but must correspond one to one in the mapping table. Use lowercase and underscores for events and avoid spaces and special characters.

The version field covers at least generation tool or model version, checkpoint, parameter snapshot and export date. Store the prompt or task schema in a separate file and reference its path and hash from the sheet instead of pasting long text into a table cell.

Rights fields record input source, voice consent, commercial output, territory, term, disclosure requirements and evidence location. Any unknown item is marked as blocking and does not enter formal handoff. The record is not legal advice.

## Concrete case: one engine delivery

Use a checkable exercise. Deliver one level's audio package: three state tracks, eight ambience items, twelve UI sounds and two stem groups, about four minutes total. The client supplies the loudness target, written into the sheet with its verification date; no permanent figure is assumed here.

For each of the three music tracks record loop point, entry state and fade duration; mark which ambience items stream; map UI sounds by event name; list stem counts and alignment results for the two groups. Attach a hash to every file and cross-check the mapping against the state map row by row. Self-check finds one ambience item missing the state field in its name, so it is renamed, the mapping regenerated and only then delivered.

During acceptance the recipient samples three files for hash checks, triggers two events in engine, checks one stem group for alignment and verifies rights evidence. One stem group lacks a low-pass check record, so it is returned with a stated retest requirement. On redelivery only the returned items change and other hashes stay the same; if hashes change broadly, unrecorded edits entered the package and the whole set must be self-checked again.

## Failure cases and troubleshooting

Failure one, missing stems. Symptom: the recipient must edit one part but only a stereo master exists. Check by verifying stem counts against the sheet during self-check; the fix is to state in scope which assets must carry stems and return any gap.

Failure two, ambiguous naming. Symptom: event and file names do not match and resources cannot be found at integration. Check by validating each name against the convention; the fix is a one-to-one mapping with the convention written into the handoff note.

Failure three, no licence record. Symptom: a rights field is blank or says authorised without an evidence location. Check whether the evidence path exists; the fix is to mark unknown items as blocking and treat missing evidence as failure.

Failure four, failed review still delivered. Symptom: the sheet says pending confirmation but the package was sent. Check the acceptance column for a return mark; the fix is to return the item to yourself and repeat the full self-check. See [delivery and acceptance](../delivery-qc/).

## Rights and reproducibility

The sheet must support reproduction. Given the task schema, model version, parameter snapshot, input hash and export date, the recipient should be able to explain how every file was made. If months later only file names remain, the record was insufficient.

Write rights in layers: input source, voice consent, model or platform terms, commercial output scope, credit and disclosure, territory and term. Each layer carries a status and evidence location, and unknown items block. The sheet offers no legal guarantee; specific terms still require review. General boundaries are covered in [copyright of AI output](../copyright-of-ai-output/) and [attribution and disclosure](../attribution-and-disclosure/).

Reproducibility does not mean handing over every internal artefact. The client package contains only cleared files; original candidates, debug logs and unlicensed material stay in internal archives, referenced in the sheet by existence and hash rather than shipped.

## Exercise: complete a handoff sheet

Choose a small asset package with at least two state tracks, four ambience items and six UI sounds. Fill the sheet per file, then complete the mapping and rights sections. Validate names against the convention and deliberately create one naming error, one missing stem set and one unknown rights field, confirming that self-check blocks all three.

Ask a colleague to accept against the sheet: sample three file hashes, trigger two events, inspect one stem group and verify rights evidence. Write returns with reasons and deadlines, then redeliver only the returned items and confirm other hashes did not change.

## Acceptance criteria

Pass when scope states what is and is not delivered; every file field is filled with no blanks; the naming convention is executable and the mapping is one to one; version records include model, settings and export date; file hashes are complete; the loudness target names its specification and verification date; each rights item has status and evidence location; unknown items block; self-check is completed before handoff; returns carry reasons and deadlines; and unchanged files keep their hashes after redelivery. At that point handoff moves from sending files to delivering a package the recipient can reproduce. See [game audio runtime budget](../game-audio-runtime-budget/).
:::
