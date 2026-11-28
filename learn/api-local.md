---
id: "learn/api-local"
site: "ai"
cat: "A"
title: "API 与本地模型"
title_en: "APIs and Local Models"
summary: "从环境、推理、队列、重试、缓存到批量、成本、隐私与监控。"
summary_en: "Move from environment and inference through queues, retries, caching, batching, cost, privacy and monitoring."
level: "core"
tags: ["学习路径", "API", "本地模型", "自动化", "工程化"]
tags_en: ["learning path", "API", "local models", "automation", "engineering"]
alias: ["API 学习路径", "本地部署", "AI music pipeline"]
order: 5
links: ["[[glossary:midi-protocol]]", "[[glossary:daw]]", "[[glossary:stems]]"]
instances: ["groove-000006 | 用于练习结构化节奏事件与批量输出", "groove-000007 | 用于比较同输入多次运行的差异", "mutopia-000622 | 作为符号数据与音频回读参照"]
sources: ["https://github.com/facebookresearch/audiocraft", "https://docs.stability.ai/api-reference/stable-audio/audio-to-audio.md", "https://elevenlabs.io/docs/api-reference/music/compose", "https://github.com/facebookresearch/demucs"]
updated: "2026-11-28"
---

::: zh
## 这条路径教你什么

当音乐生成从一次手动操作变成重复生产，问题就不再只是提示词，而是任务 schema、鉴权、队列、重试、缓存、版本、成本和监控。API 与本地模型都能接入工作流，但它们的失败模式和权利边界不同。

本路径适合会一点脚本、想把 AI 音乐接入批量流程的开发者或高级制作人。建议每次 60–90 分钟，结课前完成一个可重复运行的小型生成与评测流水线。

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"API 与本地流水线从任务输入、鉴权、队列、推理、重试、缓存、导出到评测与监控，权利和成本在每一步留存。","alt_en":"An API or local pipeline runs from task input and authentication through queueing, inference, retries, caching, export, evaluation and monitoring, with rights and cost recorded throughout.","caption":"自绘示意图：能跑通一次不等于可稳定重复生产。","caption_en":"Original diagram: one successful run is not a repeatable production system.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 开始前：定义任务与验收

先写任务 schema：任务 ID、用途、输入、模型、参数、输出格式、候选数、预算、超时、权利状态和验收规则。不要把秘密、客户原始音频或无限自由文本直接塞进任务日志。

准备隔离环境、依赖锁、凭据管理、输出目录和只读输入样本。真实密钥只放环境变量或秘密管理器，不写进代码、示例、聊天和日志。

## 第一步：选择 App、API 或本地推理

一次性创作优先用 App；批量、排队、回调与系统集成更适合 API；数据不能离开本机或需要离线时评估本地模型。选择依据是交付物、控制、文件、权利、成本、隐私和团队维护能力，不是“API 更专业”。

用[模型横向对照](../../ai-model-matrix/)和[API 与应用](../../api-vs-app/)建立候选表，再用一个小样本验证真实输入、输出和失败行为。

## 第二步：搭建最小可复现任务

从一个短任务开始：固定输入、模型、参数、输出格式和目录。每次运行生成任务 ID、输入哈希、模型版本、参数、开始/结束时间、状态和输出哈希。先确保同一条记录能解释结果，再增加批量。

伪代码只使用占位凭据，例如 `os.environ["MUSIC_API_KEY"]`。不要打印请求头、完整客户素材或未经脱敏的响应体。

## 第三步：队列、重试与幂等

网络超时、限流和模型服务故障需要不同策略。超时重试要有次数和退避；限流尊重 `Retry-After`；业务参数错误不重试。任务 ID 和输入哈希用于幂等，避免重复生成和重复扣费。

设置最大等待、最大候选数和总预算。超时后返回明确状态与可恢复的中间产物，不能悄悄无限重试。失败记录要包含错误类别、时间、尝试次数和下一步。

## 第四步：缓存、版本与输出

缓存键至少包含输入哈希、模型版本、参数和输出格式。提示相同但模型升级时，不复用旧结果。缓存命中要能区分“完全相同输出”和“仅复用元数据”。

输出按任务 ID、模型版本和候选编号保存。原文件、日志、评分和人工选择分开存放；客户交付只包含获准文件，不把内部调试素材带出去。

