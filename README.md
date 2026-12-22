<div align="center">

<img src="assets/cover_5x2.png" alt="Awesome Claude Opus 5.6 Banner" width="100%">

# Awesome Claude Opus 5.6 (`awesome-opus5-6`)

**收录 Claude Opus 5.6 正式发布后黄金 18 小时内全网最经典、最硬核的 28 个实测作品、原版提示词与可直玩演示**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Cases](https://img.shields.io/badge/精选案例-28_个-D97757)
![Verbatim Prompts](https://img.shields.io/badge/原版提示词-11_条-2ea44f)
![Live Demos](https://img.shields.io/badge/可直接试玩-9_个-6b4eff)
![Verified](https://img.shields.io/badge/全链接实测核验-2026--12--22-111111)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

**简体中文** · [English](README_EN.md) · [结构化数据 JSON](data/cases.json) · [官方 `CLAUDE.md` 调优模板](prompts/CLAUDE-opus-5.6-template.md)

</div>

---

## 为什么做这个仓库？

2026 年 12 月 21 日深夜（北京时间 12 月 22 日凌晨），Anthropic 正式发布 **Claude Opus 5.6** 与 **Claude Sonnet 5.6**，并同步推出 **Claude 3D Builds**、Artifact 摄像头权限与 2 倍假日额度（12 月 21 日至 1 月 3 日）。

过去 18 小时里，X、GitHub 和 Reddit 上涌现了数百个令人头皮发麻的实测作品：有人用 20 个子智能体 44 分钟在单文件 HTML 里造出 216 万三角面的雨夜射击游戏；有人写 7 个词就长出能坐火车、零点放烟花的微缩星球；还有人让它手写气流仿真，一句词纯代码渲染出 236 万播放的雨夜 F1 赛车大片。

但刷完时间线最大的痛点是：**好作品分散在几百条推文里、真假提示词混在一起、不少早期偷跑测试和正式版混杂。**

这个仓库严格锁定 **正式发布后 ~18 小时窗口（2026-12-21 19:30 UTC — 2026-12-22 12:00 UTC）**，逐条实测核验了实时播放/点赞/收藏数据与外部链接存活，并**严格区分**：
- ✅ **原版提示词（Verbatim Prompt）**：直接取自原作者推文或回复，一字不改；
- 🎯 **可复现参考提示词（Reproducible Prompt）**：作者未贴全文时，严格按其公开管线与参数整理，绝不冒充原词。

## Opus 5.6 核心跃迁速览（2026-12-21 官方发布要点）

| 维度 | 核心变化 |
| :--- | :--- |
| **空间与 3D 推理大跃迁** | `BenchCAD 2.1` 从 Opus 5.5 的 **65.3%** 飙升至 **91.4%**，同步推出 **Claude 3D Builds**（支持导出 STL / 3MF / STEP 直接 3D 打印） |
| **价格与上下文** | API 定价维持不变：Opus 5.6 **\$4 / \$20**（每百万输入/输出 Token），Sonnet 5.6 **\$2 / \$10** 并成为免费版默认模型；支持 1M 上下文 |
| **假日双倍额度** | 2026 年 12 月 21 日至 2027 年 1 月 3 日，付费订阅用户享最高 **2x 用量额度** |
| **工程与安全双刃剑** | 长周期多子智能体（Subagents）协作极其稳健，但也更爱“过度自检重跑测试”；同时首次触及 **CB-2** 生物安全阈值，部分灰区技术请求护栏偏严 |

---

## 目录导航

- [🏆 一、官方里程碑与历史级标杆（4 个）](#-一官方里程碑与历史级标杆)
- [🎮 二、点开就能玩的 3D 游戏与开放世界（7 个，全附实测可用链接）](#-二点开就能玩的-3d-游戏与开放世界)
- [🎬 三、纯代码直出电影短片与商业级动效（7 个）](#-三纯代码直出电影短片与商业级动效)
- [🧊 四、空间物理仿真、3D Builds 与跨引擎管线（7 个）](#-四空间物理仿真3d-builds-与跨引擎管线)
- [🎨 五、脑洞交互前端与硬核系统工程（3 个）](#-五脑洞交互前端与硬核系统工程)
- [📦 六、同期必装的 4 个硬核开源仓库与官方调优法则](#-六同期必装的-4-个硬核开源仓库与官方调优法则)

---

## 🏆 一、官方里程碑与历史级标杆

> 完整可复制提示词库见：[`prompts/01-official-and-benchmarks.md`](prompts/01-official-and-benchmarks.md)

| 编号 | 作品与核心看点 | 作者 & 18h 实时热度 | 提示词 | 直达链接 |
| :---: | :--- | :--- | :---: | :--- |
| **OP56-01** | **鹈鹕骑自行车 · 2026 年初 vs 年底史诗对比（Opus 4.5 vs 5.6）**<br><sub>Anthropic 负责人同题盲测：完全没给剧情和配乐，Opus 5.6 自己调用 Blender 与本地工具编导出完整 3D 短片，18 小时狂揽 188 万浏览、7,287 收藏。</sub> | `@alexalbert__`<br><sub>👀 1.88M · ❤️ 2.6万 · 🔖 7,287</sub> | ✅ 原版 | [原帖](https://x.com/alexalbert__/status/2135100921264971953) · [提示词](prompts/01-official-and-benchmarks.md) |
| **OP56-02** | **红杉林一镜直钻原子：95 秒纯代码跨尺度缩放模拟**<br><sub>Anthropic 官方演示 Opus 5.6 空间感知跃迁：无剪辑连续缩放，从晨曦红杉林一路穿透树叶细胞直抵微观原子，自带动态比例尺。</sub> | `@claudeai`<br><sub>👀 1.25M · ❤️ 9,247 · 🔖 2,133</sub> | 🎯 复现 | [原帖](https://x.com/claudeai/status/2135097194029949001) · [提示词](prompts/01-official-and-benchmarks.md) |
| **OP56-03** | **26 个英文字母自学跨房间并展开竞速（物理仿真）**<br><sub>官方重点推荐实验（@TylerNishida）：26 个几何形状各异的字母在真实物理引擎里通过试错演化出独特步态，随后同场竞速。</sub> | `@claudeai`<br><sub>👀 51.5万 · ❤️ 7,205 · 🔖 1,176</sub> | 🎯 复现 | [原帖](https://x.com/claudeai/status/2135145195868155910) · [提示词](prompts/01-official-and-benchmarks.md) |
| **OP56-04** | **144 片拼图纯看屏 + 鼠标 Computer Use 实测（5/5 全通关）**<br><sub>Opus 5.6 视觉空间能力直通桌面操作：同限时下 5 次实测全部在 13–17 分钟内拼完，而 Opus 5.5 一次都没完成。</sub> | `@claudeai`<br><sub>👀 74.2万 · ❤️ 4,621 · 🔖 464</sub> | 🎯 复现 | [原帖](https://x.com/claudeai/status/2135097195284324682) · [提示词](prompts/01-official-and-benchmarks.md) |

<details>
<summary>📋 点击直接展开本分类「原作者原版提示词」速查</summary>

**OP56-01 · 鹈鹕骑自行车 · 2026 年初 vs 年底史诗对比（Opus 4.5 vs 5.6）**（@alexalbert__）
```text
A pelican riding a bicycle. Take it as far as it can possibly go.

[Author setup note: plus details on available tools such as CPUs and open-source libraries like Blender. No storyline or music instructions were provided.]
```

</details>

## 🎮 二、点开就能玩的 3D 游戏与开放世界

> 完整可复制提示词库见：[`prompts/02-playable-3d-games.md`](prompts/02-playable-3d-games.md)

| 编号 | 作品与核心看点 | 作者 & 18h 实时热度 | 提示词 | 直达链接 |
| :---: | :--- | :--- | :---: | :--- |
| **OP56-05** | **Ruhrside：把德国老家直接建成海陆空开放世界沙盒**<br><sub>不卷一句话玩具，直接拿开放地图数据把故乡米尔海姆做成能步行、开车、开船、开飞机的真实可玩开放世界！</sub> | `@felixrieseberg`<br><sub>👀 18.1万 · ❤️ 2,965 · 🔖 1,633</sub> | 🎯 复现 | [原帖](https://x.com/felixrieseberg/status/2135104418165211159) · [在线/源码](https://ruhrside.com/play/) · [提示词](prompts/02-playable-3d-games.md) |
| **OP56-06** | **摄像头体感滑雪游戏（Claude Artifact 首次调用摄像头！）**<br><sub>借助 Claude Artifact 刚刚开放的摄像头权限，直接歪身子体感控制单板滑雪过弯，点开链接就能玩！</sub> | `@maxleiter`<br><sub>👀 14.7万 · ❤️ 1,343 · 🔖 876</sub> | 🎯 复现 | [原帖](https://x.com/maxleiter/status/2135110195638628677) · [在线/源码](https://claude.ai/artifact/RcbnU7bwzvEfy3DLerYxSz) · [提示词](prompts/02-playable-3d-games.md) |
| **OP56-07** | **20 个子智能体 44 分钟造出凌晨 2 点霓虹暴雨写实射击游戏**<br><sub>仅消耗 Ultra 周额度 4%！单文件 42MB HTML，全场景 216 万三角面（单把步枪 15.4 万面），连枪声雨声和自动演示 Bot 全由代码生成。</sub> | `@dummerspast39`<br><sub>👀 8.4万 · ❤️ 886 · 🔖 372</sub> | 🎯 复现 | [原帖](https://x.com/dummerspast39/status/2135111025188065743) · [在线/源码](https://claude.ai/artifact/BTZFEzbxvXG497n3DkDDu2) · [提示词](prompts/02-playable-3d-games.md) |
| **OP56-08** | **Off the Page：手搓光线追踪把温哥华 6,000 栋建筑变成铅笔素描滑板世界**<br><sub>不用 Blender/Three.js 常规路线，直接手写自定义光追渲染 6,000+ 真实建筑与房间，滑板特技与敌人能把写实光追世界实时切换成铅笔素描世界！</sub> | `@danluu`<br><sub>👀 2.5万 · ❤️ 433 · 🔖 268</sub> | 🎯 复现 | [原帖](https://x.com/danluu/status/2135251978267840560) · [在线/源码](https://danluu.com/game/vancouver/) · [提示词](prompts/02-playable-3d-games.md) |
| **OP56-09** | **Times Table：随时切换年代与游戏类型的跨时代神游（Ethan Mollick）**<br><sub>沃顿商学院教授 Ethan Mollick 仅用一句话开题，3.5 小时产出完整可玩游戏，玩法和画风随年代与游戏类型实时切换！</sub> | `@emollick`<br><sub>👀 3.2万 · ❤️ 208 · 🔖 112</sub> | ✅ 原版 | [原帖](https://x.com/emollick/status/2135099327836024869) · [在线/源码](https://play-times-table.netlify.app/) · [提示词](prompts/02-playable-3d-games.md) |
| **OP56-10** | **HARROW：118.8MB 单文件 HTML 里的 770 万面 WebGPU 科幻生存恐怖大作**<br><sub>9 个子智能体自治 5.5 小时：8 章节、断肢战斗、173 个 3D 资产、手写 WGSL 延迟渲染管线、121 种程序化音效，零外部下载素材！</sub> | `@TokenGremlin`<br><sub>👀 1.9万 · ❤️ 318 · 🔖 128</sub> | 🎯 复现 | [原帖](https://x.com/TokenGremlin/status/2135207447035854885) · [在线/源码](https://opengame.io/g/z7fcke5zr5) · [提示词](prompts/02-playable-3d-games.md) |
| **OP56-11** | **Sunward：1 小时零游戏引擎纯代码造出 3D 骑行冒险游戏**<br><sub>单条提示词 1 小时直出，不靠 Unity/Unreal，所有风景模型与环境音全由原始代码生成，浏览器打开即骑。</sub> | `@TokenGremlin`<br><sub>👀 6,312 · ❤️ 130 · 🔖 26</sub> | 🎯 复现 | [原帖](https://x.com/TokenGremlin/status/2135240118151852128) · [在线/源码](https://opengame.io/g/kmya55wykd) · [提示词](prompts/02-playable-3d-games.md) |

<details>
<summary>📋 点击直接展开本分类「原作者原版提示词」速查</summary>

**OP56-09 · Times Table：随时切换年代与游戏类型的跨时代神游（Ethan Mollick）**（@emollick）
```text
a game that combines both history AND genre as playable elements that impact gameplay and graphics.
```

</details>

## 🎬 三、纯代码直出电影短片与商业级动效

> 完整可复制提示词库见：[`prompts/03-code-to-video-and-motion.md`](prompts/03-code-to-video-and-motion.md)

| 编号 | 作品与核心看点 | 作者 & 18h 实时热度 | 提示词 | 直达链接 |
| :---: | :--- | :--- | :---: | :--- |
| **OP56-12** | **雨夜 F1 赛车最后一圈缠斗：236 万浏览广播级镜头纯代码直出**<br><sub>首发 18 小时全网最高播放单帖（236 万+ 浏览）！为让雨滴贴着车身真实飞溅，Opus 5.6 竟然自己先手写了一套流体气流仿真引擎。</sub> | `@alexalbert__`<br><sub>👀 2.37M · ❤️ 8,156 · 🔖 2,313</sub> | ✅ 原版 | [原帖](https://x.com/alexalbert__/status/2135115179168072052) · [提示词](prompts/03-code-to-video-and-motion.md) |
| **OP56-13** | **“动效设计被彻底解决了”：物理运动驱动迪士尼 12 项动画法则**<br><sub>全网收藏密度最高（12.6 万浏览狂揽 3,191 收藏，收藏率 2.5%！）——结合物理运动追踪与 AE 动效经验，让代码生成顶级商业动效。</sub> | `@AmirMushich`<br><sub>👀 12.6万 · ❤️ 3,783 · 🔖 3,191</sub> | 🎯 复现 | [原帖](https://x.com/AmirMushich/status/2135153900714160129) · [提示词](prompts/03-code-to-video-and-motion.md) |
| **OP56-14** | **80 秒 4K 2.39:1 宽银幕纯代码电影短片（Theo 实测）**<br><sub>顶流开发者 @theo 首发夜实测，零外部素材、零对白，纯代码渲染 80 秒 4K 电影宽银幕叙事短片，获 3,876 赞。</sub> | `@theo`<br><sub>👀 29.9万 · ❤️ 3,876 · 🔖 637</sub> | 🎯 复现 | [原帖](https://x.com/theo/status/2135100311656366451) · [提示词](prompts/03-code-to-video-and-motion.md) |
| **OP56-15** | **每过一个检查点就进化一代画质：45 秒穿越 1980s 到 2050 赛车**<br><sub>绝佳创意单句提示词！High Effort 跑 2 小时，45 秒镜头一口气演完 70 年游戏图形进化史。</sub> | `@Mr_nexp`<br><sub>👀 1,663 · ❤️ 13 · 🔖 2</sub> | ✅ 原版 | [原帖](https://x.com/Mr_nexp/status/2135161433281216835) · [提示词](prompts/03-code-to-video-and-motion.md) |
| **OP56-16** | **一个圆串联瞳孔、黑胶、月球、空间站与黑洞（中文圈 Shader 实测）**<br><sub>中文开发者 @MinLiBuilds 同词盲测 5.6 vs 5.5：5.5 只是匀速切图，5.6 主动加速运镜并手写 Shader 算出虹膜纹理与月球环形山。</sub> | `@MinLiBuilds`<br><sub>👀 4,626 · ❤️ 10 · 🔖 4</sub> | ✅ 原版 | [原帖](https://x.com/MinLiBuilds/status/2135213298199196023) · [提示词](prompts/03-code-to-video-and-motion.md) |
| **OP56-17** | **大蓝闪蝶雨后穿越热带雨林（含 400 词殿堂级 Three.js 完整原版神咒！）**<br><sub>本库最值得直接抄作业的工程级提示词范本！原作者公开了全部 400 词规范：确定性 `renderAt(t)`、1.5 秒环境重叠无缝转场、逐帧自检修穿帮。</sub> | `@aura_uniiiii`<br><sub>👀 826 · ❤️ 28 · 🔖 4</sub> | ✅ 原版 | [原帖](https://x.com/aura_uniiiii/status/2135212773445640576) · [提示词](prompts/03-code-to-video-and-motion.md) |
| **OP56-18** | **丢进任意官网链接，一句话生成 15 秒简历级动效宣传片（Showreel）**<br><sub>极简高复用商业提示词！把 `[URL]` 换成你自己的产品官网，直接让 Opus 5.6 Max Effort 当顶级动效设计师帮你做首发宣传片。</sub> | `@ZenModeJon`<br><sub>👀 344 · ❤️ 4 · 🔖 1</sub> | ✅ 原版 | [原帖](https://x.com/ZenModeJon/status/2135252657174667519) · [提示词](prompts/03-code-to-video-and-motion.md) |

<details>
<summary>📋 点击直接展开本分类「原作者原版提示词」速查</summary>

**OP56-12 · 雨夜 F1 赛车最后一圈缠斗：236 万浏览广播级镜头纯代码直出**（@alexalbert__）
```text
give me a 30 sec clip of two invented open-wheel cars fighting for the last lap in heavy rain at night, shot like a broadcast

[Author setup note: plus technical details on tool access such as CPUs and open-source libraries like Blender.]
```

**OP56-15 · 每过一个检查点就进化一代画质：45 秒穿越 1980s 到 2050 赛车**（@Mr_nexp）
```text
Build a racing game where every checkpoint upgrades the graphics.
```

**OP56-16 · 一个圆串联瞳孔、黑胶、月球、空间站与黑洞（中文圈 Shader 实测）**（@MinLiBuilds）
```text
做一个 15 秒纯代码动画，用一个圆串联瞳孔、黑胶唱片、月球、咖啡杯、空间站和黑洞，通过连续镜头推进自然转场，并用 Shader 算出真实材质反光与加速视觉高潮。
```

**OP56-17 · 大蓝闪蝶雨后穿越热带雨林（含 400 词殿堂级 Three.js 完整原版神咒！）**（@aura_uniiiii）
```text
Create an insanely realistic cinematic short film using Three.js about a Blue Morpho butterfly flying through a breathtaking tropical rainforest after rainfall.

I want the visual quality of a high-budget wildlife documentary, combined with impossible microscopic cinematography. Imagine a camera so small that it can explore individual butterfly scales and fly alongside the butterfly through an enormous living ecosystem.

Everything must be generated entirely through code. Use Three.js, WebGL2 and custom GLSL shaders. No AI-generated images, external textures, imported models or prerecorded foo
...（完整 400 词神咒见 prompts/03-code-to-video-and-motion.md）
```

**OP56-18 · 丢进任意官网链接，一句话生成 15 秒简历级动效宣传片（Showreel）**（@ZenModeJon）
```text
make a dynamic 15-second motion graphics video for [URL] that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

</details>

## 🧊 四、空间物理仿真、3D Builds 与跨引擎管线

> 完整可复制提示词库见：[`prompts/04-spatial-physics-and-3d-pipelines.md`](prompts/04-spatial-physics-and-3d-pipelines.md)

| 编号 | 作品与核心看点 | 作者 & 18h 实时热度 | 提示词 | 直达链接 |
| :---: | :--- | :--- | :---: | :--- |
| **OP56-19** | **通宵自主迭代蚂蚁帝国生态仿真（实测让作者直呼碾压 Astra 6.3）**<br><sub>作者用 Astra 6.3 调了 3 天的蚂蚁仿真，丢给 Opus 5.6 跑了一晚直接被降维打击，近 20 万浏览热议。</sub> | `@ForwardEditor`<br><sub>👀 19.8万 · ❤️ 2,114 · 🔖 744</sub> | 🎯 复现 | [原帖](https://x.com/ForwardEditor/status/2135105319038865833) · [提示词](prompts/04-spatial-physics-and-3d-pipelines.md) |
| **OP56-20** | **500 座城市嵌套在雪花水晶球里：460 万雪花 + 12 万小人（甚至有只瘸腿鸽子）**<br><sub>想象力与空间细节天花板！东京是玻璃材质、布达佩斯是姜饼、雷克雅未克是毛线编织，500 个世界层层嵌套（37.8 万浏览、1,726 收藏）。</sub> | `@edwinarbus`<br><sub>👀 37.8万 · ❤️ 2,710 · 🔖 1,726</sub> | 🎯 复现 | [原帖](https://x.com/edwinarbus/status/2135116148907888835) · [提示词](prompts/04-spatial-physics-and-3d-pipelines.md) |
| **OP56-21** | **Opus 5.6 + Higgsfield MCP + Blender + 虚幻引擎 = 3A 级开放世界游戏**<br><sub>8 小时消耗 1.71 亿 Token：MCP 生成概念资产 → Opus 5.6 写脚本在 Blender 重建 3D 模型 → 自动组装进虚幻引擎（6,580 物件、779 NPC、载具物理）。</sub> | `@higgsfield_ai`<br><sub>👀 29.3万 · ❤️ 3,984 · 🔖 2,153</sub> | 🎯 复现 | [原帖](https://x.com/higgsfield_ai/status/2135126951614689371) · [提示词](prompts/04-spatial-physics-and-3d-pipelines.md) |
| **OP56-22** | **枫糖浆浇在松饼上：20 秒纯代码流体物理微距美食广告**<br><sub>11.8 万浏览！完全不是视频生成模型——纯代码构建 3D 几何体 + 粘性流体力学仿真 + 电影级微距焦外打光。</sub> | `@RezAIT00`<br><sub>👀 11.8万 · ❤️ 1,429 · 🔖 305</sub> | 🎯 复现 | [原帖](https://x.com/RezAIT00/status/2135098378572976608) · [提示词](prompts/04-spatial-physics-and-3d-pipelines.md) |
| **OP56-23** | **玻璃泳池流体硬核横评：Opus 5.6 vs Astra 6.3（含完整耗时与美元账单）**<br><sub>最实在的工程对照账单：Opus 5.6 耗时 1h24m / 花费 $13.82，玻璃折射、水体与夜景细节胜出；Astra 6.3 耗时 36m / $12.47，速度快一倍。</sub> | `@MrTacticalX`<br><sub>👀 5.8万 · ❤️ 264 · 🔖 66</sub> | 🎯 复现 | [原帖](https://x.com/MrTacticalX/status/2135123633106452937) · [提示词](prompts/04-spatial-physics-and-3d-pipelines.md) |
| **OP56-24** | **“建一颗住着活城市的微缩星球”：4 分钟一句话自动长出可乘坐火车与午夜烟花**<br><sub>最魔幻的自发创造力实测！作者只写了 7 个英文单词，Opus 5.6 不仅造了灯塔、红绿灯和游船，放大竟能坐火车，零点还自己放烟花！</sub> | `@evgenia_vibes`<br><sub>👀 1,724 · ❤️ 54 · 🔖 18</sub> | ✅ 原版 | [原帖](https://x.com/evgenia_vibes/status/2135107707115819052) · [提示词](prompts/04-spatial-physics-and-3d-pipelines.md) |
| **OP56-25** | **“机械表是怎么走时的？”：纯代码 3D 精密拆解 + MCP 实时配音讲解**<br><sub>把 Opus 5.6 的空间机械拆解能力接上语音/音效 MCP，一句初中物理问题直接变身博物馆级互动 3D 科普视频。</sub> | `@ElevenCreative`<br><sub>👀 962 · ❤️ 18 · 🔖 4</sub> | ✅ 原版 | [原帖](https://x.com/ElevenCreative/status/2135158317517537408) · [提示词](prompts/04-spatial-physics-and-3d-pipelines.md) |

<details>
<summary>📋 点击直接展开本分类「原作者原版提示词」速查</summary>

**OP56-24 · “建一颗住着活城市的微缩星球”：4 分钟一句话自动长出可乘坐火车与午夜烟花**（@evgenia_vibes）
```text
build a tiny planet with a living city
```

**OP56-25 · “机械表是怎么走时的？”：纯代码 3D 精密拆解 + MCP 实时配音讲解**（@ElevenCreative）
```text
How does a watch tick?

[Workflow: Opus 5.6 builds an exploded-view 3D mechanical watch animation in code showing every gear, escapement, and mainspring interacting; ElevenCreative MCP adds synchronized voiceover, mechanical ticking SFX, and score.]
```

</details>

## 🎨 五、脑洞交互前端与硬核系统工程

> 完整可复制提示词库见：[`prompts/05-creative-ui-and-hardcore-engineering.md`](prompts/05-creative-ui-and-hardcore-engineering.md)

| 编号 | 作品与核心看点 | 作者 & 18h 实时热度 | 提示词 | 直达链接 |
| :---: | :--- | :--- | :---: | :--- |
| **OP56-26** | **“全世界从未见过的最疯狂落地页”：扯一根毛线把整件毛衣拆开成网页**<br><sub>每次新模型发版作者都用同一句终极脑洞题测试，Opus 5.6 竟然发明了“物理拉毛线拆毛衣展开页面”的全新交互范式！（附可交互在线链接）</sub> | `@satvikps`<br><sub>👀 221 · ❤️ 7 · 🔖 2</sub> | ✅ 原版 | [原帖](https://x.com/satvikps/status/2135194700147785895) · [在线/源码](https://sat-library.vercel.app/#/diegetic-physics/same-sheep-one-thread) · [提示词](prompts/05-creative-ui-and-hardcore-engineering.md) |
| **OP56-27** | **漂浮日式樱花天空之城（附作者语音口述完整长提示词 + 子 Agent 调度指令）**<br><sub>耗时 7 小时、花费 $219，明确指定“只用 Sonnet 5.6 extra high 子智能体协作建模 + 产出 20 秒日式吉他配乐展示视频”！</sub> | `@ZryMiller`<br><sub>👀 5,760 · ❤️ 106 · 🔖 37</sub> | ✅ 原版 | [原帖](https://x.com/ZryMiller/status/2135213370483921091) · [提示词](prompts/05-creative-ui-and-hardcore-engineering.md) |
| **OP56-28** | **ts-rattle：用 Anthropic 新语言 Rattle 重写 TypeScript 7 编译器（Theo 开源）**<br><sub>硬核系统编程实测！@theo 直接用 Opus 5.6 将 TypeScript 7 编译器重写为 Rattle 版本并开源，发布数小时内斩获 57+ Stars 与 18.6 万浏览。</sub> | `@theo`<br><sub>👀 18.7万 · ❤️ 2,386 · 🔖 439</sub> | 🎯 复现 | [原帖](https://x.com/theo/status/2135114423237067215) · [在线/源码](https://github.com/pingdotgg/ts-rattle) · [提示词](prompts/05-creative-ui-and-hardcore-engineering.md) |

<details>
<summary>📋 点击直接展开本分类「原作者原版提示词」速查</summary>

**OP56-26 · “全世界从未见过的最疯狂落地页”：扯一根毛线把整件毛衣拆开成网页**（@satvikps）
```text
craziest landing page the world has never seen.
```

**OP56-27 · 漂浮日式樱花天空之城（附作者语音口述完整长提示词 + 子 Agent 调度指令）**（@ZryMiller）
```text
Here is my prompt. I voice to text so its a ramble but it helps model to have a lot of information.

Okay, I need you to create a floating Japanese metropolis, kind of like a floating island that is extremely detailed. I want it to have cherry blossoms. I want it to have a beautiful like landscape. I want it to have a pagodas. I want it to have like a small little village. I want it to have people doing things. I want it to have like water, boats, people fishing. I want it to be at golden hour. I want the cherry blossoms to be in bloom. I just want this to be like incredibly visually amazing l
...（完整 400 词神咒见 prompts/05-creative-ui-and-hardcore-engineering.md）
```

</details>

## 📦 六、同期必装的 4 个硬核开源仓库与官方调优法则

| 开源仓库 | 核心价值 |
| :--- | :--- |
| [ezjones/cab-9-chase](https://github.com/ezjones/cab-9-chase) | 用 Claude Opus 5.6 纯 C++ & Vulkan 从零手搓的赛博雨夜飞车光线追踪引擎（1 辆生锈飞行出租车 + 4 辆警车雨夜霓虹追逐） |
| [51bodila/CLAUDE.md-for-Opus-Sonnet-5.6](https://github.com/51bodila/CLAUDE.md-for-Opus-Sonnet-5.6) | 基于 Anthropic 官方 5.6 指南整理的 `CLAUDE.md` 必装模板（专治 Opus 5.6 过度跑测试与擅自扩范围） |
| [0xdierich/opus-sonnet-playbook](https://github.com/0xdierich/opus-sonnet-playbook) | 30 条榨干 Claude Opus 5.6 & Sonnet 5.6 的官方实战调优法则 |
| [SamPetkov/shanyraq-yurt-math](https://github.com/SamPetkov/shanyraq-yurt-math) | 首个由 Opus 5.6 协助证明的哈萨克毡房几何数学定理（含完整论文、Python 计算与 Lean 形式化证明） |

### 3 条立竿见影的 Opus 5.6 提示词实战心法

1. **给目标与工具边界，别写保姆式分步教程**：像 `@alexalbert__` 那样只写核心意图 + 本地可用工具（CPU、Blender、Three.js、FFmpeg），把镜头、配乐和架构空间交还给 5.6，它反而能发挥出惊人的自主审美。
2. **明确开启高思考深度 + 子智能体分工**：复杂 3D 游戏或长动画直接指定 `Max / High Effort`，或像 `HARROW`（9 子智能体）与 `2 AM Neon FPS`（20 子智能体）那样让它拆角色并行干活，甚至可以指定由 `Sonnet 5.6` 子智能体执行子任务省额度。
3. **务必放进 `CLAUDE.md` 防过度自检**：Opus 5.6 极其爱反复重跑测试和顺手改别的文件，强烈建议复制本仓库的 [`prompts/CLAUDE-opus-5.6-template.md`](prompts/CLAUDE-opus-5.6-template.md) 放进项目根目录。

---

## 🤝 参与共建与持续追踪

- 欢迎提 Issue / PR 补充更多带原版提示词或可试玩链接的 Opus 5.6 作品，投稿规范见 [CONTRIBUTING.md](CONTRIBUTING.md)。
- 更多每日全网高收藏 AI 实测、开源 Skill 与爆款长文实时榜单，欢迎免登录访问 **[X 创意工坊 (xworkmind.com)](https://xworkmind.com?ref=awesome_opus56)**。
