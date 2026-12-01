---
id: "project-local-batch-pipeline"
site: "ai"
cat: "A"
title: "本地批量生成流水线"
title_en: "Local Batch Generation Pipeline"
summary: "本地批量流水线：任务协议、可替换节点、版本缓存与可复核交付"
summary_en: "A local batch pipeline: task protocol, swappable inference nodes, versioned caching and reproducible delivery."
level: "core"
tags: ["项目", "批量", "缓存", "本地"]
tags_en: ["project", "batch", "cache", "local"]
alias: ["批量生成", "本地流水线", "任务队列", "batch pipeline"]
order: 308
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["流程设计", "任务编排", "复核交付"]
tool_verified: "2026-11-29"
links: []
instances: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://github.com/facebookresearch/demucs
  - https://replicate.com/docs/topics/predictions/data-retention
  - https://docs.stability.ai/api-reference/stable-audio/audio-to-audio.md
  - https://elevenlabs.io/docs/api-reference/music/compose
updated: "2026-11-29"
example_mode: "references"
example_basis: "批量生成的风险在可复现与可追溯：本页用任务协议、版本键、缓存命中记录与逐任务日志作证据，说明同一输入能复现同一输出，而不是展示某一次好听的结果。"
---

::: zh
批量任务的需求不是一次生成，而是一批可复核的产出。新手常把整批跑完当成完成，结果换台机器、换个模型就对不上，也没人能说清某一条是怎么来的。本页把流水线拆成任务表、版本键、缓存、执行、日志、交付六段，每段都有可勾选的产出与通过判据，控制面始终留在本机。

## 需求长什么样

典型场景：为一款游戏准备二十条各二十秒的环境循环音乐，48 kHz、24 bit 立体声，按同一套任务协议生成；每条要能单独重跑、单独替换模型，整批能交付第三方复核。交付物是二十条 WAV 加一份清单、一份校验文件和一份运行日志，共二十三件。需求方要的不是最动听的一条，而是同一提示、同一种子、同一模型版本能再次得到同一文件；任何一条答不上来来源，整批都不算交付。

## 读者前提与学习目标

前提：你能在本地跑一个生成模型或调用一个兼容接口，会读写 JSON 或 CSV 清单，理解文件校验值的作用。学完后你应做到四件事：把需求写成带版本键的任务表；把控制面留在本机、把推理节点做成可替换项；用缓存键避免重复计费与重复等待；用日志和校验值让陌生人复核整批结果。

## 输入清单与前置条件

开工前需要六项：一份任务表（任务编号、提示模板、变量值、种子）；一个固定版本键（模型名、权重哈希、参数版本）；一台有足够磁盘的机器，按本案约 115.2 MB 原始音频再加日志余量预留；一份重试策略（最多两次、带退避间隔）；一份权利与数据处理说明；一个能计算校验值的工具。缺版本键会让缓存串味；缺重试策略会让一次超时毁掉整批；缺权利说明会让素材无法交付。任何一项缺失先补齐再开批。

## 边界与约束

控制面留在本机，推理节点可以按同一任务协议切换本地或远端，但切换必须记录进版本键。缓存键必须包含模型版本与种子，只按提示文本缓存会在换模型后命中旧结果。重试只针对明确的超时与错误，不针对音质不满意，后者属于筛选，要走单变量复测。平台的数据保留与条款以 2026-11-29 核验为准，不写永久承诺。本页只讲批量闭环，不比较模型音质排名。

## 可执行步骤

1. 把二十条需求写成任务表，每行含编号、提示、变量、种子，种子取 1001 到 1020。
2. 定义版本键，包含模型名、权重哈希与参数版本 v3，写入任务表表头。
3. 把推理节点封装成统一接口，本地与远端都实现同一组入参出参。
4. 按缓存键查缓存，命中的任务直接取回文件，不发起推理。
5. 未命中的任务按每批四条入队，共五批，记录每条的开始与结束时间。
6. 对失败任务按策略重试，最多两次，每次记录失败原因与退避间隔。
7. 导出二十条 WAV，生成清单、校验文件与运行日志，共二十三件。
8. 用同一任务表再跑一次，核对二十条全部命中缓存、零次推理，然后归档。

## 图示：控制面留在本机

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：二十条游戏循环音乐

某游戏项目要二十条各二十秒的环境循环，48 kHz、24 bit 立体声。任务表二十行，种子从 1001 到 1020；版本键写模型名、权重哈希与参数版本 v3。四条一组共五批；首轮二十条里三条超时，各重试一次成功，合计二十三次推理。二十条原始音频约 115.2 MB，按 20 乘 20 秒乘 48000 乘 3 字节乘 2 声道计算。交付二十三件：二十条 WAV、一份清单、一份校验文件、一份日志。用同一任务表与版本键再跑一次，二十条全部命中缓存、推理次数为零，逐条校验值与首次一致；换权重后版本键变化，缓存不命中，重新生成三条做对照。

## 失败案例与排查

- 输入：任务表没写种子，同一提示每次结果不同：种子写进任务行并参与缓存键。
- 输入：磁盘按成品体积预留，日志与缓存写满：按原始音频加日志预留，本案至少 115.2 MB 再加余量。
- 工具：换模型后仍命中旧缓存：缓存键加入权重哈希，版本变化自然失效。
- 工具：把音质不满意当失败反复重试：重试只处理超时与错误，音质问题走单变量复测。
- 权利：用了有数据保留条款的服务却按本地流程交付：按 2026-11-29 核验条款，记录数据去向与保留期。
- 交付：日志没记失败原因，第三方无法复核：每条失败记录原因、时间与退避间隔，随包归档。

