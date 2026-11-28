---
id: "ai-data-residency"
site: "ai"
cat: "A"
title: "数据驻留与隐私"
title_en: "Data Residency and Privacy"
summary: "上传之前先分清：素材去哪、留多久、会不会进入训练。"
summary_en: "Before uploading, establish where the material goes, how long it stays and whether it can enter training."
level: "core"
tags: ["数据驻留", "隐私", "训练数据", "上传"]
tags_en: ["data residency", "privacy", "training data", "uploads"]
alias: ["数据驻留", "隐私检查", "data residency"]
order: 125
links: ["[[glossary:stems]]", "[[glossary:licensing]]", "[[glossary:public-domain]]"]
instances: []
sources: ["https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng", "https://replicate.com/docs/topics/predictions/data-retention"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论素材上传、保留和跨境处理，需要核对适用法规、服务保留政策及实际部署；普通MIDI回放不能证明数据存储地点或隐私措施。"
---

::: zh
## 先把“上传”拆成数据处理

把客户未发行的分轨拖进网页生成器，不是简单复制。文件会经过请求链路，形成传输副本、任务记录、输出和日志；部分内容还会交给存储、人工审核或支持团队。文件小、只试听一次、页面标“私密”，都不能证明没有后续副本。

先确认有权提供素材，再确认客户合同允许这种处理，最后核对条款与实际配置；任一项未知就暂停。具体义务取决于处理目的、各方角色与适用法规，必要时应由法务或隐私负责人复核。本文不是法律意见。

```image
{"src":"assets/images/cloud-local-boundary.svg","alt":"云端与本地路线按数据去向、保留、训练、跨境、硬件和成本六项逐行比较，敏感数据优先本地，并在同一交付周期内比较硬件投入与云服务费用。","alt_en":"Cloud and local routes are compared across data destination, retention, training, cross-border transfer, hardware and cost; sensitive data favours local processing, with hardware and service fees assessed over one delivery cycle.","caption":"自绘示意图：服务商政策、数据处理区域与许可条款需按当前版本核对。","caption_en":"Original diagram: provider policies, processing regions and licence terms must be checked against their current versions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 画出去向：从输入到每一个副本

画一张数据流图，列出文件经过的浏览器或插件、API、推理、存储、数据库、队列、备份、监控和工单系统。每站记录运营主体、地区、数据、期限和访问角色；主服务器地区不能覆盖缓存、队列与备份。

内容与元数据分开查。内容包括音频、歌词、参考曲、分轨、封面和输出；元数据包括文件名、项目名、提示、账号、设备、时间戳和分享链接。项目名本身也会泄密。导出到 DAW 后，还要确认云端是否保留任务、预览和链接。

## 保留与删除：期限必须分对象

“保留七天”不够。输入、提示、失败任务、候选与选中输出、账户历史、日志和备份可分别设期限。每项写清起算事件：上传、任务结束、关闭账户或最后访问；并区分自动删除、停用与冷存储。

删除应覆盖主存储、缓存、索引、预览、链接、日志和备份，问清各自清除周期。法定保留、争议冻结或安全日志须说明范围、依据和到期处理。备份按周期轮换，不保证立即物理清除；合同应写明隔离、禁止恢复和到期覆盖。

发起删除后保存编号与回执，到期检查列表、链接、下载入口和管理员视图，记录残留副本及预计清除日。按下删除按钮不等于全部副本消失。

## 训练使用：推理、改进和微调不是一回事

分别问四件事：输入是否只用于本次推理；是否进入训练或微调；是否用于安全过滤、审核、质量评估或人工反馈；供应商是否从输出、提示或行为继续学习。“不用于训练”若只覆盖基础模型，不代表评估集或定制模型也不使用。

核对开关是组织级还是账号级、默认值、生效时间、历史数据是否追溯、关闭后损失哪些功能。企业合同、隐私政策和截图必须对应，一张截图不能覆盖所有产品与旧任务。

不学习不代表模型忘记既有相似内容，也不代表输出没有侵权风险。客户禁止上传，不会因你只推理一次就自动放行。声音克隆或定制训练须另取书面授权，写明数据来源、期限、模型归属、退出处理与删除限制。

## 跨境与第三方：地点、访问和主体分开查

数据驻留问“存在哪里”，跨境处理还要问“谁能从哪里访问”。主存储、备份、灾备、海外支持、远程运维和人工审核可能位于不同地区；一个前端区域不能覆盖全部路径。

索取子处理者清单，核对名称、服务、地区、数据和联系方式，约定变更通知、异议处理与退出。为生成而处理，不等于可用于供应商营销或无关开发。合同应明确各方角色、再共享限制、保密和事件通知责任。

客户、制作方与平台合同必须兼容。“使用 AI”不是无限授权，开放 API 也不代表允许交给子处理者。传输机制、行业监管与出口管制交给专业人士；参考[跨境使用与权利](../cross-border-rights/)，不要把服务器地区当法律结论。

## 账号权限、日志与客户机密

账号使用企业身份、多因素认证和最小权限，分开管理员、付费人、成员与审阅者。清理共享账号、个人邮箱团队空间和长期 API 密钥。成员离队时撤销账号、令牌、链接与应用授权并留记录；升级套餐不会自动补齐控制。

日志用于追责排障，不应成为第二份素材库。优先记任务编号、操作者、时间、动作、结果和错误码，避免完整提示、音频、令牌或客户姓名。必须记录 IP 或设备时，说明目的、权限与较短期限，并支持受控查询、导出、防篡改和到期删除。

客户机密首先是合同授权问题。未发行歌曲、报价、姓名、私人录音、聊天截图和发行日期都可能是敏感信息。项目做密级标签，限制下载外链，交付后收回过期权限；保密协议不等于任意上传许可。

## 本地部署：设备内不等于自动合规

本地推理减少向外部服务发送素材，但边界必须实测。检查模型下载、许可证激活、云同步、崩溃报告、统计、更新、远程支持和插件，逐项允许、阻止或记录。离线模式要断网验证，不能只看“离线”标签。

磁盘加密、屏幕锁定、项目目录、备份加密、密钥保管和离职交接同样重要。模型、缓存、临时文件与渲染结果也须定义保留和安全删除。共享工作站上的邻接进程、管理员和备份介质都在边界内。

分开“本地运行既有模型”和“用客户数据训练模型”：前者不授权后者，后者需要数据许可、训练记录、访问控制与退出方案。本地也不自动解决版权、声音同意、输出权利或客户合同。参见[云端与本地模型](../cloud-vs-local-models/)，不要写“本地所以安全”。

## 供应商审查：要证据，不要口号

按数据类型筛选供应商：公开参考曲、内部项目和客户未发行录音不能共用一套审查。高风险项目索取数据处理附录、子处理者清单、保留删除表、事件响应流程和联系人。“绝对安全”“绝不训练”只是待核实线索。

认证要核对标准、版本、法人实体、产品、地区和审计日期及例外项。SOC 2 或 ISO 证书不是永久通行证，也不能单独证明某个音频任务符合客户合同。可要求删除演示、事件通知演练、近期渗透测试摘要和整改状态。

结论写成通过、附条件通过或阻断，并设复查触发器：条款、子处理者、AI 功能、服务区变更，安全事件或续约。留档日期、版本和答复人；制作人员不能把未知解释成“已合规”。

## 案例：未发行人声分轨能否上传

虚构案例：客户寄来未发行歌曲的人声分轨，要求在线分离。合同只写“使用 AI 辅助制作”，未列第三方处理；素材含歌手录音，账号是制作人的个人免费账号。只用于本次任务也不能成为上传理由。

暂停后向客户确认第三方处理、地区、服务商、人工审核与输出期限，再核对歌手许可和平台是否接受客户机密。若不批准，改用经审查的本地方案，或由录音方提供授权替代分轨。音高或节奏特征也不自动脱敏，仍可能关联表演者和未发行作品。

放行后归档合同授权、条款版本、账号设置、保留删除记录与处理日期。任何一项未确认，交付说明只能写“未使用外部在线处理”，不能写“已完全合规”。

## 上传前与交付后检查表

| 检查项 | 通过证据 | 未通过时 |
|---|---|---|
| 输入权利与授权 | 许可、合同、书面确认 | 停止或换输入 |
| 去向与子处理者 | 数据流图、地区与主体 | 补充，不猜 |
| 保留与删除 | 分对象期限、删除回执 | 关自动保存或换路线 |
| 训练与二次使用 | 合同、组织设置、历史说明 | 默认阻断 |
| 跨境与远程访问 | 传输说明、访问政策、法务意见 | 升级复核 |
| 账号与日志 | 权限、密钥、字段与期限 | 先收权 |
| 本地边界 | 断网、遥测、插件、备份检查 | 不称“完全本地” |
| 供应商审查 | 有日期的报告、范围例外、复查日 | 附条件或阻断 |

交付后复查链接、可见性、过期成员、下载权限和云端残留。退出时按[退出与迁移](../ai-vendor-exit/)导出并验证删除，按[过程记录](../documentation-of-process/)留证。合同对照[合同清单](../contract-checklist/)，训练同意见[训练数据与同意](../training-data-and-consent/)。

## 练习：做一页数据处理记录

选一个真实项目，不填客户姓名或未公开曲名。用一页记录六列：数据类别、来源授权、处理主体、存储访问地区、保留删除期限、训练共享状态。未知项写“待确认”，指定负责人和截止日，不写“应该没问题”。

再模拟成员离队，列出账号、密钥、应用和链接；模拟供应商删约，说明本地保留、云端清除和备份处理。让同事只凭记录判断能否上传；若无法判断，记录就未完成。
:::

::: en
## Start by unpacking “upload”

Dragging a client's unreleased stems into a browser generator is not a simple copy. The files enter a request chain and create transfer copies, task records, outputs and audit logs; some material is then handled by storage providers, reviewers or support staff. Small files, a one-off test and a “private” page label do not prove that no downstream copies exist.

Decide in this order: establish your right to provide the material, confirm that the client contract permits the processing, then check the service terms and actual configuration. If any item is unknown, pause. This is an operational review framework, not legal advice. Specific duties depend on purpose, party roles and applicable law; involve legal or privacy staff where required.

```image
{"src":"assets/images/cloud-local-boundary.svg","alt":"云端与本地路线按数据去向、保留、训练、跨境、硬件和成本六项逐行比较，敏感数据优先本地，并在同一交付周期内比较硬件投入与云服务费用。","alt_en":"Cloud and local routes are compared across data destination, retention, training, cross-border transfer, hardware and cost; sensitive data favours local processing, with hardware and service fees assessed over one delivery cycle.","caption":"自绘示意图：服务商政策、数据处理区域与许可条款需按当前版本核对。","caption_en":"Original diagram: provider policies, processing regions and licence terms must be checked against their current versions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Map the destination, including every copy

Draw a data-flow map covering each stop: browser or plugin, API gateway, inference service, object storage, database, queue, delivery network, backups, monitoring and ticketing. For every stop, record the operator, country or region, data held, retention period and access roles. A single “main server region” does not cover caches, queues or backups.

Separate content from metadata. Content includes audio, lyrics, references, stems, artwork and outputs. Metadata includes filenames, project names, prompts, accounts, device details, timestamps and share links. A project name such as an artist's unreleased album can itself disclose a secret. After exporting to your DAW, separately confirm whether tasks, previews and share links remain online.

## Retention and deletion need itemised periods

One statement such as “kept for seven days” is not enough. Inputs, prompts, failed jobs, candidates, selected outputs, account history, logs and backups may have different periods. Record the trigger for each: upload, job completion, account closure or last access. Distinguish automatic deletion, expiry and movement to cold storage.

A deletion request should cover primary storage, caches, indexes, previews, share links, logs and backups. Ask for the actual purge period for each copy. Where legal retention, dispute holds or security logs apply, the provider should explain the scope, basis and expiry rather than answer only “deletion is not possible.” Backups commonly rotate on a schedule; do not assume immediate physical erasure. The contract should specify isolation, restrictions on restoration and eventual overwriting.

Verify the result. Submit deletion, retain the request number and receipt, then check lists, share links, download routes and administrator views after the stated period. Record any remaining copies and their expected removal dates. Pressing a delete button alone does not prove that every provider copy has disappeared.

## Training use: inference, improvement and fine-tuning differ

Ask four separate questions: was the input used for this inference; did it enter training or fine-tuning; was it used for safety filtering, abuse review, quality evaluation or human feedback; and does the provider continue learning from outputs, prompts or behaviour? “Not used for training” may cover only a base model while leaving evaluation datasets or custom models outside the promise.

Check whether the control is organisation-wide or per account, its default, effective time, treatment of historical data and feature consequences. Align the enterprise contract, privacy notice and account screenshot. One settings screenshot does not cover every product line or earlier task.

A no-learning promise does not mean a model has forgotten pre-existing similarities or that outputs carry no infringement risk. Conversely, a client ban on uploads is not lifted because you intend inference only. Voice cloning and custom training need separate written permission covering data sources, retention, model ownership, exit handling and deletion limits.

## Cross-border processing and third parties need separate checks

Data residency asks where data is stored. Cross-border processing also asks who can access it from where. Primary storage, backups, disaster-recovery sites, overseas support, remote administration and human review may sit in different regions. Confirming one front-end region does not cover those access paths.

Request the current subprocessor list and check each party's name, service, region, data categories and contact details. Contract for change notice, objection handling and exit. Third-party sharing also needs a purpose limit: processing to complete a generation does not permit the provider's unrelated marketing, talent pools or model development. Define party roles, onward-sharing restrictions, confidentiality and incident-notification duties.

Client, producer and platform contracts must agree. Permission to “use AI” is not unlimited consent, and an open API does not authorise sending client stems to subprocessors. Leave transfer mechanisms, sector rules and export controls to qualified reviewers. [Cross-border use and rights](../cross-border-rights/) provides context, but a server region is not a legal conclusion.

## Control accounts, logs and client secrets

Use business identity, multi-factor authentication and least privilege. Separate administrators, billing owners, project members and read-only reviewers. Remove shared accounts, team spaces created through personal email, long-lived API keys and unnecessary third-party app permissions. On departure, revoke accounts, tokens, share links and app authorisations while retaining an audit trail. A plan or seat upgrade does not supply these controls automatically.

Logs support accountability and diagnosis; they should not become a second copy of the material. Prefer job IDs, actor, time, action, outcome and error code. Avoid complete prompts, audio, access tokens and client names. Where IP addresses or device data are necessary, document purpose, access and a short retention period. Logs also need controlled access, export, tamper protection and expiry.

Client confidentiality begins with contract and permission, not technology. Unreleased songs, fee quotes, real names, private recordings, messages and release dates can all be sensitive. Apply an internal classification, restrict downloads and external links, and revoke stale access after delivery. An NDA does not grant unrestricted upload rights.

## Local deployment is not automatically compliant

Local inference reduces transmission to an external inference service, but the boundary must be tested. Inspect model downloads, licence activation, cloud sync, crash reporting, usage statistics, automatic updates, remote support and plugin services. Allow, block or record each one. Verify offline mode with networking disconnected; a setting label is not proof.

Disk encryption, screen locking, dedicated project folders, encrypted backups, key custody and offboarding matter too. Models, caches, temporary files and renders still consume storage and need retention and secure-deletion rules. On a shared workstation or render farm, neighbouring processes, administrators and backup media sit inside the boundary.

Separate running an existing model locally from training a model on client data. The first does not authorise the second. Custom training requires data permission, training records, model access control and an exit plan. Full locality does not settle input copyright, voice consent, output rights or the client contract. Use [Cloud versus local models](../cloud-vs-local-models/) for selection, but record a conditional decision rather than “local, therefore safe.”

## Vendor review requires evidence, not slogans

Screen vendors by data class: public reference music, internal team projects and unreleased client recordings should not share one review. High-risk work needs a data-processing addendum, subprocessor list, retention and deletion schedule, incident-response process and named contact. Sales statements such as “completely secure” or “never trained on” are leads to verify, not evidence.

Check a security certification's standard, version, covered legal entity, product, region and audit date, including exceptions. A SOC 2 report or ISO certificate is neither a permanent pass nor proof that a particular audio task meets the client contract. Ask for a deletion demonstration, an incident-notification walkthrough, or a recent penetration-test summary with remediation status.

Record the verdict as approved, conditional or blocked, with a review trigger. Reassess when terms change, a subprocessor is added, an AI feature launches, service regions move, an incident occurs or a contract renews. Archive dates, versions and named responses; producers must not translate unknowns into “compliant.”

## Case study: may unreleased vocal stems be uploaded?

This fictional practice case involves an unreleased song's vocal stems sent for online separation. The contract says only “AI-assisted production” and names no third-party processing. The stems contain a singer's recorded performance, and the account is the producer's personal free account. One-off task use does not justify uploading.

Pause and ask the client to approve the processing, identify regions and providers, state whether human review is permitted and set output retention. Check whether the singer's permission covers this processing and separation, and whether the platform accepts client-confidential material. If approval is refused, use a reviewed local workflow or ask the recording party for authorised alternative stems. Extracting pitch or rhythm features is not automatic anonymisation; derived data can still identify a performer or unreleased work.

After approval, archive the contract permission, terms version, account settings, retention and deletion records, and processing date. If any item remains unresolved, the delivery note should say “no external online processing was used,” not “fully compliant.”

## Checklist before upload and after delivery

| Check | Passing evidence | If it fails |
|---|---|---|
| Input rights and client permission | Licence, contract clause, written approval | Stop or replace the input |
| Destinations and subprocessors | Data-flow map, region and party list | Request details; do not guess |
| Retention and deletion scope | Per-data schedule, deletion receipt | Disable autosave or change route |
| Training and secondary use | Contract, organisation settings, historical-data terms | Block by default |
| Cross-border access | Transfer statement, support-access policy, legal review | Escalate |
| Accounts and logs | Permission list, key register, log fields and periods | Restrict access first |
| Local boundary | Network-disconnect test, telemetry and plugin review, backup policy | Do not call it fully local |
| Vendor review | Dated report, scope and exceptions, next review | Conditional or blocked |

After delivery, recheck share links, project visibility, departed members, downloads and cloud remnants. For exit, export assets and verify deletion using [Exit and migration](../ai-vendor-exit/). Preserve process evidence with [Documentation of process](../documentation-of-process/). Compare contract language with [AI contract checklist](../contract-checklist/) and training consent with [Training data and consent](../training-data-and-consent/).

## Exercise: create a one-page processing record

Choose a real project without entering client names or unpublished titles. Complete six columns: data category, source and permission, processing party, storage and access regions, retention and deletion periods, and training or sharing status. Mark unknowns “to be confirmed,” with an owner and deadline; do not write “probably fine.”

Then simulate a team member's departure: list accounts, keys, apps and links to revoke. Simulate vendor termination: state what remains local, when cloud copies clear and how backups are handled. Finally, ask a colleague to decide whether upload is permitted using only the record. If they cannot decide, the record is unfinished.
:::
