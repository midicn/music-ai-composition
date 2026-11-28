---
id: "model-minimax-music"
site: "ai"
cat: "I"
title: "MiniMax Music"
title_en: "MiniMax Music"
summary: "按账户权限选择服务或开放权重路线，核对版本与导出。"
summary_en: "Check access separately for existing API accounts, MiniMax Audio and open-weight Music 3."
level: "core"
tags: ["模型档案", "中文歌曲", "API", "整曲生成"]
tags_en: ["model profile", "Chinese songs", "API", "full-song generation"]
alias: ["MiniMax Music", "MiniMax 音乐", "海螺音乐"]
order: 206
model_vendor: "MiniMax"
model_form: "服务 / 开放权重"
model_input: ["歌词", "文本（其他输入依入口核对）"]
model_output: ["音频"]
model_licence: "在线服务、代码和模型权重分别适用对应条款，使用前核对所选版本"
model_verified: "2026-11-03"
links: ["[[glossary:stems]]", "[[glossary:tempo]]", "[[instrument:polysynth]]"]
instances: []
sources:
  - https://platform.minimax.io/docs/guides/models-intro
  - https://www.minimax.io/blog/minimax-music-3-0-next-generation-open-weights-production-ready-versatile-music-model
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍MiniMax音乐服务，需要核对模型版本、API账户开放范围与部署路线；普通MIDI不是服务输出，也不能证明当前接口可向新用户开放或实际生成规格。"
---

::: zh
## 读者前提与学习目标

前提：你能读官方模型页与服务条款，手上有一份有权使用的歌词和项目需求单；不需要已开通付费 API。学完后你应该能分清存量付费 API、MiniMax Audio 与开放权重 Music 3 三条路线，为每条记录版本、入口与导出规格，并用一次短样验收判断哪条适合当前任务。本页把官方声明、编辑实测与编辑推断分开写：版本与开放范围来自官方页面，验收步骤是可复算的操作，选型结论是推断，均按核验日 2026-11-03 记录，不作永久承诺。

## 先确认能用哪条路线

官方模型页注明：自 2026 年 8 月 20 日起，音乐和歌词的付费 API 不再向新用户开放；已有付费用户可继续使用，所列免费音乐 API 停用。这是官方声明，新用户应先核对 MiniMax Audio 或开源 Music 3 路线，不能把 API 当作默认可用入口。

| 路线 | 开始前核对 |
|---|---|
| 存量付费 API | 当前账号是否仍有访问权限、端点和模型标识、计费与返回文件 |
| MiniMax Audio | 实际界面的生成与编辑功能、账号可用范围、导出和服务条款 |
| Music 3 开放权重 | 模型卡、代码与权重许可、部署说明和运行资源 |

三个入口不共用一张功能表。某个接口接受参考音频，不代表另一个入口也接受；网页能导出的文件，也不能直接推定为 API 返回内容。档案读法可参照[模型卡怎么读](../model-cards/)。

## 可执行步骤

1. 写需求单：用途、时长、段落、语言、交付格式与验收人，参见[配乐时间表](../music-brief-template/)。
2. 选路线：按账号权限在三条中选一条，记录入口名称与核验日期。
3. 准备输入：使用有权使用的歌词与描述，保存原文与版本。
4. 生成短样：十五到三十秒，记录实际模型标识、歌词、描述和生成时间。
5. 逐句核对：标出段落进入、漏字、尾音与音色一致性。
6. 检查文件：格式、实际时长、采样率、尾音、可否分轨或导出 MIDI。
7. 决定接续：能进 DAW 修改就归档原始返回，否则换路线重做。

## 图示：三条路线怎么选

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次短样验收

一段三十秒中文流行短样，歌词为中文。先确认账号仍属存量付费 API，记录端点与模型标识；生成后逐句核对，发现第二段进拍晚一拍、一句尾音被截断，于是保留原始返回，改为在 DAW 里裁切而不是重跑。核对分轨时发现当前入口只返回立体声，便把分轨交付标为不满足，退回需求单改范围。

| 检查项 | 记录值 | 判定 |
|---|---|---|
| 账号权限 | 存量付费 API 仍可用 | 成立 |
| 模型标识 | 按实际返回记录 | 成立 |
| 歌词 | 逐句无漏字 | 成立 |
| 段落进入 | 第二段晚一拍 | 需修 |
| 分轨 | 仅立体声 | 不满足 |

## 失败案例与排查

