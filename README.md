<table>
  <tr>
    <td width="200" align="center" valign="middle">
      <img src="assets/selfshow.jpg" width="180" alt="彭云" />
    </td>
    <td valign="middle">
      <h1>彭云 <small>waynepeng</small></h1>
      <h3>AIGC全栈工程师 ｜ 技术负责人 · 京东 / 腾讯 · 大模型应用 · 数字人 · 3D 视觉 · 3d渲染引擎专家 · 几何硕士</h3>
    </td>
  </tr>
</table>

**思想为锚，AI为帆，目光所及皆为未来！把算法做成能跑、能落地、能交付的系统，也做成能支撑团队复用的体系。** 目前在京东做算法工程，围绕 **LLM / Agent**（记忆、RAG / 向量检索、后训练 LoRA / 蒸馏）、**AIGC 全模态生成**（图像 / 视频 / 3D / 纹理 / 动作）与数字人做应用落地；此前在腾讯担任 3D 数字人技术负责人，统筹商业化数字人与超写实数字人研发。

[![京东](assets/badges/jd.svg)](https://www.jd.com/)
[![腾讯](assets/badges/tencent.svg)](https://www.tencent.com/)
[![C++](assets/badges/cpp.svg)](https://isocpp.org/)
[![Python](assets/badges/python.svg)](https://www.python.org/)
[![PyTorch](assets/badges/pytorch.svg)](https://pytorch.org/)
[![Location: Beijing](assets/badges/location.svg)](https://github.com/pengyun1314123)

[关于我](#关于我) · [个人优势](#个人优势) · [AIGC 生成能力](#aigc-生成能力) · [能力矩阵](#能力矩阵) · [工作经历](#工作经历) · <a href="https://pengyun1314123.github.io/VLMTune/" style="color:#d97706;font-weight:600">🟠 教学实验室</a> · <a href="https://pengyun1314123.github.io/embodied-ai-work/" style="color:#0ea5e9;font-weight:600">🔵 具身智能平台</a> · [代表系统](#代表系统数字人实时交互链路) · [关注方向](#关注方向与技术雷达) · [联系](#联系)

---

## 关于我

我是一名算法与工程并重、兼具技术负责人视角的 AI 工程师，**武汉大学**本硕，本科**数学**基地班，硕士**几何**方向，**现任京东算法工程师，此前在腾讯担任 3D 数字人技术负责人，更早曾作为技术合伙人创业 3 年、从 0 搭起技术团队**。职业路径从 GIS 空间数据与实时渲染起步，经过 PC / 移动端 / VR 图形引擎与腾讯的 3D 数字人技术攻坚，走到今天京东的大模型应用与 AI 编程全栈交付。我习惯从业务目标倒推技术路线，关注的不只是把系统跑起来，还包括**怎么定方向、拆任务、建体系、对结果负责**；在大模型侧，具体落在**后训练（LoRA / 蒸馏）与 Agent 记忆、RAG / 向量检索**，以及由聊天反馈驱动的评测与自进化闭环。

- **京东（当前）**：负责 2D / 3D 数字人全流程研发，LLM / Agent-Server / Skill 系统、**Agent 记忆与 RAG / 向量检索**，**AIGC 多模态生成应用**（文 / 图生图、文 / 图生视频、文 / 图生 3D、纹理生成），以及 LLM 与多模态评测平台建设，并探索后训练与自进化机制。
- **腾讯（上一段）**：作为 3D 数字人技术负责人，统筹商业化数字人方向的技术路线与研发节奏，协调算法 / 引擎 / 产品团队协作；亲自攻坚 UE5 驱动渲染插件、姿态估计与人体 / 人脸 / 头发 / 服装重建，并参与超写实数字人研发。
- **底层积累**：图形管线、物理模拟、性能剖析与移动端包体控制有长期实操经验——曾将渲染模块压缩到 **2 MB 以内**，集成到 App 后相比 Unity 等引擎方案包体缩小数倍。

一句话定位：**既能用C++写全feature自研渲染引擎和 UE 插件，也能用 Python 把 LLM / Agent（记忆、RAG / 向量检索）与 AIGC 生成模型串成完整产品；既能亲自攻坚，也能定方向、建体系、推动跨团队协作的人。**

## 个人优势

- **全栈交付**：熟练掌握基于 LLM 的对话交互系统研发、提示词优化、**LangChain** 编排、MCP / A2A / Agent-Server、意图识别与工具调用、Agent 记忆系统；熟悉 **RAG 与向量检索（Milvus / Qdrant / Elasticsearch）**，熟悉 ASR / LLM / TTS / CGCV 数字人全流程以及算法前后端协作，能单人从 0 到 1 构建完整应用，覆盖 Docker、K8s、Redis、MQ、数据库等工作。
- **多模态生成**：文生图、图生图、文生视频、图生视频、文生 3D、图生 3D 与 3D 纹理生成；熟悉 Tripo、混元 3D 等大模型的自定义部署，UniTex 纹理模型部署，以及 ComfyUI 部署与调用。
- **算法底座**：熟悉各类 AI 算法（SMPL 系列、GAN 系列、Transformer 系列、Diffusion 系列等）与几何空间算法、常用图像处理技术；长期投入 3D 姿态估计、动作生成、人脸 / 人体重建和 3D Gaussian Splatting，思维严谨、工作认真负责。
- **评测与自进化**：建设内部评测平台，覆盖 LLM 评测对比、自进化对话、多模态大模型评测，沉淀**几千条级别评测数据集 10+ 个**及若干小样本集，并随产品运营与真实聊天反馈持续增补；打通**聊天反馈 → 评测 → 蒸馏 / 后训练（LoRA）→ 自进化**的迭代闭环，支撑模型选型与能力持续升级。
- **AI 编程下的工程化**：以 AI 编程驱动全栈交付，做 v2v 模型训练部署、前端网页与移动端、后端模型 API、大模型服务部署，以及 Agent / Skill 能力建设。
- **团队与体系化**：从创业期 0→1 搭技术团队，到大厂技术负责人，长期在虚线协作与跨团队协同中推动落地；主导的评测体系服务**算法与产品团队 50+ 人**。善于把零散需求收敛成技术路线，既能亲自攻坚，也能定标准、建评测 / 资产体系，让能力可复用、交付可持续。

## AIGC 生成能力

AIGC 是我这几年的主线之一。我关注的不是单点效果，而是**从模型底座到业务服务的完整生成链路**：把扩散 / DiT 类模型、LoRA 与自定义部署、ComfyUI 编排串起来，让图像、视频、3D、纹理和动作生成真正落到产品里。

![AIGC 全模态生成能力图谱](assets/diagrams/aigc-map.svg)

| 生成模态 | 我做过的工作 | 代表性模型 / 工具 |
| --- | --- | --- |
| 文生图 / 图生图 | 创意图像生成、图像编辑与风格迁移，支撑业务素材生产 | Diffusion 系列 · LoRA · ComfyUI |
| 文生视频 / 图生视频 | 文本与图像驱动的动态内容生成，人物 / 角色动画化 | Wan2.2 · HunyuanVideo · Seedance |
| 文 / 图生 3D | 3D 资产生成服务，支持文生 3D、图生 3D、文生 3D 动作 | Tripo · 混元 3D（自定义部署） |
| 3D 纹理生成 | 生成模型输出纹理贴图，打通到 UE / glTF 资产的落地流程 | UniTex · 自研自动化脚本 |
| 动作与数字人生成 | 语音驱动口型、表情、动作生成，2D / 3D 数字人视频产出 | audio2face · Audio2Motion · 3DGS |

不止于调用模型：我同时做**生成结果的评测与选型**——搭建 LLM 与多模态评测平台，用对比评测和自进化机制决定哪个模型、哪条链路真正适合业务。生成能力和评测能力放在一起，才构成可交付的 AIGC 工程。

## 能力矩阵

| 方向 | 我能做什么 | 关键词 |
| --- | --- | --- |
| AI 对话与 Agent | LLM 对话系统、提示词优化、LangChain 编排、MCP / A2A / Agent-Server、意图识别、工具调用 | LLM · LangChain · MCP · A2A · Agent · Skill |
| AIGC 多模态生成 | 文 / 图生图、文 / 图生视频、文 / 图生 3D、纹理与动作生成，含模型部署与 ComfyUI 编排 | T2I · I2I · T2V · I2V · T2-3D · LoRA |
| 数字人全链路 | ASR → LLM → TTS → 口型 / 表情 / 动作 → 渲染 → 编码，2D / 3D 双路线 | ASR · TTS · audio2face · 3DGS |
| 3D 视觉与人体 | 姿态估计、动作生成、SMPL 人体重建、人脸 / 头发 / 服装重建 | SMPL · 3D Pose · 3DMM · UE |
| 评测平台 | LLM 对比评测、自进化对话、多模态大模型评测 | Eval · Benchmark · Auto-Eval |
| 工程与部署 | 0→1 应用构建、前后端、模型 API 与大模型服务部署 | Docker · K8s · Redis · MQ · DB |
| 图形与性能 | PBR 渲染、UE 插件、移动端 trace 调优、包体控制 | D3D · OpenGL · UE5 · Perf |
| 技术管理与体系化 | 技术路线规划、跨团队 / 虚线协同、评测体系（服务 50+ 人）、0→1 团队与项目搭建 | 体系化 · 协同 · 可复用 |

## 工作经历

近期工作经历：

| 阶段 | 公司 / 角色 | 主要方向 |
| --- | --- | --- |
| 当前 | 京东 · 算法工程师 | LLM / Agent / Skill、多模态生成、2D / 3D 数字人、评测体系 |
| 上一段 | 腾讯 · 3D 数字人技术负责人 | 技术路线与跨团队协同、UE5 驱动渲染、超写实数字人、人体重建 |
| 更早 | 橙子维阿科技 · 技术合伙人 | 技术方向决策、0→1 搭建技术团队、VR 产品 0→1 与商业化 |

### 京东 · 算法工程师（当前）

负责全流程的 2D / 3D 数字人研发，ASR、TTS、LLM 以及 Agent-Server 研发；核心是构建懂用户、懂业务的全能 AI 助理「万能博士」，同时也做懂你的数字人情感陪伴伙伴。

**主要工作**

- 对话与 Skill：JoyAI App 底层对话系统与 Skill 系统；LLM 下的 Agent-Server 与 Skill 能力建设。
- 多模态生成：文生图、图生图、文生视频、图生视频、文生 3D、图生 3D 与 3D 纹理生成；Tripo / 混元 3D 自定义部署、UniTex 纹理模型、ComfyUI 部署与调用。
- 数字人：audio2face 语音驱动的 3D 数字人；「万能博士」推流版与 2D 版数字人。
- 评测：内部评测平台建设，覆盖 LLM 评测对比、自进化对话、多模态大模型评测，服务算法与产品团队 **50+ 人**，助力模型选型与自进化升级。

**交付**

1. JoyAI App 底层对话系统与 Skill 系统，对话轮次中位数提升100%以上。
2. 内部 3D 生成网页服务 `aigc3d.jd.com`，支持文生 3D、图生 3D、文生 3D 动作。
3. audio2face 语音驱动 3D 数字人，以及「万能博士」推流版 / 2D 版数字人。
4. 评测平台与多模态评测平台建设，支撑模型选型与自进化能力升级。

**线上指标**：数字人对话系统服务**近百万级日活用户**，**峰值 QPS 几百+**；用户语音提问到客户端显示 LLM 回复首包内容**端到端 2 秒内**（含解析与生成）。相关 AI 产品综合排名**国内前列**，评测侧沉淀**数千条级评测集 10+ 个**并随产品运营与真实聊天反馈持续增补。

### 腾讯 · 3D 数字人技术负责人

作为 3D 数字人技术负责人，负责腾讯的 3D 数字人商业化业务、Unreal Engine 下的驱动渲染与前沿 AI 技术调研；同时承担超写实数字人的研发与落地，相关能力服务于[腾讯云智能数智人](https://www.tencentcloud.com/zh/document/product/1211/63239)等业务。

**主要工作**

- **UE5 数字人驱动渲染插件**：C++ 实现，输入 3D 骨骼与 BS 参数，输出完整渲染视频帧；较 UE 自带 MovieRenderQueue 更方便灵活快捷，并更好地实现了音画同步。
- **姿态与动作**：使用 3D 姿态估计算法输出人体动作帧数据，做后续平滑优化，再通过骨架迁移适配 MetaHuman 骨架及自定义模型骨架。
- **人体 / 人脸 / 头发 / 服装重建**：用 SMPL 系列实现人体 3D 重建（3DMM 框架）；照片生成人脸，输出头 FBX 与 base / normal 贴图，脚本自动化导入 UE 并用 BVH / SMPL 骨骼驱动；用 Gaussian Haircut 将图片转为 hair strands 并转成 groom 资产；研究 SewFormer（图生缝纫板片）与 DressCode（文生缝纫板片），通过 QCloth 插件在 Maya 中模拟为最终服装 mesh，并对板片做针对性优化。
- **渲染与参数化**：实现基于 PBR 材质的真实感渲染引擎；实现手语数字人的参数化表达，与前端手语翻译系统联动生成手语视频，并编写手语标注工具软件。
- **技术调研**：SMPL、3DDFA 等 3D AI 算法的调研与试验。

**交付**

- UE 插件、Python 资产自动化处理脚本、渲染服务部署；[腾讯云智能数智人](https://www.tencentcloud.com/zh/document/product/1211/63239)相关超写实数字人能力。
- 产品 / Demo：商业化 3D 手语数字人「云樱」（王者荣耀赛事手语主播）、卡通数字人「米娜」「小科」、超写实数字人「沉香」；与新华社合作的写实数字人「新小薇」、与聋协合作的手语歌曲 demo《万疆》、手语数字人「小聪」；写实主播星言、月瑶、玥橙、玥柠，卡通主播小天。

### 早期积累（2011–2019）

2011–2019 年间主要围绕 GIS 大场景空间数据、VR 与 自研3D 渲染引擎的 0→1 构建展开：从空间数据处理、几何体构建走到 PC / 移动端实时渲染，并做过陀螺仪驱动的稳定旋转控制与性能 / 包体优化。这段经历为后来的 3D 数字人技术打下了图形学与工程化基础。

**技术合伙人 · 橙子维阿科技（2015–2018）**：作为技术合伙人创业 3 年，负责技术方向决策,搭建技术团队，公司总规模一度突破 **50 人**；主导 VR 产品从 0 到 1 与商业化，橙子 VR App 一度做到行业app榜单第一,用户超2000万。这段经历让我很早就学会在资源有限的情况下定优先级、搭班子、对结果负责。

从数据到交互，我关注的能力链条：

![从空间数据到可交互数字人的能力链条](assets/diagrams/capability-chain.svg)

## 技术栈

| 类别 | 主要使用 |
| --- | --- |
| 语言 | `C++` `Python` `GLSL` `CUDA` |
| AI / 算法 | `PyTorch` `TensorRT` `Transformer` `Diffusion` `LoRA` `DPO`  |
| Agent / 工程 | `LangChain` `MCP` `A2A` `Agent-Server` `RAG` `向量检索` `ComfyUI` `Docker` `K8s` |
| 3D / 渲染 | `OpenGL` `Direct3D` `Unreal Engine` `glTF` `3D Gaussian Splatting` |
| 数据 / 服务 | `Redis` `MQ` `PostgreSQL` `GIS / 空间数据` |

## 代表系统：数字人实时交互链路

这是京东期间推进的交互主流程：用户输入可以是语音或文本，模型输出不止是文字，还携带表情、口型与动作参数，最后统一编排成帧并由渲染器输出视频或实时流。

![数字人实时交互链路](assets/diagrams/digital-human-pipeline.svg)

这个链路里最值得投入的地方，是把**音频、表情、动作、渲染**四条时间线对齐——也就是上面的 `ArrangePrepare` 那一步；它决定了数字人是「能说话的贴图」还是「可信的角色」。线上该链路服务**数十万级日活**、**峰值 QPS 百级**，从用户语音提问到客户端显示 LLM 回复首包内容**端到端 2 秒内**。

## 交互教学实验室 · VLMTune

我把大模型训练的核心知识点做成了一个**可以直接在浏览器里打开、无需部署**的交互式教学工程，面向想从零搞懂 LLM / 多模态训练的人。点开链接即可体验，配有真实运行的样例数据与计算，而不是静态示意图。

> 🟠 **在线体验（点开即用）**：<a href="https://pengyun1314123.github.io/VLMTune/" style="color:#d97706;font-weight:600;font-size:1.05em">pengyun1314123.github.io/VLMTune</a> ｜ 源码：[github.com/pengyun1314123/VLMTune](https://github.com/pengyun1314123/VLMTune)

| 板块 | 内容 |
| --- | --- |
| 总览首页 | 学习路线、核心概念速览、Transformer 信息流 3D 可视化 |
| 架构实验室 | Transformer Block 3D 结构、numpy 真实计算的注意力热力图、迷你 BPE 分词演示 |
| 数据流水线 | 8 篇埋了脏数据的样例语料走完 12 道工序，逐步展示每阶段真实输入 / 产物、SFT 模板 |
| 微调游乐场 | LoRA 参数量与显存实时计算器、7 种微调方法对比、带注解核心代码、训练 loss 曲线模拟 |
| 多模态世界 | ViT + 投影层 + LLM 架构 3D 可视化、图像 token 逐阶段产物、LLaVA 两阶段训练 |
| 知识文档 | 三篇系统化文档：架构与核心公式、微调原理与代码注解、数据全流程 |
| 模型压缩 | 剪枝，量化，蒸馏 |
| 自进化RSI | 信号源 × 进化载体 × 场景 判别器|

主要覆盖：预训练目标（CLM / MLM）、数据清洗 / 去重 / PII / 去污染、BPE、注意力 / RoPE / GQA、LoRA / QLoRA / Adapter / Prefix / DPO、ViT 视觉 token 对齐等。技术栈为 Python Flask 后端 + HTML / JS / Three.js 前端，线上版本已静态化托管在 GitHub Pages。

> 这个项目我还会**持续增加更多功能和教学内容**，欢迎到 <a href="https://github.com/pengyun1314123/VLMTune" style="color:#d97706;font-weight:600">github.com/pengyun1314123/VLMTune</a> 点个 **Star ⭐** 跟踪后续更新，也欢迎提 Issue 交流。

## 具身智能实操平台 · embodied-ai-work

把具身智能算法工程师的日常做成了一个**可在浏览器里逐项执行的实操平台**：从数据清洗与 LeRobot v3 格式转换，到 VLA / ACT / Diffusion Policy / Flow Matching / AWAC 训练，再到推理部署、量化、域随机化与 Sim2Real 评测。24 项作业全部由后端 Python 真实计算并预先跑出结果，线上静态版点开即可查看每项的参数、日志、图表与产物。

> 🔵 **在线体验（点开即用）**：<a href="https://pengyun1314123.github.io/embodied-ai-work/" style="color:#0ea5e9;font-weight:600;font-size:1.05em">pengyun1314123.github.io/embodied-ai-work</a> ｜ 源码：[github.com/pengyun1314123/embodied-ai-work](https://github.com/pengyun1314123/embodied-ai-work) ｜ 理论手册：[具身智能算法工程师工作手册](https://pengyun1314123.github.io/embodied-ai-work/%E5%85%B7%E8%BA%AB%E6%99%BA%E8%83%BD%E7%AE%97%E6%B3%95%E5%B7%A5%E7%A8%8B%E5%B8%88%E5%B7%A5%E4%BD%9C%E6%89%8B%E5%86%8C.html)

| 分组 | 可执行的作业 |
| --- | --- |
| 数据与标注 | 样例数据生成 / 质量审计 / 清洗 / 归一化往返验证 / NPZ→LeRobot v3 转换 / 多源加权混合 |
| 模型与训练 | VLA 架构探针、ACT chunk 回归、Diffusion Policy + DDIM、Flow Matching + Euler/Heun、AWAC 离线 RL、成功检测器、PBRS 奖励塑形 |
| 推理与部署 | 推理耗时追踪、Temporal Ensembling、双频控制闭环、安全层故障注入、FP32/INT8/INT4 量化基准 |
| 仿真与评测 | 域随机化迁移、系统辨识、成功率与 95% 置信区间、多 Benchmark 策略对比 |
| 工程闭环 | 可复现实验 manifest、失败案例 Pareto 归因 |

同时配套一份自包含的《具身智能算法工程师工作手册》（Markdown / 交互式 HTML，内嵌 8 个 Three.js 3D 场景），覆盖岗位职责、数据 / 训练 / 部署全链路、12 周路线图与故障排查。线上版本由 GitHub Actions 在 CI 中真实运行全部 24 项作业后导出为静态站点。

## 关注方向与技术雷达

以下是我持续跟踪与复现的开源实现，既有我自己整理 / fork 的仓库，也列出各方向当前最有代表性的上游项目，方便按图索骥交流。**这些均非本人原创**，列出只为说明我关注的技术方向。

| 方向 | 跟踪 / 复现的仓库 | 前沿上游项目 |
| --- | --- | --- |
| 3D Gaussian Splatting | [spark](https://github.com/pengyun1314123/spark) · [gsplat](https://github.com/pengyun1314123/gsplat) · [supersplat](https://github.com/pengyun1314123/supersplat) | [playcanvas/engine](https://github.com/playcanvas/engine) · [Open-DiffusionGS](https://github.com/caiyuanhao1998/Open-DiffusionGS) |
| 视频生成 | [Wan2.2](https://github.com/pengyun1314123/Wan2.2) · [seedance2-comfyui](https://github.com/pengyun1314123/seedance2-comfyui) | [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) · [LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) |
| 数字人 / 头像驱动 | [LiveAvatar](https://github.com/pengyun1314123/LiveAvatar) · [FlashAvatar-code](https://github.com/pengyun1314123/FlashAvatar-code) · [opentalking](https://github.com/pengyun1314123/opentalking) · [LiveTalking](https://github.com/pengyun1314123/LiveTalking) | [InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) · [SoulX-FlashTalk](https://github.com/Soul-AILab/SoulX-FlashTalk) |
| 2D 数字人 / 口型表情驱动 | [JoyHallo](https://github.com/pengyun1314123/JoyHallo) · [echomimic_v3](https://github.com/pengyun1314123/echomimic_v3) · [hallo3](https://github.com/pengyun1314123/hallo3) · [Wav2Lip](https://github.com/pengyun1314123/Wav2Lip) | [MuseTalk](https://github.com/TMElyralab/MuseTalk) · [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) · [Hallo2](https://github.com/fudan-generative-vision/hallo2) |
| 3D 姿态估计与人体重建 | [Multi-RoI](https://github.com/pengyun1314123/Multi-RoI) · [FMPose3D](https://github.com/pengyun1314123/FMPose3D) · [LAM](https://github.com/pengyun1314123/LAM) · [SMPLer-X](https://github.com/pengyun1314123/SMPLer-X) · [HybrIK](https://github.com/pengyun1314123/HybrIK) · [WHAM](https://github.com/pengyun1314123/WHAM) · [genHMR](https://github.com/pengyun1314123/genHMR) | [GVHMR](https://github.com/zju3dv/GVHMR) · [PromptHMR](https://github.com/yufu-wang/PromptHMR) · [4D-Humans / HMR2.0](https://github.com/shubham-goel/4D-Humans) |
| 大模型推理与 Agent | [vllm](https://github.com/pengyun1314123/vllm) · [awesome-llm-apps](https://github.com/pengyun1314123/awesome-llm-apps) | [SGLang](https://github.com/sgl-project/sglang) · [MCP Servers](https://github.com/modelcontextprotocol/servers) |
| Agent 记忆 / RAG / 向量检索 | [TencentDB-Agent-Memory](https://github.com/pengyun1314123/TencentDB-Agent-Memory) · [LightRAG](https://github.com/pengyun1314123/LightRAG) · [RAG-Anything](https://github.com/pengyun1314123/RAG-Anything) · [PIKE-RAG](https://github.com/pengyun1314123/PIKE-RAG) | [mem0](https://github.com/mem0ai/mem0) · [Letta](https://github.com/letta-ai/letta) · [Milvus](https://github.com/milvus-io/milvus) · [Qdrant](https://github.com/qdrant/qdrant) |
| 物理仿真与动作生成 | [ProtoMotions](https://github.com/pengyun1314123/ProtoMotions) · [ppf-contact-solver](https://github.com/pengyun1314123/ppf-contact-solver) | [Genesis](https://github.com/Genesis-Embodied-AI/Genesis) · [MuJoCo](https://github.com/google-deepmind/mujoco) |
| Agent 工程 / Agentic Coding | [claude-code](https://github.com/pengyun1314123/claude-code) · [claudecodeui](https://github.com/pengyun1314123/claudecodeui) · [Agent-Reach](https://github.com/pengyun1314123/Agent-Reach) | [LangGraph](https://github.com/langchain-ai/langgraph) · [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) · [DeerFlow](https://github.com/bytedance/deer-flow) · [Browser Use](https://github.com/browser-use/browser-use) · [Langfuse](https://github.com/langfuse/langfuse) · [Claude Code](https://github.com/anthropics/claude-code) · [OpenAI Codex](https://github.com/openai/codex) |
| 后训练 / 训练工程 | [minimind](https://github.com/pengyun1314123/minimind) · [nanochat](https://github.com/pengyun1314123/nanochat) | [LlamaFactory](https://github.com/hiyouga/LlamaFactory) · [ms-swift](https://github.com/modelscope/ms-swift) · [Unsloth](https://github.com/unslothai/unsloth) · [veRL](https://github.com/verl-project/verl) · [TRL](https://github.com/huggingface/trl) |

## 联系

- **GitHub**：[@pengyun1314123](https://github.com/pengyun1314123) — 最方便，欢迎提 Issue 或直接交流。
- **邮箱**：[pengyun1314123@126.com](mailto:pengyun1314123@126.com)
- **微信**：pengyun1314123
- **欢迎交流**：大模型应用、Agent / Skill / 记忆系统、RAG 与向量检索、后训练（LoRA / 蒸馏）、数字人方案、3D 重建与 AIGC 落地。目前在京东做算法工程，也很乐意聊聊 AI 编程带来的新可能。

## 近期动态

新增了llm领域的全流程方面的工作，欢迎指正建议 [LLM-WORK](https://github.com/pengyun1314123/llm-work)。同时也以一个具身智能工作者的角度详细列了任务的一角，后续逐步完善补充。[embodied-ai-work](https://github.com/pengyun1314123/embodied-ai-work)（[在线实操平台 ↗](https://pengyun1314123.github.io/embodied-ai-work/)）. 网页体验具身流水线使用 [具身智能实操台](https://pengyun1314123.github.io/embodied-ai-work/) 欢迎交流。

<p align="center">
  <a href="https://github.com/pengyun1314123">
    <img src="assets/badges/github-stats.svg" alt="GitHub stats for pengyun1314123" />
  </a>
</p>
