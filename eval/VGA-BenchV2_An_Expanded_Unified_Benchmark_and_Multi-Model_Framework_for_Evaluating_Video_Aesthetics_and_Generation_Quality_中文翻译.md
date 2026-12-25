# VGA-BenchV2：面向视频美学与生成质量评估的扩展统一基准与多模型框架

> **原文**: VGA-BenchV2: An Expanded Unified Benchmark and Multi-Model Framework for Evaluating Video Aesthetics and Generation Quality
> **作者**: Longteng Jiang, DanDan Zheng, Qianqian Qiao, Heng Huang, Huaye Wang（蚂蚁集团，北京）; Yihang Bo, Bao Peng（北京电影学院）; Jingdong Chen, Jun Zhou（蚂蚁集团，通讯作者）; Xin Jin（北京通用人工智能研究院 BIGAI / 通用人工智能国家重点实验室，通讯作者）
> **arXiv**: arXiv:2608.25452v1 [cs.CV]，2026-08-26，CC BY 4.0
> **会议**: IJCAI 2026
> **链接**: https://arxiv.org/abs/2608.25452
> **资源**: https://huggingface.co/datasets/BestiVictoryLab/VGA-Bench
> **译者说明**: 本文为完整全文翻译（正文、图注、5 张表格、公式与参考文献）。带 *（译者注）* 标记的段落为译者补充的说明，非原文内容；V2 与 V1（arXiv:2604.10127）的差异、原文中的重复表述与可疑数值均在译者注中标出。V2 的具体子维度完整定义与逐维度明细表位于原文附录，本次 arXiv HTML 版本未含附录，故本文只译出正文所载内容。

---

## 摘要

AIGC 视频生成的飞速发展，呼唤超越技术保真度、纳入以人为中心的美学评估的评测框架。现有基准常常忽略视觉美学、艺术风格与人类偏好等细粒度的感知品质。为弥补这一局限，我们提出 **VGA-BenchV2**——一个扩展的、与人类对齐的基准与优化框架，用于联合评估并提升视频生成质量与美学价值。

VGA-BenchV2 构建于 VGA-Bench 之上，保留了原有的细粒度分类法：两个主维度——**美学（Aesthetic）** 与 **生成（Generation）**——以及 52 个子维度。在该分类法指导下，我们整理了 1,016 条多样化提示词，并收集了由 12 个主流视频生成模型生成的超过 60,000 个视频。更重要的是，VGA-BenchV2 大幅扩展了人工标注监督：新增 36,000 条任务级标注，其中美学质量 16,200 条、美学标签 13,200 条、生成质量 6,600 条，相对 VGA-Bench 分别实现了 **13.46×、11.15×、1.55×** 的规模提升。

利用这一扩大的标注语料，我们开发了一套**混合评测器架构**：VAQA-Net 负责连续美学打分，两个基于 Qwen 的大视觉-语言模型（LVLM）评测器 VTag-Net 与 VGQA-Net 分别负责美学标签与生成质量评估。大量实验表明，该架构在不同生成模型上都与人类判断高度一致。除评估之外，VGA-BenchV2 进一步引入**从评估到优化（evaluation-to-optimization）** 的流水线：学到的美学评测器作为奖励模型，用于基于强化学习的生成器微调。由此形成了从基准构建与人工监督，到自动评测与模型优化的闭环，使视频生成器不仅在真实感上、也在美学质量与人类偏好对齐上取得提升。资源见 https://huggingface.co/datasets/BestiVictoryLab/VGA-Bench 。

> **图 1 | VGA-BenchV2 总览。** 左：支撑评测器训练的扩展人工标注；中：VAQA-Net、VTag-Net 与 VGQA-Net 组成的混合评测器架构；右：对 12 个最先进视频生成模型的整体评测，可视化展示了从 VGA-Bench 的 52 个子维度中挑选的 10 个代表性维度上的表现。底部面板展示使用 RL 的评估到优化流水线。
>
> *图内解读*：原图沿"数据 → 评测器 → 评测应用"自左向右展开：左侧标注层给出支撑评测器训练的扩展人工标注（对应三类任务的新增量）；中间并列展示回归型网络 VAQA-Net 与两个 LVLM 型评测器（VTag-Net、VGQA-Net，以 Qwen3-VL-32B 为骨干）；右侧为 12 个模型在 52 个子维度中挑出的 10 个代表维度上的整体评测可视化；底部面板给出"VAQA-Net 分数作奖励 → RL 微调生成器"的评估到优化流水线。

---

## 1 引言

文生视频生成已迅速从早期的概念验证系统，演进为越来越强的生成模型，能够从自然语言提示合成连贯、时序稳定、视觉上引人注目的视频 Blattmann et al. (2023a); Blattmann et al. (2023b); Luo et al. (2023); Khachatryan et al. (2023)。扩散模型 Blattmann et al. (2023a); Song et al. (2020)、基于 Transformer 的架构 Liu et al. (2022); Selva et al. (2023) 以及大规模视觉-语言预训练 Chen et al. (2023); Wang et al. (2023b); Dou et al. (2022) 的最新进展进一步加速了这一进程，使最先进的系统 Wan et al. (2025); Kong et al. (2024); Tang et al. (2025); Liu et al. (2024); HaCohen et al. (2024); Team (2024); Ma et al. (2024); Yang et al. (2024); Wang et al. (2023a); Zhang et al. (2025); Wang et al. (2025a); Guo et al. (2023); Blattmann et al. (2023a) 能够支撑日益多样的创作场景。随着这些模型在数字艺术、影视制作、广告与虚拟现实中走向真实落地，评测已不再局限于验证视频在技术上是否合理，还必须衡量生成内容是否具有美学吸引力、风格是否可控、是否与人类视觉偏好对齐。

然而，多数现有评测协议仍围绕技术正确性设计。FVD Unterthiner et al. (2019)、CLIP Score Hessel et al. (2021) 及其进阶变体 Liu et al. (2023) 等指标，主要量化分布相似性、时序一致性、提示词对齐度或低层视觉伪影。这些度量有助于诊断基础生成质量，但对构图、光照、色彩和谐、电影化表达与风格可控性等感知与艺术因素，洞察有限。更重要的是，传统指标通常只充当**被动**的评测工具：它们能对模型排名或比较，却难以提供可直接用于改进视频生成器的、与人类对齐的监督信号。