## 练习与验收标准

用一段二十行的任务表跑完流程，交给没参与的人复核。验收标准是二十三件文件数量与命名逐项对上；二十条均为二十秒、48 kHz、24 bit 立体声；日志含二十条开始与结束时间、三条失败原因与两次退避记录；首次推理二十三次；二次运行二十条全部命中缓存且推理为零；逐条校验值与首次一致；换权重后缓存失效并生成三条对照；权利说明含数据去向与核验日。对方若无法只凭清单与日志复现任一条，就不算通过。
:::

::: en
A batch job is not one generation but a set of reproducible outputs. The common mistake is treating a completed run as delivery, then finding that results no longer match on another machine or with another model, and that nobody can explain where a given file came from. This page splits the pipeline into task table, version key, cache, execution, log and delivery, each with a checkable output and a pass criterion, while the control plane stays local.

## What the brief looks like

A typical case is twenty environmental loops of twenty seconds each for a game at 48 kHz and 24 bit stereo, produced under one task protocol. Each item must be rerunnable on its own and its inference node swappable on its own, and the whole batch must be reviewable by a third party. The deliverable is twenty WAV files plus a manifest, a checksum file and a run log, twenty-three items. The requester wants not the prettiest take but the guarantee that the same prompt, seed and model version produce the same file again. If any item cannot account for its origin, the batch is not delivered.

## Prerequisites and learning goals

You can run a generation model locally or call a compatible interface, read and write a JSON or CSV manifest, and understand what a file checksum does. By the end you should be able to write a task table with version keys; keep the control plane local and make the inference node swappable; use cache keys to avoid repeated billing and waiting; and let a stranger review the whole batch using logs and checksums.

## Input checklist and prerequisites

Six inputs must be ready: a task table (task id, prompt template, variables, seed); a fixed version key (model name, weight hash, parameter version); a machine with enough disk, reserving about 115.2 MB of raw audio for this case plus log headroom; a retry policy of at most two attempts with backoff; a rights and data-handling note; and a checksum tool. Without the version key the cache gets mixed up; without a retry policy one timeout ruins the batch; without a rights note the material cannot ship. Fill any gap before starting the batch.

## Boundaries and constraints

Keep the control plane local; the inference node may switch between local and remote under the same task protocol, but the switch must be written into the version key. Cache keys must include model version and seed, because caching on prompt text alone returns stale results after a model change. Retries handle explicit timeouts and errors, not dissatisfaction with sound quality, which belongs to screening through a single-variable retest. Provider data-retention terms and policies are checked on 2026-11-29 rather than promised permanently. This page covers the batch closed loop, not model quality rankings.

## Executable steps

1. Write the twenty requests into a task table, each row with id, prompt, variables and a seed from 1001 to 1020.
2. Define the version key with model name, weight hash and parameter version v3, and write it into the table header.
3. Wrap the inference node in one interface; local and remote implement the same inputs and outputs.
4. Look up the cache by key; a hit returns the file directly with no inference call.
5. Queue misses four at a time for five batches, recording start and end times for each item.
6. Retry failures under the policy, at most two attempts, recording the cause and backoff interval each time.
7. Export twenty WAV files and generate a manifest, checksum file and run log, twenty-three items.
8. Run again with the same task table, confirm all twenty hit the cache with zero inference calls, then archive.

## Diagram: keep the control plane local

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: twenty game loops

A game project needs twenty environmental loops of twenty seconds each at 48 kHz and 24 bit stereo. The table has twenty rows with seeds from 1001 to 1020; the version key holds the model name, weight hash and parameter version v3. Four items per batch make five batches; three of the twenty time out in the first pass and each succeeds on one retry, for twenty-three inference calls in total. The twenty raw files are about 115.2 MB, computed as 20 times 20 seconds times 48000 times 3 bytes times 2 channels. Twenty-three items ship: twenty WAV files, one manifest, one checksum file and one log. A second run with the same table and version key hits the cache on all twenty with zero inference calls and identical per-file checksums; after a weight change the version key changes, the cache misses, and three files are regenerated as a comparison.

## Failure cases and troubleshooting

- Input: no seed in the table and the same prompt gives a different result each time: put the seed in each task row and include it in the cache key.
- Input: disk sized for finished files and the log and cache fill it: reserve for raw audio plus logs, at least 115.2 MB here plus headroom.
- Tool: a stale cache hit survives a model change: add the weight hash to the cache key so a version change invalidates it.
- Tool: dissatisfaction with sound quality is treated as failure and retried repeatedly: reserve retries for timeouts and errors, and route quality issues through a single-variable retest.
- Rights: a service with data-retention terms is used but delivered as if local: check the terms on 2026-11-29 and record data destination and retention period.
- Delivery: the log has no failure reasons and a third party cannot review it: record the cause, time and backoff interval for every failure and archive them with the package.

## Exercise and acceptance criteria

Run the flow with a twenty-row task table and hand it to someone outside the team. Pass when twenty-three files match the list in count and name; all twenty are twenty seconds at 48 kHz and 24 bit stereo; the log holds start and end times for twenty items, three failure causes and two backoff records; the first pass made twenty-three inference calls; the second run hits cache on all twenty with zero inference; per-file checksums match the first run; a weight change invalidates the cache and produces three comparison files; and the rights note states data destination and verification date. If that person cannot reproduce any item from the manifest and log alone, the batch has not passed.
:::
