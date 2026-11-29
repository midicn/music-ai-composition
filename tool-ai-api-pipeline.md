---
id: "tool-ai-api-pipeline"
site: "ai"
cat: "J"
title: "API 流水线"
title_en: "API Pipelines"
summary: "把生成接进批量流程，省的是重复劳动，欠的是版本、成本与可复现。"
summary_en: "Wiring generation into batch work saves repetition and owes you versions, cost and reproducibility."
level: "core"
tags: ["API", "批量", "自动化", "流水线"]
tags_en: ["API", "batch", "automation", "pipeline"]
alias: ["生成 API", "批量生成管线"]
order: 10
links: ["[[glossary:latency]]", "[[glossary:bit-depth]]", "[[glossary:sample-rate]]"]
tool_kind: "service"
tool_vendor: "生成模型 API 提供方"
tool_form: "服务"
tool_platforms: ["macOS", "Windows", "Linux"]
tool_price: "按量"
tool_jobs: ["交付", "声音设计", "编曲"]
tool_verified: "2026-11-29"
instances: []
sources: ["https://platform.stability.ai/", "https://elevenlabs.io/docs/eleven-api/guides/cookbooks/sound-effects"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "接口流水线需要查看真实端点的请求、返回、鉴权与错误处理约定；一段音频能播放不代表任务轮询、重试、限流和成本记录已经实现。"
---

::: zh
## 从一条可追踪的任务开始

批量生成最常见的失败，不是模型不好，而是任务发出后没人知道它到了哪一步、是否重复收费、为什么这一条听起来不同。可复现的流水线先把音乐要求变成带版本的数据，再让队列、回调、存储和人工复核都围绕同一个任务 ID 工作。下面是一套供应商中立的内部契约与伪代码；字段、错误码和价格均为教学示例，接入真实服务时必须按当日官方文档编写适配器，不能直接照搬端点。

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

先区分三个对象：任务描述“要什么”，运行记录“实际跑了什么”，交付物“最后批准了什么”。一次任务可以产生多个候选与多次尝试，三者不能混成一个文件。流水线的最小闭环是：校验并登记任务、幂等提交、等待状态、下载到隔离区、自动质检、人工批准、原子归档；任何一步失败都保留原因与可重放记录。

## 任务 schema：把音乐要求写成数据

任务至少包含租户、业务幂等键、提示与输入哈希、供应商与固定模型版本、种子、候选数、输出规格、预算、权利状态和回调地址。服务端再补请求哈希、配置版本、创建时间和状态；客户端不能覆盖这些审计字段。供应商不支持种子或多个候选时，适配器要明确拒绝或拆成子任务，不能悄悄丢弃参数。

```
{
  "schema_version": "music-job.v1",
  "job_id": "cue-001",
  "tenant_id": "demo-tenant",
  "idempotency_key": "brief-042/cue-a/v1",
  "input": {
    "prompt_template": "score-v3",
    "prompt": "warm instrumental, 96 BPM, electric piano, restrained pulse, clean ending",
    "asset_ids": []
  },
  "generation": {
    "provider": "adapter-a",
    "model": "pinned-model-version",
    "seed": 42017,
    "candidates": 3
  },
  "delivery": {
    "duration_s": 30,
    "sample_rate_hz": 48000,
    "bit_depth": 24,
    "channels": 2,
    "format": "wav"
  },
  "budget": {
    "max_attempts": 2,
    "max_billable_s": 180,
    "cash_cap": "<configured-cap>"
  },
  "rights": {"clearance_id": "rights-demo-001", "status": "approved"},
  "qc": {"integrated_lufs": -18, "true_peak_dbtp": -1, "max_duration_error_s": 0.5},
  "callback": {"url": "https://example.invalid/hooks/music"}
}
```

这里的三次候选、两次尝试与三十秒输出对应最多一百八十秒理论生成量；失败任务是否计费仍要按服务商规则记入账本。`-18 LUFS` 与 `-1 dBTP` 只是练习默认，不是通用交付标准。提示模板见[提示模板](../prompt-templates/)，版本原则见[可复现](../reproducibility/)。校验失败应在入队前返回结构化错误，避免把坏任务送进供应商计费系统。

## 鉴权、提交与幂等

调用者先经过身份认证与租户授权，再检查任务 schema、权利记录和预算。供应商令牌放在密钥管理器中，由服务端短期获取；示例只出现环境变量名，不出现令牌值。数据库对 `(tenant_id, idempotency_key)` 建唯一约束，并在同一事务内写任务与 outbox，确保提交命令不会丢。

```
def create_job(task, actor):
  require_auth(actor, "jobs:write")
  require_schema(task)
  require_clearance(task.rights.clearance_id)
  require_budget(task.budget)
  key = task.tenant_id + ":" + task.idempotency_key
  request_hash = canonical_hash(task)
  with db.transaction():
    old = db.jobs.unique(tenant_id, idempotency_key)
    if old:
      if old.request_hash != request_hash:
        return conflict(409)
      return old
    job = db.jobs.insert(key=key, request_hash=request_hash,
                         state="queued", attempt=0)
    db.outbox.insert("provider.submit", job.id, idempotency_key=key)
  return job

def submit_worker(job):
  token = secret_manager.token("provider-a")  # never log token
  with db.lock(job.id):
    if job.vendor_job_id:
      return
    try:
      remote = adapter.create(job.request, idempotency_key=job.key, token=token)
      db.jobs.update(job.id, vendor_job_id=remote.id, state="submitted")
    except Timeout:
      db.jobs.update(job.id, state="reconciling")
      # query by idempotency key or remote status; never blindly resubmit
```

相同键、相同内容返回原任务；相同键、不同内容返回 409。若供应商支持幂等键，把本地键映射过去；不支持时，超时后先按业务键查询或核对供应商账单与任务列表，仍无法确定就进入人工核对，而不是再扣一次费。每次尝试单独记录远端 ID、开始结束时间、请求哈希和用量。

## 队列、限流与重试

队列把“已受理”和“供应商已受理”分开。消费者使用可见性超时与租约，进程崩溃后任务能重新可见；远程任务已创建时，则先恢复远端 ID。按供应商配额设全局限流，再按租户设并发和每日预算，避免一个批量项目占满额度。下面的阈值是本地演示配置，不是任何供应商的承诺。

```
worker:
  concurrency: 4
  per_tenant_concurrency: 1
  visibility_timeout_s: 120
  max_deliveries: 3
retry:
  retry_on: [429, 500, 502, 503, 504, network_error, outcome_unknown]
  stop_on: [400, 401, 403, 404, 422, policy_reject]
  backoff_s: [5, 20, 60]
  jitter: full
  respect_retry_after: true
polling:
  interval_s: [5, 30]
  deadline_s: 1800
limits:
  submits_per_minute: 20
  active_jobs_per_tenant: 3
cache:
  key_fields: [tenant_id, provider, model_version, input_hash,
               prompt_hash, sampling, postprocess_version, rights_policy_version]
  ttl_s: 86400
  new_variants_bypass: true
```

429 与暂时性服务错误采用指数退避、随机抖动并遵守 `Retry-After`；参数错误、鉴权失败和内容政策拒绝不重试。网络超时属于“结果未知”，先核对再决定。重试次数耗尽或遇到永久错误时进入死信队列，保留最后一个错误、全部尝试和部分产物；修复配置后显式重放，不自动无限循环。

## 状态、Webhook 与失败恢复

状态机可设为 `queued → submitting → submitted → running → downloaded → qc → review → approved → archived`，旁路为 `retry_wait`、`reconciling`、`needs_review`、`failed`、`cancelled`。Webhook 只加速通知，不替代轮询对账。接收端验证签名与时间戳、检查事件 ID 唯一性，在事务提交后返回 2xx；重复或乱序事件按远端版本号处理，不能把已完成任务改回运行中。

```
def receive_webhook(request):
  raw = request.raw_body
  timestamp = request.header("X-Webhook-Timestamp")
  signature = request.header("X-Webhook-Signature")
  expected = hmac_sha256(webhook_secret, timestamp + "." + raw)
  if not constant_time_equal(expected, signature):
    return 401
  if abs(now() - int(timestamp)) > 300:
    return 401
  event = parse_json(raw)
  if not allowed_sender(request.ip) or not allowed_event(event.type):
    return 403
  with db.transaction():
    if db.webhook_events.insert_once(event.id):
      db.jobs.apply_transition(event.job_id, event.state, event.remote_version)
      db.outbox.insert("notify", event.job_id)
  return 204
```

回调地址必须来自租户登记的白名单，禁止回调触发任意内网请求。对 `submitted` 与 `running` 任务每六十秒轮询一次，回调延迟时仍能完成；超过一千八百秒则核对远端结果、取消或标记失败。供应商结果链接过期前下载；下载后先校验声明大小、实际 MIME、完整解码和 SHA-256，再进入质检。损坏文件留在隔离区，不能覆盖旧交付物。

## 缓存与存储

缓存键必须包含租户、供应商、模型版本、输入与提示哈希、采样参数、后处理版本和权利政策版本；漏一个都会把旧结果发给新任务。只缓存完整成功且 QC 通过的对象，设置 TTL；明确要求新变体时绕过缓存。跨租户不共享音频缓存，命中缓存也要新建交付记录并注明来源，不能伪装成新生成。

对象键使用 `jobs/<tenant>/<job>/<attempt>/<candidate>/source.wav`。文件先写临时对象，旁车 manifest 记录任务 ID、模型、提示、种子、格式、时长、响度、真峰值、哈希、供应商任务 ID、尝试号、费用与 QC 结果；全部成功后原子提升为正式版本。原始候选、审听副本和批准版分开保留，按项目与条款设置保留期和删除任务。不要把临时下载链接当归档，迁移时按 manifest 重新核对文件。

## 评测与人工复核

自动质检先查文件能否完整解码、采样率与位深是否正确、时长误差是否在设定内、是否削波或出现异常长静音，再测量响度与真峰值。音乐层检查结构、主题、配器、节奏、掩蔽、伪影和当前用途；这些不能用一个“音质分”代替。技术否决项先挡住，再进入[生成结果评估量表](../evaluation-rubric/)的独立评分。

批量任务至少抽样盲听，客户交付与边界候选逐条复核。评审人使用匿名编号、对齐响度、固定播放条件，并记录时间点与理由；权利或文件问题是一票否决，不能被声音高分抵消。提交人与批准人尽量分离，批准动作写入不可变审计日志。需要返工时生成新候选或新版本，不覆盖旧评分；方法见[客户审阅](../client-review-workflow/)。

## 版本、成本与监控

一次运行保存不可变 manifest：任务与请求哈希、配置版本、提示模板、完整提示、模型版本、种子、供应商响应 ID、全部尝试、后处理版本、文件哈希、QC、评审与费用。模型或提示升级先跑五条金标准任务，再切一小批流量；异常时回滚配置别名，旧任务仍按旧版本可解释。输出尽量保证过程可复现，不承诺云端模型逐波形相同。

实际 API 成本按账单公式累计：`计费秒数 × 每秒单价 + 失败任务费 + 下载/存储 + 订阅分摊 + 复核工时 × 工时单价`。下面的计算器使用虚构默认值演示工作量口径：两小时、三条候选、百分之五十返工得到九个计费单位；每个单位零点八金额、十积分，再加十八固定费用与二维护费，合计二十七点二金额和九十积分。金额与积分不能相加，实际对账仍以供应商用量与发票为准。

```cost-calculator
{"title":"流水线成本估算","title_en":"Pipeline cost estimate","description":"虚构教学默认值：两小时工作量、三条候选、百分之五十返工；金额与积分分开，不含税。","description_en":"Fictional teaching defaults: two work hours, three candidates and fifty percent rework. Cash and credits stay separate; tax is excluded.","duration":2,"candidates":3,"reworkRate":50,"unitPrice":0.8,"creditsPerUnit":10,"subscription":18,"hardware":0,"maintenance":2,"months":1}
```

监控至少覆盖入队成功率、队列年龄与 p95 等待、供应商错误率、重试率、幂等命中、回调延迟、死信数、QC 拒绝率、人工积压、存储量和每条批准交付的成本。演示告警可设为队列年龄超过十分钟持续十五分钟、重试率超过百分之二十、回调延迟超过五分钟或出现死信；阈值需按业务基线调整。日志使用任务 ID 关联，但不记录令牌、完整客户音频或敏感提示，费用看板按租户与项目拆分，并设置预算熔断。

## 安全边界

密钥轮换、最小权限和租户隔离在服务端执行；下载与回调都要限制大小、类型、地址和超时。上传文件先做恶意内容与格式检查，客户提示、歌词和文件名都视为不可信数据，不允许它们改变系统指令或触发任意路径。传输与静态存储加密，日志脱敏，生产数据不进入测试队列。批量上传前核对保留、训练使用、地区与商用范围，保留条款快照；不确定时停止交付并转人工，参见[数据驻留与隐私](../ai-data-residency/)与[平台条款](../platform-terms/)。

## 练习：把故障演一遍

用沙箱或本地假适配器提交六条任务：同一 Brief、三个种子各跑两次，保存每次输入与输出。随后依次注入 429、供应商已接受但客户端超时、重复且乱序 Webhook、损坏下载、无效鉴权和预算超限。验收时检查：同键同内容只产生一个任务，同键不同内容返回 409；暂时错误按退避重试，永久错误直接停止；未知结果先对账；重复回调不重复归档；损坏文件被隔离；超限任务不继续调用。

最后让另一位评审盲听并批准一条候选，导出 manifest、死信记录、监控截图和成本账本。通过标准是另一台机器能按记录重放流程、每个失败都有确定状态、每条批准交付都能追溯到输入与供应商用量，并且总成本可以对上账。练习方法可配合[接口与应用](../api-vs-app/)与[调用成本与配额](../ai-api-cost-map/)；先跑通这个小闭环，再扩大批量。
:::

::: en
## Start with one traceable job

The usual batch failure is not a weak model. It is a job that disappears after submission: nobody knows its state, whether it was charged twice, or why this render differs. A reproducible pipeline turns musical requirements into versioned data, then makes the queue, callbacks, storage and human review operate on one job ID. The contract and pseudocode below are vendor-neutral teaching examples. Field names, error codes and prices are illustrative; a real adapter must follow the provider's documentation on the day of integration rather than copying these endpoints verbatim.

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Separate three objects: the task says what is wanted, the run records what actually happened, and the deliverable is what was approved. One task may create several candidates and attempts; do not collapse them into one file. The minimum loop is validate and register, submit idempotently, await status, download into quarantine, run automated QC, approve manually, then archive atomically. Every failure must retain a reason and a replayable record.

## Task schema: encode the music brief

A task needs a tenant, business idempotency key, prompt and input hash, provider and pinned model version, seed, candidate count, output specification, budget, rights status and callback URL. The server adds request hash, configuration version, creation time and state; clients cannot overwrite these audit fields. If a provider does not support a seed or multiple candidates, the adapter must reject the request or split it into explicit child jobs, never silently drop a parameter.

```
{
  "schema_version": "music-job.v1",
  "job_id": "cue-001",
  "tenant_id": "demo-tenant",
  "idempotency_key": "brief-042/cue-a/v1",
  "input": {
    "prompt_template": "score-v3",
    "prompt": "warm instrumental, 96 BPM, electric piano, restrained pulse, clean ending",
    "asset_ids": []
  },
  "generation": {
    "provider": "adapter-a",
    "model": "pinned-model-version",
    "seed": 42017,
    "candidates": 3
  },
  "delivery": {
    "duration_s": 30,
    "sample_rate_hz": 48000,
    "bit_depth": 24,
    "channels": 2,
    "format": "wav"
  },
  "budget": {
    "max_attempts": 2,
    "max_billable_s": 180,
    "cash_cap": "<configured-cap>"
  },
  "rights": {"clearance_id": "rights-demo-001", "status": "approved"},
  "qc": {"integrated_lufs": -18, "true_peak_dbtp": -1, "max_duration_error_s": 0.5},
  "callback": {"url": "https://example.invalid/hooks/music"}
}
```

Three candidates, two attempts and thirty-second outputs give a theoretical maximum of 180 generated seconds; whether failed jobs are billed still follows the provider's rules and belongs in the ledger. The values `-18 LUFS` and `-1 dBTP` are exercise defaults, not universal delivery standards. See [prompt templates](../prompt-templates/) and [reproducibility](../reproducibility/). Return structured validation errors before queueing so an invalid task never reaches a billable provider.

## Authentication, submission and idempotency

Authenticate the caller and authorise the tenant before validating schema, rights and budget. Keep provider tokens in a secret manager and fetch them server-side; examples contain only environment-style names, never token values. Add a unique constraint on `(tenant_id, idempotency_key)` and write the job plus an outbox command in one transaction so submission cannot be lost.

```
def create_job(task, actor):
  require_auth(actor, "jobs:write")
  require_schema(task)
  require_clearance(task.rights.clearance_id)
  require_budget(task.budget)
  key = task.tenant_id + ":" + task.idempotency_key
  request_hash = canonical_hash(task)
  with db.transaction():
    old = db.jobs.unique(tenant_id, idempotency_key)
    if old:
      if old.request_hash != request_hash:
        return conflict(409)
      return old
    job = db.jobs.insert(key=key, request_hash=request_hash,
                         state="queued", attempt=0)
    db.outbox.insert("provider.submit", job.id, idempotency_key=key)
  return job

def submit_worker(job):
  token = secret_manager.token("provider-a")  # never log token
  with db.lock(job.id):
    if job.vendor_job_id:
      return
    try:
      remote = adapter.create(job.request, idempotency_key=job.key, token=token)
      db.jobs.update(job.id, vendor_job_id=remote.id, state="submitted")
    except Timeout:
      db.jobs.update(job.id, state="reconciling")
      # query by idempotency key or remote status; never blindly resubmit
```

The same key and content return the original job; the same key with different content returns 409. Map the local key to the provider's idempotency feature when one exists. Without provider support, reconcile by business key, provider task listings, usage records or billing after a timeout; if the outcome remains unknown, require manual reconciliation rather than risking a second charge. Record the remote ID, timestamps, request hash and usage for every attempt.

## Queues, rate limits and retries

The queue separates “accepted locally” from “accepted by the provider.” Consumers use a visibility timeout and lease so a crashed process makes work visible again; when a remote job already exists, recover its ID first. Apply a global limit derived from provider quotas, then per-tenant concurrency and daily budgets so one batch cannot consume the whole allowance. These thresholds are local demonstration settings, not provider commitments.

```
worker:
  concurrency: 4
  per_tenant_concurrency: 1
  visibility_timeout_s: 120
  max_deliveries: 3
retry:
  retry_on: [429, 500, 502, 503, 504, network_error, outcome_unknown]
  stop_on: [400, 401, 403, 404, 422, policy_reject]
  backoff_s: [5, 20, 60]
  jitter: full
  respect_retry_after: true
polling:
  interval_s: [5, 30]
  deadline_s: 1800
limits:
  submits_per_minute: 20
  active_jobs_per_tenant: 3
cache:
  key_fields: [tenant_id, provider, model_version, input_hash,
               prompt_hash, sampling, postprocess_version, rights_policy_version]
  ttl_s: 86400
  new_variants_bypass: true
```

Use exponential backoff with full jitter for 429 and transient server errors, and honour `Retry-After`. Do not retry invalid parameters, authentication failures or policy rejections. A network timeout means “outcome unknown”: reconcile first. Exhausted or permanent failures enter a dead-letter queue with the final error, every attempt and any partial artefacts. Repair the cause and replay explicitly; never loop indefinitely.

## State, webhooks and failure recovery

A suitable state machine is `queued → submitting → submitted → running → downloaded → qc → review → approved → archived`, with side states `retry_wait`, `reconciling`, `needs_review`, `failed` and `cancelled`. Webhooks accelerate notification but do not replace polling reconciliation. Verify signature and timestamp, enforce unique event IDs, and return 2xx only after the transaction commits. Apply duplicate or out-of-order events by remote version so a completed job cannot move back to running.

```
def receive_webhook(request):
  raw = request.raw_body
  timestamp = request.header("X-Webhook-Timestamp")
  signature = request.header("X-Webhook-Signature")
  expected = hmac_sha256(webhook_secret, timestamp + "." + raw)
  if not constant_time_equal(expected, signature):
    return 401
  if abs(now() - int(timestamp)) > 300:
    return 401
  event = parse_json(raw)
  if not allowed_sender(request.ip) or not allowed_event(event.type):
    return 403
  with db.transaction():
    if db.webhook_events.insert_once(event.id):
      db.jobs.apply_transition(event.job_id, event.state, event.remote_version)
      db.outbox.insert("notify", event.job_id)
  return 204
```

Callback URLs must come from a tenant-registered allowlist; a callback must never trigger an arbitrary internal-network request. Poll submitted and running jobs every sixty seconds so delayed callbacks cannot stall completion. After 1,800 seconds, reconcile the remote result, cancel, or mark failure. Download before the provider link expires, then verify declared size, actual MIME, complete decoding and SHA-256 before QC. Keep corrupt files in quarantine rather than overwriting an approved deliverable.

## Caching and storage

A cache key includes tenant, provider, model version, input and prompt hashes, sampling parameters, post-processing version and rights-policy version. Omitting one can serve an old result to a new task. Cache only complete, QC-passed objects with a TTL; bypass the cache when a new variant is explicitly requested. Never share audio caches across tenants. A hit still creates a delivery record with its provenance rather than pretending to be a fresh generation.

Use object keys such as `jobs/<tenant>/<job>/<attempt>/<candidate>/source.wav`. Write to a temporary object first. A sidecar manifest records job ID, model, prompt, seed, format, duration, loudness, true peak, hash, provider job ID, attempt, cost and QC result. Promote it atomically only after every check succeeds. Keep original candidates, audition copies and approved versions separately, with retention and deletion driven by project needs and terms. A temporary download URL is not an archive; verify files against the manifest during migration.

## Evaluation and human review

Automated QC first checks complete decoding, sample rate, bit depth, duration tolerance, clipping and abnormal silence, then measures loudness and true peak. Musical review covers form, motif, instrumentation, rhythm, masking, artefacts and fitness for the intended use; one “audio quality” score cannot replace those checks. Apply technical vetoes before the independent dimensions in the [generation evaluation rubric](../evaluation-rubric/).

Sample blind listening is the minimum for batch work; client deliveries and borderline candidates need individual review. Reviewers use anonymous IDs, aligned loudness and fixed playback conditions, recording timestamps and reasons. Rights or file defects are vetoes that high sound scores cannot offset. Separate submitter and approver where possible, and write approval to an immutable audit log. Rework creates a new candidate or version rather than overwriting old scores; see [client review workflow](../client-review-workflow/).

## Versions, cost and monitoring

Store an immutable manifest for every run: task and request hashes, configuration version, prompt template, full prompt, model version, seed, provider response ID, all attempts, post-processing version, file hashes, QC, review and cost. Before changing a model or prompt, run five golden jobs, then canary a small share of traffic. Roll back the configuration alias on regression; old jobs must remain explainable under their original versions. Aim to reproduce the process, not to promise sample-identical cloud output.

Accumulate real API cost as `billable seconds × per-second rate + failed-job fees + download/storage + allocated subscription + review hours × labour rate`. The calculator below demonstrates a workload model with fictional defaults: two hours, three candidates and fifty percent rework produce nine billable units. At 0.8 currency per unit and ten credits per unit, plus eighteen fixed fees and two maintenance, the result is 27.2 currency and ninety credits. Never add cash and credits; reconcile actual usage and invoices with the provider.

```cost-calculator
{"title":"流水线成本估算","title_en":"Pipeline cost estimate","description":"虚构教学默认值：两小时工作量、三条候选、百分之五十返工；金额与积分分开，不含税。","description_en":"Fictional teaching defaults: two work hours, three candidates and fifty percent rework. Cash and credits stay separate; tax is excluded.","duration":2,"candidates":3,"reworkRate":50,"unitPrice":0.8,"creditsPerUnit":10,"subscription":18,"hardware":0,"maintenance":2,"months":1}
```

Monitor submission success, queue age and p95 wait, provider errors, retry rate, idempotency hits, callback lag, dead letters, QC rejection, review backlog, storage and cost per approved deliverable. Demonstration alerts might fire when queue age exceeds ten minutes for fifteen minutes, retries exceed twenty percent, callback lag exceeds five minutes, or any dead letter appears; tune these against the real baseline. Correlate logs by job ID without recording tokens, full client audio or sensitive prompts. Split cost dashboards by tenant and project, and enforce a budget circuit breaker.

## Security boundaries

Rotate secrets, apply least privilege and isolate tenants server-side. Restrict download and callback sizes, types, destinations and timeouts. Scan uploads for malicious content and invalid formats. Treat prompts, lyrics and filenames as untrusted data: they must not alter system instructions or trigger arbitrary paths. Encrypt transit and storage, redact logs, and keep production data out of test queues. Before bulk uploads, verify retention, training use, region and commercial scope, preserving a terms snapshot. Stop delivery and escalate uncertainty; see [data residency and privacy](../ai-data-residency/) and [platform terms](../platform-terms/).

## Exercise: rehearse the failures

Submit six jobs through a sandbox or local fake adapter: one brief, three seeds and two runs each, preserving every input and output. Inject 429, provider acceptance followed by a client timeout, duplicate and out-of-order webhooks, a corrupt download, invalid authentication and a budget overrun. Verify that the same key and content create one job while the same key with different content returns 409; transient errors back off; permanent errors stop; unknown outcomes reconcile first; duplicate callbacks do not duplicate archives; corrupt files are quarantined; and over-budget jobs make no further calls.

Ask another reviewer to blind-listen and approve one candidate, then export the manifest, dead-letter record, monitoring evidence and cost ledger. Pass when another machine can replay the process from the records, every failure has a deterministic state, every approved deliverable traces to its input and provider usage, and total cost reconciles. Pair the exercise with [API versus app](../api-vs-app/) and [API cost and quotas](../ai-api-cost-map/). Prove this small loop before increasing batch size.
:::
