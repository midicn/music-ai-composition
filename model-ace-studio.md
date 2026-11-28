---
id: "model-ace-studio"
site: "ai"
cat: "I"
title: "ACE Studio（合成演唱）"
title_en: "ACE Studio"
summary: "把歌词和旋律唱出来，音高曲线可以手绘。"
summary_en: "Lyrics and a melody become singing, with pitch curves you can draw."
level: "core"
tags: ["模型档案", "歌声合成", "人声", "插件"]
tags_en: ["model profile", "singing synthesis", "vocals", "plugin"]
alias: ["ACE Studio", "ACE 虚拟歌手", "合成演唱"]
order: 7
model_vendor: "ACE Studio"
model_form: "独立应用及 ACE Bridge 桥接插件"
model_form_en: "Standalone application with ACE Bridge plug-in"
model_input: ["歌词", "MIDI旋律（本条声乐流程）"]
model_input_en: ["Lyrics", "MIDI melody for the vocal workflow covered here"]
model_output: ["合成歌声", "音频导出或桥接回传"]
model_output_en: ["Synthesized vocals", "Audio export or Bridge streaming"]
model_licence: "按具体声音、输入材料和当前条款核对使用范围"
model_licence_en: "Check permitted use for the specific voice, input material and current terms"
model_verified: "2026-11-02"
links: ["[[instrument:voice]]", "[[glossary:vibrato]]", "[[glossary:timbre]]"]
instances:
  - mutopia-000038 | Херувимская Пѣснь 是 178 秒的浪漫时期声乐曲，长音与乐句多，适合对照逐字音高曲线与长音非直线的处理。
  - mutopia-000041 | Good King Wenceslas 是 32 秒短声乐旋律，歌词与音节对应清楚，适合核对逐字时值与辅音位置的手工对齐。
  - mutopia-000043 | Leoni 是 31.5 秒短圣歌曲调，音域窄、句子规整，适合测试多套声库叠合声时的音高与表情一致性。
sources:
  - https://docs.acestudio.ai/
  - https://docs.acestudio.ai/daw-integration/ace-bridge-2.md
updated: "2026-11-28"
---

::: zh
本条重点是 ACE Studio 的歌声合成流程：用 MIDI 旋律和歌词生成并编辑演唱。逐字音高、时值与发音的修改，适合需要明确控制旋律和歌词的项目。当前产品也提供 AI 乐器和其他工具，不能把本条的声乐范围当成整个产品的能力边界。

## 它接什么活

适合人声必须逐字可控的工作：中文歌的咬字、需要手绘音高曲线的长音、主唱加和声的叠录设计，以及要在 DAW 与独立应用之间来回传 MIDI 的流程。不合适的情况也要说清：只要一段带伴奏的成品歌，或只需要模仿某个具体人声，这条流程不是最短路径。三条 C1 曲目只作流程对照，不是任何模型的输出，用它们检验逐字对齐方法是否稳定。

## 读者前提与学习目标

前提：你能准备带歌词的单声 MIDI，知道音高与力度编辑的基本操作，并能访问当前产品文档与账号。学完后你应能做到：区分歌词与旋律两类输入；逐字检查音高、时值与辅音位置；手绘音高曲线让长音不呈直线；核对具体声音、输入材料与当前条款，而不是只看软件名称。

## 喂什么，拿什么

声乐流程以歌词和旋律音符为主要输入，导出前应检查音素、时值和表情。DAW 集成按当前 ACE Bridge 文档验证，不要把桥接插件等同于完整音源插件。可用声音、语言、乐器功能和输出格式应以当前产品文档及账号为准。本页把信息分三类：官方声明指当前文档与条款页写明的内容；编辑实测指在自己的宿主里实际跑通的步骤；编辑推断指基于流程经验的判断，遇到版本变化应重新核对。核验日为 2026-11-02，价格、可用声音与地区范围都可能变动。

## 图示：歌声三条路线

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 最好用的地方与具体案例

