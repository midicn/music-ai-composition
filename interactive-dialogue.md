---
id: "interactive-dialogue"
site: "ai"
cat: "F"
title: "互动对白与音乐"
title_en: "Interactive Dialogue and Music"
summary: "对白在说，音乐就得让；状态切换要落在设计好的接缝上。"
summary_en: "When dialogue speaks, music yields; state changes must land on seams you designed."
level: "core"
tags: ["互动对白", "ducking", "状态切换", "游戏音频"]
tags_en: ["interactive dialogue", "ducking", "state changes", "game audio"]
alias: ["对白优先", "动态混音", "dialogue ducking"]
order: 156
links: ["[[glossary:stems]]", "[[glossary:loudness-normalization]]", "[[glossary:cue]]"]
instances: []
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.ableton.com/en/manual/live-audio-effect-reference/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论对白触发与音乐让位，需要在实际事件、路由与侧链处理中检查响应；无对白轨的固定 MIDI 不能证明 ducking 或状态切换正确，因此用可核查的状态表、操作步骤与自绘图说明，不以曲目试听或合成音作证据。"
---

::: zh
玩家在听台词时，音乐只有一个任务：别挡路。人声的可懂区在一千到四千赫兹，音乐里最抓耳的也是这一段，两边一撞，词就糊了。本页不提供曲目试听，而是把 ducking 参数、状态表与接缝核对写成可复算的步骤；含合成对白的项目还要单独核对授权。

## 对白优先是硬规则

做法不是把音乐整体拧小，而是先把中频让出来，再决定整体降多少。对白优先意味着音乐可以难听一点，台词必须清楚。判断要落到可听得懂的字，而不是音乐自己是否好听；对白结束后也不要立刻把音乐推满，等一到两秒。

## 读者前提与学习目标

前提：你能把音乐与对白分成独立轨，能在引擎或 DAW 里设置侧链与状态事件，并能拿到干净的对白轨。学完后你应能做到四件事：按频段而非整体音量设计 ducking；写出状态与切换方式表；把切换点落在小节线或预留不断层；把失败归到触发、参数、接缝或授权中的一类。

## ducking 不是拧小

侧链压缩能让音乐在对白出现时自动退，但退多少、多快、多久回来，都要设。退得太少没用，退得太多像有人拧旋钮，回来太快会抽气。常见做法是退六到九分贝，启动几十毫秒，释放半秒到一秒，并且只对一个中频段做，保留低频和空气感。旁白、喊话、无线电语音要分开设，无线电本身带宽窄，音乐退得可以少一些。

## 状态表

电平与时间按项目调，职责和切换方式先定下来。

| 状态 | 音乐 | 对白 | 切换方式 |
|---|---|---|---|
| 探索 | 环境层加稀疏动机 | 无 | 淡入二到四秒 |
| 对话 | 只留低频与和声垫 | 主 | 三百到五百毫秒内退六到九分贝 |
| 战斗 | 节奏层加主题 | 喊话 | 小节线切，保留一层不断 |
| 过场 | 完整 cue | 优先 | 预渲染，按时间码走 |
| 菜单 | 循环，无打击 | 无 | 交叉淡化 |

## 图示：对白与音乐的核验清单

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

对白若由合成语音生成，上图的六项要逐条核验：用途、素材来源、声音同意、模型条款、署名披露与地域期限。任一未知进入待确认，任一否即阻断。授权清单不构成法律保证；平台许可不等于著作权，也不等于不侵权。

## 切换的接缝

状态切换最怕两件事：拍点对不上，尾巴拖进下一个状态。所有状态共享速度和调性，切换点落在小节线；做不到就预留一层不断的声音，把接缝盖住。对白开始前留半拍，让玩家有反应时间；对白结束后不要立刻把音乐推满，等一到两秒。过场用预渲染的 cue，按时间码走，不要交给实时系统即兴。

## 具体案例：一次对话状态的切换

一场一百二十秒的场景里，玩家在 0:45 触发一段十五秒对话。音乐从探索层切到对话层，退 8 dB，只压 1–4 kHz 中段，启动 30 ms、释放 700 ms。记录如下，数值为教学示例，实际按项目调。

| 时间点 | 事件 | 音乐动作 | 判定 |
|---|---|---|---|
| 0:44.5 | 对白前留半拍 | 提前 300 ms 开始退 | 通过 |
| 0:45.0 | 对白开始 | 中段退 8 dB，低频保留 | 通过 |
| 0:60.0 | 对白结束 | 不立刻推满，保持 1.5 秒 | 通过 |
| 0:61.5 | 恢复探索层 | 交叉淡化回原电平 | 通过 |

工具能力按三类记录：官方声明取自引擎与插件文档，编辑实测取自本机按本页步骤复现的响应，编辑推断仅作流程建议；版本、价格、许可与隐私条款按 2026-11-28 核对，不写永久承诺。交付规格可对照[交付清单](../delivery-manifest-template/)。

## 失败案例与排查

- 战斗时音乐忽大忽小：ducking 挂在对白总线上，被音效一起触发，改挂到纯对白总线。
- 词还是不清楚：只降了整体音量没让中频，改对 1–4 kHz 做频段 ducking。
- 回来时抽气：释放太短，延长到半秒到一秒。
- 状态切换拍点乱：切换点没落在小节线，共享速度并预留不断层。
- 生成音乐进引擎没有干净分轨：没法只留一层，应要求交付分层资产，见[质量清单](../quality-checklists/)。
- 合成对白授权不明：按六项清单核验，未确认前不交付；涉及多语版本见[本地化配音](../localization-and-dubbing/)。