- 新用户默认 API 可用：按官方声明改查 MiniMax Audio 或 Music 3，不沿用旧教程。
- 把网页导出当 API 返回：分别检查两个入口的文件属性与参数。
- 把立体声当分轨：逐个打开导出文件，确认是否真有独立轨。
- 重试造成重复任务：重试前先查任务状态与计费规则。
- 权利状态不清：在线服务条款与开放权重许可分别核对；账号能生成，不等于输入和输出用途都已获许可。
- 把条款写成永久承诺：版本、价格、许可与隐私都写核验日，不写成长期不变。

## 练习与验收标准

用一段有权使用的歌词，在上述三条路线中选一条做一次短样验收，交付需求单、参数记录、逐句核对表与文件属性表。验收标准是：路线与账号权限对应；写明实际模型标识与核验日；逐句问题有时间点；分轨或 MIDI 逐文件核验；原始返回与交付文件分开归档；权利与隐私按当前条款记录，不写永久承诺。做到这些，你比较的才是当前可用入口，而不是旧教程里的默认假设。
:::

::: en
## Prerequisites and learning goals

You can read the official model page and service terms, and you have lyrics you are allowed to use plus a project brief; paid API access is not required. By the end you should be able to tell apart three routes, the existing paid API, MiniMax Audio and open-weight Music 3, record version, entry point and export spec for each, and run one short-sample acceptance to decide which fits the task. Official claims, editorial tests and editorial inferences are written separately: versions and availability come from official pages, the acceptance steps are reproducible operations, and the selection conclusion is an inference. All are dated 2026-11-03 and are not permanent commitments.

## Establish which route is available

The official models page states that from August 20, 2026, paid Music Generation and Lyrics Generation APIs are no longer offered to new users. Existing paying users can continue, while the listed free music APIs are discontinued. This is an official claim: new users should check MiniMax Audio or the open-weight Music 3 route instead of assuming API access.

| Route | Check before starting |
|---|---|
| Existing paid API access | Account eligibility, current endpoint and model identifier, billing and returned files |
| MiniMax Audio | Actual generation and editing controls, account availability, exports and service terms |
| Music 3 open weights | Model card, code and weight licences, deployment instructions and resources |

Do not share one capability table across all three routes. An audio-reference input on one endpoint does not establish that another entry accepts it, and browser exports do not define API responses. Use [how to read a model card](../model-cards/) as a reference for profiles.

## Executable steps

1. Write the brief: purpose, duration, sections, language, delivery format and acceptance owner; see the [music brief](../music-brief-template/).
2. Pick a route: choose one of the three by account eligibility and record the entry name and verification date.
3. Prepare inputs: use lyrics you are allowed to use and keep the original text and version.
4. Generate a short sample of fifteen to thirty seconds, recording the actual model identifier, lyrics, description and time.
5. Check line by line: mark section entries, missing words, tails and voice consistency.
6. Inspect the file: format, measured duration, sample rate, tails, and whether stems or MIDI are available.
7. Decide the handoff: if it can be edited in a DAW, archive the original response; otherwise change route and retry.

## Diagram: choosing a route

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one short-sample acceptance

A thirty-second Chinese pop sample uses Chinese lyrics. First confirm the account is still on the existing paid API and record the endpoint and model identifier. After generation, check line by line: the second section enters one beat late and one line's tail is cut off, so keep the original response and trim in the DAW instead of rerunning. When checking stems, the current entry returns only stereo, so mark stem delivery as unmet and send the brief back for a scope change.

| Check | Recorded value | Verdict |
|---|---|---|
| Account eligibility | Existing paid API still available | Valid |
| Model identifier | Recorded from actual response | Valid |
| Lyrics | No missing words line by line | Valid |
| Section entry | Second section one beat late | Needs repair |
| Stems | Stereo only | Unmet |

## Failure cases and troubleshooting

- New users assume the API is available: follow the official statement and check MiniMax Audio or Music 3 instead of reusing old tutorials.
- Browser exports mistaken for API responses: check file properties and parameters at the two entries separately.
- Stereo mistaken for stems: open every exported file and confirm real independent tracks.
- Retries create duplicate jobs: check task state and billing rules before retrying.
- Rights status unclear: check online service terms separately from open-weight licences; account access alone does not clear input material or every intended use.
- Terms written as permanent promises: date version, price, licence and privacy records, and do not present them as fixed forever.

## Exercise and acceptance criteria

Using lyrics you are allowed to use, run one short-sample acceptance on one of the three routes. Submit the brief, parameter record, line-by-line check and file properties. Pass when the route matches account eligibility; the actual model identifier and verification date are written down; each line problem has a time point; stems or MIDI are checked file by file; original responses and delivery files are archived separately; and rights and privacy follow current terms with no permanent promises. Then you are comparing the entry actually available today, not the default assumption in an old tutorial.
:::
