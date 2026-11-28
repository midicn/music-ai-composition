---
id: "lyric-intelligibility"
site: "ai"
cat: "E"
title: "咬字清晰度"
title_en: "Lyric Intelligibility"
summary: "从辅音、字尾到逐句验收，定位并修好合成人声的听不懂"
summary_en: "Locate and repair unclear synthetic vocals, from consonants and endings to line-by-line acceptance."
level: "core"
tags: ["咬字", "辅音", "字尾", "可懂度"]
tags_en: ["diction", "consonants", "word endings", "intelligibility"]
alias: ["可懂度", "吐字", "diction", "lyric intelligibility"]
order: 5
links: ["[[instrument:voice]]", "[[instrument:popular-voice]]", "[[glossary:legato]]"]
instances:
  - mutopia-000527 | 《Home, Sweet Home》的声乐与钢琴编配，适合把重复歌词映射到同一旋律；MIDI 不唱词，不证明咬字
  - mutopia-000546 | 《Sapphische Ode》的独立声乐旋律，适合练习逐字对齐与长乐句密度；不证明德语音素
  - openscore-000270 | 《Ich hab’ ein glühend Messer》的声乐与钢琴声部，适合分析密集文本下的重音和气口；不证明真人发音
sources: ["https://docs.acestudio.ai/ai-vocal-synth/creating-ai-vocals/editing-lyrics.md", "https://docs.acestudio.ai/ai-vocal-synth/creating-ai-vocals/vocal-parameters"]
updated: "2026-11-28"
---

::: zh
## 先定位“听不懂”发生在哪一层

咬字清晰度不是“人声够不够亮”，而是听众能否在真实播放条件下还原词句。先分开四层：文本输错、合成漏字或改词、演唱时序挤掉辅音、混音盖住本来正确的音。字幕能帮助理解，却不能证明发行音频可懂；耳机里听清，也不等于手机外放成立。

最有效的第一步是保留 A0，标出时间点、原词、听到的词和播放条件。只听人声 Solo 能找到生成问题，却会漏掉遮蔽；只听混音又容易把编曲问题误判成发音问题。两遍都要听。文末三首真实曲库作品带声乐编配，可作为歌词、音符和乐句的参照，但 MIDI 没有唱出词句，不是咬字前后证据。

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"咬字检查从歌词和音节进入重音、辅音、字尾与气口，再经过局部重生成、混音检查和逐句验收。","alt_en":"Diction checks move from lyrics and syllables through stress, consonants, endings and breaths to local regeneration, mix review and line-by-line acceptance.","caption":"自绘示意图：先把词唱对，再确认它在伴奏和真实设备上仍然听得清；许可是 midicn · CC BY 4.0。","caption_en":"Original diagram: sing the words correctly first, then confirm they remain clear with accompaniment and on real playback devices; licensed by midicn under CC BY 4.0.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 辅音与字尾：先保住词的边界

辅音决定一个词从哪里开始、在哪里结束。中文的送气区别、英文的尾辅音和词间连读，往往比元音更快丢失。检查时不要只听“像不像”，要做替换测试：把目标词放在相同音高、时值和伴奏里，听者能否区分最小对立对。中文可先查 b/p、d/t、g/k；英文可查词尾 `-s`、`-t`、`-k` 是否完整。

字尾要单独验收。元音缩短、鼻音消失、塞音只留很短的气流，都会改变词义或让相邻词粘连。先检查音符结束是否给字尾留出时间，再看音素编辑和效果器。长音应落在稳定的元音主体上，释放段保留字尾；不要把每个字尾都拖长，也不要用削波或门限把弱辅音切没。工具支持音素编辑时，按它自己的符号规则修改，不把一款软件的拼写当成通用标准。

## 音节密度、重音与声调

密度用实际唱出的音节数除以可用拍数，不按字数或词典音节拍脑袋。先按自然语速朗读、打拍，再数一拍需要容纳几个音节。八分音符并不自动等于八分之一拍的人声速度；辅音簇、连读和装饰音都会占用时间。密度过高时，先删低信息字、换短词或重写旋律，别只让模型“唱快一点”。

