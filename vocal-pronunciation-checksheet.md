---
id: "vocal-pronunciation-checksheet"
site: "ai"
cat: "E"
level: "core"
order: 207
tags: ["制作流程", "工作表", "人声", "咬字", "换气"]
tags_en: ["production", "worksheet", "vocals", "diction", "breath"]
alias: ["AI歌声校对表", "逐句检查咬字与换气", "AI Vocal Pronunciation Checksheet"]
title: "AI歌声校对表"
title_en: "AI Vocal Pronunciation Checksheet"
summary: "把歌词、音节、音符和时间点对应起来，逐句修到能唱清、能接回工程。"
summary_en: "Align lyrics, syllables, notes and timestamps, then revise each phrase until it sings clearly and returns to the session."
updated: "2026-11-28"
instances: ["groove-000006 | 用于练习乐句与节奏网格的对齐，不证明任何歌声模型发音", "groove-000007 | 用于比较同乐句不同微时序下的听感", "mutopia-000622 | 作为旋律与歌词结构参照，不冒充合成人声"]
sources: ["https://docs.acestudio.ai/ai-vocal-synth/creating-ai-vocals/vocal-parameters", "https://docs.acestudio.ai/project/file-management/export-files", "https://help.suno.com/en/"]
links: ["[[glossary:timbre]]", "[[glossary:tempo]]", "[[instrument:voice]]"]
---

::: zh
## 先确认你在修哪一种人声

“AI 歌声校对”不是通用按钮。端到端歌曲模型可能只让你改提示或局部重生成；歌声合成工具可能允许逐句编辑歌词、音符、音素和表现参数；分离出来的人声通常只能做音频修复，不能逐音改唱。先写清当前工具支持什么，再决定校对表能修到哪一层。

上传真实声音或参考录音前，确认用途、期限、地区、修改权和撤回方式。客户素材、未公开 demo 和他人声线不要默认上传。校对表记录的是可听问题与修改证据，不是授权证明。

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"歌声校对从歌词、音节、音符、重音和气口进入实际演唱检查，再把问题写回时间点与修改单。","alt_en":"Vocal checking moves from lyrics, syllables, notes, stress and breath into sung-performance review, then writes problems back to timestamps and revision tickets.","caption":"自绘示意图：校对单位是词、音符和乐句，不是“更自然”。","caption_en":"Original diagram: the unit of revision is the word, note and phrase, not “more natural”.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 第一步：建立可定位的歌词母版

把歌词另存为纯文本，按乐句编号，并保留音节或拼音辅助行。不要把段落标记、舞台提示和歌词混在一起。每句写预期重音、气口和关键词；多音字、人名、地名、缩写和外来词单独标读音。

示例格式：

```
L03 / 00:18.4–00:22.0
歌词：你把灯留给天亮
音节：ni / ba / deng / liu / gei / tian / liang
重音：灯、亮
气口：留给之后
风险：留与亮之间不能吞字；天亮不能唱成 tiān liàng 以外的声调
```

母版是修改的唯一依据。工具里改完后，回写版本号，不覆盖旧文本。

## 第二步：把问题写到时间点和音符上

先完整听一遍，再逐句回放。问题必须写成“时间码 + 词 + 症状 + 可能层级”。例如“00:19.6，‘留’字尾模糊；可能是音符过短、辅音挤压或伴奏掩蔽”。不要只写“AI 唱得不像”。

```prompt-builder
{"title":"歌声问题修改单","title_en":"Vocal revision brief","description":"把听感问题写成可测试的修改单：定位、症状、唯一改动、验收和回退。","description_en":"Turn a listening issue into a testable ticket: location, symptom, single change, acceptance and rollback."}
```

| 层级 | 先查什么 | 最小动作 |
|---|---|---|
| 文本 | 错字、漏字、标签被唱出 | 改歌词母版，保留版本 |
| 音节 | 音节与音符数不匹配 | 删字、换词或重排音符 |
| 音符 | 时值过短、音高跳跃、连音生硬 | 只改该句音符或时值 |
| 发音 | 辅音、元音、声调、口音 | 按工具支持的音素/读音规则调整 |
| 表现 | 气口、力度、颤音、滑音 | 一次只改一个表现参数 |
| 混音 | 人声被伴奏遮住 | 先查频率与电平，再修人声 |

