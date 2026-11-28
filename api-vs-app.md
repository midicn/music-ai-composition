---
id: api-vs-app
site: ai
cat: A
title: 接口与应用
title_en: API versus App
summary: 从一次创作到批量生产，按工作量、数据边界与维护能力选择入口。
summary_en: Choose an app, API, local model or plug-in by workload, data boundaries and maintenance capacity.
level: core
tags: [接口, 自动化, 工作流, 批处理]
tags_en: [API, automation, workflow, batch]
alias: [API, 接口, 批量生成, api vs app]
order: 9
links:
  - "[[glossary:daw]]"
  - "[[glossary:stems]]"
  - "[[glossary:monitoring]]"
instances:
  - groove-000006 | 固定节奏材料用于对照批量任务中的版本差异，不证明接口质量
  - groove-000007 | 同一材料的另一种演绎，用于检查参数改动是否可复现
  - mutopia-000622 | 符号旋律与结构参照，用于验证音频或 MIDI 导出后可编辑
sources:
  - https://replicate.com/docs/topics/predictions/lifecycle
  - https://replicate.com/docs/topics/predictions/data-retention
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - 生成服务的接口与应用的能力差异，参考公开文档。
  - 自动化批处理的成本与风险；工程实践惯例是主要依据。
updated: 2026-11-28
---

::: zh
## 从一次创作到批量生产

做一首歌，界面上试听、改提示、下载文件往往最直接；每天交付几十个固定规格的版本，才值得讨论队列、自动验收和成本上限。先写下重复次数、改动幅度、故障负责人和数据边界。API 不是更专业的徽章，App 也不是低效的代名词；真正的分界是重复劳动是否稳定到值得工程化。

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 先分清 App、API、本地与插件

**App** 提供现成试听与导出，适合探索和一次交付。**API** 用程序提交、查询和取回文件，适合固定输入、重复输出与系统集成；鉴权、排队、存储和排错由使用者承担。**本地模型** 改变推理位置，可做成本地 API、应用或插件，适合数据不能外传或长期高频运算，但要承担硬件、升级与备份。**插件** 把处理放进 DAW，减少切窗口并保留工程上下文。

路线可以组合：App 找方向，插件处理音频，稳定步骤交给本地或远端 API。同一模型在不同入口的功能、配额、导出与条款未必相同，要按“入口＋模型版本＋账号档位＋日期”记录。

## 一张表决定走哪条路

| 工作情况 | 优先路线 | 原因与代价 |
|---|---|---|
| 一首歌或一个广告，只做一两次 | App＋DAW | 立即试听；无需维护密钥、队列与回调 |
| 每次换结构，主要在工程内修音频 | App＋插件 | 保留上下文；核对授权与离线可用性 |
| 输入固定，每周重复数十次以上 | API＋人工审听 | 减少手工下载和命名；先证明故障可恢复 |
| 未公开录音、合同素材不能上传 | 本地模型或离线插件 | 数据留在本机；核算硬件、许可与维护 |
| 游戏或安装包要求稳定低延迟 | 本地推理＋缓存 | 避免云端排队与网络抖动；先做压力测试 |
| 突发流量，但无人值守 | 暂不扩大自动化 | 先补监控、预算闸门和降级路线 |

次数不是门槛：每天十分钟的手工流程可能不值得自动化，已有发布系统则会降低接入成本。进一步选型见[工具选择](../choosing-a-tool/)，位置边界见[云端与本地模型](../cloud-vs-local-models/)。

## 最小闭环：先让一个任务可追踪

先冻结一个可交付物：时长、格式、采样率、声道、命名和验收人。再用 App 做三个候选，记录完整提示、参数、种子、模型版本和选择理由。随后只把一个任务接入脚本，保存请求 ID、状态、错误码、费用与输出哈希；下载后实际打开文件，而不是只确认接口返回“成功”。

最后人为制造一次超时、一次限流和一次无效输入，检查系统能否区分、恢复并留痕。一个任务能从提交追到文件、从失败追到原因，才有资格扩大批量。界面发现方向，程序重复执行，人负责音乐验收，这个分工比全自动可靠。

## 可靠性：鉴权、队列、重试、限流与回调