为填补这一评测空白，学界已提出一系列视频生成基准。V-Bench Huang et al. (2024) 是迈向标准化多维评测的代表性努力，但它对视频美学的处理仍较粗糙，且严重依赖 MUSIQ Ke et al. (2021)、DINO Caron et al. (2021) 等现成打分模型。VGA-Bench Jiang et al. (2026) 通过引入细粒度分类法联合评测美学质量、美学标签与生成质量，进一步推进了这一方向。然而，随着视频生成模型越来越强、应用越来越广，仅有基准已不足够：可靠的美学评测需要规模大得多的人工标注监督、表达力更强的评测器架构，以及一套把人类偏好判断转化为可执行优化信号的机制。这些需求催生了 VGA-BenchV2——它把 VGA-Bench 从细粒度评测基准，扩展为统一了大规模标注、混合自动评测与基于强化学习的模型优化的、与人类对齐的框架。

值得注意的是，V-Bench Huang et al. (2024) 是开创性的、跨多维度系统评估 AIGC 视频的努力，标志着向标准化评测迈出的重要一步。但它把视频美学的多面性简化为有限的一组标量度量，并严重依赖 MUSIQ Ke et al. (2021)、DINO Caron et al. (2021) 等现成打分模型。这种依赖不可避免地导致粒度粗糙、潜在领域偏差，以及可解释性有限、难以指导生成模型改进。VGA-Bench Jiang et al. (2026) 通过引入联合评测视频美学质量、美学标签与生成质量的细粒度基准，进一步推进了这一方向。然而，其评测器训练仍受限于人工标注监督的规模，且该基准主要聚焦于评测本身，尚未形成从人类偏好建模到生成模型优化的闭环。

> *（译者注：上两段在原文中确实连续出现、内容高度重复——第一段承接"现有评测协议"的更宏观批评，第二段几乎重述了同一组局限。这是原文的写作冗余，此处按原文完整译出，读者可略过。）*

为解决上述局限，本文提出 VGA-BenchV2（见图 1）——一个扩展的、与人类对齐的基准与优化框架，用于视频美学与生成质量评估。构建于 VGA-Bench Jiang et al. (2026) 之上，VGA-BenchV2 保留了原有的细粒度分类法（两个主维度：美学与生成，共 52 个子维度），同时在人工标注规模、评测器架构与优化能力上做了实质扩展。我们的主要贡献概括如下：

- **大规模人工标注扩展**：与 VGA-Bench Jiang et al. (2026) 相比，VGA-BenchV2 通过新增 36,000 条任务级标注大幅扩展了人工标注监督，其中包括 16,200 条美学质量评估标注、13,200 条美学标签标注与 6,600 条生成质量评估标注。这对应三个任务相对 VGA-Bench 的 13.46×、11.15×、1.55× 规模提升，把该基准从面向评测的套件转变为大规模、与人类对齐的**训练基础设施**。
- **人工监督的混合评测器架构**：利用扩大的标注语料，我们开发了一套混合评测器系统，由负责连续美学打分的 VAQA-Net，以及两个基于 Qwen 的大视觉-语言模型评测器 VTag-Net、VGQA-Net 组成（分别负责美学标签与生成质量评估）。该设计把专门化的美学回归与基于 LVLM 的语义推理结合起来，实现可扩展、可解释且与人类对齐的跨模型评测。
- **通过强化学习打通评估到优化**：超越被动评测，VGA-BenchV2 引入评估到优化的流水线，让学到的美学评测器充当奖励模型，用于基于强化学习的视频生成器微调。通过把美学分数作为奖励信号，该框架将人类审美偏好转化为可执行的优化目标，证明 VGA-BenchV2 能直接引导生成模型走向更高的美学质量与更好的人类偏好对齐。
- **统一的基准、评测器与优化基础设施**：VGA-BenchV2 把 52 个细粒度评测维度、1,016 条多样化提示词、12 个主流模型生成的 60,000 多个视频、大规模人工标注、混合自动评测器以及基于强化学习的优化，集成到一个统一框架中，从而支持系统化分析、公平的跨模型比较以及视频生成模型的闭环改进。

我们相信，VGA-BenchV2 不仅是一个严格的评测平台，更是推动下一代具备更强审美智能、艺术可控性与人类偏好对齐能力的视频生成系统的关键基础设施。

> **图 2 | VGA-Bench（V1）与 VGA-BenchV2（V2）的对比。** 两者都包含人工标注与多模型评测；V2 扩展了标注规模、增加了混合评测器，并支持可选的 RL 优化。
>
> *图内解读*：原图将 V1 与 V2 并置对照，两者共同的部分是"人工标注 + 多模型评测"；差异集中在三处——标注规模（V2 新增 36,000 条）、评测器（V1 三个专用网络 → V2 混合架构）、以及优化能力（V1 无 → V2 支持可选的 RL 微调闭环）。

---

## 2 相关工作

**表 1 | 与现有视频生成基准的对比。** VGA-BenchV2 保留 VGA-Bench 的细粒度美学与生成分类法，同时以混合人类对齐评测器与评估到优化流水线做了进一步扩展。

| 基准 | 美学维度数 | 评测器架构 | 标注用途 | RL 优化 |
| --- | --- | --- | --- | --- |
| V-Bench Huang et al. (2024) | 1 | 现成专家模型 | 仅用于对齐验证 | ✗ |
| V-Bench2.0 Zheng et al. (2025) | 2 | 现成专家模型 | 仅用于对齐验证 | ✗ |
| T2V-CompBench Sun et al. (2025) | 0 | 基于 MLLM | 仅用于对齐验证 | ✗ |
| ChronoMagic-Bench Yuan et al. (2024) | 0 | 混合式 | 仅用于对齐验证 | ✗ |
| StoryEval Wang et al. (2025b) | 0 | 基于 MLLM | 仅用于对齐验证 | ✗ |
| VGA-Bench Jiang et al. (2026) | 21 | 专用网络 | 训练 + 对齐 | ✗ |
| **VGA-BenchV2（本文）** | **21** | **混合式：专用网络 + LVLM** | **训练、对齐 + 奖励** | **✓** |

"标注用途"一列是两张基准表的关键分野：V1 与更早的基准把人工标注主要用于**验证**自动指标与人类是否一致（Alignment Only），VGA-Bench 开始用标注**训练**评测器（Training & Alignment），而 V2 进一步把标注用于训练**奖励模型**（Reward），从而支撑 RL 微调。