逐字对齐是核心优势：时值、音高、辅音位置都能手改，做中文歌的咬字比纯文本模型可控。音高曲线可手绘，颤音深度与延迟能按句调整，长音不至于一条直线。多套声库可以叠成合声。以 mutopia-000041 为例，先用 32 秒短曲核对每个音节的时值与辅音落点，再把其中一版叠上低八度和声；若某句长音发直，就手绘一段缓慢上扬的曲线再听。混用不同路线时，每一条路线都要分别记录授权，见[署名与披露](../attribution-and-disclosure/)。

| 对照素材 | 检查点 | 操作 |
|---|---|---|
| Херувимская Пѣснь，178 秒 | 长音是否发直 | 手绘音高曲线并逐句调整颤音 |
| Good King Wenceslas，32 秒 | 音节与辅音落点 | 逐字核对时值，必要时改音素 |
| Leoni，31.5 秒 | 叠合声是否齐 | 两套声库对齐音高与表情再合 |

## 会翻车的地方与排查

- 咬字含糊：检查音素与时值，逐字改辅音位置，不要靠整体提速掩盖。
- 长音一条直线：音高曲线没画，按句加入缓慢起伏与颤音延迟。
- 叠和声打架：两套声库的音高与表情没对齐，先单听再合。
- DAW 同步或导出失败：桥接插件不是完整音源，按当前 ACE Bridge 文档重查步骤。
- 声音或版本变化后交接断裂：保留干声、歌词、MIDI 与软件、声音版本记录。
- 以为订阅状态等于商用许可：能否商用取决于具体声音、输入材料与当前条款。

## 收费、授权与替代品

核对所选声音的使用条款、输入素材权限，以及当前计划允许的导出和后续使用。保存软件、声音版本和当时条款记录；价格、可用声音与地区范围以当前官方页面及账号为准，不写永久承诺。替代：要开源、可自建声库，换 DiffSinger；要整首歌连伴奏一起出，换 Suno。它适合人声必须逐字可控的活。

## 练习与验收标准

取一条带歌词的八小节旋律，按上面流程做一次生成与编辑，交付歌词与 MIDI、逐字核对表、音高曲线修改记录、三条 C1 对照素材的检查表和一份结论。验收标准是：歌词与旋律输入分别记录；每个音节的时值、音高与辅音位置有核对记录；长音有手绘曲线且听感不直；叠和声前各声库单听通过；声明、实测与推断三类信息分开写；核验日写明；能用当前条款说明具体声音能否商用。做到这些，逐字可控才真正落在交付物上。

```audiolab
{"type":"instrument","gm":"Synth Choir","synth":"vocal","phrase":["D4","F4","A4","G4","F4","E4","D4"],"label":"演唱旋律参照","label_en":"Vocal-melody reference","hint":"这段合成合唱不唱歌词，也未使用 ACE 声音；只听音高走向，不据此判断咬字或换气。","hint_en":"This synthetic choir sings no lyrics and uses no ACE voice; hear pitch direction without treating it as diction or breathing evidence."}
```
:::

::: en
This entry focuses on ACE Studio's vocal-synthesis workflow: generating and editing singing from MIDI melody and lyrics. Explicit pitch, timing and pronunciation edits suit projects requiring control over melody and words. The current product also includes AI instruments and other tools, so this vocal focus is not the boundary of the whole product.

## The jobs it takes

It suits work where every syllable must be controllable: diction in Chinese songs, long notes needing a drawn pitch curve, layered lead-and-backing harmony, and workflows moving MIDI between a DAW and a standalone app. The mismatches matter too: if you only need a finished song with backing, or want to imitate one specific person's voice, this workflow is not the shortest path. The three C1 tracks serve only as workflow comparisons and are not outputs of any model; use them to test whether your syllable-level method is stable.

## Prerequisites and learning goals