重音同时服务语义和音乐。英文多音节词要有主重音，虚词不宜个个抢强拍；中文关键词要落在清楚的重拍，同时检查声调是否被旋律扭曲。四声不是必须机械地逐字上下行，但听者不应把一个字听成另一个字。把关键词、次关键词和虚词分三级，先保证关键词，再处理装饰。长音、高音和密集十六分音符是优先压力测试区。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e q q","bpm":92,"cycles":2,"label":"四拍四音节留白练习","label_en":"Four-beat, four-syllable spacing exercise","hint":"每次点击只代表一个音节拍点，不合成歌词；比较 e e q q 与八个 e 的密度，并在自己的工程里另标气口。这段声音不能证明任何语言的真人发音。","hint_en":"Each click represents a syllable position, not sung language. Compare e e q q with eight e events, then mark breaths separately in your session. This sound is not evidence of human pronunciation in any language."}
```

## 气口：在唱之前留出呼吸

气口是歌词的一部分，不是事后剪掉的噪声。先按完整句子唱一遍，在自然换气处做记号，再把记号放进旋律和生成范围。句法边界通常比固定字数可靠；“雨把地址／冲刷”与“雨把旧地址冲刷”的呼吸位置不同，语义重量也不同。不要在词组中间硬塞停顿来抢救过长旋律。

生成后检查气口有没有变成抢拍、漏气口或突然抽气。短句可以保留少量呼吸帮助自然度，快速段落则先减少音节，不能拿剪掉全部呼吸冒充连贯。局部重生成要带上前一短语的尾音和后半句，只听 replacement 的一个字不够，接缝处的字尾、起音和情绪必须一起听。

## 语言与口音：能唱不等于发音对

语言、口音和音色是三件事。换一个“带口音”标签，不会自动修正声调、重音或音素；声音听起来像某种口音，也不证明目标语言发音正确。多语言歌词先定主语言、逐行切换和角色，再处理各语言的音节数、重音与气口。人名、缩写、方言词和多音字单独标注，不让模型猜。

中文至少让普通话审听者核对声调和同音歧义；英文至少让熟悉目标口音的审听者核对重音、弱读、连读和词尾。审听必须针对实际导出的演唱文件，记录版本、时间点和错误词。合成试听、浏览器语音或文字转语音只能帮助排查，不是母语者演唱能力、口音真实性或真人发音证明。

## 混音掩蔽：词没丢也会被盖住

如果人声 Solo 正确，回到伴奏后却听不懂，先查遮蔽，不要立刻重唱。军鼓、镲片、密集吉他和合成器起音会与辅音争抢同一时间；铺底和主音也可能占用人声需要的中频。把可疑声部成对静音，保留人声，再加入一件乐器，听哪个字后退，就找到第一组冲突。

修改顺序是先删重复、缩短音长、让位或自动化，最后才做小幅均衡。不要给所有声部切同一块中频，也不要靠提升高频让一切变亮。混响和加倍会抹掉字尾，叠唱应低于主唱并轮换进入。分别检查耳机、单声道和手机外放，比较时匹配整体响度；更响不等于更清楚。方法见[平衡与遮蔽](../balance-and-masking-ai/)。

## 逐句校对：把耳朵判断变成记录

逐句校对使用固定表格：时间范围、原歌词、实际听到、语言、错误类型、修改动作、版本和复听结果。错误类型只写可验证的现象，例如“词尾 t 丢失”“第二音节并入下一字”“声调听起来换成另一个字”，不写“不自然”就结束。先对文本，再听 Solo，再放回伴奏，最后看字幕与音频是否一致。

一句没过就暂停整首精修，先解决高频错误来源。若同一个字尾连续失败，检查系统性的时值或音素规则；若只在副歌失败，检查密度、叠加和混音。每次只改一个变量，保留改前版本。工作表可直接使用[AI歌声校对表](../vocal-pronunciation-checksheet/)，不要凭记忆返修。

## 局部重生成：只改失败的一小段

先写清不可变条件：语言、歌词、旋律、速度、前后句和已通过的伴奏。再定义最小修改范围，例如只重生成 00:21.0–00:24.8 的“我没带伞／站在街口”，不要整首重来。范围外材料保持不动；若工具只能整段生成，就生成候选后在 DAW 替换同一范围，并核对共同起点。

局部重生成至少保留两条候选。先比失败点，再听前后完整乐句，最后回听主歌、副歌和结尾，确认音色、情绪、节奏与结构没有漂移。接缝出现双击、爆音、尾音截断或气口突变，就回到边界检查，不能把接缝交给母带掩盖。详细边界写法见[局部返修单](../local-edit-repair-plan/)。

```prompt-builder
{"title":"咬字修订单构建器","title_en":"Diction revision prompt builder","description":"把失败句、语言、字尾或音素、重音、气口、保留条件和验收写进现有字段；只在本地组合文本，不调用模型。默认示例是器乐内容，请全部替换。","description_en":"Record the failed line, language, ending or phoneme, stress, breath, preserved material and acceptance checks in the available fields. It combines text locally and calls no model. Replace the instrumental example completely."}
```

## 完整案例：四小节预副歌怎样从吞字到可验收

以下为原创教学模拟，不是任何模型或声库的实测。虚构项目《借伞》目标 92 BPM、4/4，预副歌 00:18.0–00:28.5 共四小节。A0 原句是“雨把旧地址冲刷／我没带伞站在街角”，15 个音节没有气口。问题定位为：00:18.6“地址”的第二音节并入“冲”，00:21.3 的 s 被军鼓盖住，00:24.5“角”的元音释放不足。

| 版本 | 单一改动 | 检查结果 |
|---|---|---|
| A0 | 原始密度与混音，作为回退基线 | 三个时间点均可复现，不靠提升音量判断 |
| B1 | 删“旧”，改为“雨把地址｜冲刷／我没带伞｜站在街口”，14 音节并留两处气口 | Solo 中“地址”和“伞”完整；接缝不抢拍 |
| B2 | 保留 B1，只在问题短语把铺底自动化降 2 dB，军鼓降 1 dB，缩短人声混响发送 | 响度匹配后，伴奏不再盖住 s；字尾没有被效果器抹掉 |

模拟验收记录：三位听者不看字幕、随机听响度匹配的 B1/B2，均写对 B2 的 14 个音节；手机外放保留关键词，单声道没有新问题。制作人再完整听一遍，确认前后乐句、音色和 00:28.5 的收尾。此记录只示范表格如何填写；真实项目必须换成自己的听者、文件和结果，不能把合成试听当真人发音证明。

## 失败案例：越修越亮，仍然听不懂

另一位制作人听到“副歌咬字差”，同时给所有乐器加高频、给人声加强压缩、缩短字尾，再增加混响。独奏更刺激，混音更硬，手机外放仍然含混。错误在于同时改四个变量，又把亮度当成可懂度；压缩抬起弱字，也抬起了伴奏，字尾被处理链一起削掉。

修复应从 A0 开始：先确认错误来自生成还是遮蔽，再删一层冲突声部，只重生成失败句，最后用最小自动化恢复字尾。如果时间拉伸已破坏辅音，就重生成而不是继续修音。另一个常见失败是拿浏览器合成音宣布“中文发音正确”；那只能证明浏览器发出了声音，不能证明声库、口音或真人发音达标。

## 练习与验收

做六个练习。第一，用有权使用的真人录音核对 b/p、d/t、g/k 最小对立对，记录每个词尾；没有授权录音就改做朗读自测，不冒充真人证据。第二，给英文 `-s/-t/-k` 各写一句，在相同音高上比较保留与删除词尾。第三，把15音节句放到76、92、108 BPM，标出首次唱不顺处并删一个低信息字。第四，给一句英文标主重音、弱读和连读，再请目标口音审听者核对。第五，做“人声 Solo／加军鼓／加铺底”三轮遮蔽定位。第六，选一个失败句做两条局部候选，交付 A0/B1/B2 和逐句记录。

验收必须同时满足：歌词无错字、漏字、添字和重复；辅音与字尾可辨；声调、重音和词义正确；气口不破坏句法；局部接缝自然；完整歌曲无新问题；在匹配响度、耳机、单声道和手机外放下关键词仍清楚。语言或口音结论要有目标语言审听者签注，签注针对实际导出文件。最后重新打开交付文件，核对版本、起点和尾音，再进入[交付前检查](../delivery-qc/)。
:::

::: en
## Locate the failure layer first

Intelligibility is not the same as a bright vocal. It is the listener's ability to recover the words under real playback conditions. Separate four layers: incorrect text, omitted or rewritten synthesis, performance timing that removes consonants, and a mix that masks otherwise correct sounds. Subtitles can aid comprehension but do not prove that the release audio is understandable. Headphone clarity does not guarantee phone-speaker clarity.

Keep A0 and record the timestamp, intended word, heard word and playback condition before changing anything. A solo vocal reveals generation faults but misses masking; the full mix alone can make an arrangement problem look like a pronunciation problem. Hear both. The three real library works below provide vocal arrangements for mapping words, notes and phrases, but their MIDI does not sing the text and is not before-and-after diction evidence.

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"咬字检查从歌词和音节进入重音、辅音、字尾与气口，再经过局部重生成、混音检查和逐句验收。","alt_en":"Diction checks move from lyrics and syllables through stress, consonants, endings and breaths to local regeneration, mix review and line-by-line acceptance.","caption":"自绘示意图：先把词唱对，再确认它在伴奏和真实设备上仍然听得清；许可是 midicn · CC BY 4.0。","caption_en":"Original diagram: sing the words correctly first, then confirm they remain clear with accompaniment and on real playback devices; licensed by midicn under CC BY 4.0.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Consonants and endings preserve word boundaries

Consonants tell listeners where a word begins and ends. Mandarin aspiration contrasts, English final consonants and liaison often disappear before vowels do. Do not judge only whether the result “sounds similar.” Run a substitution test: place the target word at the same pitch and duration in the same accompaniment, then ask whether listeners can distinguish a minimal pair. Check Mandarin b/p, d/t and g/k; check whether English `-s`, `-t` and `-k` survive in full.

Accept endings separately. A shortened vowel, missing nasal or extremely brief stop can change meaning or glue neighbouring words together. First confirm that the note release leaves time for the ending, then inspect phoneme editing and effects. Put the sustained part of a long note on a stable vowel and retain the ending during release. Do not drag every ending longer, and do not use clipping or a gate to remove weak consonants. Where phoneme editing exists, use that tool's notation rather than treating one product's spelling as universal.

## Syllable density, stress and lexical tone

Calculate density from syllables actually sung divided by available beats, not from character count or dictionary syllables alone. Read at a natural pace, tap the beat and count how many syllables share one beat. An eighth-note grid does not guarantee an eighth-note vocal delivery: clusters, liaison and ornaments consume time. When density is excessive, delete a low-information character, choose a shorter word or rewrite the melody. “Sing faster” is not a repair plan.

Stress serves both meaning and music. A multisyllabic English word needs a primary stress, and function words should not all seize the downbeat. Mandarin keywords need a clear metric position without destroying lexical tone. Four tones need not mechanically follow every melodic rise and fall, but one character must not turn into another in the listener's ear. Divide words into primary, secondary and unstressed levels, secure the keywords first, and add decoration later. Long notes, high notes and dense sixteenth-note passages are priority stress tests.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e q q","bpm":92,"cycles":2,"label":"四拍四音节留白练习","label_en":"Four-beat, four-syllable spacing exercise","hint":"每次点击只代表一个音节拍点，不合成歌词；比较 e e q q 与八个 e 的密度，并在自己的工程里另标气口。这段声音不能证明任何语言的真人发音。","hint_en":"Each click represents a syllable position, not sung language. Compare e e q q with eight e events, then mark breaths separately in your session. This sound is not evidence of human pronunciation in any language."}
```

