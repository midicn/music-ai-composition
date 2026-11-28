---
id: "arrangement-control"
site: "ai"
cat: "C"
title: "编曲控制"
title_en: "Controlling Arrangement"
summary: "密度靠分配音区与角色，不靠一层层往上加"
summary_en: "Density comes from assigning register and roles, not from stacking more layers on top."
level: "core"
tags: ["编曲", "密度", "音区", "段落对比"]
tags_en: ["arrangement", "density", "register", "section contrast"]
alias: ["编曲控制", "配器密度", "arrangement control"]
order: 8
links: ["[[glossary:texture]]", "[[glossary:register]]", "[[glossary:voicing]]"]
instances: ["groove-000006 | 138 BPM 的四四拍鼓组，可先建立节奏骨架，再练习声部增减；鼓组 MIDI 不包含配器音色", "groove-000007 | 65 BPM 的慢速摇滚鼓组，事件较少，适合观察留白与节奏层密度", "mutopia-000622 | 人声与钢琴符号素材 Sally in Our Alley，可对照主旋律、伴奏和分组关系；不是 AI 编曲输出"]
sources: ["https://www.orch-idea.org/intro/", "https://www.ableton.com/en/manual/editing-midi/"]
updated: "2026-11-28"
---

::: zh
## 先把“满”拆成可控制的变量

“再丰满一点”不是制作指令。AI 可能把它翻译成更多轨、更长和弦或更密节奏，于是每件乐器都正确，合奏却没有主角。编曲控制的起点不是音色库，而是一张分工表：这一段谁负责记忆点，谁支撑和声，谁提供运动，谁只在句尾出现。

密度至少有三个维度：同时工作的角色数量、每个角色的事件密度、这些事件占用的音区。八条轻敲装饰可以很空，四件齐奏长和弦也可以很满。先定角色与活动，再选音色；音量不能代替编曲。段落骨架见[段落结构控制](../structure-control/)。

## 声部角色：每段只设一个注意力中心

给每条可编辑声部写一句“工作说明”。主音负责可辨认的动机，和声层负责支撑与色彩，贝斯负责和声底部，鼓组负责推进，装饰负责回应或连接。角色不是终身头衔：钢琴在主歌是和声层，到桥段可以变成主角，但同一时刻不要默认它既铺满又领奏。

主角、支撑、装饰构成三层注意力。主角需要清楚起音和音区；支撑可以延音、重复或降低运动密度；装饰应避开主角的强拍和长音。角色相同的声部优先轮奏，而不是同时全力演奏。例如两把吉他分别占主歌与副歌的句尾，比全程叠加更容易听出回应。

## 音区与密度：先分车道，再选车

把音区写成相对位置，而不是死守一组 MIDI 数字。低音不撞旋律最低音，和声不堆满主唱所在区域，装饰不长期占据最高、最敏感的频段。移八度、删重复和弦音、换疏密 voicing，往往比新增音色更有效。

每层还要限定“怎么活动”：长音铺底、每小节一次的根音、句首和弦、句尾回应，或只在预副歌出现。写下活动频率后，密度才可检查。若三层都在每个八分音符运动，应先减少其中两层的运动，而不是只把推子拉低。音区冲突与遮蔽的后续处理见[平衡与遮蔽](../balance-and-masking-ai/)。

## 用图检查角色、音区与段落边界