尽管视频生成模型进步迅速，对其评测仍具挑战。FVD Unterthiner et al. (2019)、CLIP Score Hessel et al. (2021) 及其进阶变体 Liu et al. (2023) 等早期指标，主要衡量分布相似性、时序一致性、提示词对齐度或低层视觉伪影。它们对评估基础技术质量有用，却不足以刻画构图、光照、色彩和谐、艺术风格与整体审美吸引力等细粒度感知因素。

近期的一系列基准推动了更系统的视频生成模型评测。V-Bench Huang et al. (2024) 提供了有代表性的多维评测协议，V-Bench2 Zheng et al. (2025) 进一步扩展了评测范围。其他基准，包括 ChronoMagic-Bench Yuan et al. (2024)、T2V-CompBench Sun et al. (2025) 与 StoryEval Wang et al. (2025b)，则聚焦于时序连贯性、组合绑定与叙事一致性等互补方面。与这些工作相比，VGA-Bench Jiang et al. (2026) 的独特之处在于它对视频美学做了细粒度处理，在统一分类法内联合建模美学质量、美学标签与生成质量。

VGA-BenchV2 进一步把 VGA-Bench Jiang et al. (2026) 从细粒度评测基准扩展为与人类对齐的评测与优化框架。具体而言，它强化了人工标注监督，引入结合"专用美学打分 + 基于 LVLM 的标签与生成质量评估"的混合评测器架构，并进一步把评测与基于强化学习的生成器优化连接起来。通过这种方式，VGA-BenchV2 超越了被动基准测试，形成一个连接基准设计、人工标注、自动评测与模型改进的闭环框架。

---

## 3 VGA-BenchV2 的构建

### 3.1 继承的评测分类法

VGA-BenchV2 继承 VGA-Bench Jiang et al. (2026) 的细粒度评测分类法，以保证连续性、可复现性与跨版本可比性。我们并未重新设计基准维度，而是保留原有分类法作为评测骨架，把 V2 的扩展集中在人工标注扩充、混合评测器训练与评估到优化。总体上，该分类法包含 52 个子维度，组织为两个主类别：**美学**与**生成**。

**美学**类别由两个互补视角构成。

- **美学质量（Aesthetic Quality）** 以连续分数度量生成视频的感知吸引力，涵盖改编自 VADB Qiao et al. (2025) 的十个维度：整体评分（Ovr）、构图（Com）、景别（SS）、光照（Lig）、影调（VT）、色彩（Col）、景深（DoF）、表情（Exp）、服装（Cos）与妆容（Mak）。
- **美学标签（Aesthetic Tagging）** 以分类标签描述离散的视觉与风格属性。遵循摄影与电影摄影原理 Qiao et al. (2025); Matbouly (2022); Deren (1960); Brown (2016)，它包含十一个标签维度：构图类型（CT）、景别（ST）、光源数量（NoLS）、光源位置（LSP）、光质（LQ）、光色（LC）、色温（ColT）、饱和度（Sat）、亮度（Bri）、对比度（Con）与景深（DoF）。这 21 个美学相关维度既支持定量的模型排名，也支持对视觉风格可控性的可解释分析。

> *（译者注：V2 把色温的缩写改为 ColT，修掉了 V1 中"色温 Col"与"色彩 Col"共用缩写的歧义——V1 的表 8（标签）与表 7（美学质量）里 Col 含义不同，读起来容易混淆。）*

**生成**类别评估生成视频是否语义忠实、物理合理、视觉稳定。沿用 VGA-Bench Jiang et al. (2026) 并在 V-Bench Huang et al. (2024) 基础上，VGA-BenchV2 保留 31 个生成质量子维度，分为三方面。

- **视频-文本一致性** 包含：角色-文本一致性（Cha-T）、动作-文本一致性（Act-T）、物体-文本一致性（Obj-T）、场景-文本一致性（Sce-T）、物体位置-文本一致性（Pos-T）、镜头运动-文本一致性（Cam-T）、物体属性-文本一致性（Att-T）、视频内容-文本一致性（Cnt-T）、视频风格-文本一致性（Sty-T）与视频速度-文本一致性（Spd-T）。
- **真实性与合理性** 包含：刚体碰撞真实性（Rig-R）、流体运动真实性（Flu-R）、气体运动真实性（Gas-R）、渐变变化真实性（Gra-R）、物体轨迹真实性（Tra-R）、动作真实性（Act-R）、场景真实性（Sce-R）、物体真实性（Obj-R）、角色生成质量（Cha-R）、天气表现真实性（Wea-R）、时代表现真实性（Tim-R）、光影真实性（Lig-R）、运动场景合理性（Dyn-R）、文本属性表现（Att-R）、整体真实性（Glo-R）与不现实描述-想象性呈现（Ima-R）。
- **基础质量** 包含：视频无噪（Noi）、异常光照检测（AbL）、视频清晰度（Cla）、静态内容稳定性（Sta）与静态内容无畸变（Dis）。我们用后缀 "-T" 表示视频-文本一致性维度，"-R" 表示真实性或合理性维度，基础质量维度则使用独立的助记缩写。详细定义与评估标准见原文附录。

> *（译者注：V1 的视频-文本一致性是 11 维、真实性与合理性是 15 维；V2 把 V1 一致性里的第 11 项"不现实描述-想象性呈现"归入了真实性与合理性类（记为 Ima-R），于是变成 10 + 16 + 5 = 31。这属于归类调整，维度总数与语义未变。）*

> **图 3 | 三个核心维度的提示词、其对应子维度，以及示例生成视频。**
>
> *图内解读*：与 V1 图 2 同一套示例。原图分三行展示"维度对齐提示词 → 目标子维度 → 生成视频帧"：美学质量行强调色彩对比与构图整齐；美学标签行包含"单一光源 + 侧光 + 框架式构图 + 冷色温"等多标签组合；生成质量行给关键词（场景 + 天气）与对应维度（场景-文本一致性、场景真实性、天气表现真实性）。

### 3.2 提示词套件与视频池

VGA-BenchV2 继承 VGA-Bench Jiang et al. (2026) 的提示词套件，以保证跨版本可比性与稳定的逐维度评测。该套件按**显式属性指明**原则设计：每条提示词显式触发一个或多个目标维度，使标注者与自动评测器只评估那些在提示词中有语义依据的属性。这一设计降低了人工标注与自动评测两个环节的歧义。