## Plan the breath before synthesis

A breath belongs to the lyric; it is not noise to remove afterwards. Sing the complete sentence, mark natural inhalation points, then place those marks in the melody and generation range. Syntactic boundaries are more reliable than a fixed character count. “The rain has washed the address” and a longer uninterrupted clause need different breathing and carry different semantic weight. Do not insert an artificial pause inside a phrase merely to rescue an overcrowded melody.

After generation, check whether breaths become early entries, missing breaths or abrupt gasps. Short phrases can retain a little breath for naturalness, but fast passages need fewer syllables first. Removing every breath does not create continuity. Regenerate with the preceding tail and the following half-phrase attached. The replacement word alone is insufficient: hear the seam's ending, attack and emotional continuity together.

## Language and accent are separate from timbre

Language, accent and timbre are three different things. An “accented” tag does not repair tone, stress or phonemes; a voice that resembles an accent does not prove correct target-language pronunciation. For multilingual lyrics, establish the lead language, line-by-line switches and speaker before adjusting syllables, stress and breaths for each language. Mark names, abbreviations, dialect words and polyphonic characters separately instead of leaving them to the model.

For Mandarin, have a Mandarin reviewer check tones and homophone ambiguity. For English, have a reviewer familiar with the target accent check stress, weak forms, liaison and endings. Review the actual exported vocal and record version, timestamp and incorrect word. Synthetic playback, browser speech and text-to-speech can support troubleshooting, but none proves human singing ability, accent authenticity or real-person pronunciation.

