---
id: "ai-for-film-scoring"
site: "ai"
cat: "F"
title: "影视配乐"
title_en: "AI for Film Scoring"
summary: "AI 能出 temp 和短 cue，长片的结构与主题仍要人来写"
summary_en: "AI can draft temp scores and short cues; long arcs and themes still need a composer"
level: "core"
tags: ["影视配乐", "临时音轨", "主题发展", "导演沟通"]
tags_en: ["film scoring", "temp score", "thematic development", "director notes"]
alias: ["影视配乐", "电影配乐", "film scoring"]
order: 1
links: ["[[glossary:cue]]", "[[glossary:stems]]"]
instances:
  - atepp-000001 | 主题动机清楚，用来对照短 cue 生成后主题是否在各段保持一致。
  - atepp-000002 | 织体层次分明，适合检查配器草稿与导演给出的具体参数是否对应。
  - atepp-000003 | 段落对明显，用来练习把长段落拆成主题、织体、节奏三层。
sources:
  - https://www.aes.org/
  - https://www.soundonsound.com/
updated: "2026-11-28"
---

::: zh
导演丢来三段别的电影的音乐，说"要这种感觉"。真正要写的是四十分钟的片子，情绪要随剧情转向，主题要在结尾回来。让 AI 生成一段音乐很快，难的是段落之间的关系。本页把流程拆成可核查的时间线、参数表与验收步骤，三条 C1 曲目只作流程对照，不是模型输出。

## 问题：导演给的是感觉，要交的是四十分钟

生成模型擅长在给定描述下产出一段自洽的两三分钟音乐，配器合理、情绪明确、结尾能收。它不擅长三件事：跨场景的主题发展、按画面长度精确伸缩、以及和导演来回修改时保持一致。原因是每次生成都独立，模型没有贯穿全片的记忆，也记不住上一版被否掉的那条低音。模型能力属于官方声明，核验日 2026-11-28；哪些环节最容易返工是编辑实测与推断。

## 读者前提与学习目标

前提：你能把片子的入点、出点标在时间线上，并能导出分轨或 MIDI。学完应做到四件事：把工作拆成时间线、temp 与定稿三层；把导演的形容词翻译成配器、音区、密度、有无打击这些参数；判断哪些短 cue 可整段生成再修；在长段落上决定哪部分必须由人搭结构。

## 原理：生成是独立的，结构要人搭

每次生成都从提示重新开始，模型不持有全片上下文。主题之所以会变，是因为没有把主题本身当作固定输入；伸缩之所以失败，是因为没有先量出画面时长；来回修改之所以走样，是因为上一版被否定的细节从未被记录。把这三类信息写进项目文档，再把剩下的部分交给生成，才可控。

## 可执行步骤：把工作拆开

1. 在时间线上标出每场的入点、出点与大致长度，再决定哪段交给生成。
2. 前期用 AI 做 temp score，一场戏生成三到五个方向，只用来对齐语言。
3. 这些 temp 文件不进最终版，单独放在临时目录并写明版本。
4. 定稿阶段把配乐拆成主题、织体、节奏三层，主题自己写或自己改。
5. AI 只负责铺底、变奏草稿与过渡段，十秒到一分钟的短 cue 可整段生成再修。
6. 把导演参考翻译成具体参数，配器、音区、密度、有无打击，逐条写进提示。
7. 每次导演反馈记成一条修订项，注明否掉的是哪一小节，避免下一版重犯。

## 耳朵要抓的点

合成音色与短句只用于练习听辨，不是模型输出，也不是处理前后对比。真实判断要在成片里做：听固定音型能否撑住整场，听四音动机是否被压缩和扩展，听长段落的情绪是否能维持十分钟以上。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","A4","G4","E4","D4","C4"],"label":"音色与短句练习","label_en":"Timbre and phrase exercise","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## 图示：按投放规格定切点与响度

短 cue 的切点与响度必须按具体投放规格验收。先问对方要做什么，再决定导出什么；宣传片、正片、流媒体剪版各有自己的时间点与响度目标，不能用一套参数覆盖全部。

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：三条 C1 曲目做流程对照

下面三条是 C1 参考曲目，用来对照流程，不是 AI 模型输出。拿 atepp-000001 清楚的动机检查短 cue 生成后主题是否一致；拿 atepp-000002 分明的织体检查参数翻译是否到位；拿 atepp-000003 的段落对比练习三层拆分。

| 曲目 | 对照用途 | 要看的结果 | 不通过时的动作 |
|---|---|---|---|
| atepp-000001 | 主题是否跨段一致 | 动机在各段可辨认 | 把主题固定为输入素材 |
| atepp-000002 | 参数与配器是否对应 | 音区与密度符合简报 | 重写参数而非继续用形容词 |
| atepp-000003 | 三层拆分是否成立 | 主题、织体、节奏可分离 | 由人先搭主题再生成其余层 |

## 失败案例与排查

- temp 混进最终版：临时目录与定稿目录分开，交付前按清单核对。
- 导演的形容词来回猜：每句参考换成配器、音区、密度、打击四项具体参数。
- 短 cue 长段落都整段生成：十秒到一分钟可试，超过就由人先搭结构。
- 下一版又犯了被否的细节：把每次反馈记成修订项，标明小节位置。
- 主题在结尾没回来：把主题当固定输入单独保存，不靠重新生成碰运气。
- 用合成短句当模型对比：它只用于听辨练习，真实结果要在成片与导出分轨里判断。