## 第五步：本地推理与环境

本地模型先核对代码与权重许可、硬件、显存、磁盘、推理依赖和许可证文本。建立可重复环境，固定版本并记录设备、驱动和运行时。不要假设“本地”等于免费、安全或输出可商用。

先跑最小样本，测加载时间、生成时间、峰值资源、失败恢复和输出格式，再决定是否批量。模型更新或驱动变化后重新跑基线，不覆盖旧环境记录。深入方法见[云端与本地模型](../../cloud-vs-local-models/)。

## 第六步：批量、评测与人工复核

批量任务要先过小样本盲听和文件检查，再扩大规模。评测覆盖结构、歌词、音质、可编辑性、权利和成本；任何硬项失败都不能被平均分抵消。

人工复核只处理候选选择、边界案例和权利疑问，不替代所有自动检查。保留失败样本和误判记录，持续改进任务 schema 与评测规则。

```cost-calculator
{"title":"流水线成本估算","title_en":"Pipeline cost estimate","description":"估算 API 调用、返工、订阅、硬件与维护；金额与积分分开。","description_en":"Estimate API calls, rework, subscription, hardware and maintenance. Cash and credits stay separate.","duration":8,"candidates":4,"reworkRate":20,"unitPrice":0.25,"creditsPerUnit":5,"subscription":50,"hardware":500,"maintenance":10,"months":3}
```

## 第七步：监控、隐私与退出

监控任务成功率、排队时间、生成时间、重试率、缓存命中、单任务成本、人工通过率和权利阻断。日志默认脱敏，设置保留期限和访问权限；客户音频不进入公开分析。

```rights-check
{"title":"流水线权利与数据检查","title_en":"Pipeline rights and data check","description":"核对输入、声音、输出商用、地区、媒介、披露与数据处理；未知项不能放行。","description_en":"Check inputs, voices, commercial output, territory, media, disclosure and data handling. Unknown items cannot clear delivery."}
```