## Mix masking can hide correct words

If the solo vocal is correct but becomes unclear with accompaniment, inspect masking before rerecording. Snare, hi-hat, dense guitar and synth attacks compete with consonants in time; pads and lead lines can also occupy the midrange the voice needs. Mute suspect parts in pairs. Keep the vocal, add one instrument and identify which word recedes. That is the first conflict pair.

Remove duplication, shorten notes, automate space and only then make small EQ moves. Do not cut the same midrange block from every part or brighten everything. Reverb and doubling blur endings; stacked vocals should sit below the lead and may enter alternately. Check headphones, mono and a phone speaker, and match overall loudness when comparing. Louder is not clearer. See [Balance and Masking](../balance-and-masking-ai/).

## Turn line-by-line proofreading into a record

Use a fixed table: time range, intended lyric, heard lyric, language, error type, action, version and retest result. Name observable events such as “final t absent,” “second syllable merged into the next character” or “tone heard as another character.” Do not stop at “unnatural.” Check text first, then the solo vocal, then the accompaniment, and finally confirm that subtitles match the audio.

If one line fails, pause whole-song polishing and address the frequent source first. Repeated failures on the same ending suggest a systematic duration or phoneme-rule problem; failures only in the chorus suggest density, stacking or masking. Change one variable at a time and retain the previous version. Use the [AI Vocal Pronunciation Checksheet](../vocal-pronunciation-checksheet/) rather than repairing from memory.