提示词套件包含 1,016 条提示词，其中美学质量 200 条、美学标签 220 条、生成质量 596 条。每个维度至少由 50 条提示词覆盖，套件同时支持单维度与多维度组合。我们还保留了两个轻量子集（508 条与 127 条），以便在不同算力预算下高效评测。

在 VGA-BenchV2 中，提示词套件充当三个下游组件的统一锚点：大规模人工标注、有监督的评测器训练，以及评估到优化实验。通过复用与 VGA-Bench 相同的维度对齐提示词，VGA-BenchV2 得以隔离"扩展人工监督"与"改进评测器设计"的效果，同时保持一致的基准协议用于比较视频生成模型。

> **图 4 | 三个核心维度的人工标注示例。**
>
> *图内解读*：上半部为美学质量逐维度打分（如 Overall 4.8 / Composition 5.6 / Lighting 4.4），中部为美学标签的离散取值（如光源数量=单一光源、亮度/色温类别），下半部为生成质量的结构化选项问答（如"静态内容稳定性：2（较不稳定，内容有明显变化，但整体仍可辨认为一致）"）。

### 3.3 大规模人工标注扩展

VGA-BenchV2 的一个核心目标，是把 VGA-Bench 从面向评测的基准，转变为面向自动视频评测器的、与人类对齐的训练基础设施。为此，我们在 VGA-Bench Jiang et al. (2026) 的基础上大幅扩展了任务级人工标注。具体地，VGA-BenchV2 引入 36,000 条新采集的标注，包括美学质量评估 16,200 条、美学标签 13,200 条、生成质量评估 6,600 条。这些标注为评测器训练、对齐验证与奖励建模提供直接监督。

**表 2 | VGA-BenchV2 中的人工标注扩展。** 我们报告美学质量、美学标签与生成质量三类任务级监督量。VGA-BenchV2 大幅增加了用于评测器训练与对齐的人工标注数据量。

| 任务 | VGA-Bench 监督量 | V2 新增标注 | V2 合计 | 规模提升 |
| --- | --- | --- | --- | --- |
| 美学质量 | 1,300 | +16,200 | 17,500 | 13.46× |
| 美学标签 | 1,300 | +13,200 | 14,500 | 11.15× |
| 生成质量 | 12,000 | +6,600 | 18,600 | 1.55× |
| **合计** | **14,600** | **+36,000** | **50,600** | **3.47×** |

*（这张表是理解 V2 贡献的关键：相对新增的绝对量，更值得注意的是"基数效应"——美学质量与美学标签的监督量从千级被拉到万级（13× 以上），而生成质量原本已有 12,000 条、增幅只有 1.55×。这也解释了为什么 VTag-Net 换成了 32B 级 LVLM 做指令微调后指标大幅跃升。）*

#### 3.3.1 标注协议与质量控制

我们采用"专家引导 + 多标注者"的标注协议。领域专家首先为每个任务提供示范标注与详细的评分准则；受训标注者随后参照示范标注剩余样本；专家再做分批审计，以保证标注一致性。若某批次未通过质量检查，整批被驳回并重新标注。

对于美学质量，每个样本按 0–10 打分，最终分数由多次独立评分取平均得到。对于美学标签，标注者给出构图类型、光源位置、景别、色温、对比度等离散视觉标签，最终标签由多数表决确定。对于生成质量，每个维度被表述为一个任务特定的问题，并配以结构化的有序选项，使标签能刻画语义一致性、真实性与基础视觉质量的不同等级。

重要的是，所有标注任务都遵循继承自提示词套件的显式触发原则：标注者只评估提示词明确指定的维度。这避免了在未提及属性上做主观臆测，确保每个标签在"提示词-视频"对上都有语义依据。

### 3.4 混合自动评测网络

借助扩大后的人工标注语料，VGA-BenchV2 超越了轻量级的任务专用评测器，训练出一套鲁棒的、与人类对齐的混合评测器系统。该架构把专门化的美学回归与基于 LVLM 的语义推理结合起来，由负责连续美学打分的 VAQA-Net、负责美学标签的 VTag-Net 与负责生成质量评估的 VGQA-Net 组成。

**VAQA-Net（美学打分）**：我们采用两阶段迁移学习策略。首先，视频编码器从 VADB 预训练模型初始化，以继承美学表征。其次，模型在大规模生成视频数据集上微调，该数据集包含来自 12 个主流生成模型的 8,366 个视频及其高质量人工标注。评估在 1,186 个生成视频的留出集上进行，以检验泛化能力。

**VTag-Net 与 VGQA-Net（基于 LVLM 的评测器）**：为支持语义推理与细致评估，我们采用 Qwen3-VL-32B Bai et al. (2025) 作为骨干，并施加指令微调以适配任务。

- **VTag-Net**：在真实 VADB 视频与 11,100 个带有美学家标签人工标注的生成视频的混合数据上训练，输出离散视觉标签。
- **VGQA-Net**：在 7,054 个带有问答对人工标注的生成视频上训练，优化其连贯推理与生成质量评估能力。

训练集包含来自全部 12 个源模型的代表性样本，以保证跨生成范式的泛化性。

VAQA-Net、VTag-Net 与 VGQA-Net 的网络架构见图 5。

> **图 5 | 混合评测网络总览。** VAQA-Net 通过预训练编码器与回归头预测标量美学分数；VTag-Net 与 VGQA-Net 则以 LVLM 为骨干，通过指令微调实现美学标签与质量推理。
>
> *图内解读*：左侧 VAQA-Net 沿用 V1 结构（冻结视频编码器 + MLP + 多任务回归头，输出整体与 9 个子维度分数）；右侧两个 LVLM 评测器把视频帧与任务指令一起送入 Qwen3-VL-32B 骨干，VTag-Net 输出 11 个标签维度上的离散类别（如"单一光源""冷色温"），VGQA-Net 输出针对 31 个维度的结构化问答答案（带等级的选项文本）。与 V1 里 VTag-Net 的"分类头"式网络相比，LVLM 版具备显式的语言推理能力，输出也更易解释。

### 3.5 评估到优化接口

VGA-BenchV2 中学到的评测器不仅是被动的评测指标，还可以作为生成器优化的奖励模型。具体来说，VAQA-Net 预测的美学分数提供了一个反映与人类对齐的视觉偏好的标量奖励。该奖励可被纳入基于强化学习的微调流水线，使视频生成器在保持稳定的同时，优化到更高的美学质量。

