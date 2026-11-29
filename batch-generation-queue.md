---
id: "batch-generation-queue"
site: "ai"
cat: "A"
title: "批量生成与队列"
title_en: "Batch Generation and Queues"
summary: "把一次性生成变成可排队、可重试、可恢复的批量生产流程。"
summary_en: "Turn one-off generation into a queued, retryable and resumable batch production flow."
level: "core"
tags: ["批量生成", "队列", "API", "幂等", "重试"]
tags_en: ["batching", "queue", "API", "idempotency", "retry"]
alias: ["批量生成", "生成队列", "batch queue"]
order: 285
links: []
example_mode: "references"
instances: []
example_basis: "本页交付对象是工程流程与验收记录，不用曲目试听作证据，改用可核查的任务单、参数、日志与自绘流水线图说明每一步如何复现。"
sources:
  - https://replicate.com/docs/topics/predictions/data-retention
  - https://elevenlabs.io/docs/api-reference/music/compose
  - https://docs.stability.ai/api-reference/stable-audio/audio-to-audio.md
updated: "2026-11-29"
---

::: zh
## 读者前提与学习目标

当一段音乐从手工试一次变成每天几十次，失败方式就从提示词写得好不好，转成任务怎么排队、超时怎么恢复、重复请求怎么不重复扣费。本页面向会写脚本、能把一次生成封装成函数的开发者和制作人，学完应能把单条调用改造成可观察、可恢复的批量队列。

你需要先有一份可独立运行的最小任务：固定输入、模型、参数、输出格式和输出目录。还没做到这一步，先读[API 任务单](../api-task-schema/)与[API 与应用](../api-vs-app/)。本文只讲工程流程，不宣称任何产品的当前配额或永久价格，涉及易变事实均按 2026-11-29 核验。

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 任务单先于队列

队列不是把一堆请求塞进线程那么简单。先把每条任务写成同一份字段：任务 ID、用途、输入引用或哈希、模型或检查点、参数、输出格式、候选数、预算上限、超时、权利状态、验收规则。字段缺一项，队列就只能凭运气判断成功与失败。

任务 ID 必须由任务内容派生，而不是用递增序号。同一输入、同一模型、同一参数应得到同一 ID；这样中断后重跑能识别已完成项，不会重复生成。输入是客户原始素材时，任务日志只留脱敏引用和哈希，不把素材正文写进队列记录。

## 可执行步骤：从单条到批量

第一步，把现有单次调用包成纯函数：输入任务单，输出文件加一份运行记录。先连续跑三次同一任务，确认输入、输出和失败行为可解释，再谈并发。

第二步，建立队列文件。每行是一条任务单加状态字段：待运行、运行中、成功、失败、已放弃。状态变更写追加日志，不覆盖旧记录；这样任何时刻都能回答哪些任务完成、哪些卡住、哪些被人工跳过。

第三步，加执行器。执行器每次只取一条待运行任务，写入开始时间和运行标识，调用纯函数，再写结束时间、状态、输出哈希和错误类别。一次只处理一条，先把可恢复性做对。

第四步，扩大并发。并发上限从一开始，按实测的限流和服务稳定性逐步提高。每提高一档都重跑同一小批样本，确认成功率没有下降、输出哈希仍能追溯，再继续。

## 并发、限流与幂等

网络超时、限流和业务参数错误需要不同处理。超时可以按次数和退避重试；遇到限流要尊重服务给出的重试间隔；参数错误、权限错误、素材格式错误属于业务失败，重试只会浪费预算。

幂等是批量的安全绳。任务 ID 加输入哈希构成唯一键，缓存和已完成表都按这个键查询。命中缓存时记录是复用结果还是复用元数据，不能把两者混为一谈。模型或参数变化必须进入键，否则升级后会拿旧结果冒充新输出。

设置三道硬上限：单任务最大等待、整批最大候选数、整批总预算。任一上限触发就停止派发新任务，把剩余项标记成暂停并写明原因，而不是悄悄无限重试。

## 具体案例：两百条候选的排程

设定一个可核查的练习场景：为一支三十秒器乐广告生成两百条候选，分四个音色方向，每方向五十条。任务单固定时长、段落标记、第 24 秒落点和导出格式，只让音色方向作为变量。

执行器每次取一条任务，先查已完成表。若同一键已有成功记录，直接复用输出并记录复用；否则调用生成节点。并发先设为二，跑完二十条后检查失败率和单条耗时；稳定后提到四，再跑二十条复核。