```image
{"src":"assets/images/structure-control.svg","alt":"编曲控制示意把段落边界与声部角色、音区占用和密度变化叠在一起，要求每段写明进入、退出与留白，并在接缝处检查尾音和主角是否连续。","alt_en":"An arrangement-control diagram combines section boundaries with part roles, register lanes and density changes, requiring explicit entries, exits and rests while checking tails and focus at each seam.","caption":"自绘示意图：段落名只定位范围，真正的控制来自每段谁进入、谁退出、谁占哪个音区。","caption_en":"Original diagram: section names locate ranges; real control comes from who enters, who exits and which register each part occupies.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

读图时先沿时间轴找段界，再逐段圈出主角和音区重叠，最后看进出动作是否造成空洞或堵塞。图不规定每首歌都用相同编制；它把“丰满”变成可以在工程里逐项核对的对象。

## 段落进入、退出与留白都要写动作

不要只写“主歌、副歌、桥段”。每段至少记录长度、主角、声部增减、进入拍点、退出方式和一句留白。进入可以只动鼓或贝斯，退出可以撤掉铺底、齐停或保留尾音。

留白不是随便静音。句尾留气口、歌词前撤装饰、下一和弦前结束长音，都是编曲动作。动态先用编制、节奏细分、音区和力度写出，再用自动化落实；不要让压缩器提前拉平。桥段可停鼓而保留贝斯，也可只撤主奏、留下和声。紧张感来自持续节拍或长音，彻底断开则写齐停与再进入条件。

## 完整案例：把《晚班车站》从七层减到五层

这是一个原创教学案例，不是某首真实歌曲或模型输出。作品为 100 BPM、4/4、A 小调，六十四小节。原候选有主唱、主音合成器、电钢琴、木吉他、铺底、贝斯和鼓组七组，所有和弦声部长期落在 C4–C5，副歌只增加音量，结果手机外放发闷，第二主歌像重复播放。

| 段落 | 小节 | 主角与声部任务 | 进入、退出与留白 | 密度 |
|---|---|---|---|---|
| 前奏 | 1–4 | 主音两小节动机；电钢琴轻和声 | 主音先进，鼓第四小节第一拍进 | 2 层 |
| 主歌一 | 5–20 | 主唱；贝斯每小节根音，电钢琴句首回应 | 木吉他撤出；每四小节句尾留半拍 | 3 层 |
| 预副歌 | 21–28 | 主唱；铺底上行，吉他改八分分解 | 鼓保持，贝斯第八小节停在属和弦 | 4 层 |
| 副歌一 | 29–44 | 主唱与主音共同成立，但不同时占同音区 | 第一拍全进，木吉他退出；最后一拍齐停 | 5 层 |
| 主歌二 | 45–52 | 主唱；主音只在句尾回答 | 鼓与贝斯先恢复，第二乐句再进人声 | 3 层 |
| 桥段 | 53–60 | 电钢琴短暂成为主角 | 鼓与铺底撤出，末两小节只留贝斯脉冲 | 2 层 |
| 末副歌 | 61–76 | 主唱、主音；增加高音区和弦色彩，不加新长音层 | 直接强拍进，第七十六小节第一拍收束 | 5 层 |
| 尾奏 | 77–80 | 主音回收动机 | 其余声部逐层撤出，末小节留完整衰减 | 2 层至 0 |

具体重排分四步。先把电钢琴和声移到主唱下方，删去与旋律重复的音；木吉他从前奏、主歌和副歌退出，只在预副歌分解演奏。再把主音副歌旋律上移一个八度，高音区和弦只弹色彩音，避免整块和弦抬高。最后撤掉桥段鼓与铺底，用贝斯四拍脉冲接回末副歌；每个长音在下一歌词字头前结束，保留主音尾音而不压住下一次起音。

修完后五个位置抽查：主歌、预副歌、第一次副歌、桥段、末副歌。三位听者不看工程图，均能指出主唱是前四段中心，并听出桥段明显变疏；副歌辨识来自节奏 subdivision、音区和轮奏，不来自整体增响。记录显示副歌同时活动角色从七层降到五层，这只是该案例的结果，不是通用上限。

## 失败案例：七轨齐奏仍然没有层次

另一位制作人把同一候选每轨复制一遍，再让钢琴、吉他、铺底和合成器都从 C4 开始，每小节铺满八分音符。副歌加入更高八度后，手机只剩刺耳高频，耳机则像持续嗡鸣。继续加混响和总线压缩，只让尾音互相遮盖，段落之间反而更难分辨。

问题不在乐器数量，而在四处：四个声部抢同一角色；音区重叠；所有层以同一密度运动；进入退出只有电平变化。修复必须回到未处理候选，先 mute 复制的轨道，再删重复和弦音，恢复各层活动频率，最后重写桥段撤出和末副歌进入。若生成物只有立体声，不能假装已经获得独立声部；应索取分轨、使用可编辑 MIDI，或保留为整曲参考。

## 生成与筛选：先看结构，再被音色说服

先生成至少三条候选，固定目标速度、调性、段落长度和角色表。每条用相同播放音量，隐藏文件名随机试听。第一轮只标主角是否可追、段界是否可听、桥段是否真的变疏、留白是否存在；音色、混响和响度放到第二轮。

通过初筛后，打开钢琴卷帘或 MIDI 事件视图，逐段数活动角色与每小节事件，检查是否有隐藏层、重叠长音和错误八度。再选一条只改一个变量，例如“桥段撤鼓”或“副歌吉他改轮奏”，生成三条对照。不要同时换速度、音色和编制，否则无法判断哪项有效。筛选流程见[评估生成结果](../evaluating-generations/)。

```prompt-builder
{"title":"编曲控制提示构建器","title_en":"Arrangement-control prompt builder","description":"填写段落、主角、音区和进出动作，组合一条可复制的编曲提示；生成后仍须逐段验收。","description_en":"Specify sections, focus, registers, entries and exits to assemble a copyable arrangement prompt; verify every section after generation."}
```

提示里要同时写正向任务和排除项：低音只走根音、铺底用长音、装饰停在句尾；不要所有和弦声部密集中音区，不要鼓与贝斯在每个细分拍同时击打。没有专用排除字段时，把“不要什么”改写为正面演奏方式。不同模型支持的字段不同，提示不是控制保证。

## DAW 重排：把候选变成能继续修改的工程

先保存只读候选，确认拿到的是 MIDI、独立声部还是音频分离结果。把共同时间零点、速度、拍号和调性对齐，再按角色命名轨：LEAD、HARM、BASS、DRUM、FX。音频分离可能带残留，单轨修改后必须回听总和；不能把分离轨当成原始独立录音。

重排顺序是：标段界 → 静音判断角色 → 删重复层 → 移音区或八度 → 改事件密度与音长 → 写进入退出 → 做电平自动化。用复制、mute 和删除解决编曲，用少量力度或控制器塑造演奏，不要先靠 EQ 救场。每轮另存版本，记下小节、动作和回退点。导入与回读细节见[DAW 导入检查单](../daw-import-checklist/)与[MIDI 后期编辑](../midi-post-editing/)。

## 验收：用耳朵、时间轴和回退版本共同通过

先做盲听：另一个人不知道提示，能否指出每段主角、两次明显疏密变化和一次完整留白。再做工程检查：每个活动角色有归属，主要长音不越过下一段歌词或和弦，进入退出没有双起音、断尾或突然变干的尾音。最后在耳机、手机外放和单声道各听一遍，确认关键声部没有消失。

通过标准写成五项：每段一个明确中心；至少两次可听密度变化；所有段界有进入或退出动作；至少一处设计留白；删掉任一层后，剩下声部仍能说明角色分工。失败记录用“小节—症状—动作—结果”，不用“更高级”。交付原候选、三份对照、编曲表、DAW 工程和变更日志，才算完成控制。

## 练习：交付一份编曲控制包

选八至十六小节有权使用的多轨或 MIDI。A 保留原稿；B 只删重复层并移音区；C 只改节奏密度与音长；D 再写桥段撤出和回归进入。每版匹配响度、随机顺序，至少三人独立标主角、密度和留白，并记录一个副作用。

交付角色表、音区图、段落进出表、A–D 四版工程、四条同长度渲染和一张带小节的评分表。通过标准是另外一人能按表重做修改，B–D 的差异可以归因，桥段不靠增响取胜，所有尾音完整。下面的固定节奏用前四拍稀疏、后四拍细分，只练密度变化；它不是模型输出，也不包含真实配器音色。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q h q e e q q","bpm":100,"label":"编曲密度节奏练习","label_en":"Arrangement-density rhythm exercise","hint":"浏览器合成八拍，用前四拍稀疏、后四拍细分练习密度变化；不是模型输出或配器示范。","hint_en":"Eight browser-synthesized beats contrast a sparse first bar with subdivision in the second; not model output or orchestration audio."}
```
:::