形式上，给定提示词 $p$，当前策略 $\pi_\theta$ 生成视频 $v\sim\pi_\theta(\cdot\mid p)$，VAQA-Net 输出标量奖励：

$$
r_\phi(v)=\mathrm{VAQA}_\phi(v), \tag{1}
$$

其中 $\phi$ 表示冻结的评测器参数。为稳定训练，施加 KL 正则化：

$$
\tilde{r}(v,p)=r_\phi(v)-\lambda_{\mathrm{KL}}\,D_{\mathrm{KL}}\!\left(\pi_\theta(\cdot\mid p)\,\|\,\pi_{\mathrm{ref}}(\cdot\mid p)\right), \tag{2}
$$

归一化优势为

$$
A_i=\frac{\tilde{r}_i-\mu_{\mathcal{B}}}{\sigma_{\mathcal{B}}+\epsilon}, \tag{3}
$$

其中 $\mu_{\mathcal{B}}$ 与 $\sigma_{\mathcal{B}}$ 分别是批内的均值与标准差。

在策略优化方面，未裁剪与裁剪后的优势定义为

$$
\begin{split}
r_{i,t}&=\rho_{i,t}A_i,\\
c_{i,t}&=\mathrm{clip}(\rho_{i,t},1-\epsilon,1+\epsilon)A_i,\\
\rho_{i,t}&=\frac{\pi_{\theta}(a_{i,t}\mid s_{i,t})}{\pi_{\theta_{\mathrm{old}}}(a_{i,t}\mid s_{i,t})},
\end{split} \tag{4}
$$

裁剪后的 GRPO 目标为

$$
\mathcal{L}_{\mathrm{GRPO}}(\theta)=-\mathbb{E}_{i,t}\big[\min(r_{i,t},c_{i,t})\big]. \tag{5}
$$

该形式鼓励高奖励样本贡献更强的更新，同时约束策略漂移。详细的实现与训练参数见第 4 节。

> *（译者注：这套公式即 GRPO（Group Relative Policy Optimization）的标准写法：式(1)–(2) 把"评测器分数"当作奖励并减去相对参考策略的 KL 惩罚；式(3) 用同一批视频内部做 z-score 归一化得到优势，从而**不需要价值网络（critic）**，这就是 GRPO 相对 PPO 最核心的简化；式(4)–(5) 再用 PPO 式的重要性采样比率裁剪做保守更新。把它用在视频生成上时，奖励信号来自一个"打分器"，因此奖励模型的质量直接决定微调能把生成器推多远——这正是 V2 花大力气扩大人工标注的根本原因。）*

---

## 4 实验与结果

### 4.1 自动评测器的验证

**表 3 | 美学评测器的验证。** 我们对 VAQA-Net 报告 SROCC（%），对 VTag-Net 报告分类准确率（%）。具体地，对类别数 ≤4 的维度采用 Top-1 准确率，对类别数 >4 的维度采用 Top-2 准确率（以 * 标记），以适配不同的标签空间大小。

| VAQA-Net 维度 | SROCC | VTag-Net 维度 | 类别数 | Acc. |
| --- | --- | --- | --- | --- |
| 整体评分（Overall Score） | 87.6 | 色温（ColT） | 3 | 64.8 |
| 构图（Com） | 86.9 | 饱和度（Sat） | 3 | 71.9 |
| 景别（SS） | 87.4 | 亮度（Bri） | 3 | 70.3 |
| 光照（Lig） | 87.2 | 对比度（Con） | 3 | 75.0 |
| 影调（VT） | 87.4 | 光质（LQ） | 2 | 66.3 |
| 色彩（Col） | 86.5 | 光色（LC） | 4 | 93.6 |
| 景深（DoF） | 87.4 | 光源位置（LSP） | 5 | 68.3* |
| 表情（Exp） | 89.2 | 光源数量（NoLS） | 2 | 83.7 |
| 服装（Cos） | 88.4 | 构图类型（CT） | 7 | 49.8* |
| 妆容（Mak） | 86.3 | 景别（ST） | 5 | 75.9* |
|  |  | 景深（DoF） | 2 | 76.1 |

**表 4 | VGQA-Net 的验证。** 我们报告 31 个子维度上的准确率（%）。后缀 -T 与 -R 分别表示视频-文本一致性与真实性/合理性。

| 维度 | Acc. | 维度 | Acc. | 维度 | Acc. | 维度 | Acc. |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cha-T | 70.5 | Sty-T | 69.6 | Sce-R | 89.2 | Glo-R | 69.8 |
| Act-T | 70.7 | Spd-T | 76.6 | Obj-R | 81.2 | Ima-R | 59.2 |
| Obj-T | 75.2 | Rig-R | 62.2 | Cha-R | 56.8 | Noi | 58.3 |
| Sce-T | 74.7 | Flu-R | 75.6 | Wea-R | 66.8 | AbL | 85.7 |
| Pos-T | 64.3 | Gas-R | 78.3 | Tim-R | 83.1 | Cla | 66.4 |
| Cam-T | 72.5 | Gra-R | 80.4 | Lig-R | 80.5 | Sta | 50.5 |
| Att-T | 72.6 | Tra-R | 62.1 | Dyn-R | 67.0 | Dis | 71.7 |
| Cnt-T | 58.4 | Act-R | 80.2 | Att-R | 78.7 | – | – |

*（31 个维度的平均准确率约 71.3%（由表中 31 个数值求平均可得）。最高为 Sce-R 89.2%、AbL 85.7%、Lig-R 80.5%；最低为 Sta 50.5%、Cha-R 56.8%、Noi 58.3%——"静态内容稳定性"接近二分类瞎猜水平，说明它是最难判定的维度之一。）*

为确保 VGA-BenchV2 的可靠性，我们在留出测试集上把自动评测器与人类真值做了严格对照验证。在美学方面，表 3 显示 VAQA-Net 在整体评分上取得了 87.6% 的高 SROCC，表明其与人类专家具有很强的排序一致性。同时，VTag-Net 给出稳健的分类性能，尤其在光色（93.6%）与光源数量（83.7%）这类客观维度上，验证了其识别视觉元素的精度。在生成质量方面，VGQA-Net（表 4）在全部 31 个细粒度维度上表现出一致的对齐度，平均准确率约 71.3%。在场景真实性（89.2%）、异常光照检测（85.7%）这类挑战性类别上的高分，确认了我们基于 MLLM 的评测器能作为有效、可扩展的人类评估代理。

