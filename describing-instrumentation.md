---
id: "describing-instrumentation"
site: "ai"
cat: "B"
title: "描述配器"
title_en: "Describing Instrumentation"
summary: "说清谁在演奏、怎么演奏、占多大比重，比说丰富有用得多。"
summary_en: "Say who plays, how they play and how much space they take, which beats saying rich."
level: "core"
tags: ["配器", "提示", "织体", "描述"]
tags_en: ["instrumentation", "prompt", "texture", "description"]
alias: ["描述配器", "编制描述", "instrumentation"]
order: 3
links: ["[[glossary:timbre]]", "[[glossary:register]]", "[[instrument:violin]]"]
instances: []
sources:
  - https://kb.stability.ai/knowledge-base/stable-audio-3-prompt-guide
  - https://www.britannica.com/art/orchestration
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论把乐器角色与声音目标写入提示，需要对照具体生成器说明和配器方法；固定 MIDI 没有执行这些提示，不能证明模型遵守乐器分工。"
---

::: zh
「弦乐铺底，铜管加入，最后全奏」这种描述，人看得懂，模型不一定。它需要知道谁在演奏、在哪个音区、占多大比重、什么时候进出。本页把配器描述拆成可填写的三层织体表和可逐项验收的步骤。方括号是变量标记，不是跨模型通用语法；具体语法以所用工具的当前说明为准，核验日 2026-11-28。

## 问题：列乐器名单不等于写出织体

生成工具不会自动理解「丰富」「有层次」这类形容词。它更需要可执行的分工：哪件乐器负责主旋律，哪件提供和声支撑，哪件只做点缀或节奏。配器描述的核心不是列乐器名单，而是画出一张织体图，让每个声部都有角色、音区、力度与进出时间。

## 读者前提与学习目标

前提：你知道目标段落的用途与大致时长，并能看懂所用生成工具的提示说明。学完后你应能做到四件事：把形容词改写成三层织体；为每层写清乐器、音区、力度与进出；用相对说法控制比重；生成后按层逐项验收并补全缺失层。

## 三层织体模型

| 层 | 要写什么 | 示例写法 |
|---|---|---|
| 主奏声部 | 乐器、音区、力度、进入点 | 大提琴在低音区独奏，从第 1 小节进入 |
| 支撑声部 | 乐器、和声角色、密度 | 中音区弦乐长音铺底，力度弱 |
| 装饰或节奏层 | 乐器、节奏型、出现范围 | 钢琴在高音区单点，每两小节一次 |

比重用相对说法，如「弦乐为主，钢琴点缀」；音区用具体说法，「低音区的大提琴」比「低沉的弦乐」更可控。需要留白时明确写「前八小节只有钢琴」。官方提示指南属于官方声明，本页的三层写法属于编辑实测，哪一层次序更适合你的段落属于编辑推断。

## 可执行步骤：从骨架到细节

1. 先定用途与时长，写出一句话的音乐目标，不用形容词。
2. 定几件乐器：主奏一件、支撑一至二件、装饰一件，避免一次列十几件。
3. 为每层写乐器、音区、力度与进入退出时间，填进三层表。
4. 用相对说法写比重，例如「弦乐为主，钢琴点缀」。
5. 用「逐渐加入」描述层次推进，标明每次加入发生在第几小节。
6. 自己读一遍提示，看能否在脑中听到大概样子；读不通就改回短句。
7. 生成后对照三层表逐项检查，缺哪层补哪层，每轮只改一个变量。
8. 记录模型版本与提示文本，便于复现问题，见[模型卡怎么读](../model-cards/)。

## 图示：提示词的八项构成

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一段八小节铺底的提示对照

以下为虚拟教学项目，提示文本为示例，不代表任何模型会按字面执行。

| 项目 | 原始描述 | 改写后 | 验收点 |
|---|---|---|---|
| 主奏 | 有点悲伤的弦乐 | 大提琴低音区独奏，第 1 至 8 小节 | 主旋律可辨 |
| 支撑 | 弦乐铺底 | 中提琴与二提长音，弱力度，第 3 小节进入 | 不盖过主奏 |
| 装饰 | 加点钢琴 | 钢琴高音区单点，每两小节一次，第 5 小节起 | 密度不过量 |
| 比重 | 丰富一点 | 弦乐为主，钢琴点缀 | 三层可区分 |
| 留白 | 开头空一点 | 前两小节只有大提琴 | 开头无填充层 |

五行里有四处从形容词改成可执行描述，一处保留为相对比重说明。验收时逐行对照，缺哪层补哪层；声音目标与音色的关系另见[音色选择](../instrumental-timbres-ai/)。

## 失败案例与排查

- 只列十几件乐器：模型平均分配导致没有重点，减到三至四件。
- 用「丰富」「温暖」当指令：改成具体乐器、音区与力度。
- 音区写成「低沉」之类感觉词：换成具体乐器与音区名。
- 所有声部同时进入：写明第几小节进入，用「逐渐加入」。
- 提示里写满方括号当语法：确认所用工具说明，方括号只是变量标记。
- 一轮同时改乐器、音区与力度：每轮只改一个变量，保留旧版本。
- 生成后只听整体：按三层表逐项检查，记录缺失层与补写内容。

