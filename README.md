# insurance-case-collector

保险案例收集与整理技能（v9）。

采集真实保险理赔、风控、销售案例，结构化归档为可检索的案例库。当需要收集保险案例、整理理赔实录、建立行业案例库时使用。

## AI 卡片（AI Usage Card） · insurance-case-collector

> 给 AI 阅读的功能与用法说明（类似项目 /help）。当用户问「insurance-case-collector 怎么用 / 不会用 / 有哪些功能」时，AI 先读本卡片，再按下面步骤教用户。

- 仓库：https://github.com/chendb888/insurance-case-collector
- 类型：项目
- 最近更新：2026-09-17

### 功能清单（全部功能）

- `SKILL.md` — 技能主文档：架构、字段规范、规则提取引擎、标准流程、错误处理
- `references/feishu-field-format.md` — 飞书多维表格字段格式说明
- `references/mistakes-learned.md` — 实践中的关键教训

### 如何使用

- Node.js 24+（native fetch / AbortSignal.timeout）
- Chromium 通过 CDP 端口暴露调试端口
- 飞书多维表格（Bitable）作为数据存储

### 不会用怎么办（给 AI 的指引）

- 用户说「不会用 / 怎么开始 / 有什么功能」：按上面「功能清单」逐条说明，再按「如何使用」给出步骤与一个最小示例。
- 用户问细节/报错：先读仓库 README / 说明文件（如 `SKILL.md`、`AGENTS.md`）确认后再回答，不要猜测未写明的功能。

## 内容

- `SKILL.md` — 技能主文档：架构、字段规范、规则提取引擎、标准流程、错误处理
- `references/feishu-field-format.md` — 飞书多维表格字段格式说明
- `references/mistakes-learned.md` — 实践中的关键教训

## 核心能力

- 多渠道搜索（腾讯新闻等），三组关键词共 30 条候选
- 双字段去重：链接精确匹配 + 标题相似度 > 95%
- 纯规则提取（零大模型参与），三字段独立推断
- 截图优先策略：长页面用 PDF（无像素上限），短页面用 PNG
- 截图失败回滚：截图成功后再写入，避免半成品数据
- 运行后自动校验截图覆盖率

## 运行环境

- Node.js 24+（native fetch / AbortSignal.timeout）
- Chromium 通过 CDP 端口暴露调试端口
- 飞书多维表格（Bitable）作为数据存储