这些高分不仅证明了我们模型的有效性，也表明它们的预测与专家人工标注紧密对齐，印证了表 1 所强调的"与人类对齐的监督"。

> *（译者注：与 V1 的对比值得留意。V1 的 VAQA-Net 用"五分类准确率"（把 0–10 分打散成 5 档）报告 76.9%，V2 改用 SROCC 报告 87.6%——指标本身换了，不能直接说"提升了 10 个点"。VTag-Net 则从"分类头小网络 + Top-2 准确率（Con 90%、Sat 89%）"变成"32B LVLM 指令微调 + 分级准确率"，报告口径不同（多数维度改报 Top-1），数值整体看似下降（如 CT 45%→49.8% 实为 Top-2 vs Top-2 可比，而 Sat 89%→71.9% 是 Top-2 换 Top-1 的不可比）。对这类跨版本数字，务必回到指标定义上看。）*

### 4.2 VGA-BenchV2 评测结果

我们用训练好的 VAQA-Net、VTag-Net 与 VGQA-Net 评测所有生成模型，考察它们在多样化的美学与质量维度上的表现。为保证排名公平无偏，用于评测的所有生成视频都严格排除在评测器训练过程之外，避免数据泄漏。被评测模型按发布时间排列：Stable Video Diffusion（SVD）Blattmann et al. (2023a)、AnimateDiff-v2 Guo et al. (2023)、LaVie Wang et al. (2025a)、Show-1 Zhang et al. (2025)、ModelScope Wang et al. (2023a)、CogVideoX Yang et al. (2024)、Latte-1 Ma et al. (2024)、Mochi Team (2024)、LTXVideo HaCohen et al. (2024)、HunyuanVideo Kong et al. (2024)、Wan2.2 Wan et al. (2025) 与 Sora2 Liu et al. (2024)。

排名指标定义如下：

- **美学质量**：按预测分数的平均值排名（越高越好）。
- **美学标签**：以对齐准确率为指标（即生成视频是否成功体现了提示词所要求的标签），平均准确率越高说明可控性越好。
- **生成质量**：按所有子维度的平均分排名，平均值越高说明生成保真度与一致性越好。

将三个主类别内所有子维度归一化后求平均得到最终汇总结果，见表 5。各模型在具体子维度上的详细表现见原文附录。

> *（译者注：与 V1 相比，V2 的评测模型名单里 Wan2.1 换成了 Wan2.2——V2 的评测对象更新了一代，但 V1 的附录表 7–12 仍是 Wan2.1 的结果。）*

### 4.3 通过强化学习进行美学优化

为验证评测器的实际效用，我们使用第 3.5 节所述的评估到优化接口微调 Wan2.1。如图 6 所示，以 VAQA-Net 的整体评分作为奖励，采用 Flow-GRPO Liu et al. (2025)，并结合 LoRA 与 ODE-to-SDE 转换。

在留出测试集上的定量结果显示，平均美学分数从 **0.49 提升到 0.52**。定性结果显示，微调后的视频呈现出更具吸引力的视觉构图与更高的整体美学质量。这些结果表明，VGA-BenchV2 的评测器不仅支持被动评测，还能支撑由奖励驱动的视频生成器优化。

> **图 6 | RL 美学优化流水线。** 我们使用 Flow-GRPO 算法微调视频生成模型，并以 VAQA-Net 作为奖励模型以提升艺术质量。
>
> *图内解读*：原图为闭环流程图：文本提示 → 待微调生成器（Wan2.1 + LoRA）→ 采样视频 → VAQA-Net 打Overall分 → 与参考策略的 KL 一起构成奖励 → 组内相对优势归一化 → 裁剪后的 GRPO 更新回生成器；图中标注了 LoRA 低秩适配与 ODE-to-SDE 采样转换两个实现细节（Flow-GRPO 需要对确定性 ODE 采样做随机化，才能获得可探索的策略分布）。

**表 5 | 最先进文生视频生成模型在美学分数（Aes. Score）、标签分类准确率（Tag Cla.）与生成等级（Gen. Level）上的性能对比**

| 模型 | Aes. Score | Tag Cla. | Gen. Level |
| --- | --- | --- | --- |
| SVD Blattmann et al. (2023a) | 0.20 | 0.60 | 0.69 |
| AnimateDiff Guo et al. (2023) | 0.36 | 0.57 | 0.67 |
| LaVie Wang et al. (2025a) | 0.34 | 0.58 | 0.68 |
| Show-1 Zhang et al. (2025) | 0.29 | 0.60 | 0.04 |
| ModelScope Wang et al. (2023a) | 0.31 | 0.51 | 0.64 |
| CogVideoX Yang et al. (2024) | 0.41 | 0.56 | 0.70 |
| Latte-1 Ma et al. (2024) | 0.35 | 0.60 | 0.68 |
| Mochi Team (2024) | 0.21 | 0.68 | 0.71 |
| LTXVideo HaCohen et al. (2024) | 0.22 | 0.61 | 0.61 |
| HunyuanVideo Kong et al. (2024) | 0.45 | 0.66 | 0.73 |
| Wan2.2 Wan et al. (2025) | 0.46 | 0.63 | 0.71 |
| Sora2 Liu et al. (2024) | 0.50 | 0.64 | 0.80 |

*（与 V1 表 5 的对照要点：① 美学分 Aes. Score 在两版中**完全一致**（0.20…0.50），因为 V1/V2 用的是同一套美学评分口径与同一批视频；② 标签分类 Tag Cla. 与生成等级 Gen. Level 则差异极大（V1 的 Sora2 标签分仅 0.18，V2 为 0.64；V1 生成等级普遍 0.45–0.55，V2 为 0.61–0.80），反映评测器换了骨干与口径（VTag/VGQA 改用 Qwen3-VL-32B 做指令微调、标签改按"是否体现提示词要求的标签"的对齐准确率计分），两版的 Tag/Gen 数值不可直接跨表比较；③ Show-1 的 Gen. Level = 0.04 明显是离群值（V1 中为 0.28，且其余模型均在 0.6 以上），原文未作解释，疑为其视频在多个生成质量维度上触发了"-1 无效/不适用"或系统性失败，此处按原文保留。）*

---

## 5 结论