## 第三步：一次只改一个主要变量

先修文本，再修音节与音符，再修发音，最后修表现。每次修改前复制版本，只改一个主要变量。修改后先独听该句，再播放前后各一句，最后放回伴奏。单个字清楚却破坏整句节奏，仍然失败。

短片段验收要听三件事：关键词是否可懂，乐句是否连贯，拍点是否稳定。长音看元音是否稳定，短音看辅音是否清楚，高音看是否挤压或破音。不要靠“整体更自然”通过。

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"blown","phrase":["C4","E4","G4","E4","C4"],"label":"元音短句定位练习","label_en":"Vowel-phrase location exercise","hint":"浏览器合成示意，只练习回到同一乐句和固定音高；它不是真人声音，也不证明任何发音已获许可。","hint_en":"A browser-synthesized example for returning to the same phrase and pitches; it is not a human voice and proves no pronunciation clearance."}
```

## 第四步：处理换气、重音与多语言

换气不是把呼吸全部剪掉。先按语义找气口，再让旋律支持它；如果旋律不支持，删掉气口前最不重要的字，或重写乐句。快速段落尤其要留气。

中文注意声调、多音字和字尾；英文注意重读音节、弱读、连读和辅音簇。混合语言先确定主语言和切换行，再让母语者试读。不要假设模型会自动切换口音，也不要把一种语言的结果推广到所有语言。

## 第五步：导出、回工程与复测

若工具支持，保存带效果参考版和便于编辑的版本，并记录实际导出范围、格式、采样率和起点。导入 DAW 后先查共同起点、尾音和伴奏关系，再复测问题句。分离人声不等于原始干声；没有音符级数据时，不要把音频描述成可逐音编辑工程。

复测表至少包含：

| 字段 | 示例 |
|---|---|
| 版本 | v03 |
| 时间码 | 00:19.6 |
| 原问题 | “留”字尾模糊 |
| 唯一改动 | 该字音符延长 80 ms |
| 独听 | 通过 |
| 前后句 | 通过 |
| 伴奏合听 | 00:20.1 仍被吉他掩蔽 |
| 下一步 | 先降吉他该句电平，再复测 |

## 失败案例与练习

**案例一：只修单字，整句塌掉。**“亮”字拉长后清楚了，但“天亮”的乐句节奏被拖慢。正确做法不是继续拉长，而是缩短前一个字或重写该句音符。

**案例二：发音对了，权利错了。**声音很像某位歌手，却没有同意。立即停止使用该声线，改为描述音区、气声和力度，或取得覆盖用途的书面同意。

**练习：**选四句歌词，建立母版，生成或合成两版，逐句记录时间码、音节、重音、气口和问题。每轮只改一个变量，保存旧版，最后导出并放回伴奏复测。通过标准：每个问题都能定位；每个修改都有回退；关键词在独听和合听中都可懂；权利与工具能力边界写清。
:::

::: en
## First identify the vocal layer you can edit

“AI vocal checking” is not a universal button. An end-to-end song model may only allow prompt changes or local regeneration; a singing synthesizer may expose lyrics, notes, phonemes and expression per phrase; a separated vocal usually supports audio repair, not note-level singing edits. Record what the current tool supports before deciding how deep the checksheet can go.

Before uploading a real voice or reference, confirm purpose, term, territory, modification rights and withdrawal. Do not upload client material, unreleased demos or another person's voice by default. The checksheet records audible problems and revision evidence, not permission.

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"歌声校对从歌词、音节、音符、重音和气口进入实际演唱检查，再把问题写回时间点与修改单。","alt_en":"Vocal checking moves from lyrics, syllables, notes, stress and breath into sung-performance review, then writes problems back to timestamps and revision tickets.","caption":"自绘示意图：校对单位是词、音符和乐句，不是“更自然”。","caption_en":"Original diagram: the unit of revision is the word, note and phrase, not “more natural”.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Step 1: create a locatable lyric master

Save lyrics as plain text, number phrases and keep a syllable or pronunciation helper line. Do not mix section labels, stage directions and lyrics. Mark expected stress, breath and keywords for each phrase; annotate polyphones, names, places, abbreviations and foreign words separately.

Example format:

```
L03 / 00:18.4–00:22.0
Lyric: ni ba deng liu gei tian liang
Syllables: ni / ba / deng / liu / gei / tian / liang
Stress: deng, liang
Breath: after liu gei
Risk: do not swallow the ending of liu; keep the intended tones for tian liang
```

The master is the only source of revision. After editing in the tool, write the version back instead of overwriting the old text.

## Step 2: write problems to timestamps and notes

Listen once through, then replay phrase by phrase. A problem must read “timecode + word + symptom + possible layer.” For example: “00:19.6, the ending of liu is blurred; possibly a short note, crowded consonant or accompaniment masking.” “The AI sounds wrong” is not a ticket.

```prompt-builder
{"title":"歌声问题修改单","title_en":"Vocal revision brief","description":"把听感问题写成可测试的修改单：定位、症状、唯一改动、验收和回退。","description_en":"Turn a listening issue into a testable ticket: location, symptom, single change, acceptance and rollback."}
```

| Layer | Check first | Minimal action |
|---|---|---|
| Text | Wrong or missing words; labels sung | Revise the lyric master and keep versions |
| Syllables | Syllable/note count mismatch | Delete, replace or reassign notes |
| Notes | Short duration, awkward leap, abrupt legato | Change only that phrase's notes or duration |
| Pronunciation | Consonants, vowels, tone, accent | Use supported phoneme or pronunciation rules |
| Expression | Breath, dynamics, vibrato, portamento | Change one expression parameter at a time |
| Mix | Vocal masked by accompaniment | Check frequency and level before repairing the voice |

## Step 3: change one main variable at a time

Fix text first, then syllables and notes, then pronunciation, then expression. Duplicate the version before each edit. After revising, solo the phrase, play the surrounding phrases, then return it to the accompaniment. A clear word that breaks the musical line still fails.

Short-section acceptance asks three things: are keywords intelligible, is the phrase continuous, and is timing stable? Long notes need stable vowels; short notes need clear consonants; high notes must not squeeze or break. “More natural overall” is not a pass.

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"blown","phrase":["C4","E4","G4","E4","C4"],"label":"元音短句定位练习","label_en":"Vowel-phrase location exercise","hint":"浏览器合成示意，只练习回到同一乐句和固定音高；它不是真人声音，也不证明任何发音已获许可。","hint_en":"A browser-synthesized example for returning to the same phrase and pitches; it is not a human voice and proves no pronunciation clearance."}
```

