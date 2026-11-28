---
id: "adaptive-music-with-ai"
site: "ai"
cat: "F"
title: "自适应音乐"
title_en: "Adaptive Music with AI"
summary: "分层与重排的前提是共享速度、调性和小节边界"
summary_en: "Layering and resequencing only work when tempo, key and bar lines are shared"
level: "core"
tags: ["自适应音乐", "分层", "重排", "过渡"]
tags_en: ["adaptive music", "layering", "resequencing", "transitions"]
alias: ["自适应配乐", "动态音乐", "adaptive music"]
order: 3
links: ["[[glossary:stems]]", "[[glossary:tempo]]"]
instances:
  - oga-000000 | 结构规整、循环边界清晰，可用来对照各层是否在同一小节网格上进入。
  - oga-000001 | 密度变化明显，适合检查同一骨架下只改密度与音区时会不会串调。
  - oga-000002 | 结尾留有余量，用来测试横向重排的切换点是否落在乐句末而非半拍上。
sources:
  - https://www.audiokinetic.com/
  - https://www.fmod.com/
updated: "2026-11-28"
---

::: zh
自适应音乐要同时回答两个问题：这一刻听哪几层，下一段从哪里接进来。用 AI 直接生成四条"同一首曲子的不同强度版本"，往往速度差两拍、调差半音、和声进行也不一样，引擎一交叉淡化就露馅。本页把约束拆成可执行的骨架与检查步骤，三条 C1 曲目只作流程对照，不是模型输出。

## 问题：四条"同一首曲子"对不上

生成模型按自己的和声逻辑走，不会自动满足共享速度、调性与小节边界。四条分别生成的强度版本，单听每条都成立，叠在一起就成了四首歌。错不在音质，在于生成前没有先定骨架。中间件的行为以官方文档为准，核验日 2026-11-28；关于哪类错位最常听到的判断来自编辑实测与推断。

## 读者前提与学习目标

前提：你能导出带 BPM 标记的分轨或 MIDI，并能在音频中间件或 DAW 里做小节级切换。学完应做到：先搭骨架再生成；把纵向分层与横向重排分开设计；用三条参考曲目做流程对照；在交叉淡化失败时定位到骨架、切换点或层间相位中的一类。

## 原理：纵向分层与横向重排

纵向分层靠共享速度、调性与和声网格，各层只改变密度和音区。横向重排靠小节边界，切换点必须落在乐句结束或强拍上，最好提前半小节准备。层数越多，共享骨架越要简单，否则每加一层都要重新对齐。把这两件事分开，出错时才知道改哪一处。

## 可执行步骤

1. 先做四到八小节的和声与节奏骨架，定死调、速度、每小节和弦。
2. 以骨架为条件生成各层，或干脆用同一段 MIDI 换配器。
3. 每层导出时写清 BPM 与起始小节，文件名带版本号。
4. 在引擎里把重排量化到小节，淡入淡出不超过半拍。
5. 转场单独做两小节，不指望淡入淡出解决全部问题。
6. 所有层同时打开，再逐层关掉，听有没有相位或调性冲突。
7. 每次生成前复核骨架未被改动，改动就重跑前面步骤。

## 耳朵要抓的点

合成节奏只用于数拍，不是模型输出，也不是处理前后对比。真实检查要在导出音频与中间件里做：先听层间相位，再听切换点是否落在乐句末尾。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":100,"label":"合成节奏示意","label_en":"Synthesized rhythm","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## 图示：先定位任务再选工具

自适应音乐属于"生成之后还要在引擎里运行"的任务。先确认任务落在需求、生成、分离编辑、混音交付四段的哪一段，再比较工具；权利核验贯穿全程。

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：三条 C1 曲目做流程对照

下面三条是 C1 参考曲目，用来对照流程是否成立，不是 AI 模型输出。拿 oga-000000 的规整边界检查各层是否同一网格进入；拿 oga-000001 的密度变化检查只改密度与音区会不会串调；拿 oga-000002 的余量结尾测试切换点是否落在乐句末。

| 曲目 | 对照用途 | 要看的结果 | 不通过时的动作 |
|---|---|---|---|
| oga-000000 | 层进入是否同网格 | 各层首拍对齐 | 回骨架重设起始小节 |
| oga-000001 | 密度与音区变化 | 调性不漂移 | 减少层间音区重叠 |
| oga-000002 | 切换点位置 | 落在乐句末 | 转场单独做两小节 |

## 失败案例与排查

- 交叉淡化时调性打架：回到骨架，确认各层调与和弦一致，别在淡化器上找答案。
- 层数一多就乱：简化共享骨架，每加一层重新对齐。
- 切换点卡在半拍：把重排量化到小节，提前半小节准备转场。
- 所有层同时打开出现相位抵消：检查是否由同一段素材改配器，必要时重录一层。
- 把合成节奏当成可用循环资产：它只用于数拍，真实资产必须在引擎里验收。
- 生成前骨架被改：锁定骨架版本，每次改动留一条记录。

## 练习与验收标准