我们提出 VGA-BenchV2——一个扩展的、与人类对齐的基准与优化框架。它构建于 VGA-Bench 之上，保留 52 个子维度、1,016 条提示词与 60,000 多个视频，同时引入三项关键进展：面向美学质量、美学标签与生成质量的扩展人工标注监督；由 VAQA-Net 与基于 LVLM 的 VTag-Net、VGQA-Net 组成的混合评测器架构，实现准确、可解释且可扩展的评估；以及评估到优化的流水线，使基于 RL 的视频生成器微调成为可能，把输出对齐到人类审美偏好。实验表明，VGA-BenchV2 提供了更精确、与人类对齐的评测，并促进了多维度优化。未来，它可以扩展到更高分辨率的视频、更多美学维度、跨模态生成与可控创作应用，支撑兼顾保真度、艺术性与人类偏好的下一代 AIGC 视频系统。

---

## 伦理声明

我们严格确保本基准中的所有提示词与生成视频都经过严格筛查，排除色情、暴力或其他冒犯性内容。此外，所有人工作流程均遵循伦理准则，并已通过相关机构审查委员会（IRB）的审查与批准。

## 致谢

本工作由蚂蚁集团研究基金、国家自然科学基金（Grant No. 62072014）以及通用人工智能国家重点实验室开放课题（BIGAI/北京大学，北京，中国，项目号 SKLAGI2025OP01）资助。

---

## 参考文献

（按原文作者-年份制，保留原始条目）

- Bai et al. (2025) S. Bai, Y. Cai, R. Chen, et al. *Qwen3-VL Technical Report.* arXiv:2511.21631.
- Blattmann et al. (2023a) A. Blattmann, T. Dockhorn, S. Kulal, et al. *Stable Video Diffusion: Scaling Latent Video Diffusion Models to Large Datasets.* arXiv:2311.15127.
- Blattmann et al. (2023b) A. Blattmann, R. Rombach, H. Ling, et al. *Align Your Latents: High-Resolution Video Synthesis with Latent Diffusion Models.* CVPR 2023, pp. 22563–22575.
- Brown (2016) B. Brown. *Cinematography: Theory and Practice: Image Making for Cinematographers and Directors.* Routledge.
- Caron et al. (2021) M. Caron, H. Touvron, I. Misra, et al. *Emerging Properties in Self-Supervised Vision Transformers.* ICCV 2021, pp. 9650–9660.
- Chen et al. (2023) F. Chen, D. Zhang, M. Han, et al. *VLP: A Survey on Vision-Language Pre-training.* Machine Intelligence Research 20(1), pp. 38–56.
- Deren (1960) M. Deren. *Cinematography: The Creative Use of Reality.* Daedalus 89(1), pp. 150–167.
- Dou et al. (2022) Z. Dou, A. Kamath, Z. Gan, et al. *Coarse-to-Fine Vision-Language Pre-training with Fusion in the Backbone.* NeurIPS 35, pp. 32942–32956.
- Guo et al. (2023) Y. Guo, C. Yang, A. Rao, et al. *AnimateDiff: Animate Your Personalized Text-to-Image Diffusion Models without Specific Tuning.* arXiv:2307.04725.
- HaCohen et al. (2024) Y. HaCohen, N. Chiprut, B. Brazowski, et al. *LTX-Video: Realtime Video Latent Diffusion.* arXiv:2501.00103.
- Hessel et al. (2021) J. Hessel, A. Holtzman, M. Forbes, R. Le Bras, Y. Choi. *CLIPScore: A Reference-free Evaluation Metric for Image Captioning.* EMNLP 2021, pp. 7514–7528.
- Huang et al. (2024) Z. Huang, Y. He, J. Yu, et al. *VBench: Comprehensive Benchmark Suite for Video Generative Models.* CVPR 2024, pp. 21807–21818.
- Jiang et al. (2026) L. Jiang, D. Zheng, Q. Qiao, H. Huang, H. Wang, Y. Bo, B. Peng, J. Chen, J. Zhou, X. Jin. *VGA-Bench: A Unified Benchmark and Multi-Model Framework for Video Aesthetics and Generation Quality Evaluation.* arXiv:2604.10127. *（即本文的 V1 前作）*
- Ke et al. (2021) J. Ke, Q. Wang, Y. Wang, P. Milanfar, F. Yang. *MUSIQ: Multi-scale Image Quality Transformer.* ICCV 2021, pp. 5148–5157.
- Khachatryan et al. (2023) L. Khachatryan, A. Movsisyan, V. Tadevosyan, et al. *Text2Video-Zero: Text-to-Image Diffusion Models are Zero-Shot Video Generators.* ICCV 2023, pp. 15954–15964.
- Kong et al. (2024) W. Kong, Q. Tian, Z. Zhang, et al. *HunyuanVideo: A Systematic Framework for Large Video Generative Models.* arXiv:2412.03603.
- Liu et al. (2025) J. Liu, G. Liu, J. Liang, et al. *Flow-GRPO: Training Flow Matching Models via Online RL.* arXiv:2505.05470.
- Liu et al. (2024) Y. Liu, K. Zhang, Y. Li, et al. *Sora: A Review on Background, Technology, Limitations, and Opportunities of Large Vision Models.* arXiv:2402.17177.
- Liu et al. (2023) Y. Liu, L. Li, S. Ren, et al. *FETV: A Benchmark for Fine-Grained Evaluation of Open-Domain Text-to-Video Generation.* NeurIPS 36, pp. 62352–62387.
- Liu et al. (2022) Z. Liu, J. Ning, Y. Cao, et al. *Video Swin Transformer.* CVPR 2022, pp. 3202–3211.
- Luo et al. (2023) Z. Luo, D. Chen, Y. Zhang, et al. *VideoFusion: Decomposed Diffusion Models for High-Quality Video Generation.* arXiv:2303.08320.
- Ma et al. (2024) X. Ma, Y. Wang, G. Jia, et al. *Latte: Latent Diffusion Transformer for Video Generation.* arXiv:2401.03048.
- Matbouly (2022) M. Y. Matbouly. *Quantifying the Unquantifiable: The Color of Cinematic Lighting and Its Effect on Audience's Impressions towards the Appearance of Film Characters.* Current Psychology 41(6), pp. 3694–3715.
- Qiao et al. (2025) Q. Qiao, D. Zheng, Y. Bo, et al. *VADB: A Large-Scale Video Aesthetic Database with Professional and Multi-Dimensional Annotations.* arXiv:2510.25238.
- Selva et al. (2023) J. Selva, A. S. Johansen, S. Escalera, et al. *Video Transformers: A Survey.* IEEE TPAMI 45(11), pp. 12922–12943.
- Song et al. (2020) Y. Song, J. Sohl-Dickstein, D. P. Kingma, A. Kumar, S. Ermon, B. Poole. *Score-Based Generative Modeling through Stochastic Differential Equations.* arXiv:2011.13456.
- Sun et al. (2025) K. Sun, K. Huang, X. Liu, et al. *T2V-CompBench: A Comprehensive Benchmark for Compositional Text-to-Video Generation.* CVPR 2025, pp. 8406–8416.
- Tang et al. (2025) S. Tang, Y. Wang, L. Chen, et al. *Human-Centric Foundation Models: Perception, Generation and Agentic Modeling.* arXiv:2502.08556.
- Team (2024) G. Team. *Mochi 1.* GitHub. https://github.com/genmoai/models
- Unterthiner et al. (2019) T. Unterthiner, S. Van Steenkiste, K. Kurach, et al. *FVD: A New Metric for Video Generation.*
- Wan et al. (2025) T. Wan, A. Wang, B. Ai, et al. *Wan: Open and Advanced Large-Scale Video Generative Models.* arXiv:2503.20314.
- Wang et al. (2023a) J. Wang, H. Yuan, D. Chen, et al. *ModelScope Text-to-Video Technical Report.* arXiv:2308.06571.
- Wang et al. (2023b) W. Wang, H. Bao, L. Dong, et al. *Image as a Foreign Language: BEiT Pretraining for Vision and Vision-Language Tasks.* CVPR 2023, pp. 19175–19186.
- Wang et al. (2025a) Y. Wang, X. Chen, X. Ma, et al. *LaVie: High-Quality Video Generation with Cascaded Latent Diffusion Models.* IJCV 133(5), pp. 3059–3078.
- Wang et al. (2025b) Y. Wang, X. He, K. Wang, et al. *Is Your World Simulator a Good Story Presenter? A Consecutive Events-Based Benchmark for Future Long Video Generation.* CVPR 2025, pp. 13629–13638.
- Yang et al. (2024) Z. Yang, J. Teng, W. Zheng, et al. *CogVideoX: Text-to-Video Diffusion Models with an Expert Transformer.* arXiv:2408.06072.
- Yuan et al. (2024) S. Yuan, J. Huang, Y. Xu, et al. *ChronoMagic-Bench: A Benchmark for Metamorphic Evaluation of Text-to-Time-Lapse Video Generation.* NeurIPS 37, pp. 21236–21270.
- Zhang et al. (2025) D. J. Zhang, J. Z. Wu, J. Liu, et al. *Show-1: Marrying Pixel and Latent Diffusion Models for Text-to-Video Generation.* IJCV 133(4), pp. 1879–1893.
- Zheng et al. (2025) D. Zheng, Z. Huang, H. Liu, et al. *VBench-2.0: Advancing Video Generation Benchmark Suite for Intrinsic Faithfulness.* arXiv:2503.21755.