**鉴权** 决定谁能否提交和花费。密钥放在服务端密钥管理器或环境变量中，不写进前端、仓库和日志；开发与生产分开，按最小权限配置并定期轮换。请求带上项目、租户和预算标签，避免只有总账。401、403 应先修身份或权限，不是加重试。

**队列与限流** 决定系统何时过载。并发数、每分钟请求数、队列长度和预算上限是四道闸门；远程服务还要遵守配额与 `Retry-After`。设置最大等待时间和优先级，防止批量任务饿死紧急修改。持久化任务 ID，并区分已接收、排队、运行、成功、失败和取消。

**重试** 只用于网络中断、408、429 或可恢复的 5xx；参数错误、权利拒绝和余额不足不盲试。用指数退避加随机抖动、次数上限和死信记录；超时后先按任务 ID 查询，再决定是否重发。支持幂等键就用，否则谨慎处理不确定计费，避免重复扣费。

**回调** 只是通知。校验签名、时间戳和事件 ID，按至少送达一次设计，允许重复与乱序；处理函数幂等，并用主动查询兜底。回调拖延或丢失都不应阻断结果取得。工程实践见[接口流水线](../tool-ai-api-pipeline/)。

## 存储、版本与成本

**存储** 把临时链接变成资产。原始候选、选中版和交付版分开保存，文件旁放 JSON 记录输入、参数、模型、时间、费用、许可和哈希；下载后校验格式与完整性。临时 URL 会过期，重要文件保留两份独立副本并定期恢复演练；删除覆盖本地、云端和备份。

**版本** 不只是改名。固定代码提交、请求 schema、模型或权重版本、提示模板、种子和导出规格；无法固定模型时，用金样集回归。缓存键包含输入哈希与模型版本，避免取回旧结果。选中版单独标记，失败候选保留原因。

**成本** 用合格交付物衡量，不用单次调用价。总成本包括订阅、用量、存储、流量、硬件摊销、电力、维护、审听和返工；失败重试与人工拯救也要计入。批量折扣可能被低通过率吃掉，本地推理也可能被空闲显卡和运维吃掉。

```cost-calculator
{"title":"批量生成成本演算（虚构默认值）","title_en":"Batch-generation cost exercise (fictional defaults)","description":"以下默认值只用于教学：6 小时任务、每条交付 4 个候选、25% 返工；金额与积分分开，不代表任何服务报价。","description_en":"These fictional teaching defaults use six task hours, four candidates per delivery and 25% rework. Cash and credits stay separate; this is not a service quote.","duration":6,"candidates":4,"reworkRate":25,"unitPrice":0.8,"creditsPerUnit":12,"subscription":30,"hardware":0,"maintenance":20,"months":1}
```

默认值产生 30 个计费单位、74 个金额单位和 360 积分。人工审听、存储、流量与税费需另算；订阅已含用量时，把对应单价或积分设为零。比较本地路线时，把硬件、电力和维护放进同一周期，再除以实际合格交付数，而不是理论生成数。

## 隐私、可观测性与退出

**隐私** 先画数据流：输入去向、日志内容、保留期、训练、跨境和删除权限。本地不等于自动安全；机器权限、模型许可和插件联网仍要检查。日志默认记任务元数据，不记敏感提示、原始录音或密钥。

**可观测性** 回答“慢在排队还是推理、钱花在哪、为什么失败”。记录请求 ID、两类耗时、尝试次数、错误类、费用、输出哈希和验收结果；观察积压年龄、成功率、重复率、回调延迟和预算消耗。告警要有负责人和动作。

**退出** 从第一天准备。保留无损音频、MIDI、工程、提示、参数、来源与权利记录；密钥外置，业务代码不依赖专有字段。每季度演练导出、换入口、重开、核对哈希与验收。供应商涨价、停服或改条款时，用 App、人工或本地降级。更多方法见[退出与迁移](../ai-vendor-exit/)。

## 两个案例

### 案例一：一次 30 秒广告，不写 API

客户今晚要三个方向，次日精修。App 各生成两个候选，保留四个进 DAW，用插件做必要清理，再按口播避让、品牌落点和 15 秒剪版筛选。交付批准版、器乐版和分轨。API 不会自动改善音乐，只增加密钥、失败和下载管理；记录候选与条款已足够。素材禁止上传时，用有权使用的占位素材探索，确认后用本地路线处理正式文件。

### 案例二：每周 300 个游戏循环候选