::: en
## Break “full” into controllable variables

“Make it fuller” is not a production instruction. AI may translate it into more tracks, longer chords or busier rhythm, so every part is correct but the ensemble has no focus. Arrangement control starts with a division-of-labour sheet: who carries the memorable line, who supports the harmony, who supplies motion, and who appears only at phrase ends.

Density has at least three dimensions: the number of active roles, the event density within each role, and the registers those events occupy. Eight light ornaments can feel spacious; four long chords in unison can feel crowded. Define roles and activity before timbre; level cannot replace arrangement. Use [song structure control](../structure-control/) to establish the section skeleton.

## Part roles: one centre of attention per section

Give every editable part a job description. The lead carries a recognisable motive, harmony supplies support and colour, bass anchors the harmonic bottom, drums propel, and decoration answers or connects. Roles are not permanent titles: piano may support a verse and lead a bridge, but it should not automatically fill both jobs at once.

Focus, support and decoration create three levels of attention. The focus needs a clear attack and register; support may sustain, repeat or move less often; decoration should avoid the focus on strong beats and long notes. When two parts share a job, alternate them instead of letting both play at full intensity. Two guitars answering at different phrase ends communicate more than both playing continuously.

## Register and density: choose lanes before vehicles

Describe register as relative placement, not a rigid set of MIDI numbers. Keep bass below the melody, harmony out of the vocal’s occupied range, and decoration out of the most sensitive high register for long periods. Moving by an octave, deleting duplicate chord tones or choosing a sparser voicing often works better than adding another timbre.