---

## 术语与背景速览（译者整理）

| 术语 | 含义 |
| --- | --- |
| VGA-BenchV2 | V1（CVPR 2026）的扩展版：标注量 ×3.47、评测器换成混合架构、新增 RL 优化闭环；IJCAI 2026 |
| 任务级标注（task-level annotation） | 以"任务"为单位计数的标注条目：美学质量一条 = 一个视频的一个维度打分；美学标签一条 = 一个样本的一轮标签标注；生成质量一条 = 一个维度的一个问答答案 |
| 混合评测器（hybrid evaluator） | VAQA-Net（专用回归网络，输出连续分数）+ VTag-Net / VGQA-Net（Qwen3-VL-32B 指令微调，输出标签与问答） |
| SROCC | Spearman 等级相关系数：只关心排序是否一致，不看绝对误差，适合美学这类主观连续量 |
| Top-1 / Top-2 准确率 | 类别少（≤4）用 Top-1，类别多（>4）用 Top-2——因为 5 类以上时"最可能的两个里有一个对"更能反映判别力 |
| 评估到优化（Eval-to-Opt） | 把评测器当奖励模型，用 RL 微调生成器；V2 的核心新增能力 |
| Flow-GRPO | 面向 flow matching（扩散/流模型）的 GRPO 变体（Liu et al. 2025），需 ODE→SDE 转换以引入随机性做探索 |
| GRPO | Group Relative Policy Optimization：同组样本内做优势归一化，省掉 critic 网络 |
| LoRA | 低秩适配，只训练少量低秩矩阵，用于低成本微调 Wan2.1 |
| KL 正则项 λ_KL·D_KL(π_θ‖π_ref) | 约束新策略不要偏离参考策略太远，防止奖励被"刷分" |
| 显式触发原则（explicit-trigger） | 只评提示词中明确写出的维度，避免在沉默属性上主观打分 |
| 标注用途（Annotation Usage）分类 | Alignment Only（仅验证）/ Training & Alignment（训练评测器）/ Training, Alignment & Reward（训练奖励模型）——表 1 的演进主轴 |

**核心数字速记**

- **52 子维度** = 美学 21（质量 10 + 标签 11）+ 生成 31（一致性 10 + 真实性 16 + 基础质量 5，V2 把"不现实描述"从一致性挪到真实性）
- **1,016 prompts** = 200 + 220 + 596；轻量子集 508 / 127；12 个模型、60,000+ 视频（与 V1 同一套）
- **新增 36,000 条标注** = 16,200（美学质量）+ 13,200（美学标签）+ 6,600（生成质量）；合计 14,600 → 50,600，**3.47×**
- **放大倍数**：美学质量 13.46×（1,300→17,500）、美学标签 11.15×（1,300→14,500）、生成质量 1.55×（12,000→18,600）
- **训练数据规模**：VAQA-Net 8,366 视频（留出测试 1,186）；VTag-Net 真实 VADB + 11,100 生成视频；VGQA-Net 7,054 视频
- **评测器指标**：VAQA-Net SROCC 86.3–89.2（整体 87.6）；VTag-Net 准确率 49.8–93.6（LC 最高 93.6，CT 最低 49.8）；VGQA-Net 31 维平均 ≈71.3%（Sce-R 89.2 最高，Sta 50.5 最低）
- **主排行（表 5）**：Sora2 三项全最高（0.50 / 0.64 / 0.80）；Show-1 生成等级 0.04 异常低
- **RL 实验**：Wan2.1 + Flow-GRPO + LoRA，奖励 = VAQA-Net Overall，美学分 **0.49 → 0.52**
