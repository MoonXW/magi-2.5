<div align="center">

# ImagiVideo — MAGI 2.5 AI 视频生成平台介绍与实战案例库

**用一段文字、首尾关键帧或多模态参考素材，一次性生成 4–30 秒原生 1080p 电影级视频与同步原生音频。**

[![官网入口](https://img.shields.io/badge/官方网站-imagivideo.app-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://imagivideo.app)
[![分辨率](https://img.shields.io/badge/原生输出-1080p%20Full%20HD%20@%2025fps-2563eb?style=for-the-badge)](https://imagivideo.app/#workspace)
[![时长](https://img.shields.io/badge/单次生成-4–30秒连续镜头-7c3aed?style=for-the-badge)](https://imagivideo.app/#how-it-works)
[![原生音频](https://img.shields.io/badge/音频引擎-单流音画同步-059669?style=for-the-badge)](https://imagivideo.app/#controls)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge)](./LICENSE)

[English](./README.md) | **简体中文**

<br />

<a href="https://imagivideo.app">
  <img src="./assets/featured-montage.jpg" alt="ImagiVideo MAGI 2.5 AI 视频生成平台效果总览" width="100%" />
</a>

*立即在线体验：**[https://imagivideo.app](https://imagivideo.app)***

</div>

---

## 目录

- [ImagiVideo 是什么？](#imagivideo-是什么)
- [核心能力与技术规格](#核心能力与技术规格)
- [支持的主流 AI 视频模型](#支持的主流-ai-视频模型)
- [8 大精选使用案例与实操提示词](#8-大精选使用案例与实操提示词)
- [适用人群与典型场景](#适用人群与典型场景)
- [3 步快速生成一条大片](#3-步快速生成一条大片)
- [提示词结构指南与模板库](#提示词结构指南与模板库)
- [积分与定价概览](#积分与定价概览)
- [模型对比评测指南](#模型对比评测指南)
- [常见问题（FAQ）](#常见问题faq)
- [官方链接与支持](#官方链接与支持)

---

## ImagiVideo 是什么？

**[ImagiVideo](https://imagivideo.app)** 是一个专注于电影级多模态创作的在线 AI 视频生成工作室，核心围绕 **Sand.ai 的 MAGI 2.5** 模型家族打造，同时集成 **MAGI 2.5 Flash**、**MAGI 2 (480B MoE)**、**Seedance 2.5** 与 **Veo 3.1** 等多款前沿视频引擎。

与传统“先生成静音画面、再单独配音和贴音效”的割裂工作流不同，ImagiVideo 通过**单流音画联合生成（Single-Stream Audio-Video Synthesis）**，在一次生成中直接输出 **原生 1080p 高清画面 + 帧级同步的对白口型、拟音（Foley）、环境音与配乐**，支持无水印 MP4 直接导出和透明的按秒积分计费。

本仓库整理了 **[imagivideo.app](https://imagivideo.app)** 的完整功能说明、8 大真实场景案例、参数配置及可直接复用的 Prompt 模板库。

---

## 核心能力与技术规格

| 核心维度 | ImagiVideo 平台规格 |
| :--- | :--- |
| **原生分辨率与帧率** | 全系支持原生 **1080p Full HD**、**25 fps** 输出 |
| **单次生成时长** | **4–30 秒**连续单次生成（MAGI 2.5 Flash 支持 `4–15s`，默认 5s 预览草稿） |
| **画幅比例** | 支持 6 种常用比例：`16:9`、`9:16`、`1:1`、`4:3`、`3:4`、`21:9` 宽银幕 |
| **原生同步音频** | 音画联合生成（用 `"双引号"` 触发精准口型同步对白、拟音、环境音），支持自由开关且**不额外加收积分** |
| **创作模式** | **文生视频（Text to Video）**、**图生视频（首帧 + 可选尾帧锁定）**、**全能参考（Omni-Reference）** |
| **多模态参考控制** | 单次任务同时融合人物肖像图、动作参考视频与音色音频片段，保持跨镜头角色与风格一致 |
| **提示词上限** | 最高支持 **8,000 字符**，可按时间轴分段导演运镜（如 `0–3s`、`3–6s`） |
| **批量变体生成** | 单次可同时生成 **1–4 个**同步变体，适合广告投放 A/B 测试 |
| **编辑与无缝续写** | 支持提示词驱动画面编辑（天气、服装、背景替换）及最长 30 秒场景延展 |
| **导出与商用** | 即时下载**无水印 MP4**（付费积分包与 Plus/Pro 订阅包含商用授权） |

---

## 支持的主流 AI 视频模型

在 **[ImagiVideo Studio](https://imagivideo.app/#workspace)** 中可根据镜头需求一键切换引擎：

| 模型引擎 | 积分消耗 | 核心优势 | 推荐场景 |
| :--- | :---: | :--- | :--- |
| **MAGI 2.5** *(旗舰)* | `20 积分/秒` | 全能多模态参考、4–30s 单次生成、原生 1080p + 同步音频 | 多镜头叙事短片、商业广告、带对白与拟音场景 |
| **MAGI 2.5 Flash** *(极速)* | `20 积分/秒` | 4–15s 快速出片、原生 1080p 与可选原生音频 | 分镜草稿验证、短视频开头 Hook、批量素材测试 |
| **MAGI 2 (480B MoE)** *(在线)* | `20 积分/秒` | Sand.ai 单流音画 Transformer、首尾帧锁定 | 首尾关键帧平滑过渡、可控构图叙事 |
| **Seedance 2.5** | `28 积分/秒` | 高动态动作编排、多镜头 1080p 电影感合成 | 动作戏、舞蹈编排、高节奏社交视频广告 |
| **Veo 3.1** | `32 积分/秒` | 写实物理规律与影棚级光影质感 | 奢品微距产品片、建筑与超写实镜头 |

---

## 8 大精选使用案例与实操提示词

以下 8 个案例覆盖**科幻宽银幕、叙事分镜、精准拟音、图生视频动画、商业微距广告、剧场版动画与建筑延时**，均附可直接复用的参数与提示词。

---

### 案例 1：科幻宽银幕轨道飞行（`21:9` · 文生视频）

> **官方演示视频**：[▶ 点击观看 `scene-saturn.mp4`](https://imagivideo.app/video/magi/scene-saturn.mp4)

<a href="https://imagivideo.app/video/magi/scene-saturn.mp4">
  <img src="./assets/scene-saturn.jpg" alt="ImagiVideo MAGI 2.5 土星冰环 21:9 科幻镜头" width="100%" />
</a>

- **适用场景**：影视前期预演（Pre-viz）、科幻片头、VFX 视觉概念提案。
- **推荐参数**：`MAGI 2.5` · `21:9` · `1080p` · `Native Audio ON`
- **提示词（Prompt）**：
  ```text
  Ultra-wide 21:9 cinema shot gliding inches above Saturn’s shimmering ice rings. Millions of crystalline boulders catch crisp rim sunlight against pitch-black space while a deep sub-bass drone and crystalline particle chimes resonate.
  ```

---

### 案例 2：暴风雨灯塔分段运镜叙事（`16:9` · 时间轴分段导演）

> **官方演示视频**：[▶ 点击观看 `demo-lighthouse.mp4`](https://imagivideo.app/video/magi/demo-lighthouse.mp4)

<a href="https://imagivideo.app/video/magi/demo-lighthouse.mp4">
  <img src="./assets/demo-lighthouse.jpg" alt="ImagiVideo MAGI 2.5 暴风雨灯塔叙事镜头" width="100%" />
</a>

- **适用场景**：剧情短片、悬疑预告片、导演分镜调度演示。
- **推荐参数**：`MAGI 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **提示词（Prompt）**：
  ```text
  A lighthouse keeper in a heavy navy wool coat carries a glowing brass lantern up a wet stone spiral staircase. 0–3s Low tracking camera follows his boots; 3–6s Slow tilt up as rain lashes the arched sea window with muffled thunder.
  ```

---

### 案例 3：铁匠锻造火星与帧级同步拟音（`16:9` · 物理粒子 + 音效）

> **官方演示视频**：[▶ 点击观看 `demo-forge.mp4`](https://imagivideo.app/video/magi/demo-forge.mp4)

<a href="https://imagivideo.app/video/magi/demo-forge.mp4">
  <img src="./assets/demo-forge.jpg" alt="ImagiVideo MAGI 2.5 铁匠打铁火星与同步音效" width="100%" />
</a>

- **适用场景**：品牌匠心纪录片、游戏 CG 预告、高同步精度拟音展示。
- **推荐参数**：`MAGI 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **提示词（Prompt）**：
  ```text
  Medium close-up inside a stone forge. A bearded blacksmith in a worn leather apron strikes a white-hot iron ring on an anvil, sending embers across the lens in frame-accurate sync with sharp metallic hammer rings and roaring fire.
  ```

---

### 案例 4：复古保龄球馆照片转视频（`图生视频` · 首帧锁定）

> **官方演示视频**：[▶ 点击观看 `demo-bowling.mp4`](https://imagivideo.app/video/magi/demo-bowling.mp4)

<a href="https://imagivideo.app/video/magi/demo-bowling.mp4">
  <img src="./assets/demo-bowling.jpg" alt="ImagiVideo MAGI 2.5 图生视频生活化场景" width="100%" />
</a>

- **适用场景**：静态品牌硬照动态化、UGC 社交媒体短视频、Reels / TikTok 开头吸引镜头。
- **推荐参数**：`MAGI 2.5` · `Image to Video（上传首帧）` · `1080p` · `Native Audio ON`
- **提示词（Prompt）**：
  ```text
  Starting from the reference photograph, two friends in vintage denim jackets laugh under warm neon lane lights as the speaker cradles a glossy red bowling ball, natural micro-expressions, rolling pins and lively alley ambience in the background.
  ```

---

### 案例 5：地下科研密室跟焦与空间音效（`Prompt Spotlight`）

<img src="./assets/sci-fi-lab.webp" alt="ImagiVideo MAGI 2.5 科幻科研密室跟焦案例" width="100%" />

- **适用场景**：美术视觉设定、电影氛围打光测试、游戏世界观概念片。
- **推荐参数**：`MAGI 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **提示词（Prompt）**：
  ```text
  A teal-lit underground research vault with a dark mirror pool. An explorer in a matte white helmet with a glowing cyan visor stripe raises a signal flare under warm tungsten lamps. 0–3s Slow push-in on raindrops across the visor; 3–6s Rack focus to ripples breaking behind him. Low sub-bass hum, water drips, crisp flare crackle.
  ```

---

### 案例 6：奢品香水微距商业产品片（`图生视频` · 影棚光影）

<img src="./assets/case-commercial-perfume.jpg" alt="ImagiVideo 奢品香水商业微距广告概念图" width="100%" />

- **适用场景**：独立站/电商详情页首屏视频、美妆香氛商业片、单张产品图批量生成 4 组广告变体。
- **推荐参数**：`MAGI 2.5` 或 `Veo 3.1` · `16:9` / `9:16` · `1080p` · `Native Audio ON`
- **提示词（Prompt）**：
  ```text
  Studio macro commercial shot of a minimalist frosted amber glass perfume bottle resting on wet black volcanic basalt rock. 0–3s Ultra-slow orbital dolly around the glass shoulders as golden rim light glides across specular reflections and mist drifts behind; 3–6s A single crystal droplet slides down the frosted glass. Soft airy crystalline shimmer and delicate water droplet chime.
  ```

---

### 案例 7：赛博雨夜剧场版动画镜头（`文生视频` / `多图参考`）

<img src="./assets/case-anime-mecha-rain.jpg" alt="ImagiVideo 赛博雨夜剧场版动画案例图" width="100%" />

- **适用场景**：MV 视觉、二次元番剧预告、独立游戏宣传片、风格化角色连贯叙事。
- **推荐参数**：`MAGI 2.5` 或 `Seedance 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **提示词（Prompt）**：
  ```text
  High-detail theatrical anime shot at night on a neon-lit elevated monorail platform in pouring rain. A lone courier in a glowing yellow rain poncho stands near the edge holding a sealed aluminum case. 0–4s Medium wide shot with shimmering neon puddle reflections; 4–7s Express train headlights slice through the mist and rush past, whipping the poncho in the wind. Dense rainstorm, electric rail hum, passing train whoosh.
  ```

---

### 案例 8：北欧悬崖玻璃建筑电影感延时（`16:9` · 建筑与文旅）

<img src="./assets/case-architecture-timelapse.jpg" alt="ImagiVideo 北欧悬崖玻璃建筑电影感案例图" width="100%" />

- **适用场景**：高端地产宣传、精品民宿/酒店推广、建筑可视化漫游短片。
- **推荐参数**：`MAGI 2.5` · `16:9` · `1080p` · `Native Audio ON`
- **提示词（Prompt）**：
  ```text
  Wide architectural cinema shot of a cantilevered glass and cedar cliffside pavilion overlooking misty Nordic fjords at golden hour. 0–5s Smooth aerial glide toward the warm interior fireplace glow contrasting against cool twilight clouds sweeping across the valley; 5–10s Subtle shift into dusk as timber sconces illuminate the infinity terrace. Soft mountain wind, distant fjord water ambience, subtle fireplace crackle.
  ```

---

## 适用人群与典型场景

| 品牌与增长营销团队 | 影视导演与视频剪辑师 | 设计师与美术指导 |
| :---: | :---: | :---: |
| <img src="./assets/gallery-1.jpg" alt="品牌营销与商业广告场景" width="260" /> | <img src="./assets/gallery-2.jpg" alt="电影预演与叙事剪辑场景" width="260" /> | <img src="./assets/gallery-3.jpg" alt="美术指导与动态视觉设计" width="260" /> |
| **商业广告与 UGC** — 单张产品图快速测试影棚光影、材质反光及 4 组竖屏信息流开头。 | **叙事电影与预演** — 21:9 宽银幕运镜调度、精准对白节奏测试、30 秒多镜头连续生成。 | **动态视觉方向** — 从情绪板直接验证雨滴、玻璃、织物与轮廓光的真实动态质感。 |

---

## 3 步快速生成一条大片

1. **进入工作台**：打开 **[https://imagivideo.app/#workspace](https://imagivideo.app/#workspace)**，选择引擎（`MAGI 2.5`、`MAGI 2.5 Flash`、`MAGI 2`、`Seedance 2.5` 或 `Veo 3.1`）与生成模式。
2. **编写分镜与音频提示**：输入最高 **8,000 字符**的分段运镜提示词，按需上传首尾帧或参考图/视频/音频，并勾选 **Native Audio**。
3. **草稿验证并导出**：建议先生成 **5 秒草稿**（MAGI 2.5 仅需 `100 积分`）确认构图与声音，再无缝延展至 **30 秒**，直接导出**无水印 1080p MP4**。

---

## 提示词结构指南与模板库

在 **MAGI 2.5** 上写出电影级稳定效果，推荐遵循**三段式结构**：

1. **画面基调**：镜头焦段与景别 + 主体特征 + 场景材质 + 光影色调（如 `35mm anamorphic`, `warm tungsten rim light`）。
2. **时间轴运镜**：按秒拆解镜头运动与焦点切换（如 `0–3s slow push-in`、`3–6s rack focus`）。
3. **原生音频与对白**：明确描述拟音与环境声，需要人物说话时用 `"英文或中文双引号"` 包裹台词以触发口型同步。

更多可直接复制的模板文件：
- 🎬 **[电影分镜与叙事提示词库](./prompts/cinema-storyboards.md)**
- 🛍️ **[商业产品与广告投放提示词库](./prompts/commercial-product-ads.md)**
- 📱 **[短视频 9:16 竖屏爆款提示词库](./prompts/social-short-form.md)**

---

## 积分与定价概览

ImagiVideo 采用按秒透明计费（MAGI 2.5 1080p 为 `20 积分/秒`，一条 5 秒视频消耗 **100 积分**）。开启原生音频**不额外加价**，任务若失败或被拦截将**自动退还积分**。

| 方案类型 | 可选档位 | 包含积分 | 权益亮点 |
| :--- | :--- | :--- | :--- |
| **一次性积分包** | Starter (`$39.90`) · Creator (`$69.90`) · Business (`$139.90`) | `2,500` – `15,000 积分` | 积分永久有效；Creator/Business 含商用授权 |
| **按月订阅** | Basic (`$29.90/月`) · Plus (`$59.90/月`) · Pro (`$129.90/月`) | `2,500` – `15,000 积分/月` | 无水印 1080p MP4；Plus/Pro 含商用授权 |
| **按年订阅（立省 33%）** | Basic (`$19.90/月`) · Plus (`$39.90/月`) · Pro (`$89.90/月`) | `30,000` – `180,000 积分/年` | 订阅首日一次性解锁全年全部积分额度 |

完整套餐说明请访问 **[imagivideo.app/pricing](https://imagivideo.app/pricing)**。

---

## 模型对比评测指南

想了解 MAGI 2.5 与其他主流 AI 视频模型的详细区别，可查看官方对比文档：

- [MAGI 2.5 vs Seedance 2.5](https://imagivideo.app/magi-2-5-vs-seedance-2-5)
- [MAGI 2.5 vs Kling 4](https://imagivideo.app/magi-2-5-vs-kling-4)
- [MAGI 2.5 vs Wan 3](https://imagivideo.app/magi-2-5-vs-wan-3)
- [MAGI 2.5 vs Veo 3.1](https://imagivideo.app/magi-2-5-vs-veo-3-1)
- [MAGI 2.5 vs MAGI 2](https://imagivideo.app/magi-2-5-vs-magi-2)

---

## 常见问题（FAQ）

**1. ImagiVideo 上的 MAGI 2.5 是什么？**
MAGI 2.5 是基于 Sand.ai MAGI 模型家族的旗舰视频生成模型，支持在 [ImagiVideo](https://imagivideo.app) 上直接生成 4–30 秒原生 1080p 高清视频与单流同步音频。

**2. 支持人物对白口型同步和拟音吗？**
支持。只需在提示词中用 `"双引号"` 写出对白内容并描述环境音/拟音，MAGI 2.5 会在同一条生成流中完成音画同步，且开关音频不额外加收积分。

**3. 导出视频有水印吗？可以用于商业项目吗？**
全站导出的 MP4 均无水印。购买 Creator/Business 积分包或 Plus/Pro 订阅套餐即可获得商业使用授权。

**4. 生成失败会扣积分吗？**
不会。任何失败或未通过审核的生成任务都会自动将预扣积分全额退回账户。

---

## 官方链接与支持

- **官方网站与工作台**：[https://imagivideo.app](https://imagivideo.app)
- **定价与积分说明**：[https://imagivideo.app/pricing](https://imagivideo.app/pricing)
- **关于我们**：[https://imagivideo.app/about](https://imagivideo.app/about)
- **官方客服邮箱**：`support@imagivideo.app`
