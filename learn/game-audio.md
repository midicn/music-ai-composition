---
id: "learn/game-audio"
site: "ai"
cat: "F"
title: "游戏交互音乐"
title_en: "Interactive Game Music"
summary: "从循环、分层、状态切换到中间件集成、运行时验收与交付。"
summary_en: "Move from loops and layers through state switching, middleware integration, runtime testing and delivery."
level: "core"
tags: ["学习路径", "游戏", "循环", "分层", "中间件"]
tags_en: ["learning path", "games", "loops", "layers", "middleware"]
alias: ["游戏音频路径", "交互音乐", "game audio path"]
order: 4
links: ["[[glossary:stems]]", "[[glossary:daw]]", "[[glossary:tempo]]"]
instances: ["groove-000006 | 用于练习循环接缝与节奏网格", "groove-000007 | 用于比较分层切换与微时序", "mutopia-000622 | 作为主题动机与结构参照，不冒充模型输出"]
sources: ["https://github.com/facebookresearch/audiocraft", "https://stability.ai/guides/stable-audio-3-prompt-guide", "https://www.audiokinetic.com/en/products/wwise", "https://www.fmod.com/"]
updated: "2026-11-28"
---

::: zh
## 这条路径教你什么

游戏音乐不是一条完整歌曲，而是一组能被运行时触发的资产：循环、分层、转场、短音效和状态音乐。AI 可以加速方向探索与素材生成，但循环接缝、任意小节切换、内存、延迟和故障恢复必须由可测试的系统保证。

本路径适合能做简单音频编辑、想进入游戏音频的学习者。建议每次 60–90 分钟，结课前完成一个可运行的小型交互音乐原型。

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 开始前：定义玩法与音频状态

先写玩法状态：探索、战斗、解谜、胜利、失败、暂停、菜单。每个状态写进入条件、退出条件、音乐层级、循环长度、是否允许中断、转场规则和失败时的备用声音。不要只写“战斗音乐”。

建立 `brief`、`loops`、`layers`、`one-shots`、`middleware`、`builds`、`rights` 目录。文件名包含状态、层级、版本和循环点，例如 `combat_layer02_loop_v03.wav`。

## 第一步：把玩法写成音频状态机

用表格列出状态、触发事件、音乐行为、允许切换、最长等待和降级方案。例如“探索→战斗”允许在下一小节切换；“断网”不停止已加载循环；“生成超时”使用预渲染备用轨。

练习：为三个玩法状态画状态机，并给每条转换写一个验收条件。状态机是运行时合同，不是创作说明。

状态表的字段与验收写法见[游戏状态切换表](../../game-state-transition-map/)。
## 第二步：生成循环与分层候选

先生成 8–16 小节短循环，确认速度、调性、和声与尾音，再做无缝循环。分层文件共享速度、调性、小节长度和起点；否则切换时会拍点错位。

每个方向只改变一个变量，例如节奏、主奏或氛围。匿名为 A/B/C，对齐响度盲听；选择理由必须指向玩法：是否长时间不疲劳、是否能承受任意循环、分层后是否仍成立。

```model-compare
{"title":"游戏音频路线对比","title_en":"Game-audio route comparison","description":"以下为虚构教学候选，演示硬门与评分；不代表真实引擎或工具的当前能力。","description_en":"These fictional teaching candidates demonstrate hard gates and scoring; they do not describe a real engine or tool's current capabilities.","candidates":[{"id":"prerendered","name":"预渲染循环","name_en":"Pre-rendered loops","description":"稳定、可测试，但运行时变化较少。","description_en":"Stable and testable, with limited runtime variation.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"generated-layers","name":"生成分层","name_en":"Generated layers","description":"变化丰富，但接缝与资源占用需严格验收。","description_en":"Rich variation, but seams and resource use need strict testing.","gates":{"delivery":"yes","control":"unknown","files":"yes","rights":"unknown","cost":"unknown","privacy":"unknown"}},{"id":"realtime","name":"实时生成","name_en":"Real-time generation","description":"交互性强，但延迟、网络与模型更新风险高。","description_en":"Highly interactive, with latency, network and model-update risk.","gates":{"delivery":"unknown","control":"unknown","files":"unknown","rights":"unknown","cost":"unknown","privacy":"unknown"}}]}
```

分层设计与候选生成见[交互分层](../../interactive-layers/)与[自适应音乐](../../adaptive-music-with-ai/)。
## 第三步：循环与分层验收

