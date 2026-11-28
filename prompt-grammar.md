---
id: "prompt-grammar"
site: "ai"
cat: "B"
title: "提示语法与结构标记"
title_en: "Prompt Grammar and Section Tags"
summary: "把提示当分句写：先定骨架，再下约束，最后排除。"
summary_en: "Treat a prompt as clauses, fixing the skeleton, then constraints, then exclusions, in that order."
level: "core"
tags: ["提示词", "语法", "段落标记", "约束"]
tags_en: ["prompting", "grammar", "section tags", "constraints"]
alias: ["提示语法", "结构标记", "prompt grammar"]
order: 129
links: ["[[glossary:tempo]]", "[[glossary:ternary-form]]", "[[glossary:texture]]"]
instances: []
sources:
  - https://help.suno.com/en/articles/3726721
  - https://help.udio.com/en/articles/10716221-create-a-song-with-your-own-lyrics
updated: "2026-11-28"
example_mode: "references"
example_basis: "提示语法与段落标记取决于平台实际支持的字段和编辑方式；播放一首歌不能证明关键词优先级，也不能保证另一服务按同样标记生成，故用可核查的平台字段说明与自绘结构图。"
---

::: zh
"温暖、复古、弦乐、慢、电影感、不要鼓"这样的提示，模型只能按词频猜重点。本页不提供曲目试听，因为播放一首歌无法证明关键词的优先级，也不能保证另一服务按同样标记生成；判断只取自平台实际支持的字段说明与下面这些可核查的步骤。

## 问题：逗号堆出来的不是语法

提示有结构：段落标记告诉它歌长什么样，控制词告诉它哪里必须准确，排除项告诉它别做什么。顺序错了，后面的词会覆盖前面的。语法的作用不是堆词，而是减少歧义，让每次修改都能归因到某一句。

## 读者前提与学习目标

前提：你已选好一个生成平台，并能查到它支持的字段与歌词格式。学完后你应能做到四件事：分清段落标记、控制词与排除项三类成分；按从骨架到修饰的顺序写提示；每轮只改一个约束并归因；标记失效时改用行序与重复副歌表达结构。

## 标记与控制词

| 成分 | 写法示例 | 放在哪 | 作用 | 常见误用 |
|---|---|---|---|---|
| 段落标记 | [Intro] [Verse] [Chorus] | 歌词行之间 | 划分结构与进入点 | 标记语言与歌词语言混用 |
| 速度 | 92 BPM | 开头 | 锁定律动 | 写在长描述末尾 |
| 调性 | D minor | 速度之后 | 限定和声色彩 | 与参考音频的调性冲突 |
| 编制 | 弦乐四重奏、无鼓 | 中段 | 定音色与密度 | 同义乐器堆叠 |
| 排除 | no drums, no vocals | 最后 | 去掉不想要的部分 | 与正面词互相矛盾 |
| 长度 | 30 seconds | 结构之前 | 控制裁剪 | 与段落数不匹配 |

标记语言与歌词语言要一致，否则模型可能把标记当歌词唱出来；同一个乐器不要堆叠同义词，否则密度失控。

## 可执行步骤：约束的先后

1. 定体裁与编制，作为提示的骨架。
2. 写速度与调性，锁定律动与和声色彩。
3. 写段落与长度，使段落数与时长匹配。
4. 写情绪与排除项，放在最后；不要把"不要电子鼓"放在"电子鼓"前面。
5. 每轮只改一个约束，保留修改前后的提示与输出，才知道哪一句有效。
6. 平台不认方括号时，改用普通行或空行分段，让结构可读而非成为噪声。

## 图示：提示词结构

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

方括号只是给人看的变量边界，不是所有模型都识别。识别不了就换成普通行或空行分段；歌词与标记分行写，模型更容易把结构当成结构。

## 具体案例：可复用的骨架

下面是一段带变量槽的骨架，只用于说明结构，不代表跨模型通用语法。[Style] 90 BPM, A minor, [ensemble], [mood]. [Intro] 4 bars. [Verse] ... [Chorus] ... No [unwanted].

| 槽位 | 本次填值 | 下次只改一处 |
|---|---|---|
| [Style] | 温暖复古电影感 | 保持不动 |
| [ensemble] | 弦乐四重奏 | 改为木管三重奏 |
| [mood] | 克制、略带忧伤 | 保持不动 |
| [unwanted] | drums, vocals | 保持不动 |

第一版只改 [ensemble]，确认编制是否生效；第二版再改 [mood]。两版并排比较，结构差异才能归因到一个变量。

## 失败案例与排查：语法失效的时候

- 模型不认标记：删掉一半修饰，只留速度、编制、段落三样，再逐项加回。
- 标记与歌词语言不同：统一语言，或改用歌词里真实出现的段落词。
- 约束互相打架：检查排除项是否与正面词矛盾，删掉冲突的一方。
- 提示超过有效长度：缩短描述，把可省的情绪词移出。
- 换了模型仍不认标记：改用行序与重复副歌表达结构，别在符号上较劲。
- 每轮改多处无法归因：回到每轮只改一个约束，保留修改前后记录。