You need a single-line MIDI with lyrics, basic pitch and velocity editing, and access to current documentation and an account. By the end you should be able to distinguish lyrics from melody as two inputs; check pitch, timing and consonant placement syllable by syllable; draw pitch curves so long notes are not flat; and check the specific voice, input material and current terms rather than relying on the product name.

## What goes in, what comes out

The vocal workflow uses lyrics and melody notes, with phonemes, timing and expression checked before export. Verify DAW integration against current ACE Bridge documentation rather than equating a bridge with a complete instrument plug-in. Check current documentation and account access for voices, languages, instrument features and outputs. This page separates three kinds of information: official statements are what current documentation and terms pages say; editorial tests are steps actually run in a host; editorial inference is a judgement based on workflow experience and should be rechecked when versions change. The verification date is 2026-11-02; prices, available voices and regional availability may all change.

## Diagram: three voice-synthesis routes

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it shines: a worked case

Syllable-level alignment is the core advantage: timing, pitch and consonant placement are editable, making diction more controllable than with text-only models. Pitch curves are drawable, so vibrato depth and onset can differ per phrase and long notes need not be flat. Several voicebanks can be stacked into harmony. Take mutopia-000041: use the 32-second tune to check each syllable's timing and consonant landing, then stack a lower octave on one version. If a long note sounds flat, draw a slow upward curve and listen again. When routes are mixed, record rights for every route; see [attribution and disclosure](../attribution-and-disclosure/).

| Comparison track | Check point | Action |
|---|---|---|
| Херувимская Пѣснь, 178 seconds | Are long notes flat | Draw a pitch curve and adjust vibrato per phrase |
| Good King Wenceslas, 32 seconds | Syllable and consonant landing | Check timing syllable by syllable; edit phonemes if needed |
| Leoni, 31.5 seconds | Does layered harmony align | Align pitch and expression across voicebanks before combining |

## Failure cases and troubleshooting

- Diction is unclear: check phonemes and timing, edit consonant placement syllable by syllable, and do not hide the problem by speeding up.
- A long note is flat: no pitch curve was drawn; add slow movement and vibrato onset per phrase.
- Layered harmonies clash: the two voicebanks differ in pitch or expression; audition each alone before combining.
- DAW sync or export fails: a bridge is not a complete instrument; recheck the steps in current ACE Bridge documentation.
- Handoff breaks after a voice or software change: retain dry vocals, lyrics, MIDI and version records.
- Subscription status mistaken for commercial permission: use depends on the specific voice, input material and current terms.

## Cost, licence, alternatives

Check the selected voice's terms, input permissions and the current plan's export and subsequent-use conditions. Retain software and voice versions and the applicable terms; verify prices, available voices and regions on the current official pages and account, and make no permanent promises. Alternatives: DiffSinger for an open-source route with your own trained voicebank; Suno when you want a whole song with backing. This is the tool for work where every syllable of the vocal must be controllable.

## Exercise and acceptance criteria

Take an eight-bar melody with lyrics and run one generation-and-edit cycle. Submit the lyrics and MIDI, a syllable-by-syllable table, a pitch-curve edit record, a check table for the three C1 comparison tracks and a conclusion. Pass when lyrics and melody inputs are recorded separately; every syllable has timing, pitch and consonant checks; long notes have a drawn curve and do not sound flat; each voicebank passes a solo check before layering; official statements, editorial tests and editorial inference are separated; the verification date is stated; and current terms explain whether the specific voice can be used commercially. Then syllable-level control is actually present in the deliverable.

```audiolab
{"type":"instrument","gm":"Synth Choir","synth":"vocal","phrase":["D4","F4","A4","G4","F4","E4","D4"],"label":"Vocal-melody reference","label_en":"Vocal-melody reference","hint":"This synthetic choir sings no lyrics and uses no ACE voice; hear pitch direction without treating it as diction or breathing evidence.","hint_en":"This synthetic choir sings no lyrics and uses no ACE voice; hear pitch direction without treating it as diction or breathing evidence."}
```
:::