循环要在开头、中间、任意小节和长时间重复中检查接缝。听瞬态、混响尾、底噪、相位和速度漂移；用波形与耳朵双重判断。分层分别 Solo、两两组合、全部合听，确认任意组合都能成立。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"循环网格练习","label_en":"Loop-grid exercise","hint":"浏览器合成节奏，只用于练习循环点与分层事件；它不是游戏音频成品。","hint_en":"A browser-synthesized grid for practising loop points and layered events; it is not game audio."}
```

记录每个文件的 BPM、调性、小节数、采样率、位深、声道、循环点、响度和哈希。文件能播放不等于循环无缝，详见[游戏循环](../../work-game-loop/)。

接缝的逐项检查见[游戏循环接缝审计](../../game-loop-seam-audit/)，格式与循环点口径见[游戏循环格式对照](../../reference-game-loop-formats/)。
## 第四步：接入中间件与状态切换

把资产导入实际引擎或中间件，配置事件、状态、参数、优先级、中断和降级。不要只在 DAW 里展示；运行时要验证切换是否落在设计的小节或转场。

测试正常路径、快速连续切换、暂停/恢复、读档、死亡、胜利、设置变更和音频设备拔出。每次切换记录等待时间、是否丢音、是否重复触发和最终状态。

引擎导入与参数配置见[游戏中间件里的 AI](../../tool-ai-game-middleware/)。
## 第五步：运行时性能与故障验收

在目标设备上测长时运行、内存、CPU/GPU、加载时间、并发声部和网络断开。生成服务不能成为唯一运行时依赖；预渲染资产应能在网络失败时继续工作。

为超时、文件缺失、模型更新和输出异常准备静音、备用轨或人工接管。故障切换必须可重复，不是现场碰运气。可预测的朴素声音通常比不可预测的惊喜更适合作业系统。

运行时预算的字段与通过线见[游戏音频运行时预算](../../game-audio-runtime-budget/)。
## 第六步：混音、交付与权利

先建立各层相对电平，再处理总线、动态和空间。游戏音频要经耳机、电视、手机外放和单声道检查；避免过宽声场在折叠后消失。响度按引擎、平台和客户规范确认，不写死单一目标。

```cost-calculator
{"title":"游戏音频项目成本估算","title_en":"Game-audio project cost estimate","description":"估算循环、分层、中间件集成和运行时测试；金额与积分分开。","description_en":"Estimate loops, layers, middleware integration and runtime testing. Cash and credits stay separate.","duration":4,"candidates":3,"reworkRate":35,"unitPrice":0.5,"creditsPerUnit":10,"subscription":20,"hardware":0,"maintenance":0,"months":1}
```

交付包含循环、分层、音效、中间件工程、状态机、命名表、循环点、响度、来源与权利记录。声音、采样和生成平台条款分别核对，客户合同若禁止生成则整条路径不用。

交付清单见[游戏音频交付表](../../game-audio-handoff-sheet/)，引擎侧要点见[交付到引擎](../../delivering-to-engine/)。
## 结课项目：可运行的交互音乐原型

完成三个玩法状态，每个至少一条循环；增加一个可切换分层和一条短音效；在引擎或中间件中实现探索→战斗→胜利切换，并准备断网与超时降级。

通过标准：循环任意重复无爆音；分层共享速度与调性；状态切换可预测；目标设备长时运行稳定；故障时有备用资产；所有文件能在构建包中追溯。做到这些，AI 才成为游戏音频生产中的探索工具，而不是运行时赌注。
:::

::: en
## What this path teaches

Game music is not one complete song. It is a set of runtime assets: loops, layers, transitions, one-shots and state music. AI can accelerate exploration and generation, but seams, arbitrary bar switches, memory, latency and recovery must be guaranteed by a testable system.

This path suits learners who can edit simple audio and want to enter game audio. Plan 60–90 minutes per session and finish with a small interactive-music prototype.

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Before you start: define play and audio states

Write gameplay states first: exploration, combat, puzzle, victory, defeat, pause and menu. For each, define entry, exit, music layers, loop length, interruption rules, transition and fallback. “Combat music” is not enough.

Create `brief`, `loops`, `layers`, `one-shots`, `middleware`, `builds` and `rights` folders. Names include state, layer, version and loop point, such as `combat_layer02_loop_v03.wav`.

## Step 1: turn play into an audio state machine

List state, trigger, music behaviour, permitted transitions, maximum wait and fallback in a table. Exploration may enter combat at the next bar; disconnection must not stop a loaded loop; generation timeout must use a pre-rendered backup.

Exercise: draw a state machine for three gameplay states and give every transition an acceptance condition. The state machine is a runtime contract, not a creative brief.

Field definitions and acceptance for the state table are in the [game state transition map](../../game-state-transition-map/).
## Step 2: generate loop and layer candidates

Start with 8–16-bar loops, verify tempo, key, harmony and tail, then make a seamless loop. Layers share tempo, key, bar length and start; otherwise switches drift.

Change one variable per direction, such as rhythm, lead or atmosphere. Anonymise A/B/C, align loudness and blind-listen. Reasons must point to play: does it survive repetition, arbitrary looping and layering?

```model-compare
{"title":"游戏音频路线对比","title_en":"Game-audio route comparison","description":"以下为虚构教学候选，演示硬门与评分；不代表真实引擎或工具的当前能力。","description_en":"These fictional teaching candidates demonstrate hard gates and scoring; they do not describe a real engine or tool's current capabilities.","candidates":[{"id":"prerendered","name":"预渲染循环","name_en":"Pre-rendered loops","description":"稳定、可测试，但运行时变化较少。","description_en":"Stable and testable, with limited runtime variation.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"generated-layers","name":"生成分层","name_en":"Generated layers","description":"变化丰富，但接缝与资源占用需严格验收。","description_en":"Rich variation, but seams and resource use need strict testing.","gates":{"delivery":"yes","control":"unknown","files":"yes","rights":"unknown","cost":"unknown","privacy":"unknown"}},{"id":"realtime","name":"实时生成","name_en":"Real-time generation","description":"交互性强，但延迟、网络与模型更新风险高。","description_en":"Highly interactive, with latency, network and model-update risk.","gates":{"delivery":"unknown","control":"unknown","files":"unknown","rights":"unknown","cost":"unknown","privacy":"unknown"}}]}
```

Layer design and candidate generation are covered by [interactive layers](../../interactive-layers/) and [adaptive music](../../adaptive-music-with-ai/).
## Step 3: accept loops and layers

Check seams at the start, middle, arbitrary bars and long repeats. Hear transients, reverb tails, noise, phase and tempo drift; use waveform and ears together. Solo layers, combine pairs and then hear everything, confirming every permitted combination works.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"循环网格练习","label_en":"Loop-grid exercise","hint":"浏览器合成节奏，只用于练习循环点与分层事件；它不是游戏音频成品。","hint_en":"A browser-synthesized grid for practising loop points and layered events; it is not game audio."}
```

Record BPM, key, bars, sample rate, bit depth, channels, loop points, loudness and hash for every file. Playable does not mean seamless; see [game loops](../../work-game-loop/).

The seam checklist is in the [game loop seam audit](../../game-loop-seam-audit/); format and loop-point conventions are in the [game loop format reference](../../reference-game-loop-formats/).
## Step 4: integrate middleware and state changes

Import assets into the real engine or middleware and configure events, states, parameters, priorities, interruption and fallback. Do not stop at the DAW demo; verify runtime switches land on the designed bar or transition.

Test normal play, rapid repeated switches, pause/resume, load game, death, victory, settings changes and audio-device removal. Log wait time, lost audio, duplicate triggers and final state for every switch.

Engine import and parameter setup are covered by [AI in game middleware](../../tool-ai-game-middleware/).
## Step 5: runtime performance and failure acceptance

On target hardware, test long runs, memory, CPU/GPU, load time, concurrent voices and disconnection. A generation service cannot be the only runtime dependency; pre-rendered assets must continue when the network fails.

Prepare silence, a backup track or human takeover for timeout, missing files, model updates and bad outputs. Failover must be repeatable, not improvised on site. Predictable plain sound usually serves an operational system better than unpredictable surprise.

Budget fields and passing lines are in the [game audio runtime budget](../../game-audio-runtime-budget/).
## Step 6: mix, deliver and clear rights

Set relative layer levels before bus processing, dynamics and space. Check headphones, TV, phone and mono; excessive width must not disappear when folded. Confirm loudness against engine, platform and client specifications rather than one universal target.

```cost-calculator
{"title":"游戏音频项目成本估算","title_en":"Game-audio project cost estimate","description":"估算循环、分层、中间件集成和运行时测试；金额与积分分开。","description_en":"Estimate loops, layers, middleware integration and runtime testing. Cash and credits stay separate.","duration":4,"candidates":3,"reworkRate":35,"unitPrice":0.5,"creditsPerUnit":10,"subscription":20,"hardware":0,"maintenance":0,"months":1}
```

Deliver loops, layers, one-shots, middleware project, state machine, naming table, loop points, loudness, provenance and rights records. Check voices, samples and platform terms separately; if the client contract forbids generation, do not use it anywhere in the route.

See the [game audio handoff sheet](../../game-audio-handoff-sheet/) for the delivery list and [delivering to the engine](../../delivering-to-engine/) for engine-side points.
## Capstone: a runnable interactive-music prototype

Build three gameplay states with at least one loop each, add one switchable layer and a one-shot, implement exploration→combat→victory in an engine or middleware, and prepare offline and timeout fallbacks.

Pass when loops repeat without clicks, layers share tempo and key, state changes are predictable, target hardware remains stable, fallback assets exist and every file traces into the build. Then AI becomes an exploration tool in game-audio production rather than a runtime gamble.
:::