## Regenerate only the failed passage

Write the invariants first: language, lyric, melody, tempo, surrounding lines and approved accompaniment. Define the smallest repair range, such as 00:21.0–00:24.8 for “I came without an umbrella / and stood at the street corner.” Leave everything outside it unchanged. If the tool can only generate a larger section, create candidates and replace the same range in the DAW, checking the common origin.

Keep at least two local candidates. Compare the failure point, hear the complete surrounding phrases, then replay verse, chorus and ending for drift in timbre, emotion, rhythm and structure. Double attacks, clicks, truncated tails or abrupt breath changes at a seam return to boundary editing; mastering must not conceal them. See the [Local Edit Repair Plan](../local-edit-repair-plan/) for a complete boundary worksheet.

```prompt-builder
{"title":"咬字修订单构建器","title_en":"Diction revision prompt builder","description":"把失败句、语言、字尾或音素、重音、气口、保留条件和验收写进现有字段；只在本地组合文本，不调用模型。默认示例是器乐内容，请全部替换。","description_en":"Record the failed line, language, ending or phoneme, stress, breath, preserved material and acceptance checks in the available fields. It combines text locally and calls no model. Replace the instrumental example completely."}
```

## Complete case: repairing a four-bar pre-chorus

This original teaching simulation is not a test of any model or voicebank. The fictional project *Borrowed Umbrella* targets 92 BPM in 4/4; its pre-chorus runs from 00:18.0 to 00:28.5 across four bars. A0 uses “雨把旧地址冲刷／我没带伞站在街角,” fifteen syllables without a breath. At 00:18.6, the second syllable of “地址” merges into “冲”; at 00:21.3, the s of “伞” is masked by snare; at 00:24.5, the vowel release of “角” is insufficient.