## 练习与验收标准

用上面的骨架写两条提示：基准版与只改一个变量版，各生成一次并记录输出，再按结构、歌词、音质与可编辑性四项比较。验收标准是：提示按体裁、速度调性、段落长度、情绪排除的顺序排布；段落标记与歌词分行；每轮只改一处且留有前后记录；方括号按平台支持情况使用；四项验收各有结论；失效时能按排查清单逐条定位。做到这些，语法才是减少歧义的工具，而不是越长越准的咒语。
:::

::: en
A prompt like "warm, vintage, strings, slow, cinematic, no drums" leaves the model guessing by word frequency. This page offers no track audition, because playing a song cannot prove keyword priority or that another service follows the same tags; the judgement rests on documented platform fields and the checkable steps below.

## The problem: commas are not grammar

Prompts have structure: section tags say what shape the song takes, control words say what must be exact, exclusions say what to leave out. Put them in the wrong order and later words overwrite earlier ones. Grammar is not about piling up words but about reducing ambiguity so every edit can be attributed to one clause.

## Prerequisites and learning goals

You have picked a generation platform and can look up the fields and lyric format it supports. By the end you should be able to distinguish section tags, control words and exclusions; order a prompt from skeleton to trim; change one constraint per round and attribute the result; and, when tags fail, express form through line order and repeated choruses.

## Tags and control words

| Element | Example | Placement | Job | Common misuse |
|---|---|---|---|---|
| Section tag | [Intro] [Verse] [Chorus] | Between lyric lines | Marks form and entry points | Tag language differs from lyric language |
| Tempo | 92 BPM | Opening | Locks the pulse | Buried at the end of a long description |
| Key | D minor | After tempo | Narrows harmonic colour | Conflicts with the reference key |
| Ensemble | String quartet, no drums | Middle | Sets timbre and density | Stacking synonyms for one instrument |
| Exclusion | no drums, no vocals | Last | Removes unwanted elements | Contradicts a positive term |
| Length | 30 seconds | Before form | Controls trimming | Does not match the section count |

Keep tag language consistent with lyric language or the model may sing the tags; do not stack synonyms for one instrument or density runs away.

## Executable steps: the order of constraints

1. Fix genre and ensemble as the skeleton.
2. Add tempo and key to lock the pulse and harmonic colour.
3. Add sections and length, matching section count to duration.
4. Add mood and exclusions last; never put "no electronic drums" before "electronic drums."
5. Change one constraint per round and keep prompts and outputs before and after, so you know which line did the work.
6. If the platform ignores brackets, use plain lines or blank-line paragraphs so structure reads as structure rather than noise.

## Diagram: prompt anatomy

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Brackets are human-facing variable boundaries, not a syntax every model understands. If they are ignored, use plain lines or blank-line paragraphs; keep lyrics and tags on separate lines so structure reads as structure.

## Worked case: a reusable skeleton

Here is a skeleton with variable slots, shown only to illustrate structure and not as universal syntax: [Style] 90 BPM, A minor, [ensemble], [mood]. [Intro] 4 bars. [Verse] ... [Chorus] ... No [unwanted].

| Slot | This take | Change one next time |
|---|---|---|
| [Style] | warm vintage cinematic | Keep unchanged |
| [ensemble] | string quartet | Change to woodwind trio |
| [mood] | restrained, slightly sad | Keep unchanged |
| [unwanted] | drums, vocals | Keep unchanged |

Version one changes only [ensemble] to test whether instrumentation takes effect; version two changes [mood]. Comparing the two side by side attributes the structural difference to one variable.

## Failure cases and troubleshooting: when grammar fails

- Tags unrecognised: cut half the modifiers, keep tempo, ensemble and sections, then add items back one at a time.
- Tag and lyric languages differ: unify the language or use section words that actually appear in the lyrics.
- Constraints contradict: check exclusions against positive terms and delete the conflicting side.
- Prompt exceeds effective length: shorten the description and move optional mood words out.
- A new model still ignores tags: express form through line order and repeated choruses instead of fighting the notation.
- Several changes per round prevent attribution: return to one constraint per round and keep before-and-after records.

## Exercise and acceptance criteria

Write two prompts from the skeleton above, a baseline and one with a single variable changed, generate once each and record the outputs, then compare on structure, lyrics, audio quality and editability. Pass when the prompt is ordered genre, tempo and key, sections and length, mood and exclusions; tags and lyrics are on separate lines; one change per round is recorded before and after; brackets are used according to platform support; all four checks have conclusions; and failures can be located through the troubleshooting list. Then grammar is a tool for reducing ambiguity, not a spell that improves with length.
:::
