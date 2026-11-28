---
id: "cloud-vs-local-models"
site: "ai"
cat: "A"
title: "云端与本地模型"
title_en: "Cloud versus Local Models"
summary: "云端省硬件、迭代快，本地保隐私、可离线，取舍在数据与成本。"
summary_en: "Cloud saves hardware and iterates fast; local keeps privacy and works offline. The trade is data and cost."
level: "core"
tags: ["云端", "本地", "隐私", "成本"]
tags_en: ["cloud", "local", "privacy", "cost"]
alias: ["云端模型", "本地模型", "离线生成", "cloud vs local"]
order: 8
links: ["[[glossary:daw]]", "[[glossary:sampler]]", "[[glossary:monitoring]]"]
instances: []
sources: ["https://github.com/facebookresearch/audiocraft", "https://replicate.com/docs/topics/predictions/data-retention"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页比较本地推理和云端数据处理，需要核对安装要求、运行位置与服务保留政策；普通MIDI试听不能证明素材未上传或模型能够离线运行。"
---

::: zh
## 先问数据走哪条路

“云端还是本地”不是音质二选一，而是素材、计算和责任放在哪里的选择。同一个模型可经公共 API、隔离私有环境、边缘节点或本地工作站运行；界面相同，不代表数据路径相同。先画清输入、提示、日志、输出和人工修订的流向，再比较候选。隐私细节见[数据驻留与隐私](../ai-data-residency/)。

硬门先于评分：交付、控制、文件、权利、成本和隐私六项必须有证据；未知先补证，音质与低价不能抵消。下面互动候选均为虚构教学例子，不描述真实产品。

```image
{"src":"assets/images/cloud-local-boundary.svg","alt":"云端与本地路线按数据去向、保留、训练、跨境、硬件和成本六项逐行比较，敏感数据优先本地，并在同一交付周期内比较硬件投入与云服务费用。","alt_en":"Cloud and local routes are compared across data destination, retention, training, cross-border transfer, hardware and cost; sensitive data favours local processing, with hardware and service fees assessed over one delivery cycle.","caption":"自绘示意图：服务商政策、数据处理区域与许可条款需按当前版本核对。","caption_en":"Original diagram: provider policies, processing regions and licence terms must be checked against their current versions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

```model-compare
{"title":"云端与本地候选对比（虚构）","title_en":"Cloud and local candidate comparison (fictional)","description":"以下为虚构教学候选，只演示硬门淘汰与评分；不代表任何真实产品的当前能力。","description_en":"These fictional teaching candidates demonstrate hard-gate elimination and scoring; they do not describe any real product's current capabilities.","candidates":[{"id":"cloud-a","name":"云端候选 A（虚构）","name_en":"Cloud candidate A (fictional)","description":"公共 API，交付与控制已通过，隐私证据待确认。","description_en":"Public API with delivery and control cleared; privacy evidence is missing.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"unknown"}},{"id":"local-b","name":"本地候选 B（虚构）","name_en":"Local candidate B (fictional)","description":"隔离工作站，本练习假定六项硬门均有证据并通过。","description_en":"Isolated workstation; this exercise assumes evidence and passage for all six gates.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"hybrid-c","name":"混合候选 C（虚构）","name_en":"Hybrid candidate C (fictional)","description":"云端做公开创意、本地处理敏感素材，但权利与成本门待核验。","description_en":"Cloud for public ideation and local for sensitive material; rights and cost gates remain unverified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"unknown","cost":"unknown","privacy":"yes"}}],"criteria":[{"id":"quality","label":"输出质量","label_en":"Output quality","weight":3},{"id":"workflow","label":"工作流适配","label_en":"Workflow fit","weight":2},{"id":"delivery-fit","label":"交付适配","label_en":"Delivery fit","weight":2},{"id":"cost-fit","label":"成本适配","label_en":"Cost fit","weight":2},{"id":"operations","label":"运维负担","label_en":"Operational burden","weight":1}]}
```

## 十三项维度，先硬门后评分

| 维度 | 云端要核对 | 本地要核对 |
|---|---|---|
| 硬件 | 是否买卡、GPU 配额、队列与峰值容量 | 显存、内存、硬盘、驱动、量化损失与持续吞吐 |
| 部署 | 公共 API、VPC、区域、子处理方与责任划分 | 工作站、私有服务器或边缘设备的管理边界 |
| 延迟 | 排队、上传、推理、下载与 DAW 接入的端到端时间 | 模型加载、预热、音频缓冲与声卡驱动 |
| 离线 | 断网后还能否提交、取回和激活 | 断网实测，不只检查模型文件已下载 |
| 隐私 | 谁能访问、是否跨境、加密与管理员日志 | 本机账号、共享目录、备份与远程管理 |
| 数据留存 | 提示、输入、输出、日志和备份各留多久 | 本地缓存、崩溃日志和备份的保留与删除 |
| 训练 | 是否用于训练、能否关闭、账号档位是否一致 | 自建训练数据的同意、许可与再分发条件 |
| 成本 | 调用、订阅、存储、导出、返工与支持费用 | 采购、摊销、电力、散热、维护与停机 |
| 维护 | 版本变更、限额、故障、兼容与供应商支持 | 补丁、依赖、监控、硬件更换与模型更新 |
| 可复现 | 是否锁定模型版本、参数与输入摘要 | 代码提交、权重哈希、环境与驱动记录 |
| 许可 | 代码、权重、输入和输出权利分别核验 | 部署、商用、修改与再分发限制分别核验 |
| 团队能力 | 密钥、预算、集成、故障响应与条款管理 | 系统、安全、GPU、批处理与值班能力 |
| 退出 | 导出格式、数据删除、书面确认与替代服务 | 工程迁移、干净机器恢复与回退路线 |

逐项填写“通过、不通过、未知”，附证据、责任人和日期。未知不是通过；硬门清除后，才给输出质量、工作流和成本打分。

## 用 TCO 比较，不比较单价

总拥有成本应写成：一次性投入摊销＋计算或订阅＋存储与导出＋电力散热＋运维人力＋返工＋培训迁移＋退出准备。分母用“最终接受的交付数”，而不是生成次数。这样失败候选和人工修订才会进入成本。

下面是一组虚构人民币算例，不是报价：每月接受 20 件交付，每件 4 个候选，返工率 25%，计费单位为 20×4×1.25＝100；人力 100 元/小时，一次性投入按 24 个月摊销，不计残值。

| 月成本项目 | 云端 | 本地 |
|---|---:|---:|
| 计算或订阅 | 200＋100＝300 元 | 0 元 |
| 存储导出或电力散热 | 50 元 | 150 元 |
| 硬件与部署摊销 | 0 元 | 18000÷24＋3000÷24＝875 元 |
| 运维人力 | 6 小时＝600 元 | 4 小时＝400 元 |
| 合计 | 950 元 | 1425 元 |

云端每件约 47.5 元，本地每件 71.25 元。固定成本差额为 875 元；云端每件随用量增加 10 元、人力 30 元，本地人力 20 元，差额为每件 20 元。按这些假设，第 44 件起本地更低；60 件时云端 2550 元、本地 2225 元。税费、融资、故障损失和训练成本未列，不等于零。实际测算见[调用成本与配额](../ai-api-cost-map/)。

## 部署、延迟与离线

实时不是本地的同义词。云端交互助手的端到端 p95 若低于应用预算，也可以使用；涉及采样级同步或音频帧截止时，要验证本地推理、预渲染和触发链路，不能只看网络 ping。测试须含排队、上传、推理、下载与 DAW 接入，记录 p50、p95 和超时率。小样本只能做冒烟测试，不能承诺服务等级。

本地也要测冷启动、预热、显存不足和长时间运行。批处理可接受几分钟等待，现场触发有帧级截止；两种需求不要共用验收阈值。需要现场稳定时，可提前生成资产，运行时用传统 MIDI、采样器或 DSP 触发。

“支持离线”要断网验收：模型、授权、依赖和账号激活是否仍可用，缓存能否取回，恢复网络后如何同步。本地运行不等于断网可用；云端生成后带回文件，也不等于推理离线。

## 隐私、留存与训练

本地减少素材出机，但不是零风险。共享磁盘、管理员权限、崩溃日志、备份和远程桌面都可能暴露数据。云端即使允许关闭训练，也仍要核对输入输出留存、日志、备份、子处理方、处理地区与删除时限。

“不用于训练”和“不留存”是两件事。先查当前账号档位的合同与设置，保存条款日期和截图；再确认删除覆盖哪些对象、备份何时清除。客户声音还涉及同意与用途限制，不能由模型许可代替。条款入口见[平台条款](../platform-terms/)。

若自行微调，训练数据的授权、标注质量、隔离和删除同样要设计。把客户素材加入训练集前，应另取书面授权；推理服务允许上传，不代表允许再训练。

## 可复现、许可与团队

可复现首先是过程可复核，不是保证同一波形。记录模型版本或权重哈希、代码提交、环境锁文件、驱动、采样参数、种子、输入文件摘要、候选序号和人工修订。云端会更新版本别名；本地也会受驱动、精度和硬件影响。方法见[可复现](../reproducibility/)。

许可分四层：代码能否使用、权重能否部署和商用、输入是否有权处理、输出能否按项目交付。开放权重不等于无限制开源，云订阅也不等于拥有模型。核对商用门槛、署名、修改、再分发和声音模仿限制，并让模型许可与客户合同一致。

团队能力是硬门。先指定谁管密钥、预算、补丁、监控、备份和故障值班，再决定自建。没有 GPU 与安全运维能力时，托管云或签有数据处理协议的私有云，比无人维护的本地服务器更可控。

## 维护与退出

本地路线每月安排依赖更新、磁盘与备份检查、模型回归测试和硬件故障演练；云端路线每月核对版本、价格、限额、条款和数据删除。两者都要保留上一版可运行环境，避免升级后无法重做。

退出测试在项目开始时就做：导出音频、分轨、MIDI、工程、提示、参数、许可证据和修订记录，在干净机器上打开；删除云端测试数据并取得确认；演练一次本地回退。只有临时链接或平台会话的交付不算完成。完整方法见[退出与迁移](../ai-vendor-exit/)。

## 决策树

```
素材是否有权上传？
├─ 否 → 本地或隔离私有部署
└─ 是 → 留存与训练条款是否明确？
   ├─ 否 → 换服务或转本地
   └─ 是 → 是否要求断网可用？
      ├─ 是 → 本地，先做断网验收
      └─ 否 → 是否有交互延迟上限？
         ├─ 有 → 测端到端 p95；达标才保留云端
         └─ 无 → 锁定版本并比较 10/50/100 件 TCO
                  ├─ 云端低 → 云端
                  └─ 本地低且团队能运维 → 本地或混合
```

树中的每条分支都要回到交付、权利和退出测试。混合方案按数据级别拆分：公开素材走云端，敏感素材走隔离环境；不要先把所有素材混成一个目录再决定。

## 两个案例

### 独立创作者：八件公开器乐

创作者每月交付 8 件原创器乐循环，素材均有权公开，笔记本没有独立显卡。按同一算例，云端为 470 元，本地为 1185 元，因此选云端。他设置调用上限，保存提示与输出；客户临时索要工程时，先确认能否导出，不把立体声成品冒充可编辑工程。

### 保密工作室：六十件客户项目

工作室每月接受 60 件交付，含未发布人声和合同素材，隐私是一票否决。团队有专人维护隔离工作站，模型许可允许商用。按同一算例，本地为 2225 元，低于云端的 2550 元，因此选本地批处理，并保留离线备份与恢复演练。若团队无人值班，就改选合同明确的私有云，而不是勉强自建。

## 练习

1. 选一个真实项目，把十三项维度逐行写成通过、不通过或未知，每行附证据、责任人和日期。
2. 用上面的虚构候选练一次硬门淘汰；只有补到证据，才把未知改为通过。
3. 对每条候选跑 30 次代表性请求，记录 p50、p95、超时、输出格式和实际耗时；再断网 30 分钟验证离线边界。样本不用于推断长期服务等级。
4. 分别计算 10、50、100 件接受交付的 TCO，并单列返工、培训与退出成本。
5. 导出一份最小交付包，在干净机器恢复，删除测试数据。最终交一页决策记录：选择、证据、预算上限、停止条件和回退路线。

:::

::: en
## Start with the data path

“Cloud or local” is not a sound-quality contest. It decides where material, computation and responsibility sit. The same model may run through a public API, an isolated private environment, an edge node or a local workstation; identical interfaces do not imply identical data paths. Map inputs, prompts, logs, outputs and human edits before comparing candidates. See [data residency and privacy](../ai-data-residency/) for the detailed checks.

Hard gates come before scores: delivery, control, files, rights, cost and privacy each need evidence. An unknown remains unresolved and cannot be offset by sound or price. Every candidate in the interactive comparison below is fictional and does not describe any real product's current capabilities.

```image
{"src":"assets/images/cloud-local-boundary.svg","alt":"云端与本地路线按数据去向、保留、训练、跨境、硬件和成本六项逐行比较，敏感数据优先本地，并在同一交付周期内比较硬件投入与云服务费用。","alt_en":"Cloud and local routes are compared across data destination, retention, training, cross-border transfer, hardware and cost; sensitive data favours local processing, with hardware and service fees assessed over one delivery cycle.","caption":"自绘示意图：服务商政策、数据处理区域与许可条款需按当前版本核对。","caption_en":"Original diagram: provider policies, processing regions and licence terms must be checked against their current versions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

```model-compare
{"title":"云端与本地候选对比（虚构）","title_en":"Cloud and local candidate comparison (fictional)","description":"以下为虚构教学候选，只演示硬门淘汰与评分；不代表任何真实产品的当前能力。","description_en":"These fictional teaching candidates demonstrate hard-gate elimination and scoring; they do not describe any real product's current capabilities.","candidates":[{"id":"cloud-a","name":"云端候选 A（虚构）","name_en":"Cloud candidate A (fictional)","description":"公共 API，交付与控制已通过，隐私证据待确认。","description_en":"Public API with delivery and control cleared; privacy evidence is missing.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"unknown"}},{"id":"local-b","name":"本地候选 B（虚构）","name_en":"Local candidate B (fictional)","description":"隔离工作站，本练习假定六项硬门均有证据并通过。","description_en":"Isolated workstation; this exercise assumes evidence and passage for all six gates.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"hybrid-c","name":"混合候选 C（虚构）","name_en":"Hybrid candidate C (fictional)","description":"云端做公开创意、本地处理敏感素材，但权利与成本门待核验。","description_en":"Cloud for public ideation and local for sensitive material; rights and cost gates remain unverified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"unknown","cost":"unknown","privacy":"yes"}}],"criteria":[{"id":"quality","label":"输出质量","label_en":"Output quality","weight":3},{"id":"workflow","label":"工作流适配","label_en":"Workflow fit","weight":2},{"id":"delivery-fit","label":"交付适配","label_en":"Delivery fit","weight":2},{"id":"cost-fit","label":"成本适配","label_en":"Cost fit","weight":2},{"id":"operations","label":"运维负担","label_en":"Operational burden","weight":1}]}
```

## Thirteen dimensions: hard gates before scores

| Dimension | Cloud checks | Local checks |
|---|---|---|
| Hardware | GPU purchase, quota, queues and peak capacity | VRAM, RAM, storage, drivers, quantisation loss and sustained throughput |
| Deployment | Public API, VPC, region, subprocessors and responsibility split | Workstation, private server or edge-device administration boundary |
| Latency | End-to-end queue, upload, inference, download and DAW integration | Model loading, warm-up, audio buffers and interface drivers |
| Offline | Submission, retrieval and activation without a network | A real disconnect test, not merely downloaded model files |
| Privacy | Access, cross-border processing, encryption and administrator logs | Local accounts, shared folders, backups and remote administration |
| Data retention | Retention of prompts, inputs, outputs, logs and backups | Local caches, crash logs and backup retention and deletion |
| Training | Training use, opt-out, account-tier consistency | Consent, licensing and redistribution terms for self-built training data |
| Cost | Calls, subscription, storage, export, rework and support | Purchase, amortisation, power, cooling, maintenance and downtime |
| Maintenance | Version changes, limits, incidents, compatibility and vendor support | Patches, dependencies, monitoring, hardware replacement and model updates |
| Reproducibility | Pinned model version, parameters and input digest | Code commit, weight hash, environment and driver records |
| Licensing | Separate checks for code, weights, inputs and outputs | Separate checks for deployment, commercial use, modification and redistribution |
| Team capability | Keys, budgets, integration, incident response and terms management | Systems, security, GPU, batch-processing and on-call capability |
| Exit | Export formats, deletion, written confirmation and replacement service | Session migration, clean-machine recovery and rollback route |

Record each item as pass, fail or unknown, with evidence, an owner and a verification date. Unknown is not pass. Score output quality, workflow and cost only after every hard gate is cleared.

## Compare TCO, not unit price

Write total cost of ownership as: amortised setup plus compute or subscription, storage and export, power and cooling, operations labour, rework, training and migration, and exit preparation. Divide by accepted deliverables rather than generations so rejected candidates and human edits enter the calculation.

The following CNY example is fictional, not a price quote: 20 accepted deliveries per month, four candidates per delivery and 25% rework, giving 20×4×1.25＝100 billed units. Labour is CNY 100 per hour; one-time investment is amortised over 24 months with no residual value.

| Monthly cost item | Cloud | Local |
|---|---:|---:|
| Compute or subscription | 200＋100＝300 CNY | 0 CNY |
| Storage/export or power/cooling | 50 CNY | 150 CNY |
| Hardware and setup amortisation | 0 CNY | 18000÷24＋3000÷24＝875 CNY |
| Operations labour | 6 hours＝600 CNY | 4 hours＝400 CNY |
| Total | 950 CNY | 1425 CNY |

Cloud costs about CNY 47.5 per accepted delivery and local CNY 71.25. The fixed-cost difference is CNY 875; cloud adds CNY 10 in usage and CNY 30 in labour per delivery, while local adds CNY 20 in labour. Under these assumptions, local becomes cheaper at the 44th delivery; at 60 deliveries cloud costs CNY 2550 and local CNY 2225. Tax, financing, failure losses and training costs are unlisted, not zero. Use [call costs and quotas](../ai-api-cost-map/) for an actual estimate.

## Deployment, latency and offline work

Real-time does not mean local. A cloud interaction assistant can be suitable when its measured end-to-end p95 is below the application budget. For sample-accurate synchronisation or audio-frame deadlines, validate local inference, pre-rendering and the trigger chain rather than relying on network ping. Tests must include queueing, upload, inference, download and DAW integration, with p50, p95 and timeout rate recorded. A small sample is a smoke test, not a service-level promise.

Local systems also need cold-start, warm-up, VRAM-exhaustion and endurance tests. Batch work can tolerate minutes of waiting; live triggers have frame deadlines, so do not share one acceptance threshold. For reliable live use, generate assets in advance and trigger them with conventional MIDI, samplers or DSP.

“Offline-capable” requires a disconnect test: do the model, licence, fonts, dependencies and account activation still work, can cached jobs be retrieved, and how does synchronisation resume? Local execution does not guarantee disconnected operation; generating in the cloud and bringing files back is not offline inference.

## Privacy, retention and training

Local processing keeps material from leaving the machine, but it is not risk-free. Shared disks, administrator access, crash logs, backups and remote desktops can all expose data. Even when cloud training is disabled, check input and output retention, logs, backups, subprocessors, processing regions and deletion deadlines.

“Not used for training” and “not retained” are different claims. Check the contract and settings for the actual account tier, save the terms date and screenshots, then confirm which objects deletion covers and when backups are cleared. Client voices also require consent and purpose limits; a model licence cannot replace them. Start with [platform terms](../platform-terms/).

If you fine-tune, design consent, annotation quality, isolation and deletion for the training data as well. Obtain separate written permission before adding client material to a training set; permission to upload for inference does not grant permission to retrain.

## Reproducibility, licensing and team capability

Reproducibility means a reviewable process, not an identical waveform. Record the model version or weight hash, code commit, environment lock, drivers, sampling parameters, seed, input-file digest, candidate index and human edits. Cloud services update version aliases; local results also vary with drivers, precision and hardware. See [reproducibility](../reproducibility/).

Licensing has four layers: whether code may be used, whether weights may be deployed commercially, whether inputs may be processed, and whether outputs may be delivered for the project. Open weights do not mean unrestricted open source, and a cloud subscription does not confer model ownership. Check commercial thresholds, attribution, modification, redistribution and voice-imitation limits, then align the model licence with the client contract.

Team capability is a hard gate. Name who owns keys, budgets, patches, monitoring, backups and incident response before choosing self-hosting. Without GPU and security operations capability, a managed cloud service or private cloud under an explicit data-processing agreement is more controllable than an unmaintained local server.

## Maintenance and exit

For local deployment, schedule dependency updates, disk and backup checks, model regression tests and hardware-failure drills every month. For cloud deployment, review versions, prices, limits, terms and deletion monthly. In both cases, retain the previous runnable environment so an upgrade does not make a result impossible to recreate.

Run the exit test at project start: export audio, stems, MIDI, sessions, prompts, parameters, licence evidence and edit records; open them on a clean machine; delete cloud test data and obtain confirmation; rehearse local rollback. A delivery that exists only as temporary links or a platform session is not complete. See [exit and migration](../ai-vendor-exit/).

## Decision tree

```
May the material be uploaded?
├─ No → Local or isolated private deployment
└─ Yes → Are retention and training terms explicit?
   ├─ No → Change service or move local
   └─ Yes → Must it work without a network?
      ├─ Yes → Local, with a disconnect test first
      └─ No → Is there an interactive latency limit?
         ├─ Yes → Keep cloud only if end-to-end p95 passes
         └─ No → Pin versions and compare TCO at 10/50/100 deliveries
                  ├─ Cloud lower → Cloud
                  └─ Local lower and team capable → Local or hybrid
```

Every branch returns to delivery, rights and exit testing. Split a hybrid workflow by data class: public material may use cloud while sensitive material stays isolated. Do not combine all material into one folder before making that decision.

## Two cases

### Independent creator: eight public instrumental deliveries

A creator delivers eight original instrumental loops per month, owns the right to publish every source and has a laptop without a discrete GPU. Under the same example, cloud costs CNY 470 and local CNY 1185, so cloud wins. The creator sets a call ceiling and saves prompts and outputs. When a client requests a session, export availability is checked first; a stereo master is never presented as an editable session.

### Confidential studio: sixty client deliveries

A studio accepts 60 deliveries per month containing unreleased vocals and contracted material, making privacy a one-vote gate. An engineer maintains an isolated workstation and the model licence permits commercial use. Under the same example, local costs CNY 2225 versus cloud at CNY 2550, so the studio chooses local batch processing with offline backup and restore drills. If nobody can provide on-call support, choose a private cloud with explicit contract terms rather than forcing self-hosting.

## Exercise

1. Choose a real project and record pass, fail or unknown for all thirteen dimensions, with evidence, an owner and a date for every row.
2. Practise hard-gate elimination with the fictional candidates. Change unknown to pass only after obtaining evidence.
3. Run 30 representative requests per candidate and record p50, p95, timeouts, output format and elapsed time; then disconnect for 30 minutes to test the offline boundary. Do not infer long-term service levels from this sample.
4. Calculate TCO at 10, 50 and 100 accepted deliveries, listing rework, training and exit costs separately.
5. Export a minimal delivery package, restore it on a clean machine and delete the test data. Submit a one-page decision record with the route, evidence, budget ceiling, stop conditions and rollback.

:::
