---
id: "balance-and-masking-ai"
site: "ai"
cat: "D"
title: "平衡与遮蔽"
title_en: "Balance and Masking"
summary: "生成的声部先抢频段，再谈均衡，顺序反了只会越修越薄"
summary_en: "Generated parts fight over the same register first, so fix register and density before reaching for EQ."
level: "core"
tags: ["平衡", "遮蔽", "音区", "编曲密度"]
tags_en: ["balance", "masking", "register", "density"]
alias: ["遮蔽", "声部打架", "balance and masking"]
order: 2
links: ["[[glossary:eq]]", "[[glossary:register]]", "[[glossary:mix-bus]]"]
instances: []
sources: ["https://www.ableton.com/en/manual/mixing/", "https://www.ableton.com/en/manual/live-audio-effect-reference/"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论轨间平衡和频段遮蔽，需要在实际混音中检查声部及处理链；固定独奏或曲库MIDI不能证明多轨遮蔽诊断或均衡前后效果。"
---

::: zh
## 先问谁应该被听见

平衡不是让每条轨一样响，而是让每个段落有明确的主角。主歌里通常是歌词，副歌可能是主唱与节奏组共同成立，桥段则可以换一个关注点。遮蔽也不只是“频率撞车”：两个声部音区接近、同时起音、持续时间很长，即使主频不完全相同，也会互相遮住。

AI 编曲容易把“丰富”理解成层数。铺底、钢琴、吉他和合成器都挤在中音区，主唱又叠加多条和声，结果是每轨独奏合格，合奏没有焦点。先写清主角、支撑和装饰，再决定谁移动、降低或退出。角色不清时，均衡只是给混乱重新着色。完整工序见[混 AI 分轨](../mixing-ai-stems/)。

## 遮蔽有三层，不只一个频段

**频率冲突**来自能量集中。200–500 Hz 的厚与 1–4 kHz 的辨识度只是常见排查入口，不是每首歌的固定答案；实际范围随音高、音色和编曲改变。**音区冲突**来自音符本身靠近，换音色未必能解决。**时间冲突**来自同时起音、共同延音和相同律动，长铺底压住短句尤其明显。

判断时把可疑声部成对静音：保留 A，加入 B，再保留 B，加入 A。若加入后关键信息明显后退，就找到了冲突对；不要只盯频谱图上的一个峰。随后分别改变音区、音长和电平，找出最小有效动作。很多时候，缩短一个和弦比继续衰减某个频率更有效。

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"平衡与遮蔽检查从声部角色、音区和时间重叠开始，经过电平、动态与均衡，再回到合奏、单声道和手机外放验证。","alt_en":"Balance and masking checks move from part roles, register and timing overlap through level, dynamics and EQ, then return to ensemble, mono and phone-speaker verification.","caption":"自绘示意图：先解除角色、音区与时间冲突，再让均衡处理剩余问题；许可为 midicn · CC BY 4.0。","caption_en":"Original diagram: resolve role, register and timing conflicts before EQ handles what remains; licensed by midicn under CC BY 4.0.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 先排声部角色，再排音区

给每件乐器写一句角色：主唱负责词义，主音负责记忆点，贝斯负责和声底部，鼓负责推进，铺底负责气氛。角色相同的两条轨不要默认同时全力演奏。主歌装饰可以只在句尾出现，副歌再增加响应；桥段减一层，往往比全程堆满更有层次。

再做按段落记录的音区表。若主唱与钢琴、吉他在同一句都密集落在中音区，优先删重复和弦音、用更疏的 voicing、把伴奏移八度或让两件乐器轮奏。移八度后重听和声与音色：低八度可能撞贝斯，高八度可能刺耳。密度控制见[编曲控制](../arrangement-control/)。

时间也属于编排。让铺底避开主唱字头、缩短和弦尾音、删掉与主音同拍的点缀，都能释放空间。错开起音不是随机移动所有轨；先确认演奏意图，保持节奏组对齐，只改确有遮蔽的声部。

## 电平、自动化与动态各管一件事

先关处理，保留导入时的相对关系，用固定增益避免削波。从主唱或主奏开始建立平衡，再加鼓与贝斯，最后加和声、铺底和装饰。推子决定声部是否在场，自动化决定何时在场，压缩决定已有动态怎样变化，三者不能互相替代。

主歌到副歌的层次先用音量自动化写出，不要让压缩器先拉平。字与字、击打与击打之间用片段增益整理；持续过响的短语再从少量压缩开始。素材若已被严重限平，应换动态更好的分轨或重做演奏，后期不能凭空恢复呼吸。

均衡放在这些决定之后，只对合听仍成立的冲突做小幅、窄范围衰减。不要给所有轨切同一块中频，也不要靠提升 4 kHz 让一切变清楚。侧链适合持续竞争，例如铺底在整句人声期间退让；短促遮蔽通常用自动化更自然。

## AI 分轨要先排除“假冲突”

分轨可能直接来自生成工程，也可能由模型分离。前者能按声部编辑，后者常带原混音残余：主唱尾音留在“其他”里，镲片渗入钢琴，贝斯泛音被分走。这部分浑浊来自分离，继续均衡可能同时伤害两轨。

先 Solo 找残余，再合听判断它是否影响主角；比较分轨相加与原候选，检查相位、偏移和缺失声部。关键声部残留或失真时，应重新分离、索取导出或重生成，不用门限切碎可懂人声。只有立体声成品仍可诊断遮蔽，但编辑空间有限。验收见[分轨验收表](../stem-acceptance-sheet/)与[单声道兼容](../mono-check-ai/)。

## 完整案例：修好一首副歌，不修薄整首歌

虚构项目《雨后的路口》为 100 BPM、4/4、A 小调。主歌 1–16 小节，副歌 17–32 小节，桥段 33–40 小节，末副歌 41–56 小节。工程含主唱、主音合成器、电钢琴、吉他、铺底、贝斯和鼓组七组可编辑声部。原始版本副歌很大，却听不清主唱，手机外放时只剩闷响。

| 步骤 | 诊断 | 修改与验收 |
|---|---|---|
| 定角色 | 主唱、主音、电钢琴和吉他在副歌同时抢中音区 | 主唱负责词，主音负责钩子；电钢琴改为句首和弦，吉他在主音空隙回应 |
| 调音区 | 电钢琴与铺底都在主唱下方密集延音 | 电钢琴减少低于 C4 的和弦音，铺底避开主唱字头，不改主唱音高 |
| 调时间 | 三层和弦在同一拍起音并一直延到句尾 | 缩短铺底释放，删去与主音同拍的吉他点缀，节奏组保持对齐 |
| 调电平 | 副歌全部声部一起上升，主唱没有增加 | 主歌铺底自动化降 3 dB，副歌不再整体推响，主唱保持稳定 |
| 做动态与 EQ | 主唱个别响词突出，电钢琴仍有局部浑浊 | 主唱只做约 1–2 dB 的峰值控制；电钢琴在确认的冲突处衰减约 2 dB |
| 复查 | 单声道主音变薄，手机外放低频过多 | 收窄主音的宽度效果，降低铺底低频发送，不继续加亮主唱 |

修改后，主歌保留空间，副歌靠删层与轮奏增加冲击，而不是更响。三位听者随机对比响度匹配的 A/B，均认为修改版主唱更易懂；单声道中主音与主唱没有消失。结论不是参数通用，而是角色、音区、时间和电平必须先成立。

## 失败案例：越修越亮，却越来越不清楚

另一位制作人拿到同一工程，先把每轨 Solo，觉得每件都不够亮，于是给所有乐器提升高频，又把铺底、吉他和电钢琴都在 300 Hz 附近切一刀，最后用总线限幅把响度推高。耳机里暂时更刺激，手机外放却更闷，主歌变薄，副歌人声发硬，桥段还出现明显抽吸。

问题出在四处：用独奏标准决定合奏音量；把不同声部的厚度当成同一频率问题；在角色与自动化之前压缩；用响度提升冒充清晰度。修复应回到未处理版本，先恢复被切掉的必要低频，撤回普遍高频提升，再按段落重做主角与自动化。若限幅已破坏文件，就从预母带重新导出。这个失败说明，处理数量不是专业程度，撤销错误比继续叠插件更重要。

## A/B 对照：别把更响当成更清楚

修改前保存 A0，每次只改一个主要变量并另存 B1、B2。对照片段至少包含主歌、副歌和桥段，长度统一；匹配整体响度，随机播放顺序，最好隐藏版本名。先判断主唱是否易懂、钩子是否突出、段落是否更有层次，再描述音色，不先看 meters。

分别在可靠耳机或音箱、单声道和手机扬声器上复查。单声道用于发现宽度处理与相位造成的损失；手机外放用于检查中低频过度堆积和小扬声器无法重放的元素。关键信息若只能在大音箱上成立，就仍未完成。对照方法见[盲听测试](../blind-listening-tests/)。

## 修改顺序与练习

推荐顺序是：备份与验收 → 关处理听原曲 → 写角色表 → 整理增益 → 删层、移音区、改音长 → 推子与段落自动化 → 片段增益与必要动态 → 针对性均衡或侧链 → 空间处理 → 单声道、手机、A/B 与完整曲复查。每一步若让关键声部变薄或让段落变平，就撤回，不带着错误进入下一步。

练习选一段有权使用的 8–16 小节多轨素材。第一轮不听 EQ，只列角色和冲突对，完成一次删层或音区修改；第二轮只做电平与自动化，区分主歌、副歌的注意力；第三轮处理残余频率冲突，做响度匹配的随机 A/B。每轮记录时间点、动作、改善和副作用，最后验收单声道与手机外放。

交付平衡表、A0/B1/B2 三个版本和两段同长度对照音频。通过标准是：另一人看不到处理链也能指出每段主角，主唱或主奏在三种播放条件下都成立，修改版没有靠整体变响取胜。这才是在解决遮蔽，而不是只增加插件。
:::

::: en
## Ask who should be heard first

Balance does not mean making every track equally loud. It means giving each section a clear focus. Lyrics usually lead a verse; chorus impact may come from the voice and rhythm section together; a bridge can redirect attention. Masking is not only “frequency collision”. Parts also mask each other when their registers overlap, their attacks coincide and their notes sustain together, even if their strongest frequencies differ.

AI arranging often translates “rich” into “more layers”. Pad, piano, guitar and synth all gather around the midrange while vocal harmonies multiply, so every part passes a solo test but the combination has no focus. Write down the lead, support and decoration for the section before deciding who moves, drops or leaves. Without clear roles, EQ merely recolours the confusion. See [mixing AI stems](../mixing-ai-stems/) for the full sequence.

## Masking has three layers, not one frequency

**Frequency conflict** comes from concentrated energy. The 200–500 Hz body and 1–4 kHz presence ranges are useful starting points, not universal answers; pitch, timbre and arrangement change the real ranges. **Register conflict** comes from nearby notes, and changing timbre may not solve it. **Timing conflict** comes from shared attacks, sustains and rhythmic placement. A long pad pressing on short vocal phrases is a common example.

Isolate pairs. Keep A and add B, then keep B and add A. If a key phrase recedes when the second part enters, you have found a conflicting pair; do not chase one spectrum peak alone. Change register, duration and level separately, then use the smallest effective move. Shortening a chord often helps more than another frequency cut.

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"平衡与遮蔽检查从声部角色、音区和时间重叠开始，经过电平、动态与均衡，再回到合奏、单声道和手机外放验证。","alt_en":"Balance and masking checks move from part roles, register and timing overlap through level, dynamics and EQ, then return to ensemble, mono and phone-speaker verification.","caption":"自绘示意图：先解除角色、音区与时间冲突，再让均衡处理剩余问题；许可为 midicn · CC BY 4.0。","caption_en":"Original diagram: resolve role, register and timing conflicts before EQ handles what remains; licensed by midicn under CC BY 4.0.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Assign roles before registers

Give every instrument one job: the vocal carries meaning, the lead hook carries memory, bass anchors harmony, drums propel, pad supplies atmosphere. Two parts with the same job should not automatically play at full intensity together. A verse decoration can appear only at phrase ends; responses can enter in the chorus; removing a layer in the bridge can create more shape than filling every bar.

Then map registers by section. If vocal, piano and guitar all crowd the midrange in the same phrase, remove duplicate chord tones, use a wider voicing, move accompaniment by an octave or alternate the parts. After an octave move, recheck harmony and timbre: downward can collide with bass, upward can create a new harshness. For density at the arrangement stage, see [arrangement control](../arrangement-control/).

Timing is arrangement too. Keep the pad away from vocal attacks, shorten chord releases and remove decoration that duplicates the hook on the same beat. Offsetting attacks is not random nudging across the session. Preserve the intended performance and rhythm-section alignment, changing only parts with a confirmed masking problem.

## Level, automation and dynamics do different jobs

Bypass processing, retain the imported relationships and use fixed gain to prevent clipping. Build balance from the vocal or lead, add drums and bass, then harmony, pad and decoration. Faders decide whether a part is present; automation decides when it is present; compression shapes dynamics that already exist. One cannot replace another.

Write section energy with volume automation before using compression to flatten it. Use clip gain for small differences between words or hits; when a sustained phrase remains too strong, begin with modest compression. If the source is already heavily limited, seek a more dynamic stem or performance rather than expecting post-production to restore breath.

EQ follows those decisions. Attenuate only conflicts that remain in context, with small, narrow moves that survive listening. Do not cut the same midrange block from every track or make everything clear by boosting 4 kHz. Sidechain suits a sustained competitor, such as a pad yielding throughout a vocal line; short, occasional conflicts usually respond more naturally to automation.

## Rule out false conflicts in AI stems

Stems may come directly from a generated session or from model separation. The former can be edited by part; the latter often contains residue from the original mix. Vocal tails remain in “other”, cymbals leak into piano and bass harmonics move elsewhere. Some cloudiness comes from separation rather than the arrangement, and further EQ may damage both tracks.

Solo to locate residue, then hear it in context. Compare the stem sum with the original candidate and check phase, offsets and missing parts. When residue or distortion compromises an essential part, re-separate, request another export or regenerate; do not use a gate to chop intelligible vocals into fragments. With only a stereo master you can diagnose masking, but editing options remain limited. See the [stem acceptance sheet](../stem-acceptance-sheet/) and [mono compatibility](../mono-check-ai/).

## Complete case: repair the chorus without thinning the song

The fictional project *After the Rain* runs at 100 BPM in 4/4 and A minor. Bars 1–16 are the verse, 17–32 the chorus, 33–40 the bridge and 41–56 the final chorus. Seven editable groups contain vocal, lead synth, electric piano, guitar, pad, bass and drums. The original chorus feels large but obscures the vocal; on a phone it becomes a dull roar.

| Step | Diagnosis | Change and acceptance |
|---|---|---|
| Assign roles | Vocal, lead, piano and guitar compete for the midrange | Vocal carries words, lead carries the hook; piano plays opening chords, guitar answers in lead gaps |
| Change register | Piano and pad sustain densely below the vocal | Remove piano chord tones below C4, keep pad releases away from vocal attacks, leave vocal pitch intact |
| Change timing | Three chord layers attack together and sustain to phrase ends | Shorten pad releases, remove guitar decoration on the hook, keep rhythm section aligned |
| Set levels | Every chorus part rises while the vocal does not | Automate verse pad down 3 dB; stop raising the whole chorus and hold the vocal steady |
| Shape dynamics and EQ | A few vocal words dominate; piano remains locally muddy | Limit only about 1–2 dB on vocal peaks; attenuate the confirmed piano conflict by about 2 dB |
| Recheck | Lead thins in mono; phone has excessive low end | Narrow the lead width effect, reduce low-frequency pad send, do not brighten the vocal further |

The verse now breathes and the chorus gains impact through subtraction and alternation rather than greater loudness. Three listeners compare loudness-matched A/B versions in random order and all find the revised vocal easier to understand. Lead and vocal survive mono. These numbers are not presets; the result depends on establishing roles, register, timing and level first.

## Failure case: brighter processing, less clarity

Another producer solos every track, decides each needs more brightness, boosts high frequencies across the arrangement and cuts around 300 Hz from pad, guitar and piano. Bus limiting then raises loudness. Headphones sound more exciting at first, but the phone gets duller, the verse thinner, the chorus vocal harsher and the bridge starts pumping.

Four mistakes caused this: judging ensemble levels by solo impressions; treating every part’s body as one frequency problem; compressing before roles and automation; and mistaking loudness for clarity. Return to the untreated version, restore necessary low end, remove broad high-frequency boosts and rebuild section focus with automation. If limiting has damaged the file, export again from the pre-master. Undoing the mistake is better than adding more plug-ins.

## A/B testing: louder is not clearer

Save A0 before changes, alter one main variable per B1 or B2 version and keep each new state. Use matching passages from verse, chorus and bridge with equal duration. Match overall loudness, randomise order and hide version names where possible. Judge vocal intelligibility, hook prominence and section contrast before discussing timbre or looking at meters.

Recheck on reliable headphones or monitors, in mono and on a phone speaker. Mono reveals cancellation and width-related loss; a phone reveals low-mid congestion and elements the device cannot reproduce. If essential information works only on large monitors, the job is unfinished. See [blind listening tests](../blind-listening-tests/).

## Revision order and exercise

Use this order: back up and accept → hear the untreated mix → map roles → organise gain → delete, revoice or shorten parts → set faders and section automation → use clip gain and necessary dynamics → apply targeted EQ or sidechain → add space → recheck mono, phone, A/B and the full song. If a step thins an essential part or flattens a section, undo it before continuing.

Choose 8–16 bars of authorised multitrack material and loop three passes. In pass one, ignore EQ, list roles and conflicting pairs, and make one deletion or register change. In pass two, use only level and automation to give verse and chorus different focus. In pass three, address residual frequency conflict and run a loudness-matched, randomised A/B. Record timestamp, action, improvement and side effect for every pass.

Deliver a balance map, A0/B1/B2 sessions and two equal-length comparison excerpts. Pass when another listener can identify each section’s focus without seeing the processing chain, the vocal or lead survives all three playback conditions, and the revision does not win merely by being louder. That is masking control rather than plug-in accumulation.
:::
