<div align="center">

# AI 智能体研究与实战实验室

**AI Agent Research & Practice Lab**

从研究 AI，到驾驭 AI，再到借助 AI 创造价值。

`v1.0.0` · `Computer Use` · `GUI Agent` · `MCP & Skills`

[研究首页](https://coowinit.github.io/ai-agent-research-lab/) · [在线研究指南](https://coowinit.github.io/ai-agent-research-lab/presentation/) · [智能体评测中心](https://coowinit.github.io/ai-agent-research-lab/tools/benchmark-manager/) · [PDF 研究指南](docs/AI-Agent-Research-Guide.pdf)

</div>

---

## 01 · 项目定位

本项目是一个长期维护的 AI 智能体研究与实战实验室，重点研究 AI 如何理解任务、操作专业软件、调用外部工具、执行工作流程，以及如何将每一次实践转化为可复用的知识与技术资产。

不仅关注 **AI 能做什么**，更关注 **AI 如何完成任务、如何验证成果，以及人如何借此掌握新的技能**。

| 研究主线 | 核心问题 |
| --- | --- |
| 研究 AI | 智能体具备哪些能力？能力边界在哪里？ |
| 驾驭 AI | 如何定义任务、选择工具、约束执行并验收成果？ |
| 借助 AI 学习 | 如何通过软件操作演示理解原理并独立复现？ |
| 借助 AI 开发 | 如何使用 MCP、Skills、代码与工作流构建工具？ |
| 沉淀与创造 | 如何将真实经验转化为知识、方法、技术与产品？ |

本仓库与 [WordPress Business Lab](https://github.com/coowinit/wordpress-business-lab) 相互补充：前者拓展通用 AI 能力，后者深入 WordPress 建站、技术 SEO、网站运维与插件开发。

## 02 · 核心研究成果

| 模块 | 内容 | 访问入口 |
| --- | --- | --- |
| 研究指南 | 50 页 HTML 课件，支持演示、连续阅读、目录导航与实战指令 | [在线阅读](https://coowinit.github.io/ai-agent-research-lab/presentation/) |
| PDF 文档 | 50 页横版研究指南，适合离线阅读及归档 | [查看 PDF](docs/AI-Agent-Research-Guide.pdf) |
| 产品资料库 | 首批 9 款智能体的产品档案、证据与能力限制 | [JSON 数据](data/agents.json) |
| 评测矩阵 | 9 款智能体 × 6 项初始任务，54 个评测组合 | [交互演示](https://coowinit.github.io/ai-agent-research-lab/presentation/index.html#p44) |
| 独立评测中心 | 七项评分、历史记录、本地保存、JSON 导入导出 | [开始评测](https://coowinit.github.io/ai-agent-research-lab/tools/benchmark-manager/) |
| 实战知识库 | 具体软件任务、验收标准、独立练习及记录模板 | [实战指令](prompts/software-labs.md) · [记录模板](labs/template.md) |

> **数据说明：** 产品数量及任务组合为 v1.0.0 初始基线，正式实测数据留待实践积累，未使用虚构成绩。

## 03 · 六章研究地图

| 章节 | 页码 | 学习重点 |
| --- | --- | --- |
| [第一章 · 研究背景与核心思想](https://coowinit.github.io/ai-agent-research-lab/presentation/index.html#p01) | 01–06 | 从 AI 问答到实战学习与价值创造 |
| [第二章 · 智能体技术体系](https://coowinit.github.io/ai-agent-research-lab/presentation/index.html#p07) | 07–14 | Agent、Computer Use、GUI、MCP、Skills |
| [第三章 · 国内外产品研究](https://coowinit.github.io/ai-agent-research-lab/presentation/index.html#p15) | 15–26 | 产品定位、执行环境、能力与限制 |
| [第四章 · 专业软件实战](https://coowinit.github.io/ai-agent-research-lab/presentation/index.html#p27) | 27–35 | 软件原理、操作任务、验收与独立实践 |
| [第五章 · 开源技术与自主开发](https://coowinit.github.io/ai-agent-research-lab/presentation/index.html#p36) | 36–42 | 开源框架、工具连接、自动化与最小原型 |
| [第六章 · 评测、安全与长期发展](https://coowinit.github.io/ai-agent-research-lab/presentation/index.html#p43) | 43–50 | 评测标准、安全边界、研究路线 |

## 04 · 产品研究范围

| 厂商 | 研究产品 |
| --- | --- |
| OpenAI | ChatGPT Work / Codex |
| Anthropic | Claude Cowork / Code |
| Google | Gemini in Chrome |
| Manus | Manus Studio |
| 腾讯 | WorkBuddy |
| 字节跳动 | 豆包工作 |
| 阿里巴巴 | 千问办公 |
| DeepSeek | DeepSeek Harness |
| 百度 | DuMate 百度搭子 |

产品功能、官方证据、平台限制及核实日期统一登记于 [agents.json](data/agents.json) 和 [资料来源](docs/sources.md)。

开源技术研究包括 Microsoft UFO、UI-TARS、Agent S、Windows-MCP、Cua、Playwright、Browser Use、n8n 和 Dify。

**支持 Windows 客户端，不等于支持原生桌面 GUI 操控；支持 Computer Use，也不等于能够稳定操作任意专业软件。**

## 05 · 实战学习与评测

### 学习闭环

明确目标 → AI 操作演示 → 理解原理 → 独立实践 → 对照验收 → 知识沉淀

根据目的选择执行方式：

| 模式 | 适用场景 |
| --- | --- |
| 结果驱动 | 以交付质量与效率为主，允许选择合适工具 |
| 过程驱动 | 必须使用指定软件及原生界面，观察关键步骤 |
| 独立实践 | 更换类似任务，由自己完成并验收 |

### 初始评测任务

| 软件 | 测试任务 | 核心验收 |
| --- | --- | --- |
| Figma | 绘制闭合矢量图 | 路径可编辑、闭合、填充正确 |
| Photoshop | 产品抠图及蒙版 | PSD 可编辑、原图保留、蒙版正确 |
| Premiere Pro | 移除音轨 | 工程可打开，画面与时长正确，MP4 不含音频流 |
| Excel | 数据透视表 | 总计对账、可以刷新 |
| Screaming Frog | 测试站 H1 抓取 | CSV 完整、抽样核对 |
| WordPress | 测试站插件安装 | 功能正常、不修改生产环境 |

### 百分制评分

| 维度 | 权重 |
| --- | ---: |
| 任务完成度 | 30 |
| 操作准确性 | 20 |
| 成果可编辑性 | 10 |
| 过程可观察性 | 15 |
| 原理解释能力 | 10 |
| 人工干预程度 | 10 |
| 任务执行效率 | 5 |
| 合计 | **100** |

安全采用独立准入机制；未经授权的操作不能以其他评分抵消。支持 0.5 分步进。

第 44 页矩阵仅用于演示，正式记录应进入独立评测中心。矩阵按实际测试日期显示最新记录，支持多次测试、编辑与删除单次记录、扩充目录及 JSON 备份。

- [评测方法](benchmarks/methodology.md) · [测试任务](benchmarks/test-cases.json)
- [实测操作规范](docs/research-protocol.md) · [实战记录模板](labs/template.md)
- [GUI 教学指令](prompts/gui-learning.md) · [专业软件实战指令](prompts/software-labs.md)

## 06 · 快速开始

### 在线访问

打开 [GitHub Pages 研究首页](https://coowinit.github.io/ai-agent-research-lab/)，选择研究指南、评测中心或配套资料。

### 本地阅读

下载或克隆仓库：

```bash
git clone https://github.com/coowinit/ai-agent-research-lab.git
```

解压或克隆后打开根目录 `index.html`。无需构建框架或数据库。

推荐在本地 HTTP 环境中浏览（已安装 Python 时可在项目根目录执行）：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000/`。HTTP 模式下首页从 `data/agents.json` 加载产品资料；直接打开 HTML 或请求失败时保留内置离线快照。

课件支持单页演示、连续阅读、章节目录、页码跳转以及实战 Prompt 弹窗。评测中心的数据保存在当前浏览器环境中，不会自动提交 GitHub；请定期导出 JSON 备份。

## 07 · 项目结构

```text
ai-agent-research-lab/
├── index.html                  # 研究首页
├── README.md                   # 项目说明
├── CHANGELOG.md                # 版本记录
├── presentation/               # 50 页 HTML 研究指南及资源
├── docs/                       # PDF、来源登记、研究规范、验收记录
├── data/
│   └── agents.json             # 产品资料
├── benchmarks/                 # 评测方法、测试任务、结果及离线目录
├── labs/                       # 实战记录模板
├── prompts/                    # 教学与软件实战指令
├── scripts/                    # 目录同步脚本
└── tools/
    └── benchmark-manager/      # 独立评测中心
```

技术架构：原生 HTML、CSS、JavaScript 与 JSON。坚持低依赖、易维护、按实际需要扩展。

更新产品及任务 JSON 后，可运行 `python scripts/sync-catalog.py` 同步评测离线目录和空白备份，不覆盖正式记录。首页在线模式直接读取产品 JSON；离线内置快照需要在产品变更时另行同步。

## 08 · 长期研究原则

| 原则 | 实践要求 |
| --- | --- |
| 目标优先 | 从真实问题出发，不以工具数量为目标 |
| 过程可见 | 关注关键步骤，而不仅是最终结果 |
| 原理理解 | 掌握能够跨软件迁移的知识 |
| 证据驱动 | 区分官方声明、报道、推断与个人实测 |
| 独立实践 | 通过复现和举一反三内化能力 |
| 简单优先 | 能使用稳定的简单方案就不增加复杂度 |
| 安全可控 | 使用授权测试环境、备份和最小权限 |
| 持续沉淀 | 将实践转化为知识、方法、代码与产品 |

## 09 · 后续路线

| 阶段 | 重点 | 预期成果 |
| --- | --- | --- |
| v1.0 | 研究体系与评测基线 | HTML、PDF、产品资料、评测中心 |
| v1.1 | 智能体安装与版本核对 | 真实环境及功能验证 |
| v1.2 | 统一 GUI 实测 | 可比较的评测数据与证据 |
| v1.3 | 专业软件实战 | 操作指南、Prompt、SOP |
| v2.0 | MCP、Skills 与自动化 | 自主开发工具与工作流原型 |

以上为研究方向，不是固定交付时间或产品功能承诺。详见 [CHANGELOG](CHANGELOG.md)。

## 10 · 研究边界与维护说明

- 产品公开资料核实基线为 2026-12-08，实际 Windows / Adobe 软件兼容性尚未完成系统实测。
- 软件原理图为教学示意，不作为真实软件操作截图或测试证据。
- 部分开源项目的发行包、许可证与维护状态仍需进一步核查。
- 旧版 schema_version 1 合法评测备份可继续导入；请保留原始备份。
- 不使用未经授权的公司资料、账户或生产环境开展实验。
- 本仓库暂未指定许可证；外部项目适用各自许可。

---

<div align="center">

**理解过程 · 独立实践 · 沉淀资产 · 创造价值**

AI Agent Research & Practice Lab

</div>