## 练习与验收标准

选一段两分钟的片场，按上面七步做出 temp、定稿拆分与一条短 cue，交付时间线、参数表、修订记录和一张对照表。验收标准是：每场入点出点与长度写明；temp 与定稿目录分离；导演参考已翻译成四项参数；主题由人写或人改；短 cue 长度在十秒到一分钟；每条反馈都有小节位置；三条 C1 曲目各有一条对照结论；合成短句只作听辨用途。流程拆分见[配乐时间表](../cue-sheet-template/)，分轨交付见[给客户交付](../work-deliver-client/)。做到这些，你交付的是有结构关系的配乐，而不是一段好听的孤曲。
:::

::: en
A director sends three cues from other films and says "that feeling". What has to be delivered is forty minutes of picture, with mood turning as the plot turns and the theme returning at the end. Generating one cue is quick; the relationship between cues is hard. This page breaks the workflow into a checkable timeline, a parameter sheet and acceptance steps. The three C1 tracks are for process comparison, not model output.

## The problem: a feeling in, forty minutes out

A generation model produces two or three self-consistent minutes from a description, with sensible orchestration, a clear mood and a closing ending. It is bad at three things: thematic development across scenes, stretching or compressing to picture length, and staying consistent through rounds of director notes. Each generation is independent; the model carries no memory of the whole film and cannot recall the bass line rejected two versions ago. Model capability is an official statement verified on 2026-11-28; which stages rework most is editorial testing and inference.

## Prerequisites and learning goals

You can mark in and out points on a timeline and export stems or MIDI. By the end you should be able to split work into timeline, temp and final layers; translate adjectives into instrumentation, register, density and whether there is percussion; judge which short cues can be generated whole and fixed; and decide which part of a long sequence a person must build.

## How it works: generation is independent, structure is human

Every generation restarts from a prompt and holds no whole-film context. A theme changes because it was never fixed as an input; stretching fails because picture length was never measured; revision drifts because the rejected detail was never recorded. Put those three kinds of information into the project file and hand the rest to generation.

## Executable steps: split the work

1. Mark each scene's in point, out point and rough length on the timeline before deciding which part goes to generation.
2. Use AI for temp scores early, generating three to five directions per scene only to align vocabulary.
3. Keep temp files out of the final version, in a separate folder with a version note.
4. At the final stage split the score into theme, texture and rhythm; write or rewrite the theme yourself.
5. Let AI supply beds, variation drafts and transitions; a short cue of ten seconds to a minute can be generated whole and fixed.
6. Translate the director's references into instrumentation, register, density and whether there is percussion, and write each into the prompt.
7. Log every director note as a revision item naming the bar that was rejected, so the next pass does not repeat it.

## What the ear catches

The synthesized timbre and phrase are for listening practice, not model output or a processing comparison. Real judgement happens in the picture: hear whether one ostinato holds a scene, whether a four-note cell is compressed and extended, and whether a long sequence sustains a mood past ten minutes.

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","A4","G4","E4","D4","C4"],"label":"Timbre and phrase exercise","label_en":"Timbre and phrase exercise","hint":"A browser-synthesized exercise, not model output or a processing comparison.","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## Diagram: edit points and loudness follow the placement spec

Short-cue edit points and loudness must be checked against the actual placement specification. Ask what the recipient will do before deciding what to export; a trailer, a feature and a streaming cutdown each have their own time points and loudness targets, and one setting cannot cover them all.

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three C1 tracks for process comparison

These three C1 tracks are reference material for the process, not AI model output. Use the clear motive of atepp-000001 to check theme consistency across short cues, the distinct texture of atepp-000002 to check parameter translation, and the section contrast of atepp-000003 to practise the three-layer split.

| Track | Comparison use | Result to look for | Action when it fails |
|---|---|---|---|
| atepp-000001 | Theme stays consistent | Motive recognisable in each section | Save the theme as a fixed input |
| atepp-000002 | Parameters match orchestration | Register and density match the brief | Rewrite parameters, not adjectives |
| atepp-000003 | Three-layer split holds | Theme, texture and rhythm separate | Build the theme by hand, generate the rest |

## Failure cases and troubleshooting

- Temp score slipped into the final: keep temp and final folders apart and check against a list before delivery.
- Guessing through adjectives: convert each reference into four concrete parameters, instrumentation, register, density and percussion.
- Whole-piece generation for long sequences: try it for ten seconds to a minute; beyond that, build a structure by hand first.
- A rejected detail returned: log each note as a revision item with its bar position.
- The theme never came back at the end: save the theme as a fixed input instead of hoping regeneration reproduces it.
- A synthesized phrase used as a model comparison: it is for listening practice only; judge real results in picture and exported stems.

## Exercise and acceptance criteria

Take a two-minute scene and produce a temp, a final split and one short cue through the seven steps. Submit a timeline, a parameter sheet, a revision log and a comparison sheet. Pass when in, out and length are written for every scene; temp and final folders are separate; each reference is translated into four parameters; the theme is written or revised by a person; the short cue runs ten seconds to a minute; each note has a bar position; each C1 track has a comparison conclusion; and the synthesized phrase is used only for listening practice. See the [cue sheet](../cue-sheet-template/) for the breakdown and [delivering to a client](../work-deliver-client/) for stems. Then you are delivering a score with structural relationships, not one pleasing isolated cue.
:::