结果记录成一张表：任务 ID、方向变量、状态、尝试次数、开始与结束时间、输出哈希、错误类别、人工选择。两百条跑完时，你能准确回答每个方向各有多少条通过硬门、哪一类失败最多、总耗费是否落在预算内。若答案需要靠回忆，说明记录字段不合格。

## 失败案例与排查

失败一，重复扣费。原因是任务 ID 用递增序号，重跑时全部变成新任务。排查方法是故意中断队列后重跑，核对已完成任务是否被再次调用；正确做法是任务 ID 由输入与参数派生。

失败二，限流风暴。原因是超时一律立即重试，多个并发同时撞上服务上限。排查方法是制造一次限流响应，观察重试间隔是否被遵守；正确做法是按响应提示退避，并把限流单列为一种错误类别。

失败三，升级后输出错配。原因是缓存键只含提示文本，模型换了仍命中旧结果。排查方法是固定提示、只换模型版本，看缓存是否命中；正确做法是把模型版本和参数写进键。

失败四，日志泄密。原因是把请求头和完整客户素材写进任务记录。排查方法是搜索日志中是否出现凭据片段或素材路径；正确做法是默认脱敏、设置保留期限和访问权限。

## 权利、成本与监控

队列解决的是怎么跑，不解决能不能用。每条任务仍需标注输入来源、用途、地区、输出商用状态和披露要求；任一关键项未知，就把任务标成阻断，不进入正式交付。平台条款、数据处理区域和许可文本按 2026-11-29 核验，不写永久承诺。

成本按金额与积分分开记。单价、订阅、硬件和维护费进入金额账，积分单独累计，不与金额相加。返工产生的额外调用计入返工桶，不混进原始候选数。每批结束输出一条汇总：计费单位、金额、积分、最大成本项。

监控指标至少包括成功率、平均排队时间、平均生成时间、重试率、缓存命中率、单任务成本和人工通过率。指标异常先停止扩容，再定位原因。批量生成的价值不是跑得多，而是每条输出都能追溯到输入、参数和当时的服务状态。

## 练习：搭建可恢复的批量队列

选一个你有权使用的最小输入，设计一个二十条任务的队列。字段按上面的清单写全，故意制造一次中断、一次超时和一次参数错误，然后恢复运行。要求恢复后已完成任务不被重复调用，超时任务按退避重试，参数错误任务被明确放弃并记录原因。

接着做一次缓存对照：固定提示和参数，只改模型版本，确认不会命中旧结果。再跑一次并发阶梯，从一提到四，每档记录成功率与耗时。

## 验收标准

通过标准是：同一任务单重复运行得到一致的任务 ID；中断后重跑不重复生成或扣费；三类失败分别被识别和处理；缓存键含模型版本与参数；日志无凭据和完整素材；每批有金额与积分分账；每条输出可追溯到输入、参数和状态日志；任一权利项未知时任务被阻断。达到这些，批量才从能跑变成可维护。方法可对照[生成结果评估量表](../evaluation-rubric/)与[版本管理](../versioning-ai-projects/)。
:::

::: en
## Reader prerequisites and learning goals

When a piece of music moves from one manual attempt to dozens a day, the failure modes stop being about prompt quality and start being about how tasks queue up, how timeouts recover and how repeated requests avoid duplicate charges. This page is for developers and producers who can script and can wrap a single generation in a function. By the end you should be able to turn one call into an observable, resumable batch queue.

You need a working minimal task first: fixed input, model, settings, output format and output directory. If you do not have that yet, read the [API task schema](../api-task-schema/) and [API versus App](../api-vs-app/). This page covers engineering flow only; it claims no current quotas or permanent prices for any product, and all volatile facts are dated 2026-11-29.

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The task schema comes before the queue

A queue is not simply many requests thrown at threads. First write every task with the same fields: task ID, purpose, input reference or hash, model or checkpoint, settings, output format, candidate count, budget cap, timeout, rights status and acceptance rules. Miss one field and the queue can only guess what success means.

Derive the task ID from task content, never from an incrementing counter. The same input, model and settings must yield the same ID, so an interrupted run can identify finished items instead of regenerating them. When the input is raw client material, store only a redacted reference and hash in the log, not the material itself.

## Executable steps: from one task to a batch

Step one, wrap the existing call as a pure function: it takes a task schema and returns a file plus a run record. Run the same task three times in a row and confirm that input, output and failure behaviour are explainable before adding concurrency.

Step two, create the queue file. Each line holds a task schema plus a status field: pending, running, succeeded, failed or abandoned. Append status changes to a log rather than overwriting old records, so at any moment you can say which tasks finished, which stalled and which a human skipped.