## 练习与验收标准

选一段八小节的虚拟铺底，写一张三层织体表与一条完整提示，再生成一次并逐项验收。验收标准是：主奏、支撑、装饰三层各有乐器、音区、力度与进入点；比重用相对说法；留白明确写出小节范围；没有「丰富」「温暖」这类空形容词；每轮只改一个变量；模型版本与提示文本已记录；验收结论逐行对照三层表；结尾说明具体语法以工具当前版本为准并写明核验日期。做到这些，你写的才是可执行的配器描述，而不是一份乐器名单。
:::

::: en
"Strings underneath, brass enters, full tutti at the end" is clear to a person but not necessarily to a model. It needs to know who plays, in which register, taking how much space, and entering when. This page turns instrumentation into a fillable three-layer table and a step-by-step acceptance procedure. Brackets mark variables, not universal model syntax; check the current guide for your tool, verification date 2026-11-28.

## The problem: an instrument list is not a texture

Generation tools do not automatically understand words like rich or layered. They need a workable division of labour: which instrument carries the tune, which supplies harmony, which only punctuates or keeps time. Describing instrumentation is not listing instruments but drawing a texture map in which every part has a role, register, dynamic and entry time.

## Prerequisites and learning goals

You need the intended use and approximate length of the passage, plus the prompt guide for your tool. By the end you should be able to rewrite adjectives as a three-layer texture; specify instrument, register, dynamic and entry for each layer; control weight with relative wording; and verify each layer after generation, filling in what is missing.

## The three-layer model

| Layer | What to write | Example wording |
|---|---|---|
| Lead part | Instrument, register, dynamic, entry | Solo cello in the low register, from bar 1 |
| Support part | Instrument, harmonic role, density | Mid-register strings holding long notes, soft |
| Decorative or rhythmic | Instrument, pattern, range | Piano high-register single notes, once every two bars |

Give weight relatively, as in "strings lead, piano punctuates". Be concrete about register: "cello in the low register" is more controllable than "dark strings". When space matters, say "piano alone for the first eight bars". Official prompt guides are official statements; the three-layer format here is an editorial test; which layering suits your passage is editorial inference.

## Executable steps: from skeleton to detail

1. Fix the use and duration, then write a one-sentence musical goal without adjectives.
2. Choose a few instruments: one lead, one or two support, one decorative; avoid a dozen at once.
3. For each layer, write instrument, register, dynamic and entry or exit, filling the three-layer table.
4. Express weight in relative terms, such as "strings lead, piano punctuates".
5. Describe layering with "enters gradually" and state which bar each addition occurs in.
6. Read the prompt back and see whether you can hear roughly what you meant; shorten anything that reads badly.
7. After generation, check against the three-layer table and fill missing layers, changing one variable per round.
8. Record model version and prompt text so problems can be reproduced; see [How to Read a Model Card](../model-cards/).

## Diagram: the eight parts of a prompt

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: an eight-bar underscore prompt

The following is a fictional teaching project; the prompt text is an example and no model is assumed to follow it literally.

| Item | Original wording | Rewritten | Acceptance point |
|---|---|---|---|
| Lead | Somewhat sad strings | Solo cello, low register, bars 1 to 8 | Lead line identifiable |
| Support | Strings underneath | Viola and second violins holding soft long notes, bar 3 | Does not cover the lead |
| Decorative | Add some piano | Piano high single notes every two bars, from bar 5 | Density stays low |
| Weight | Make it richer | Strings lead, piano punctuates | Three layers distinguishable |
| Space | Leave the start empty | Cello alone for the first two bars | No filler layer at the opening |

Four of five rows turn adjectives into executable descriptions; the fifth stays as relative weight. Verify row by row and fill missing layers; see [Instrumental Timbres with AI](../instrumental-timbres-ai/) for the relation between sound goals and timbre.

## Failure cases and troubleshooting

- A dozen instruments at once: the model spreads them evenly and loses focus; reduce to three or four.
- Rich or warm used as an instruction: replace with concrete instruments, registers and dynamics.
- Register written as a feeling word: switch to a named instrument and register.
- Every part entering together: state the entry bar and use "enters gradually".
- Brackets treated as universal syntax: check your tool's guide; brackets only mark variables here.
- Changing instrument, register and dynamic in one round: change one variable and keep the old version.
- Judging only by the overall sound: check against the three-layer table and log missing layers.

## Exercise and acceptance criteria

Take a fictional eight-bar underscore, write a three-layer table and one full prompt, then generate once and verify item by item. Pass when lead, support and decorative layers each specify instrument, register, dynamic and entry; weight uses relative wording; silence names its bar range; no empty adjectives remain; one variable changed per round; model version and prompt text are recorded; verification follows the three-layer table row by row; and the closing note states that syntax depends on the current tool version with a verification date. Then you have written executable instrumentation, not an instrument list.
:::
