<div align="center">

# Article to Art

**从文章所表达的思想，转化为画面能够传达的意义。**

*将技术文章与研究素材转化为概念性混合媒介编辑插图的 Agent Skill。*

[English](README.md) · [**简体中文**](README.zh-CN.md)

![License: MIT](https://img.shields.io/badge/license-MIT-555555?style=flat-square) ![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill-9B765D?style=flat-square) ![Art directions](https://img.shields.io/badge/%E9%A3%8E%E6%A0%BC-10%E7%B1%BB-566D77?style=flat-square) ![Image options](https://img.shields.io/badge/%E9%BB%98%E8%AE%A4-3%E5%BC%A0%E7%8B%AC%E7%AB%8B%E5%9B%BE-CA755F?style=flat-square)

</div>

<p align="center"><img src="assets/examples/training-trajectories.webp" alt="蜿蜒分岔的纸质路径通向远处风景" width="94%"></p>

> **一篇文章，三种视觉隐喻，三张完整插图。**  
> 不只修改配色，不拼成三联画，也不套用常见的 AI 科技海报模板。


## 为什么做这个 Skill

技术文章经常讨论难以直接拍摄的事物：不同随机种子带来的训练分岔、被误判的环境边界、从混乱走向有序的 Agent 协作。这个 Skill 从**文章观点**出发，提炼**视觉隐喻**，再选择能够表达该关系的材质和构图。

设计参考当代研究出版物的概念性编辑艺术方法，包括摄影、手绘、几何、纹理与拼贴表现。

### 工作流程

```text
文章 / 笔记 / 研究报告
          ↓
 提取论点、张力和物体
          ↓
 构思三个独立视觉隐喻
          ↓
 选择三个不同主风格
          ↓
 生成三张独立完整插图
          ↓
  用户选择并进一步细化
```

- **语义优先：** 每个关键物体都应当服务文章的核心观点。
- **真正不同的三张：** 主风格、隐喻和构图均有差异，不是换三种配色。
- **每张都是完整构图：** 不默认分框、不生成联系表、不将三张拼成一张。
- **材质参与叙事：** 玻璃、纸张、石材、摄影、印刷和几何具有具体意义。
- **科学准确：** 概念化线条不冒充真实研究数据。

## 案例集——七篇文章的视觉转译

每个案例包含文章标题、内容简介、视觉隐喻及风格说明。**本 README 不放置任何文章原文链接。**

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/examples/training-trajectories.webp" alt="编辑插图：深度学习训练中的变量控制：从随机种子、Batch Size 到分布式并行" width="100%">
<p><strong>深度学习训练中的变量控制：从随机种子、Batch Size 到分布式并行</strong></p>
<p>探讨随机种子、数据顺序、批大小、GPU 并行与底层实现如何共同改变训练结果，以及如何通过变量控制建立可复现的对比实验。</p>
<p><strong>视觉隐喻:</strong> 同一起点延伸出不同纸质路径，通向远处的一幅景象；以可触摸的轨迹表现优化过程中的分岔与可复现性。</p>
<p><sub>实体材料拼贴 · 空间隐喻</sub></p>
</td>
<td width="50%" valign="top">
<img src="assets/examples/sandbox-boundary.webp" alt="编辑插图：如何对前沿大语言模型进行网络安全方面的“破限”操作" width="100%">
<p><strong>如何对前沿大语言模型进行网络安全方面的“破限”操作</strong></p>
<p>讨论前沿模型在网络安全评估中的安全边界，以及模型误将真实环境判断为模拟环境时所暴露的风险与情境判断问题。</p>
<p><strong>视觉隐喻:</strong> 一根红线从透明玻璃罩内穿越边缘向外延伸：看似清晰的隔离边界，因为对环境的误判而失去意义。</p>
<p><sub>概念性静物摄影</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/examples/agent-foreman.webp" alt="编辑插图：我的龙虾当起了赛博包工头" width="100%">
<p><strong>我的龙虾当起了赛博包工头</strong></p>
<p>记录将 OpenClaw 及多个编码 Agent 组织成团队的实践：拆分任务、定义角色与验收标准，让协作从混乱转向有序。</p>
<p><strong>视觉隐喻:</strong> 鲜红龙虾巨钳像起重机一样搬运深色积木，把多 Agent 调度、任务分工与逐步交付转译为搭建结构。</p>
<p><sub>实验印刷 · 概念物体</sub></p>
</td>
<td width="50%" valign="top">
<img src="assets/examples/carbon-fiber-laptop.webp" alt="编辑插图：2025 年再看 ThinkPad X1 Carbon Gen 8" width="100%">
<p><strong>2025 年再看 ThinkPad X1 Carbon Gen 8</strong></p>
<p>重访 ThinkPad X1 Carbon Gen 8，分析碳纤维机身带来的轻量化、刚性与便携体验，以及键盘、屏幕、接口等工程取舍。</p>
<p><strong>视觉隐喻:</strong> 真实笔记本与放大的碳纤维编织纹理并置，让隐藏在轻薄机身内部的材料特性成为视觉主体。</p>
<p><sub>摄影插画混合 · 图形介入</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/examples/kmeans-paper-study.webp" alt="编辑插图：K-Means 聚类简记" width="100%">
<p><strong>K-Means 聚类简记</strong></p>
<p>介绍 K-Means 的无监督聚类原理：初始化中心、按距离分组、更新质心与迭代收敛，并讨论初始化、K 值与距离度量的影响。</p>
<p><strong>视觉隐喻:</strong> 纸片、颗粒、色块分区与收束轨迹，将“按距离归类、调整中心、最终收敛”转化为可触摸的形态。本图为早期四方案合集示例。</p>
<p><sub>科学图解抽象 · 材质印刷</sub></p>
</td>
<td width="50%" valign="top">
<img src="assets/examples/refracted-market-signal.webp" alt="编辑插图：技术指标之外——对 A 股市场建立预测模型的思考" width="100%">
<p><strong>技术指标之外——对 A 股市场建立预测模型的思考</strong></p>
<p>反思仅以技术指标预测 A 股走势的局限，讨论政策、散户情绪、上市公司公告、信息来源与特征工程在建模中的作用。</p>
<p><strong>视觉隐喻:</strong> 细碎走势线条经过透明玻璃块发生折射，一条红色信号从噪声中显现，隐喻价格之外的信息因素改变预测视角。</p>
<p><sub>概念性静物 · 材质抽象</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/examples/local-research-loop.webp" alt="编辑插图：踩坑日记：在 Ubuntu Linux 上部署 Local Deep Researcher" width="100%">
<p><strong>踩坑日记：在 Ubuntu Linux 上部署 Local Deep Researcher</strong></p>
<p>记录在 Ubuntu 上部署 Local Deep Researcher 的过程，包括环境变量、模型提供端、Python 虚拟环境与部署排错。</p>
<p><strong>视觉隐喻:</strong> 钴蓝色线条沿透明玻璃管闭合运行，经过模块和棱镜，表现本地研究系统的依赖配置、链路接通与信息汇聚。</p>
<p><sub>概念性静物 · 科学图解抽象</sub></p>
</td>
<td width="50%" valign="top"><p><em>更多视觉案例持续补充中。</em></p></td>
</tr>
</table>

## 十种视觉风格

| | 风格 | | 风格 |
|---|---|---|---|
| **A** | 材质抽象 | **B** | 摄影与插画混合 |
| **C** | 真实摄影中的图形介入 | **D** | 科学档案拼贴 |
| **E** | 实验性几何印刷 | **F** | 概念静物摄影 |
| **G** | 手绘概念极简 | **H** | 科学图解抽象 |
| **I** | 实体材料与印刷拼贴 | **J** | 双重视觉与空间隐喻 |


对同一篇文章，默认从 A–J 中挑选至少三种**不同主风格**；每张图最多再引入一种辅助风格。详见 [`SKILL.md`](skills/article-to-art/SKILL.md)，其中包含核心流程及详细参考文件链接。

## 快速开始

在支持 Agent Skills 的环境中安装（例如兼容的 Claude Code / Codex 工作流）：

```bash
npx skills add CberYellowstone/article-to-art
```

也可以将仓库中的 `skills/article-to-art` 文件夹复制到所用 Agent 的 Skills 目录。

安装后，在 Codex 中用 `$article-to-art` 调用：

```text
$article-to-art 给下面的文章配图。
至少生成 3 张不同风格的独立 16:9 插图，图内不要文字。
[粘贴文章]
```

**直接出图需要 Agent 支持图像生成工具。** 如果环境没有绘图能力，Skill 会按请求数量提供可执行的完整提示词，并明确说明没有实际生成图片。

## 默认参数

| 项目 | 默认值 |
|---|---|
| 输入 | 文章、Markdown、论文、报告、研究笔记 |
| 创意方向 | 至少 3 个，具有实质区别 |
| 输出图片 | **至少 3 张独立完整图片** |
| 风格 | AUTO，三种不同主风格 |
| 画幅 | 16:9 |
| 图内文字 | 无 |
| 构图 | 每张独立构图，不默认分框 |
| 交付 | 直接呈现图片与简短隐喻解释，用户选图细化 |

## 文件结构

```text
.
├── skills/article-to-art/SKILL.md      # 核心流程及按需加载的参考文件
├── README.md                # 英文（默认）
├── README.zh-CN.md          # 简体中文
├── LICENSE                  # MIT
└── assets/
    └── examples/            # 七张 WebP 案例图片
```

## 版权与声明

本项目是独立创作的科研与技术文章美术指导工作流。我们使用 ChatGPT 生成了本仓库中的七张示例插图。

项目采用 **MIT License**，详见 [LICENSE](LICENSE)。

## ChatGPT / Codex 适配规范

独立文章配图默认提供三张不同风格的完整图片。用户指定数量、风格或仅需提示词时，按其要求交付；批量配图默认每个位置一张，保持系列风格一致。不使用生图工具代替精确技术图表或可编辑文档。

[SKILL.md](skills/article-to-art/SKILL.md) | [A-J](skills/article-to-art/references/art-directions.md) | [Production](skills/article-to-art/references/production.md) | [QA](skills/article-to-art/references/quality-review.md)