退出时保留任务 schema、输入输出哈希、模型与参数版本、评分和授权记录。更换供应商后，用同一小样本做迁移对照，确认不是只能播放而无法重建。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"结构化事件练习","label_en":"Structured-event exercise","hint":"浏览器合成节奏，只用于练习把事件写成可重复任务；它不是 API 或模型输出。","hint_en":"A browser-synthesized grid for practising repeatable event tasks; it is not API or model output."}
```

## 结课项目：可重复的生成流水线

完成一个包含 5–10 个任务的小型流水线：固定输入样本、任务 schema、鉴权、队列、重试、幂等、缓存、输出、评分、成本与监控。至少人为制造一次超时、一次限流和一次参数错误，验证恢复路径。

通过标准：重复运行不重复扣费；失败不无限重试；模型版本变化不误用旧缓存；每个输出可追溯到输入和参数；日志无秘密；权利未知项会阻断；更换模型后能用同一基准复测。做到这些，AI 音乐才从手工抽签进入可维护的生产系统。
:::

::: en
## What this path teaches

When music generation moves from one manual action to repeatable production, the problem is no longer just prompting. It is task schema, authentication, queues, retries, caching, versions, cost and monitoring. APIs and local models can both serve a workflow, but their failure modes and rights boundaries differ.

This path suits developers or advanced producers who can script a little and want batch AI-music production. Plan 60–90 minutes per session and finish with a small repeatable generation and evaluation pipeline.

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"API 与本地流水线从任务输入、鉴权、队列、推理、重试、缓存、导出到评测与监控，权利和成本在每一步留存。","alt_en":"An API or local pipeline runs from task input and authentication through queueing, inference, retries, caching, export, evaluation and monitoring, with rights and cost recorded throughout.","caption":"自绘示意图：能跑通一次不等于可稳定重复生产。","caption_en":"Original diagram: one successful run is not a repeatable production system.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Before you start: define tasks and acceptance

Write a task schema: task ID, purpose, inputs, model, settings, output format, candidate count, budget, timeout, rights status and acceptance rules. Do not place secrets, raw client audio or unlimited free text directly in task logs.

Prepare an isolated environment, dependency lock, credential management, output directory and read-only input samples. Real keys belong in environment variables or a secret manager, never code, examples, chat or logs.

## Step 1: choose App, API or local inference

Use an App for one-off work; an API for batching, queues, callbacks and integration; evaluate local models when data cannot leave the machine or offline operation is required. Choose by deliverable, control, files, rights, cost, privacy and maintenance capacity, not because an API sounds more professional.

Build a candidate table with the [model comparison matrix](../../ai-model-matrix/) and [API versus App](../../api-vs-app/, then verify real inputs, outputs and failure behaviour with a small sample.

## Step 2: build the smallest reproducible task

Start with one short task: fixed input, model, settings, output format and directory. Every run records task ID, input hash, model version, settings, start/end time, status and output hash. Make the record explain the result before adding batching.

Pseudocode uses placeholder credentials such as `os.environ["MUSIC_API_KEY"]`. Never print headers, complete client material or unredacted response bodies.

## Step 3: queue, retry and idempotency

Timeouts, rate limits and service faults need different strategies. Bound timeout retries with backoff; respect `Retry-After` for limits; do not retry invalid parameters. Task ID and input hash provide idempotency so repeated runs do not duplicate generation or charges.

Set maximum wait, candidate count and total budget. Timeout returns an explicit state and recoverable intermediate output, never silent infinite retry. Failure records include error class, time, attempts and next action.

## Step 4: cache, version and output

Cache keys include at least input hash, model version, settings and output format. Do not reuse old results when the model changes. Distinguish an identical cached output from reused metadata.

Save outputs by task ID, model version and candidate number. Keep originals, logs, scores and human choices separately; client delivery contains only cleared files, not internal debugging material.

## Step 5: local inference and environment

Check code and weight licences, hardware, VRAM, disk, inference dependencies and licence text before local deployment. Build a reproducible environment, pin versions and record device, driver and runtime. Local does not automatically mean free, secure or commercially usable.

Run a minimal sample and measure load time, generation time, peak resources, recovery and output format before batching. Rerun the baseline after model or driver changes; never overwrite the old environment record. See [cloud versus local models](../../cloud-vs-local-models/).

## Step 6: batch, evaluate and review

Pass a small blind-listening and file-check sample before scaling. Evaluation covers structure, lyrics, audio quality, editability, rights and cost; a hard failure cannot be averaged away.

Human review handles candidate choice, edge cases and rights questions, not every automatic check. Retain failures and false positives to improve task schema and evaluation rules.

```cost-calculator
{"title":"流水线成本估算","title_en":"Pipeline cost estimate","description":"估算 API 调用、返工、订阅、硬件与维护；金额与积分分开。","description_en":"Estimate API calls, rework, subscription, hardware and maintenance. Cash and credits stay separate.","duration":8,"candidates":4,"reworkRate":20,"unitPrice":0.25,"creditsPerUnit":5,"subscription":50,"hardware":500,"maintenance":10,"months":3}
```

## Step 7: monitor, protect privacy and retain an exit

Monitor success rate, queue time, generation time, retries, cache hits, cost per task, human pass rate and rights blocks. Logs are redacted by default with retention and access controls; client audio does not enter public analytics.

```rights-check
{"title":"流水线权利与数据检查","title_en":"Pipeline rights and data check","description":"核对输入、声音、输出商用、地区、媒介、披露与数据处理；未知项不能放行。","description_en":"Check inputs, voices, commercial output, territory, media, disclosure and data handling. Unknown items cannot clear delivery."}
```

On exit, retain task schema, input/output hashes, model and settings versions, scores and permission records. After changing supplier, run the same small migration sample to prove more than playback.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"结构化事件练习","label_en":"Structured-event exercise","hint":"浏览器合成节奏，只用于练习把事件写成可重复任务；它不是 API 或模型输出。","hint_en":"A browser-synthesized grid for practising repeatable event tasks; it is not API or model output."}
```

## Capstone: a repeatable generation pipeline

Build a 5–10-task pipeline with fixed samples, task schema, authentication, queue, retries, idempotency, cache, output, scoring, cost and monitoring. Deliberately cause one timeout, one rate limit and one parameter error, then verify recovery.

Pass when repeat runs do not duplicate charges, failures do not retry forever, model changes do not reuse stale cache, every output traces to inputs and settings, logs contain no secrets, unknown rights block delivery and a new model can be compared on the same baseline. Then AI music moves from manual chance to maintainable production.
:::
