---
id: "prompt-multilingual"
site: "ai"
cat: "B"
title: "多语言提示"
title_en: "Prompting Across Languages"
summary: "换语言不只是换字幕，声调、重音与音节数都会改变结果。"
summary_en: "Changing language changes tone, stress and syllable count, not just the words on the screen."
level: "core"
tags: ["多语言", "提示词", "声调", "重音"]
tags_en: ["multilingual", "prompting", "tone", "stress"]
alias: ["多语言提示", "中英提示", "multilingual prompting"]
order: 131
links: ["[[glossary:phrase]]", "[[glossary:word-painting]]", "[[instrument:voice]]"]
instances: []
sources: ["https://dreamtonics.com/svstudio-resources/", "https://www.w3.org/TR/speech-synthesis/", "https://help.udio.com/en/articles/10716221-create-a-song-with-your-own-lyrics"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "多语言提示与歌词需分别核对语言支持、音素和发音控制；普通器乐播放不包含语言辨识证据，更不能证明声调、重音或连读正确。"
---

::: zh
## 换语言不是换字幕

把同一首中文歌换成英文，不是把字幕翻译一遍。旋律不变时，音节数、词重音、声调、连读、句尾和气口都会重新分配；模型对语言标签、声库和版本的支持，也会改变可唱范围。一条可靠的多语言提示，必须同时说明主语言、切换位置、逐词读法和验收方式，而不是只写“中英双语”。

```image
{"src":"assets/images/prompt-multilingual.svg","alt":"多语言提示先确定主语言，再按段落标注切换行、重音、音节、气口和发音，生成后由母语者审听并核对模型版本能力。","alt_en":"A multilingual prompt sets a lead language, then marks switch lines, stress, syllables, breaths and pronunciation by section before native review and version checks.","caption":"自绘示意图：换语言会重排演唱条件，不能只替换字幕文本。","caption_en":"Original diagram: changing language rearranges performance constraints; subtitles alone are not enough.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

先记住三个分开的字段：**界面语言**决定你怎样操作，**提示语言**决定风格描述怎样写，**演唱语言**决定歌词怎样发音。中文界面里可以生成英文主唱，英文提示也不保证英文发音。把三者混成一个“language”标签，是多数失败的起点。

## 先定主语言，再写切换行

主语言是整首作品的默认发音体系，不一定是提示词使用哪种语言。先写“主唱语言为普通话，英文只出现在副歌”，再给每一段编号。第二语言应当有明确的进入行、退出行和持续时间；“偶尔来一点英文”没有可执行边界，模型只能猜。

切换行要写成事件，而不是歌词里的一个斜杠。例如：“L4 由普通话切到英语，切换前留半拍气口，歌手音色保持不变。”最好同时给段落名、行号和语言代码，如 `V1-L1—V1-L4：zh-CN`、`C-L1—C-L2：en-US`。代码是给人核对的语言标识，不假定模型认识；旁边仍要写自然语言说明。

一段内连续来回切换，比整段换语言更难控制。需要保留语义押韵或严格角色口音时，优先拆成单语段落，分别生成后再拼接。检查接缝处是否换气、辅音是否完整、音色是否突然变成另一个人。更多韵律判断可接[口音与语言](../accent-and-language/)与[换气与句读](../breath-and-phrasing/)。

## 重音、音节与气口一起排

**数演唱音节，不数汉字或单词。**中文要数字、轻声、儿化和多音字；英文要决定 `fire`、`our` 等词采用哪一种读音，也要注意爆破辅音和弱读。一个英文单词可能占一个音节，也可能在旋律上拆分；中文一个字通常对应一个音节，但拖腔与连读会改变实际长度。先按目标旋律标出每行音节，再写歌词。

重音要与强拍协商，不能机械地把所有实词都加重。英文句子的内容词更适合承担强拍，冠词、介词和助动词通常弱读；普通话则要先保住字义所依赖的声调，再安排重音与旋律。若声调与旋律持续冲突，应改旋律、改词或换唱法，而不是要求模型同时无条件服从两套冲突规则。

气口属于语言结构，也属于身体结构。在句号、语义转折和语言切换前留位置；不要让英文句尾辅音还没唱完就吸下一口气。可以先低声朗读，标出自然停顿，再把停顿映射到小节。长元音、密集辅音和快速段落的验收标准不同，别用一句“清晰有力”代替逐行安排。

## 发音标注要能被工具执行

发音标注的目的不是让页面看起来专业，而是消除具体歧义。多音字写明词义和读音，如“行长”按职务读 `hang2 zhang3`；人名、地名保留原拼写，另附读法；缩写说明是读字母还是读成一个词，例如 `AI` 可要求读 `A-I`，而不是英文代词 `I`。

标音方案要与工具能力对齐。支持音素编辑的歌声工具，可以按官方文档录入音素；只接受歌词的工具，可以在独立说明区写“这个词读作……”，不能假定它执行 IPA、拼音或自定义符号。尤其不要把 `[切换]`、`/重音/` 等说明直接混进最终歌词，除非已经试听确认它们不会被唱出来。

先拿含多音字、句尾辅音和专名的三行做最小测试。逐词对照原稿，记录听错的字、错因和发生时间。Dreamtonics 的 Synthesizer V 资源可用于核对具体产品的歌词与发音功能；W3C 的语音合成标准说明语音合成的一般框架，但不能证明某个歌声模型支持某种语言或标音方式。

## 混合语言、方言与专名

混合语言有两种常见问题：第二语言被主语言“吞掉”，或第二语言变成带主语言口音的表演。把两种语言分成清晰区块，通常比一行里频繁交替更稳。借词也要归类：已经进入中文日常表达的外来词，按中文习惯唱还是按原语言唱，要明确写出来，不能靠模型自行判断。

方言不是“口音更重一点”。写“粤语”“闽南语”“西南官话”或具体地区变体，并核对声库、音素表与训练覆盖。产品页的“支持中文”可能只覆盖普通话，不等于覆盖你需要的方言。不要用刻板印象词代替语言描述，也不要把不同方言混成同一个标签。

人名、地名和缩写建立一张独立发音表：原拼写、语言、读法、出现段落、是否必须按原语言读。审听时先查意义有没有改变，再查重音和辅音是否自然。意义错误优先于“听起来像不像母语”；关键信息不能由未经验证的合成发音承担。

## 标签本地化与版本能力核对

标签本地化不是逐词翻译。模型可能对文档规定的标签响应更稳定，直译后的词却未必等价。保留官方要求的原标签，在实验记录里附中文释义；同时分清风格标签、语言标签和结构标签。`Mandarin pop` 是风格描述，`zh-CN` 是语言标识，`[Chorus]` 是结构标记，三者不能互相替代。

每次生成前核对六项：模型显示名与日期、明确支持的演唱语言、可用的歌词或音素字段、结构标签是否可识别、方言与专名控制方式、导出及分轨限制。功能随账户、套餐和版本变化，旧教程不能当当前能力清单。条件允许时，同一短句至少生成两条，区分稳定偏差与偶发失败；不要把一次成功写成永久规则。

## 一条可复制的多语言提示

下面是一份 24 秒双语 Demo 工作表，不是某个平台的通用命令。把 Style、Lyrics 与说明分别放入工具实际提供的字段；若工具没有独立说明区，先删去标注做测试，不要猜测隐藏语法。

```
用途：验证普通话主唱、英语副歌与一次语言切换；先追求可懂度，不追求一次成片。

Style: warm mid-tempo electropop, intimate close lead vocal, restrained verse, open chorus, clear diction, light synth pulse, no vocal chops
Lead language: Mandarin Chinese; secondary language: English, chorus only.
Structure: [Intro 2 bars] [Verse 1 Mandarin, 4 lines] [Switch line Mandarin to English] [Chorus English, 2 lines] [Outro Mandarin, 1 line]

Language map:
V1-L1—V1-L4: zh-CN
SW-1: zh-CN to en-US
C-L1—C-L2: en-US
O-L1: zh-CN

Syllables: V1-L1 7; V1-L2 8; V1-L3 8; V1-L4 8; SW-1 6; C-L1 7; C-L2 7; O-L1 4.

Performance notes:
- V1-L2 后短气口；SW-1 前留半拍；副歌第一拍强进入。
- 副歌重读 TURN、NIGHT、DAY、FIND、WAY；the、into、a、will 弱读。
- 保留同一位歌者的音色；切换语言时不换角色、不突然改变距离感。
- 城市读 cheng2 shi4；名字读 ming2 zi5；Ready 读 /ˈrɛd.i/；way 读 /weɪ/。

Lyrics:
[Verse 1]
城市的灯慢慢亮
我把名字留在风里
街角的雨轻轻落下
等你穿过人潮回来
[Switch line]
Ready? I'm on my way.
[Chorus]
Turn the night into a day
We will find another way
[Outro]
等我回家
```

生成后先做语言检查：主歌是否真是普通话，`Ready` 是否多出一个音节，副歌重音是否落在虚词，切换前有没有抢拍。通过后再听编曲与音色。若当前版本不能稳定执行，就把普通话主歌和英语副歌拆开生成，再按气口拼接。

## 失败案例与母语审听

**示例失败记录：**症状是把中文歌词逐句译成英文、只写 `bilingual`，结果英文长句挤满同一旋律，副歌重音落在 `the` 上，切换处没有停顿，`Ready` 被唱成两拍。控制项只改语言映射和切换行，仍不够；随后缩短英文句、标出五个重读词，并把气口前移。重生成后节奏清楚，但英语元音仍带明显普通话色彩。结论是结构问题可修，发音覆盖不足不能靠形容词补齐。

母语审听不是让朋友说“挺自然”。给审听者原稿、干净人声和时间轴，分两轮进行：第一轮不看提示，标出听错的词、意义改变和语言归属；第二轮结合提示，标出重音、连读、气口与角色一致性。普通话、英语分别由对应母语者负责；方言必须由熟悉该变体的人听。

记录“时间点—原词—听到的词—严重度—处理”。听错成另一个词、专名读错、第二语言完全消失，属于阻断项；轻微口音可以作为风格取舍。审听仍失败时，改用真人录音、缩短第二语言片段或更换确有覆盖的声库。提示词不是权利授权，也不是发音正确性的保证。

## 练习与交付验收

选一段 16—20 秒歌词，设置一个主语言、一个第二语言和一次切换。写清行号、音节数、重音、气口与专名读法，生成两条候选；先做母语审听，再比较切换接缝。交付时保留完整提示、模型与日期、语言表、发音表、两条原始音频和逐时间点审听记录。

通过标准：没有语义性错词；主语言与第二语言可辨认；重音没有系统性倒置；切换不抢拍、不吞辅音；专名读法经过确认；所用版本的能力有当日依据。下一步可用[提示排错](../prompt-debugging/)定位问题，用[迭代修改](../iterative-refinement/)保留基线，再把有效结构存进[提示模板](../prompt-templates/)。
:::

::: en
## Changing language is not changing subtitles

Turning a Mandarin song into English is not a subtitle swap. With the melody held fixed, syllable count, word stress, tone, liaison, line endings and breaths are redistributed. The model's language labels, voice database and version also change what can be sung reliably. A useful multilingual prompt names the lead language, switch points, word-level pronunciation and acceptance method instead of saying only “bilingual.”

```image
{"src":"assets/images/prompt-multilingual.svg","alt":"多语言提示先确定主语言，再按段落标注切换行、重音、音节、气口和发音，生成后由母语者审听并核对模型版本能力。","alt_en":"A multilingual prompt sets a lead language, then marks switch lines, stress, syllables, breaths and pronunciation by section before native review and version checks.","caption":"自绘示意图：换语言会重排演唱条件，不能只替换字幕文本。","caption_en":"Original diagram: changing language rearranges performance constraints; subtitles alone are not enough.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Keep three fields separate: **interface language** governs how you operate, **prompt language** governs the style description, and **sung language** governs pronunciation. A Chinese interface can produce an English lead, and an English prompt does not guarantee English diction. Collapsing all three into one “language” label is a common starting point for failure.

## Set the lead language, then mark switch lines

The lead language is the default pronunciation system for the song, not necessarily the language used to write the prompt. Begin with “lead vocal in Mandarin; English only in the chorus,” then number every section. The second language needs an entry line, an exit line and a bounded duration. “A little English here and there” has no executable boundary, so the model guesses.

Write a switch as an event, not a slash inside a lyric. For example: “L4 switches from Mandarin to English; leave half a beat before the switch; keep the singer's timbre unchanged.” Section names, line numbers and language codes make review easier: `V1-L1—V1-L4: zh-CN` and `C-L1—C-L2: en-US`. The code is a human-readable language label, not a command the model is assumed to understand; keep the plain-language instruction beside it.

Rapid switching inside one line is harder to control than changing language for a whole section. When semantic rhyme or a strict character accent matters, generate monolingual sections separately and join them later. Check the join for breath, complete consonants and timbre continuity. See [accent and language](../accent-and-language/) and [breath and phrasing](../breath-and-phrasing/) for the related prosody checks.

## Arrange stress, syllables and breaths together

**Count sung syllables, not Chinese characters or English words.** In Mandarin, account for tone changes, neutral tones, erhua and polyphonic characters. In English, decide how words such as `fire` and `our` will be pronounced, and consider plosive clusters and weak forms. One word may occupy one syllable or split across a melody; one Chinese character usually carries one syllable, but melisma and liaison alter the effective length. Map syllables to the target melody before finalizing lyrics.

Stress must be negotiated with strong beats; do not hammer every content word. English content words usually carry sentence stress, while articles, prepositions and auxiliaries weaken. In Mandarin, preserve the tones that distinguish meaning before fitting stress to the tune. If tone and melody keep fighting, change the melody, rewrite the lyric or change the singing approach rather than demanding unconditional compliance with conflicting rules.

Breaths belong to both language and the body. Leave room at punctuation, semantic turns and language switches. Do not inhale before an English final consonant has finished. Read the line quietly, mark natural pauses, then map them to bars. Long vowels, dense consonants and fast passages need different acceptance criteria; “clear and powerful” cannot replace line-level planning.

## Make pronunciation notation executable

Pronunciation notation exists to remove a specific ambiguity, not to make a prompt look technical. For a polyphonic character, state the intended word and reading. Keep original spellings for names and places, then add pronunciation. Explain whether an abbreviation is spelled letter by letter or pronounced as a word: `AI` may need to be read “A-I,” not like the pronoun “I.”

Match the notation system to the tool. A singing synthesizer with phoneme editing may accept phonemes in its documented format. A lyrics-only tool may accept a separate note such as “this word is read…,” but it cannot be assumed to interpret IPA, pinyin or custom symbols. Never mix `[switch]`, `/stress/` or similar instructions into final lyrics unless listening confirms that they will not be sung.

Test three lines containing a polyphonic character, a final consonant and a proper name. Compare every word with the source text and record the wrong word, cause and timestamp. Dreamtonics' Synthesizer V resources can be checked for a specific product's lyric and pronunciation functions. The W3C speech-synthesis standard describes a general speech framework; it does not prove that a singing model supports a particular language or notation method.

## Mixed language, dialect and proper names

Mixed-language singing commonly fails in two ways: the second language is swallowed by the lead language, or it is performed with the lead language's accent. Clear language blocks usually behave better than frequent alternation within one line. Classify loanwords too: whether a borrowed word follows the host language or keeps its source pronunciation must be explicit.

A dialect is not merely “a stronger accent.” Name Cantonese, Hokkien, Southwestern Mandarin or the specific regional variety, then verify the voice database, phoneme inventory and documented coverage. “Chinese supported” on a product page may mean Mandarin only. Replace stereotyped accent labels with precise language descriptions, and do not merge distinct varieties under one tag.

Maintain a separate pronunciation sheet for names, places and abbreviations: original spelling, language, reading, section and whether the source-language pronunciation is mandatory. Review meaning before naturalness. A changed word or misread proper name matters more than a slightly foreign accent. Do not let an unverified synthetic pronunciation carry critical information.

## Localize labels and verify version capabilities

Label localization is not word-for-word translation. A model may respond more consistently to documented labels, while a literal translation is not necessarily equivalent. Keep the official label and add a local explanation in the experiment log. Distinguish style labels, language labels and structure labels: `Mandarin pop`, `zh-CN` and `[Chorus]` do different jobs.

Before every generation, verify six things: displayed model name and date, explicitly supported sung languages, available lyric or phoneme fields, recognition of structure labels, control of dialect and proper names, and export or stem limits. Features change with account, plan and version; an old tutorial is not a current capability list. When practical, generate at least two takes of the same short phrase to separate stable bias from an occasional failure. One success does not establish a permanent rule.

## A copyable multilingual prompt

The following worksheet targets a 24-second bilingual demo. It is not a universal platform command. Put Style, Lyrics and notes into the fields the tool actually provides. If there is no separate notes field, test without annotations first rather than guessing hidden syntax.

```
Purpose: verify a Mandarin lead, an English chorus and one language switch. Prioritize intelligibility over finishing the song in one generation.

Style: warm mid-tempo electropop, intimate close lead vocal, restrained verse, open chorus, clear diction, light synth pulse, no vocal chops
Lead language: Mandarin Chinese; secondary language: English, chorus only.
Structure: [Intro 2 bars] [Verse 1 Mandarin, 4 lines] [Switch line Mandarin to English] [Chorus English, 2 lines] [Outro Mandarin, 1 line]

Language map:
V1-L1—V1-L4: zh-CN
SW-1: zh-CN to en-US
C-L1—C-L2: en-US
O-L1: zh-CN

Syllables: V1-L1 7; V1-L2 8; V1-L3 8; V1-L4 8; SW-1 6; C-L1 7; C-L2 7; O-L1 4.

Performance notes:
- Short breath after V1-L2; half a beat before SW-1; strong chorus entrance on beat one.
- Stress TURN, NIGHT, DAY, FIND and WAY in the chorus; weaken the, into, a and will.
- Keep the same singer's timbre. Do not change character or perceived microphone distance at the switch.
- 城市: cheng2 shi4; 名字: ming2 zi5; Ready: /ˈrɛd.i/; way: /weɪ/.

Lyrics:
[Verse 1]
城市的灯慢慢亮
我把名字留在风里
街角的雨轻轻落下
等你穿过人潮回来
[Switch line]
Ready? I'm on my way.
[Chorus]
Turn the night into a day
We will find another way
[Outro]
等我回家
```

Check language before arrangement: is the verse actually Mandarin, does `Ready` gain an extra syllable, does chorus stress land on function words, and is the switch late? Only then judge arrangement and timbre. If the current version cannot perform the switch reliably, generate the Mandarin verse and English chorus separately and join them at the marked breath.

## Failure case and native review

**Illustrative failure record:** the Chinese lyric was translated line by line, the prompt said only `bilingual`, and the English clauses crowded the original melody. Chorus stress landed on `the`, the switch had no pause, and `Ready` occupied two beats. Changing only the language map and switch line was insufficient. The next revision shortened the English phrases, marked five stressed words and moved the breath earlier. The new take had clearer timing, but its English vowels still carried a strong Mandarin colour. The structural problem was fixable; insufficient pronunciation coverage could not be repaired with adjectives.

Native review is not asking a friend whether the take “sounds natural.” Give reviewers the source text, a clean vocal and a timeline. Run two passes: first, without showing the prompt, mark misheard words, meaning changes and language identity; second, with the prompt visible, mark stress, liaison, breaths and character consistency. Mandarin and English need their respective native reviewers; dialect review needs someone familiar with that variety.

Record “timestamp—intended word—heard word—severity—action.” A different word, a misread proper name or a vanished second language blocks delivery. A slight accent may be an aesthetic trade-off. If review still fails, use a human recording, shorten the second-language passage or switch to a voice with documented coverage. A prompt is neither a rights licence nor a guarantee of correct pronunciation.

## Exercise and delivery acceptance

Choose 16—20 seconds of lyrics with one lead language, one second language and one switch. Specify line numbers, syllable counts, stress, breaths and proper-name readings, then generate two candidates. Complete native review before comparing the switch join. Keep the full prompt, model and date, language map, pronunciation sheet, two original audio files and a timestamped review log.

Pass criteria: no meaning-changing word errors; both languages are identifiable; stress is not systematically displaced; the switch does not rush or swallow consonants; proper-name readings are confirmed; and the version's capabilities have a same-day basis. Next, use [prompt debugging](../prompt-debugging/) to locate the fault, [iterative refinement](../iterative-refinement/) to preserve the baseline, and [prompt templates](../prompt-templates/) to save the working structure.
:::
