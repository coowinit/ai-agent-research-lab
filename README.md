# AI 智能体研究与实战实验室

> AI Agent Research & Practice Lab · v1.0.0

从 AI 问答走向任务执行、过程理解、独立实践与价值创造。本仓库与 [WordPress Business Lab](https://github.com/coowinit/wordpress-business-lab) 互补：前者研究通用能力，后者积累专业深度。

## 快速开始

- [研究首页](index.html)（本地双击或 GitHub Pages）
- [50 页 HTML 研究指南](presentation/index.html)
- [PDF 研究指南](docs/AI-Agent-Research-Guide.pdf)
- [产品资料 JSON](data/agents.json)
- [来源登记](docs/sources.md)
- [交互式评测矩阵（第 44 页）](presentation/index.html#p44) / [独立评测中心](tools/benchmark-manager/index.html)
- [评测方法](benchmarks/methodology.md) / [测试任务](benchmarks/test-cases.json)
- [实战记录模板](labs/template.md) / [GUI 教学指令](prompts/gui-learning.md)

## 阅读路线

| 章节 | 页码 | 内容 |
|---|---|---|
| [研究背景](presentation/index.html#p01) | 01–06 | 目标与学习闭环 |
| [技术体系](presentation/index.html#p07) | 07–14 | Agent、GUI、MCP 与工作流 |
| [产品研究](presentation/index.html#p15) | 15–26 | 九款候选产品及证据边界 |
| [软件实战](presentation/index.html#p27) | 27–35 | 专业软件任务与独立练习 |
| [开源开发](presentation/index.html#p36) | 36–42 | 开源框架与最小原型 |
| [评测与发展](presentation/index.html#p43) | 43–50 | 安全、评分与研究路线 |

[实测操作规范](docs/research-protocol.md) · [版本记录](CHANGELOG.md)

## 研究范围

Computer Use、GUI Agent、Browser Agent、Coding Agent、MCP、Skills、Workflow、软件实战、开源技术、安全和产品化。

## 目录

```text
index.html           研究入口与初版产品快照
presentation/        50 页 HTML 指南及独立 CSS、JS
 docs/               PDF 与来源登记
 data/               产品结构化资料
 benchmarks/         评测方法、测试任务、空白结果、离线目录
 tools/benchmark-manager/  独立评测中心与 JSON 导入导出
 labs/               实战记录模板
 prompts/            GUI 教学指令
```

## 长期研究原则

目标优先、过程可见、原理理解、证据驱动、独立实践、简单优先、安全可控、持续沉淀。以真实问题解决和价值创造为目标，不以工具数量为目标。

## 研究规范

- 官方能力、媒体报道、推断和个人实测分开；未测试保持 null。
- Windows 客户端存在不等于原生 GUI 操控可用。
- 每次更新记录资料链接、日期、环境及限制；不以宣传代替实测。
- 使用独立测试环境与脱敏文件；不授权未批准的生产操作。
- HTML 首页当前是可离线打开的静态快照，后续再开发 JSON 动态管理工具。

## 路线图

| 阶段 | 目标 |
|---|---|
| v1.0 | 研究指南、产品数据、评测基线 |
| v1.1 | 实际安装与版本核对 |
| v1.2 | 统一 GUI 实测与结果比较 |
| v1.3 | 专业软件案例与 SOP |
| v2.0 | MCP、Skills、自动化原型 |

## 当前限制

截至 2026-12-08，产品资料为公开证据初步核验，未在实际 Windows/Adobe 环境完成测试。部分开源项目仅登记研究入口，尚未逐一核对发行包、许可证及维护状态。价格、版本与实测字段留空。暂未指定仓库许可证；各外部项目适用其自身许可。

## 评测中心

第 44 页仅供演示；正式记录进入独立评测中心。支持多次运行、编辑删除单次记录、新增目录、状态统计、本地保存及 JSON 导入导出。正式结果为空；浏览器本地记录不会自动提交 GitHub。

## 研究课件精修

50 页结构不变。课件采用研究型演示布局，新增任务场景、操作原理示意、验收方法、内容目录与阅读进度。所有图示为概念或练习示意，不是实际软件截图；主要产品来源已作针对性复查；仍非完整下载与兼容性测试。独立评测中心数据与演示矩阵保持分离。

- [专业软件实战指令库](prompts/software-labs.md)：第 28–35 页的具体操作、验收和独立练习指令，可在 HTML 内直接打开并复制。
- 桌面端默认单页演示，可切换连续阅读；目录支持按章节定位及 Esc/遮罩关闭。

## 维护与评分

- 七项分项评分自动汇总，支持 0.5 分；安全为独立准入条件。
- 评测矩阵按测试日期显示最新记录；旧版 schema_version 1 合法备份继续可导入。
- 编辑产品或任务 JSON 后运行 `python scripts/sync-catalog.py` 更新离线目录和空白备份，不覆盖正式记录。
- 许可证尚未指定，保留由仓库所有者决定；不擅自授予第三方复用权限。