## 练习与验收标准

设计一个含探索、对话、战斗三态的六十秒场景，写出状态表并设置 ducking，交付参数记录、切换点表与一次试听结论。验收标准是：状态表含职责与切换方式；ducking 写明分贝数、频段、启动与释放；切换点落在小节线或有不断层；对白前留半拍、结束后等一到两秒；合成对白按六项清单核验且无阻断项；失败能归到触发、参数、接缝或授权中的一类。做到这些，台词才真的清楚，而不是把音乐拧小了事。
:::

::: en
While a player listens to a line, the music has one job: stay out of the way. Speech is understood in roughly the one to four kilohertz region, which is also where music is most attention-grabbing, so the two collide and the words blur. This page offers no track audition. It turns ducking parameters, state tables and seam checks into reproducible steps; projects with synthetic dialogue also need a separate rights check.

## Dialogue comes first

The fix is not to turn the whole cue down but to clear the midrange first and then decide how much overall reduction is needed. Dialogue first means the music may sound worse; the line must stay clear. Judge it by intelligible words, not by how good the music sounds on its own, and do not push the music back to full the instant the line ends; wait a second or two.

## Prerequisites and learning goals

You need music and dialogue on separate tracks, a way to set sidechains and state events in an engine or DAW, and a clean dialogue track. By the end you should be able to design ducking by frequency band rather than overall level; write a table of states and transitions; land transitions on bar lines or keep a continuous layer; and classify a failure as a trigger, parameter, seam or rights problem.

## Ducking is not a volume knob

Sidechain compression can pull music down when dialogue appears, but depth, attack and release all need setting. Too little does nothing, too much sounds like someone turning a knob, and a fast release pumps. A common approach ducks six to nine decibels, attacks within tens of milliseconds and releases over half a second to a second, and touches only a midrange band so the low end and air survive. Narration, shouted lines and radio chatter need separate settings; radio is narrow-band, so the music can stay higher.

## States

Levels and timings follow the project; the job and the transition should be fixed first.

| State | Music | Dialogue | Transition |
|---|---|---|---|
| Exploration | Ambience plus sparse motif | None | Fade in over two to four seconds |
| Conversation | Low end and harmonic pad only | Primary | Duck six to nine decibels within three to five hundred milliseconds |
| Combat | Rhythmic layer plus theme | Shouts | Cut on a bar line, keep one layer running |
| Cinematic | Full cue | Primary | Prerendered, follows timecode |
| Menu | Loop without percussion | None | Crossfade |

## Diagram: dialogue and music checks

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

If the dialogue is synthetic, run all six checks above: purpose, source, voice consent, model terms, credit and territory. Any unknown waits; any no blocks release. The checklist is not legal advice; platform terms are not copyright ownership and not a guarantee of non-infringement.

## The seam

Two things break a state change: a mismatched beat and a tail that bleeds into the next state. Every state shares tempo and key, and the switch lands on a bar line; if that is impossible, keep one continuous layer running across the join. Leave half a beat before dialogue starts so the player can react, and do not push the music back to full the instant the line ends; wait a second or two. Use a prerendered cue for cinematics and follow timecode instead of letting a real-time system improvise.

## Worked case: a conversation-state transition

In a one-hundred-twenty-second scene the player triggers a fifteen-second line at 0:45. Music moves from the exploration layer to the conversation layer, ducks 8 dB, compresses only the 1–4 kHz band, attacks in 30 ms and releases in 700 ms. The log below is a teaching example; tune it to your project.

| Time | Event | Music action | Verdict |
|---|---|---|---|
| 0:44.5 | Half beat before dialogue | Ducking starts 300 ms early | Pass |
| 0:45.0 | Dialogue begins | Midrange down 8 dB, lows retained | Pass |
| 0:60.0 | Dialogue ends | Do not restore fully, hold 1.5 s | Pass |
| 0:61.5 | Back to exploration | Crossfade to original level | Pass |

Record tool capability in three categories: official statements come from engine and plug-in documentation, editorial tests come from reproducing the responses on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made. Check delivery specifications against the [delivery manifest](../delivery-manifest-template/).

## Failure cases and troubleshooting

- Music surges during combat: ducking is on the dialogue bus and triggered by effects too; route it to the dialogue-only bus.
- Words still unclear: only the overall level was lowered; duck the 1–4 kHz band instead.
- Pumping on the way back: release is too short; extend it to half a second or a second.
- Transitions fall off the beat: the switch is not on a bar line; share tempo and keep a continuous layer.
- Generated music has no clean stems in the engine: there is no way to keep one layer; require layered assets, see the [quality checklist](../quality-checklists/).
- Synthetic dialogue rights are unclear: run the six checks and hold delivery until resolved; for multi-language versions see [localization and dubbing](../localization-and-dubbing/).

## Exercise and acceptance criteria

Design a sixty-second scene with exploration, conversation and combat states, write the state table and set up ducking, then submit a parameter record, a transition-point table and a listening verdict. Pass when the state table gives each state's job and transition; ducking states decibels, band, attack and release; transitions land on bar lines or keep a continuous layer; half a beat precedes dialogue and one to two seconds follow it; synthetic dialogue passes the six checks with no blocker; and every failure is classified as a trigger, parameter, seam or rights problem. Then the line is genuinely clear, not just accompanied by quieter music.
:::