虚构工作室目标每周交付 180 个可用循环，因此提交 300 个候选，60% 通过率只是项目假设。App 建立金样，插件负责工程内修缝和响度检查，API 按固定 schema 排队生成；并发先设为 2，队列设上限，超时先查任务，重复回调只登记一次。输出按输入哈希、模型版本和候选号命名，自动检查格式，再由人审听循环接缝。远端中断时降级到本地批量，质量下降则回退人工，不用更多请求掩盖问题。

## 从界面迁移到 API 的清单

1. **量基线**：记录二十次手动任务的耗时、费用、返工和失败，先算最坏情况。
2. **定契约**：冻结输入、输出、验收、版本、预算与数据边界，未知项视为阻断。
3. **做适配层**：隔离供应商请求，密钥外置，配置按环境切换。
4. **影子运行**：自动提交但暂不交付，与 App 金样对照文件、费用和状态。
5. **故障演练**：测试超时、429、重复回调、停服、磁盘满和余额不足。
6. **小流量切换**：先接一成任务，确认无误再扩大；保留一键回退。
7. **退出演练**：导出全部资产和元数据，在另一台机器打开，验证删除与轮换密钥。

每步都要有负责人、通过证据和回退条件。目标不是“用了 API”，而是同样质量下总成本更低、失败更少、项目更容易接管。

## 练习：20 个候选的选型实验

选一个 30–60 秒、每周至少重复五次的真实任务。先用 App 做 10 个候选，再把同一 brief 接入本地或远端 API 做 10 个；若数据不允许上传，只比较本地与手动路线。隐藏入口标签，匹配响度盲听，分别记录音乐质量、可改性、操作时间、费用和权利风险，不用总分掩盖否决项。