| Version | Single change | Check result |
|---|---|---|
| A0 | Original density and mix, retained as the rollback baseline | All three timestamps reproduce without using extra loudness as a diagnosis |
| B1 | Delete “旧”; use “雨把地址｜冲刷／我没带伞｜站在街口,” fourteen syllables with two breaths | “地址” and “伞” survive in solo; the seams do not rush |
| B2 | Keep B1; automate pad down 2 dB and snare down 1 dB only in the problem phrase, and shorten the vocal reverb send | At matched loudness, accompaniment no longer masks s; effects retain the ending |

The simulated acceptance record says three listeners, without subtitles, hear loudness-matched B1/B2 in random order and transcribe all fourteen B2 syllables. Keywords survive a phone speaker, mono adds no new fault, and the producer replays the full song to confirm surrounding phrases, timbre and the 00:28.5 ending. This record demonstrates how to fill a worksheet; a real project must substitute its own listeners, files and results. Synthetic playback is not proof of human pronunciation.

## Failure case: brighter processing, still unclear

Another producer hears “poor chorus diction” and boosts highs across the arrangement, compresses the vocal harder, shortens endings and adds reverb simultaneously. The solo becomes more exciting, the mix becomes harsher, and the phone remains muddy. Four variables changed at once, brightness replaced diagnosis, and compression raised weak words together with the accompaniment while the processing chain removed their endings.

Return to A0. Determine whether the fault came from synthesis or masking, remove one conflicting layer, regenerate only the failed line and restore the ending with the smallest automation move. If time-stretching has damaged consonants, regenerate instead of repairing further. Another common failure declares “correct Mandarin pronunciation” from browser-synthesized audio. That proves only that the browser made a sound, not that a voicebank, accent or human performance passed.

## Practice and acceptance

Complete six exercises. First, check Mandarin b/p, d/t and g/k minimal pairs with authorised human recordings and log every ending; without permission, use self-read practice and do not present it as human evidence. Second, write one English sentence for each of `-s`, `-t` and `-k`, comparing retained and deleted endings at the same pitch. Third, place a fifteen-syllable sentence at 76, 92 and 108 BPM, mark the first breakdown and delete one low-information character. Fourth, mark primary stress, weak forms and liaison in an English sentence, then ask a target-accent reviewer to check it. Fifth, diagnose masking in three passes: vocal solo, add snare, add pad. Sixth, create two local candidates for one failed line and deliver A0/B1/B2 with the line-by-line record.

Acceptance requires correct lyrics with no omissions, additions or repetitions; distinguishable consonants and endings; correct tone, stress and meaning; breaths that preserve syntax; natural local seams; no new full-song faults; and clear keywords at matched loudness on headphones, in mono and on a phone speaker. Language or accent findings need a target-language reviewer's note tied to the actual export. Reopen the delivered file, verify version, origin and tail, then proceed to [Delivery QC](../delivery-qc/).
:::