## Step 4: handle breath, stress and multilingual lines

Breath is not deleting every inhale. Find the semantic breath point first, then make the melody support it. If it cannot, delete the least important word before the breath or rewrite the phrase. Fast passages need this most.

For Mandarin, watch tone, polyphones and word endings; for English, watch stressed syllables, weak forms, liaison and consonant clusters. In mixed-language songs, choose the lead language and switch lines, then ask a native speaker to read. Do not assume automatic accent switching or generalise one language result to every language.

## Step 5: export, return to the session and retest

Where supported, save an effected reference and an editing-friendly version, recording actual range, format, sample rate and start. After DAW import, check shared origin, tails and accompaniment before retesting the problem phrase. A separated vocal is not an original dry track; without note data, an audio file is not a note-editable project.

Retest fields include:

| Field | Example |
|---|---|
| Version | v03 |
| Timecode | 00:19.6 |
| Original issue | Blurred ending of liu |
| Single change | Extend that note by 80 ms |
| Solo | Pass |
| Surrounding phrases | Pass |
| With accompaniment | Still masked by guitar at 00:20.1 |
| Next action | Lower guitar level for that phrase, then retest |

## Failure cases and exercise

**Case one: one word fixed, phrase broken.** Extending liang made it clear but dragged the phrase. The correct repair is to shorten the preceding word or rewrite the notes, not keep extending.

**Case two: pronunciation right, rights wrong.** The voice resembles a real singer without consent. Stop using that voice, describe register, breathiness and dynamics instead, or obtain written consent covering the use.

**Exercise:** choose four lyric lines, build a master, generate or synthesize two versions, and log timecode, syllables, stress, breath and problems per phrase. Change one variable per round, retain old versions, export and retest with accompaniment. Pass when every problem is locatable, every edit has rollback, keywords are intelligible solo and in the mix, and rights plus tool capability boundaries are explicit.
:::