Also specify how each layer behaves: sustained pad, one root per bar, chord at the phrase opening, response at its end, or pre-chorus only. Once activity is written down, density becomes inspectable. If three layers all move in eighth notes, reduce two layers’ motion before merely lowering their faders. See [balance and masking](../balance-and-masking-ai/) for conflicts that remain after arranging.

## Use the diagram to inspect roles, registers and boundaries

```image
{"src":"assets/images/structure-control.svg","alt":"编曲控制示意把段落边界与声部角色、音区占用和密度变化叠在一起，要求每段写明进入、退出与留白，并在接缝处检查尾音和主角是否连续。","alt_en":"An arrangement-control diagram combines section boundaries with part roles, register lanes and density changes, requiring explicit entries, exits and rests while checking tails and focus at each seam.","caption":"自绘示意图：段落名只定位范围，真正的控制来自每段谁进入、谁退出、谁占哪个音区。","caption_en":"Original diagram: section names locate ranges; real control comes from who enters, who exits and which register each part occupies.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Follow the timeline to find boundaries, circle the focus and register collisions in each section, then ask whether entries and exits create a hole or a blockage. The diagram does not prescribe the same orchestration for every song. It turns “fullness” into objects that can be checked inside a session.

## Write entries, exits and rests as actions

Do not stop at “verse, chorus, bridge”. Record length, focus, part changes, entry beat, exit method and one deliberate rest for every section. Entry may begin with drums or bass alone; exit may remove the pad, stop together or retain a tail.

A rest is not arbitrary silence. A breath at a phrase end, decoration removed before a lyric, or a long chord finished before the next harmony are arranging decisions. Shape dynamics first through orchestration, subdivision, register and performance, then realise them with automation; do not let compression flatten sections in advance. A bridge may pause drums while bass continues, or remove only the lead and retain harmony. Sustained pulse or tone creates tension; a complete break needs a full stop and re-entry condition.

## Complete case: reduce After the Last Bus from seven layers to five

This is an original teaching case, not an existing song or model output. It runs at 100 BPM in 4/4 in A minor for sixty-four bars. The candidate contains vocal, lead synth, electric piano, acoustic guitar, pad, bass and drums. Every chord part stays around C4–C5, and the chorus only gets louder. The result is dull on a phone, while verse two feels like a repeat.

| Section | Bars | Focus and part jobs | Entry, exit and rest | Density |
|---|---|---|---|---|
| Intro | 1–4 | Two-bar lead motive; light piano harmony | Lead first; drums enter on beat one of bar 4 | 2 layers |
| Verse 1 | 5–20 | Vocal; one bass root per bar, piano answers at phrase starts | Guitar out; half-beat breath every four bars | 3 layers |
| Pre-Chorus | 21–28 | Vocal; rising pad, guitar changes to eighth-note picking | Drums continue; bass stops on dominant in bar 8 | 4 layers |
| Chorus 1 | 29–44 | Vocal and lead form the focus in separate registers | Full entry on beat one; guitar out; stop on final beat | 5 layers |
| Verse 2 | 45–52 | Vocal; lead answers only at phrase ends | Drums and bass return first; voice enters in phrase two | 3 layers |
| Bridge | 53–60 | Electric piano briefly becomes the focus | Drums and pad out; bass pulse alone for final two bars | 2 layers |
| Final Chorus | 61–76 | Vocal and lead; upper chord colour without another sustained layer | Direct downbeat entry; resolve on beat one of bar 76 | 5 layers |
| Outro | 77–80 | Lead recalls the motive | Other parts withdraw; final bar keeps a complete decay | 2 to 0 |

The rebuild has four stages. Move piano harmony below the vocal and remove tones duplicated by the melody. Remove guitar from intro, verse and chorus, retaining it only for pre-chorus subdivision. Move the chorus lead up an octave and give the upper harmony colour tones instead of raising every chord. Finally, remove drums and pad from the bridge, carry a four-beat bass pulse into the final chorus, and end long notes before the next lyric attack while preserving the lead’s release.

Check five locations: verse, pre-chorus, first chorus, bridge and final chorus. Without seeing the session map, three listeners all identify the vocal as the centre of the first four passages and hear the bridge become sparse. The chorus reads through subdivision, register and alternation rather than overall gain. The log shows active chorus roles falling from seven layers to five; that is a case result, not a universal ceiling.

## Failure case: seven parts in unison still have no hierarchy

Another producer duplicates every track, starts piano, guitar, pad and synth around C4, and fills every bar with eighth-note chords. Adding an octave above in the chorus leaves only harsh highs on a phone and a continuous drone on headphones. More reverb and bus compression merely make the tails conceal one another and blur the boundaries.

The problem is not instrument count. Four parts fight for the same role, their registers overlap, every layer moves at the same density, and section changes exist only in level. Recovery starts from the untreated candidate: mute the duplicates, delete repeated chord tones, restore individual activity patterns, then rebuild the bridge withdrawal and final-chorus entry. If generation produced only stereo audio, do not pretend independent parts exist. Request stems, use editable MIDI, or keep the result as a whole-track reference.

## Generate and select: judge structure before timbre persuades you

Generate at least three candidates with target tempo, key, section lengths and role sheet held fixed. Match playback level, hide filenames and randomise order. In pass one, mark whether the focus can be followed, boundaries heard, bridge genuinely thinned and rests present. Save timbre, reverb and loudness for pass two.

After initial screening, open the piano roll or MIDI event view. Count active roles and events per bar, checking for hidden layers, overlapping sustains and wrong octaves. Select one candidate and change one variable, such as “remove drums from the bridge” or “alternate chorus guitar”. Generate three controls. Do not change tempo, timbre and orchestration together, because the cause becomes unknowable. See [evaluating generations](../evaluating-generations/) for the wider screening order.

```prompt-builder
{"title":"编曲控制提示构建器","title_en":"Arrangement-control prompt builder","description":"填写段落、主角、音区和进出动作，组合一条可复制的编曲提示；生成后仍须逐段验收。","description_en":"Specify sections, focus, registers, entries and exits to assemble a copyable arrangement prompt; verify every section after generation."}
```

Include positive tasks and exclusions: bass plays roots, pad sustains, decoration stops at phrase ends; do not crowd all chord parts into the midrange or make drums and bass strike every subdivision. Without a dedicated exclusion field, rewrite “avoid this” as a positive playing method. Models expose different fields, and a prompt is not a control guarantee.

## DAW rearrangement: turn a candidate into a maintainable session

Save a read-only candidate and establish whether you received MIDI, independent parts or separated audio. Align common time zero, tempo, metre and key, then name tracks by role: LEAD, HARM, BASS, DRUM and FX. Separated audio may contain residue; always hear the sum after a single-track edit. Do not treat separated tracks as original isolated recordings.

Use this order: mark boundaries → mute to test roles → delete duplicates → move registers or octaves → change event density and duration → write entries and exits → automate level. Solve arrangement with copying, muting and deletion. Use modest velocity or controller work for performance, not EQ as the first rescue. Save a new version each pass and log bar numbers, actions and rollback points. See the [DAW import checklist](../daw-import-checklist/) and [MIDI post-editing](../midi-post-editing/) for round-trip checks.

## Acceptance: ears, timeline and rollback must agree

Begin with blind listening. Without seeing the prompt, can another person identify each section’s focus, two clear density changes and one complete rest? Then inspect the session: every active role has an owner, major sustains do not cover the next lyric or harmony, and boundaries contain no doubled attack, clipped tail or abruptly dry release. Finally, listen on headphones, a phone and in mono to confirm that essential parts survive.

Write five pass criteria: one clear focus per section; at least two audible density changes; an entry or exit action at every boundary; at least one designed rest; and a role division that remains intelligible after removing any one layer. Log failures as “bar—symptom—action—result”, never “more sophisticated”. Deliver the source candidate, three comparisons, arrangement sheet, DAW session and change log before calling the work controlled.

## Exercise: deliver an arrangement-control package

Choose 8–16 bars of multitrack or MIDI you may use. A retains the original; B only removes duplicates and moves registers; C changes rhythm density and duration; D adds a bridge withdrawal and return. Match loudness, randomise order, and have at least three listeners independently mark focus, density and rests. Record one side effect per version.

Deliver the role sheet, register map, entry/exit table, A–D sessions, four equal-length renders and a bar-specific score sheet. Pass when someone else can reproduce the edits from the documentation, differences between B and D are attributable, the bridge does not win by becoming louder, and every tail is complete. The fixed rhythm below moves from a sparse first bar to subdivision in the second. It practises density only; it is neither model output nor orchestration audio.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q h q e e q q","bpm":100,"label":"编曲密度节奏练习","label_en":"Arrangement-density rhythm exercise","hint":"浏览器合成八拍，用前四拍稀疏、后四拍细分练习密度变化；不是模型输出或配器示范。","hint_en":"Eight browser-synthesized beats contrast a sparse first bar with subdivision in the second; not model output or orchestration audio."}
```
:::