做四小节骨架，生成三条强度层，按上面七步接进中间件，交付骨架说明、三层导出表与一张对照表。验收标准是：调、速度、每小节和弦写明；各层 BPM 与起始小节齐全；切换点量化到小节且淡入不超过半拍；转场单独成段；三层同时与逐层试听都无调性或相位冲突；三条 C1 曲目各有一条对照结论；合成节奏只作数拍用途。分层资产的处理见[交互分层](../interactive-layers/)，导出规格见[交付到引擎](../delivering-to-engine/)。做到这些，你交付的是能在引擎里跑的资产，而不是四条互不相干的曲子。
:::

::: en
Adaptive music has to answer two questions at once: which layers are heard now, and where the next section enters. Ask AI for four intensity versions of one piece and they usually disagree by two beats in tempo, a semitone in key and a different chord progression, and the crossfade exposes all of it. This page turns the constraints into a buildable skeleton and checkable steps. The three C1 tracks are for process comparison, not model output.

## The problem: four versions that do not line up

A generation model follows its own harmonic logic and does not automatically share tempo, key and bar lines. Four separately generated intensity versions each work alone, but stacked together they become four different songs. The fault is not audio quality; no skeleton was fixed before generation. Middleware behaviour follows official documentation verified on 2026-11-28; which mismatches are most audible is editorial testing and inference.

## Prerequisites and learning goals

You need exports with BPM-labelled stems or MIDI and a way to switch on bar lines in middleware or a DAW. By the end you should be able to build a skeleton before generating; design vertical layering and horizontal resequencing separately; use three reference tracks for process comparison; and classify a failed crossfade as a skeleton, switch-point or inter-layer phase problem.

## How it works: vertical layering and horizontal resequencing

Vertical layering depends on a shared tempo, key and harmonic grid, with each layer changing only density and register. Horizontal resequencing depends on bar lines, so switches land at the end of a phrase or on a strong beat, ideally prepared half a bar early. The more layers there are, the simpler the shared skeleton must be, or each addition needs realigning. Keep the two designs separate so a fault points to one place.

## Executable steps

1. Build a four to eight bar skeleton of harmony and rhythm, fixing key, tempo and the chord per bar.
2. Generate each layer against that skeleton, or reuse one MIDI part with different orchestration.
3. Label BPM and start bar on every export and put a version number in the filename.
4. Quantize resequencing to the bar in the engine and keep fades under half a beat.
5. Write transitions as their own two bars instead of expecting a fade to fix everything.
6. Open all layers together, then mute them one at a time, listening for phase or key clashes.
7. Check the skeleton is unchanged before each pass; if it changed, restart from step one.

## What the ear catches

The synthesized rhythm is only for counting beats, not model output or a processing comparison. Real checks happen in exported audio and middleware: first listen for inter-layer phase, then confirm the switch lands at the end of a phrase.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":100,"label":"Synthesized rhythm","label_en":"Synthesized rhythm","hint":"A browser-synthesized exercise, not model output or a processing comparison.","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## Diagram: locate the task before comparing tools

Adaptive music is a task that must keep running inside an engine. First determine which of the four stages, brief, generation, separation and editing, mixing and delivery, the task belongs to, then compare tools. Rights checks run through all of them.

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three C1 tracks for process comparison

These three C1 tracks are reference material for checking whether the process holds, not AI model output. Use the regular boundaries of oga-000000 to check that layers enter on one grid, the density changes of oga-000001 to check that density and register alone do not shift key, and the trailing room of oga-000002 to test whether a switch lands at a phrase end.

| Track | Comparison use | Result to look for | Action when it fails |
|---|---|---|---|
| oga-000000 | Layers enter on one grid | First beats aligned | Reset start bars from the skeleton |
| oga-000001 | Density and register change | Key stays put | Reduce overlap in register |
| oga-000002 | Switch-point position | Lands at phrase end | Write a separate two-bar transition |

## Failure cases and troubleshooting

- Key clashes during a crossfade: return to the skeleton and confirm key and chords match, rather than adjusting the fader.
- chaos as layers accumulate: simplify the shared skeleton and realign after each addition.
- A switch stuck on a half beat: quantize resequencing to the bar and prepare the transition half a bar early.
- Phase cancellation with all layers open: check whether they came from one re-orchestrated part, and re-record a layer if needed.
- A synthesized rhythm mistaken for a usable loop: it is only for counting beats; real assets must be accepted in the engine.
- The skeleton changed before generation: lock its version and log every change.

## Exercise and acceptance criteria

Build a four-bar skeleton, generate three intensity layers, wire them into middleware through the seven steps, and submit the skeleton note, a three-layer export table and a comparison sheet. Pass when key, tempo and per-bar chords are written down; BPM and start bar appear on every layer; switches are quantized to the bar with fades under half a beat; transitions stand on their own two bars; all-layers and one-at-a-time listening show no key or phase clash; each C1 track has a comparison conclusion; and the synthesized rhythm is used only for counting. See [interactive layers](../interactive-layers/) for layering work and [delivering to engine](../delivering-to-engine/) for export specifications. Then you are delivering an asset that runs in an engine, not four unrelated songs.
:::