交付一张决策表、二十条任务记录、三个失败恢复日志、一份可迁移文件包和半页结论。通过标准：文件可追溯，重复回调不重复入库，预算超限会停止，断网有降级方案，别人能按记录复现。若 API 没有胜出，明确写“暂不迁移”，这同样有效。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"流水线节奏练习","label_en":"Pipeline rhythm exercise","hint":"浏览器合成节奏，只用于练习结构化事件和重复任务；它不是 API 输出。","hint_en":"A browser-synthesized grid for practising structured events and repeated tasks; it is not API output."}
```

:::

::: en
## From one-off creation to batch production

For one song, auditioning, revising a prompt and downloading a file in an interface is usually the most direct route. Daily delivery of dozens of fixed-format versions is where queues, automated checks and cost ceilings begin to matter. Before choosing an entry point, write down how often the job repeats, how much each iteration changes, who handles failures and whether data may leave the machine. An API is not a badge of professionalism, and an app is not a synonym for inefficiency. The real boundary is whether repetition has become stable enough to justify engineering.

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Separate apps, APIs, local models and plug-ins first

An **app** wraps a model, account, auditioning and export in a ready workflow. It suits exploration and one-off delivery. An **API** submits jobs, reads status and retrieves files through code. It suits fixed inputs, repeated outputs and system integration, while leaving authentication, queues, storage and debugging to the operator. A **local model** changes where inference runs. It can expose a local API, desktop app or plug-in, which helps when data cannot leave or usage is consistently high, but adds hardware, drivers, upgrades and backups. A **plug-in** changes where you work, bringing separation, repair or generation into the DAW and reducing context switches.

These routes can be combined. A common pattern is to find direction in an app, process audio with a plug-in, then automate only the confirmed steps through a local or remote API. The same model may appear in several entry points with different features, quotas, exports and terms. Record each candidate as “entry point + model version + account tier + date”.

## A decision table for choosing the route

| Working situation | Preferred route | Main reason and trade-off |
|---|---|---|
| One song or advertisement, only one or two iterations | App + DAW | Immediate audition and revision; no keys, queue or callbacks to maintain |
| Structure changes every time and most work happens in the session | App + plug-in | Preserves context; check licensing and offline availability |
| Fixed inputs repeated dozens of times per week | API + human review | Less manual downloading and naming; prove recovery before scaling |
| Unreleased recordings or contract material cannot be uploaded | Local model or offline plug-in | Data stays on a controlled machine; budget hardware, licensing and maintenance |
| A game or installation needs stable low latency | Local inference + cache | Cloud queuing and network jitter may break the experience; load-test first |
| Bursty traffic with nobody on call | Do not expand automation yet | Add monitoring, budget stops and a fallback before multiplying failures |

The counts are not industry thresholds; they are prompts to measure. If a manual process takes ten minutes a day, scripting may never repay its build cost. If a team already operates a release system, API integration may be cheap. Read [choosing a tool](../choosing-a-tool/) for a broader selection method and [cloud versus local models](../cloud-vs-local-models/) for the location boundary.

## Build the smallest traceable loop first

Do not start with three hundred jobs. Freeze one deliverable: duration, format, sample rate, channels, naming and the person who accepts it. Create three candidates in an app and record the complete prompt, settings, seed, model version and selection reason. Use them as reference samples. Then connect just one job to a script, preserving its request ID, status, error code, cost and output hash. Open the downloaded file; an API response marked successful is not enough.

Finally, cause one timeout, one rate limit and one invalid input. Check whether the system distinguishes them, recovers where appropriate and leaves usable records. Only then expand the batch. The interface discovers direction, code repeats execution and people accept the music. That division is more dependable than full automation.

## Reliability: authentication, queues, retries, limits and callbacks

**Authentication** determines who may submit work and spend money. Keep keys in a server-side secret manager or environment variables, never in front-end code, repositories or logs. Separate development and production, grant minimum permissions and rotate keys. Attach project, tenant and budget identifiers to each request, or the monthly bill becomes one unexplained total. A 401 or 403 normally calls for fixing identity or permission, not adding retries.

**Queues and rate limits** determine when the system overloads. Concurrency, requests per minute, queue length and budget ceiling are four different gates. Remote services may also impose quotas and return `Retry-After`. Give the queue a maximum wait and a priority policy so bulk work cannot starve urgent revisions. Persist job IDs and distinguish accepted, queued, running, succeeded, failed and cancelled states.

**Retries** belong to network interruptions, 408, 429 and recoverable 5xx responses. Invalid parameters, rights refusals and exhausted balances should not be retried blindly. Use exponential backoff with jitter, an attempt ceiling and a dead-letter record. After a timeout, query the existing job before resubmitting. Use an idempotency key when supported; otherwise treat uncertain charging conservatively to avoid paying twice for one job.

**Callbacks** are notifications, not the sole source of truth. Verify signatures, timestamps and event IDs. Design for at-least-once delivery, duplicates and out-of-order events; handlers should be idempotent, with status polling as a fallback. A delayed callback must not block retrieval, and a lost callback must not leave a job processing forever. See [the API pipeline](../tool-ai-api-pipeline/) for related engineering practice.

## Storage, versioning and cost

**Storage** turns temporary links into assets. Keep original candidates, selected versions and deliverables separately, with JSON metadata for inputs, settings, model, time, cost, licence and hash. Validate format and integrity after download. Temporary URLs expire, and server retention is limited. Keep important files in two independent locations and rehearse restoration. Deletion must cover local copies, cloud copies and backups.

**Versioning** is more than renaming audio. Pin the code commit, request schema, model or weights, prompt template, seed and export settings. When a model cannot be pinned, regress it against a fixed reference set. Cache keys should include the input hash and model version, or an update may retrieve an old result. Mark the approved version explicitly and keep failure reasons so “newest file” is never mistaken for “approved file”.

**Cost** should be measured per accepted deliverable, not per call. Include subscription, usage, storage, transfer, hardware amortisation, electricity, maintenance, listening and rework. Failed retries and manual rescue count too. A bulk discount can disappear through a low acceptance rate; local inference can disappear through idle hardware and operations.

```cost-calculator
{"title":"批量生成成本演算（虚构默认值）","title_en":"Batch-generation cost exercise (fictional defaults)","description":"以下默认值只用于教学：6 小时任务、每条交付 4 个候选、25% 返工；金额与积分分开，不代表任何服务报价。","description_en":"These fictional teaching defaults use six task hours, four candidates per delivery and 25% rework. Cash and credits stay separate; this is not a service quote.","duration":6,"candidates":4,"reworkRate":25,"unitPrice":0.8,"creditsPerUnit":12,"subscription":30,"hardware":0,"maintenance":20,"months":1}
```

Under the component rules, these defaults produce 30 billable units, 74 cash units and 360 credits. Listening, storage, transfer and tax are not itemised and must be added. If a subscription includes usage, set the corresponding unit price or credits to zero to avoid double counting. For a local comparison, place hardware, electricity and maintenance in the same period, then divide by accepted deliveries rather than the advertised theoretical output.

## Privacy, observability and exit

**Privacy** starts with a data-flow map: where inputs go, what logs contain, how long data remains, whether it trains models, where processing occurs and who can delete it. Local describes inference location, not automatic security. Machine permissions, model licences and plug-in network access still need checking. Log task metadata by default, not complete sensitive prompts, source recordings or keys.

**Observability** must answer whether time is spent queuing or computing, where money goes and why jobs fail. Record at least request ID, queue and run time, attempt count, error class, cost, output hash and acceptance result. Watch backlog age, success rate, duplicate rate, callback delay and budget burn. Every alert needs an owner and an action; otherwise it is merely another unread log.

**Exit** begins on day one. Retain lossless audio, MIDI, sessions, prompts, settings, provenance and rights records. Keep keys out of interface configuration and isolate business code from vendor-specific fields. Quarterly, rehearse migration: export, change entry point, reopen, compare hashes and repeat acceptance. If a vendor raises prices, closes or changes terms, retain an app, manual or local fallback. Read more in [vendor exit and migration](../ai-vendor-exit/).

## Two cases

### Case 1: one 30-second advertisement, no API

A client needs three emotional directions tonight and detailed revisions tomorrow. Generate two candidates for each direction in an app, keep four for the DAW, and use a plug-in for necessary separation or cleanup. Select against narration space, the brand hit and a 15-second cutdown. Deliver only the approved mix, instrumental and required stems. An API would not improve the music by itself; it would add keys, failures and download management. Candidate and terms records are enough. If client material cannot be uploaded, explore with authorised placeholders and process the final client files through a local route after approval.

### Case 2: 300 game-loop candidates each week

A fictional studio aims to deliver 180 accepted loops per week, so it submits 300 candidates; the 60% acceptance rate is only a project assumption. An app establishes reference samples, a plug-in handles seam repair and loudness checks in the session, and an API queues generation against a fixed schema. Start at concurrency two, cap the queue, query jobs after timeouts and register duplicate callbacks only once. Name outputs by input hash, model version and candidate number. Automate format checks, then listen for loop seams. If the remote service fails, degrade to local batches; if quality falls, return to manual work rather than hiding the problem with more requests.

## Checklist for moving from an interface to an API

1. **Measure the baseline**: log twenty manual tasks, including time, cost, rework and failures; calculate the worst case.
2. **Freeze the contract**: define input, output, acceptance, version, budget and data boundaries; mark unknowns as blockers.
3. **Build an adapter**: isolate business code from vendor requests, externalise keys and make configuration environment-specific.
4. **Shadow-run**: submit automatically but withhold delivery; compare files, costs and status records with app references.
5. **Rehearse failures**: test timeout, 429, duplicate callbacks, outage, full disk and exhausted balance.
6. **Canary-cut over**: route ten percent of jobs first, then expand after evidence; keep one-click return to manual work.
7. **Rehearse exit**: export all assets and metadata, open them on another machine, and verify deletion and key rotation.

Every step needs an owner, pass evidence and a rollback condition. The goal is not to have used an API. It is lower total cost, fewer failures and a project another person can take over at the same quality.

## Exercise: a 20-candidate route experiment

Choose a real 30–60-second task repeated at least five times per week. Make ten candidates in an app, then make ten from the same brief through a local or remote API. If data cannot be uploaded, compare only local and manual routes. Hide entry-point labels, match loudness and listen blind. Record musical quality, editability, operating time, cost and rights risk separately; do not let one total conceal a veto.

Submit one decision table, twenty job records, three failure-recovery logs, one portable file package and a half-page conclusion. Pass when every file is traceable, duplicate callbacks do not create duplicate records, exceeding budget stops work, an offline fallback exists and someone else can reproduce the experiment from the records. If the API does not win, write “do not migrate yet”. That is also a valid result.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"流水线节奏练习","label_en":"Pipeline rhythm exercise","hint":"浏览器合成节奏，只用于练习结构化事件和重复任务；它不是 API 输出。","hint_en":"A browser-synthesized grid for practising structured events and repeated tasks; it is not API output."}
```

:::