Step three, add the executor. Each run takes exactly one pending task, writes a start time and run identifier, calls the pure function, then writes end time, status, output hash and error class. Process one at a time first and get recoverability right.

Step four, scale concurrency. Start at one and raise it gradually against measured limits and service stability. Raise each level only after rerunning the same small sample and confirming that the success rate held and output hashes remain traceable.

## Concurrency, rate limits and idempotency

Timeouts, rate limits and business-parameter errors need different treatment. Timeouts can retry with bounded backoff; rate limits require respecting the interval the service reports; invalid parameters, permissions or material formats are business failures for which retrying only burns budget.

Idempotency is the safety rope. Task ID plus input hash forms a unique key used by both cache and completed table. On a cache hit, record whether you reused the output or only the metadata, and never conflate the two. Model or settings changes must enter the key, or an upgrade will serve old results as new.

Set three hard caps: maximum wait per task, maximum candidates per batch and total batch budget. When any cap trips, stop dispatching, mark remaining items as paused with a reason, and never fall into silent infinite retry.

## Concrete case: scheduling two hundred candidates

Use a checkable exercise. Generate two hundred candidates for a thirty-second instrumental ad across four timbre directions, fifty each. The task schema fixes duration, section markers, a hit at second 24 and export format; only timbre direction varies.

The executor takes one task, checks the completed table first. If the same key has a success record, reuse the output and log the reuse; otherwise call the generation node. Start concurrency at two, inspect failure rate and per-task time after twenty items; if stable, raise to four and recheck after another twenty.

Record the result as a table: task ID, direction variable, status, attempts, start and end time, output hash, error class and human choice. With two hundred done, you can say exactly how many per direction cleared the hard gates, which error class dominated and whether total spend stayed in budget. If the answer needs memory rather than the table, the fields are wrong.

## Failure cases and troubleshooting

Failure one, duplicate charges. Cause: task IDs came from an incrementing counter, so a rerun created new tasks. Check by interrupting a queue on purpose and rerunning, then verify finished tasks were not called again; the fix is deriving the ID from input and settings.

Failure two, a rate-limit storm. Cause: every timeout retried immediately while several workers hit the service ceiling together. Check by forcing one rate-limit response and watching whether the reported interval is honoured; the fix is backed-off retry with rate limit as its own error class.

Failure three, mismatched output after upgrade. Cause: the cache key held only prompt text, so a model change still hit old results. Check by fixing the prompt and changing only the model version; the fix is to include model version and settings in the key.

Failure four, leaked secrets in logs. Cause: request headers and full client material were written into task records. Check by searching logs for credential fragments or material paths; the fix is redaction by default with retention and access controls.

## Rights, cost and monitoring

A queue decides how to run, not whether you may use the result. Every task still records input source, purpose, territory, commercial-output status and disclosure needs; any key item left unknown marks the task as blocked before formal delivery. Provider terms, processing regions and licence texts are dated 2026-11-29 here, with no permanent promise.

Keep cost in two ledgers. Unit price, subscription, hardware and maintenance go to cash; credits accumulate separately and are never added to cash. Extra calls from rework go into a rework bucket, not the original candidate count. Each batch ends with one summary: billable units, cash, credits and the largest cost item.

Monitor at least success rate, average queue time, average generation time, retry rate, cache-hit rate, cost per task and human pass rate. When a metric drifts, stop scaling before diagnosing. The value of batching is not volume but that every output traces back to its input, settings and service state at run time.

## Exercise: build a resumable batch queue

Choose a minimal input you are allowed to use and design a twenty-task queue. Write every field from the checklist above, then deliberately cause one interruption, one timeout and one parameter error before resuming. Requirement: after resumption, finished tasks are not called again, the timeout retries with backoff, and the parameter error is explicitly abandoned with a recorded reason.

Next run a cache check: fix prompt and settings, change only the model version, and confirm no stale hit. Then run the concurrency ladder from one to four, recording success rate and elapsed time at each level.

## Acceptance criteria

Pass when the same task schema yields a consistent task ID on repeat runs; a resumed run never regenerates or double-charges; the three failure classes are identified and handled separately; the cache key includes model version and settings; logs contain no credentials or full material; each batch has cash and credit ledgers; each output traces to input, settings and status logs; and any unknown rights item blocks the task. At that point batching moves from runnable to maintainable. See the [generation evaluation rubric](../evaluation-rubric/) and [version management](../versioning-ai-projects/).
:::
