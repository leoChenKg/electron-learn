---
name: spec-driven-learning
description: 使用 OpenSpec 结构管理系统性技术学习项目（Electron 高级开发 · 6 个月转型版）。当用户想要学习新技术、复习编程知识、建立学习项目、启动学习阶段、创建学习提案，或提到「学习」「复习」「掌握某技术」「学习工作流」「学习计划」「开始 Phase」「创建提案」「归档」时使用此 skill。
---

# Spec 驱动学习工作流 — Electron 高级开发定制版

> 本版本基于通用 `spec-driven-learning` 改造，针对**桌面端 / 复杂工程 / 一比一复刻企业级项目（`tutor-electron-student`）** 的学习项目做了适配。

## 核心改动（相对 AI Agent 版本）

| 维度 | AI Agent 版本 | 本版本（Electron） |
|---|---|---|
| **结构层级** | Phase(月) → Week → Task 三层 | **同结构** |
| **复刻主线** | 无（独立项目堆叠） | **每个 Phase 的 Milestone 都对齐 `tutor-electron-student` 的一个功能切片** |
| **Refresh 频率** | 2 个月（AI 领域极快） | **3 个月**（桌面端节奏稳定，但 Electron 主版本 + Chromium 6 周一次仍要跟） |
| **知识来源** | 偏理论 + 第一手论文 | **以 `tutor-electron-student` 真实源码切片为锚点反推知识** |
| **Phase 数量** | 6 × 4 周 = 24 周 | 5 × 4 周 + 1 × 6 周 = **26 周**（Phase 6 为复刻整合冲刺） |
| **就业导向** | 通用 | **桌面端 / 全栈高级岗** —— 强调架构判断力 + 安全意识 |

---

## 项目结构

```
docs/                          # 全局常驻文档（Phase 无关）
├── README.md                  # 项目总览、文档导航、学习者背景
├── 01-knowledge-map.md        # Electron 完整知识地图
├── 02-roadmap-6months.md      # 6 个月周计划路线图
├── 03-resources.md            # 书单 / 教程 / 优质博客 / 开源仓库
├── 04-tips.md                 # 方法论 + 桌面端避坑指南
├── 05-setup-macos.md          # macOS 环境搭建
└── CHANGELOG.md               # Refresh 产生的文档变更历史

openspec/
├── project.md                 # 当前阶段状态 + 学习者档案（每次操作前必读）
├── changes/
│   ├── add-phase-N-<slug>/    # 当前进行中的月阶段（同时只能有 1 个）
│   │   ├── proposal.md        # 本月目标、动机、对齐 tutor 哪些模块
│   │   ├── tasks.md           # Week → Task 两级结构
│   │   ├── milestone.md       # 本月 Milestone 项目（对应 tutor 的一个功能切片）
│   │   └── specs/
│   │       └── <topic>/spec.md
│   └── archive/               # 已完成月份
└── refresh-log/               # 知识刷新记录（每 3 个月）
    ├── README.md              # 刷新机制说明
    ├── refresh-template.md    # 刷新报告模板
    └── YYYY-MM-DD-refresh.md  # 每次刷新产出

src/
└── phase-N/                   # 月度产出
    ├── week-1/                # 按周组织
    │   ├── code/              # 编程练习
    │   ├── notes/             # 学习笔记（必须含原理 + 前端类比 + 对照 tutor 源码 + 坑点）
    │   └── demo/              # 每周小 Demo（带 README）
    ├── week-2/ … week-4/
    ├── milestone/             # 🎯 本月 Milestone（独立 repo 级，对应 tutor 的功能切片）
    ├── blogs/                 # 技术博客草稿
    └── retrospective.md       # 月度复盘
```

---

## 四阶段工作流

> **每次对话开始时 AI 必须先检查 `project.md` 的 `next_refresh_due` 字段**。若已到期或超期，应主动提醒用户执行 Refresh。

### 阶段一：规划（Propose）

**触发词：**「开始 Phase N」「开始月 N」「创建提案」「规划」

1. 读 `openspec/project.md`，确认学习者背景、当前进度、整体路线
2. **检查 refresh 时效**：若距离上次 refresh 超过 3 个月，**强制先执行阶段四 Refresh**
3. 阅读 `/Users/leo/codeSpace/work/tutor-electron-student/` 中本 Phase 对应模块的真实源码，作为 Spec 的锚点
4. 在 `openspec/changes/add-phase-N-<slug>/` 下创建：
   - `proposal.md`：本月 Why（为什么学这些）+ What（学什么）+ Milestone（月末交付）+ **对齐 tutor 哪些模块**
   - `tasks.md`：Week → Task 两级结构
   - `milestone.md`：本月必有的 Milestone 项目定义（必须对应 tutor 的一个功能切片）
   - `specs/<topic>/spec.md`：核心知识点的详细规格（必须包含对 tutor 源码片段的引用）
5. **规划阶段不写任何代码**
6. 列出提案摘要，**等待用户审核确认**

### 阶段二：实施（Apply）

**触发词：**「开始执行」「apply」「继续」「下一个」

1. 读 `proposal.md` 和 `tasks.md`
2. **按 Week 顺序推进**，每周内部 task 允许灵活并行（学习 + 项目穿插）
3. 产出规则：
   - **代码** → `src/phase-N/week-M/code/`，关键逻辑必须有注释（"为什么这样写"而非"写了什么"）
   - **笔记** → `src/phase-N/week-M/notes/NN-<slug>.md`，**必须包含**：
     - 知识点介绍 + 原理（不能只有"怎么用"）
     - 与前端已知概念的对比（例如 "Electron IPC 类似浏览器 postMessage，但跨进程"）
     - 对照 `tutor-electron-student` 源码片段（必须给出文件路径与行号或片段）
     - 踩坑记录
     - 代码示例 + 逐块解释
   - **每周小 Demo** → `src/phase-N/week-M/demo/`，必须带 README + 截图/GIF
   - **月末 Milestone** → `src/phase-N/milestone/`，**独立 GitHub repo 级别**（README + 演示 + 安装包 / 部署链接）
4. 每完成一条 task 立即标记 `[x]`
5. 全部完成后列出本月收获摘要，**等待用户验收**

### 阶段三：归档（Archive）

**触发词：**「归档」「archive」「完成本月」「完成 Phase N」

1. 将 `openspec/changes/add-phase-N-<slug>/` 整体移入 `openspec/changes/archive/YYYY-MM-DD-add-phase-N-<slug>/`
2. 在 `openspec/project.md` 中将该 Phase 标记为 `✅ 已完成`，记录核心产出（GitHub 链接 / 演示视频 / 博客链接）
3. 确认 `src/phase-N/` 下产出完整，特别是 `milestone/` 必须有 README + 安装包链接
4. **提醒用户**：进入下一 Phase 的 Propose 前建议先执行 Refresh（除非距离上次 < 3 个月）
5. 告知用户下一 Phase 可以开始

### 阶段四：知识刷新（Refresh）

**触发词：**「检查更新」「refresh」「同步前沿」「sync」「刷新」

**触发时机：**
1. **强制** — 每次 Phase 归档后、下一 Phase Propose 之前（如果距离上次 ≥ 3 个月）
2. **定期** — 每 **3 个月**一次
3. **按需** — 用户主动触发（如听说 Electron 出了新版本、想换 electron-vite → rsbuild 等）
4. **超期提醒** — AI 每次对话开始时检查 `next_refresh_due`，超期应主动提醒
5. **特殊触发** — Electron 主版本跨越（如 30 → 35），可手动加塞一次 Refresh

**工作流：**

1. **读取当前状态**
   - `openspec/project.md`
   - `docs/01-knowledge-map.md`
   - `docs/02-roadmap-6months.md`
   - `docs/03-resources.md`
   - 最近一次 `refresh-log/*.md`

2. **并行执行 Web 调研**（**必须**使用 WebSearch/WebFetch）

   Electron 领域的关键信息源：
   - **Electron 官方**：[Releases](https://github.com/electron/electron/releases) / [Blog](https://www.electronjs.org/blog) / [Docs](https://www.electronjs.org/docs)
   - **构建工具**：electron-vite / electron-forge / electron-builder / electron-updater 的 Releases
   - **生态变化**：electron-store / better-sqlite3 / @electron/asar / electron-log / @sentry/electron 重要更新
   - **行业实践**：VSCode / Slack / Notion / Linear / Figma Desktop 公开博客
   - **国内桌面端实践**：飞书 / 钉钉 / 网易云音乐 / 微信桌面 公开技术分享
   - **`tutor-electron-student` 自身**：检查其依赖是否升级，有无新的最佳实践需要纳入

3. **对比分析，识别 5 类增量**

   | 类型 | 定义 | Electron 领域典型例子 |
   |---|---|---|
   | **N (New)** | 全新知识点/技术 | Electron 新 API（如 `WebContentsView` 取代 `BrowserView`）、新构建工具（electron-forge 7 / rsbuild）|
   | **P (Priority)** | 优先级迁移 | `webContents.send` 已被 `MessagePort` / `ipcRenderer.invoke` 弱化 |
   | **R (Resource)** | 资源更新 | 新教程 / 新开源项目 |
   | **D (Deprecated)** | 过时内容 | `BrowserView` 废弃、`remote` 模块完全移除、`nodeIntegration` 默认 false |
   | **M (Market)** | 市场信号 | 招聘 JD 出现新要求（如 Tauri 对比能力、性能调优经验） |

4. **产出 `refresh-log/YYYY-MM-DD-refresh.md`**

   每条增量必须有：类型标记 / 影响等级 / URL 证据 / 建议动作

5. **分级应用**

   | 等级 | 定义 | 处理方式 |
   |---|---|---|
   | **L1 小改** | 资源补充、拼写修正、链接更新 | **自动应用** |
   | **L2 中改** | 新增/替换知识点、优先级调整 | **列出建议，等用户确认** |
   | **L3 大改** | 方向调整、路线图重构（如切到 Tauri / 大幅改 Phase 结构）| **详细讨论**后应用 |

6. **应用变更到 `docs/`** + **更新 `CHANGELOG.md`** + **更新 `project.md` refresh 元数据**

7. **汇报摘要**

**重要约束：**

- 🚫 **不能修改已归档 Phase** — 只影响当前活跃 Phase 之后的内容
- 🚫 **不能凭印象脑补** — 每条建议必须有可追溯的外部证据
- 🚫 **不能频繁大改方向** — L3 在 6 个月项目里建议最多 1-2 次
- ✅ **保留历史快照** — 每次 refresh-log 永久归档
- ✅ **保持用户否决权** — L2/L3 变更必须得到用户明确确认

---

## 文件格式规范

### proposal.md

```markdown
# Change: Phase N (月 N) — [主题]

## Why
[2-3 句：为什么本月学这些，和"成为能复刻 tutor-electron-student 的高级开发者"目标的关系]

## 对应 tutor-electron-student 模块（核心！）
| tutor 模块 | 路径 | 本月学完能复刻其哪部分 |
|---|---|---|
| [模块名] | `platforms/electron/...` | [对应功能] |

## Prerequisites
- Phase N-1 已完成（或起点 Phase 1）
- 前置知识：[依赖]

## What
- Week 1: [主题] — [核心产出]
- Week 2: [...]
- Week 3: [...]
- Week 4: Milestone Project — [项目名]（对齐 tutor 的 [哪个功能切片]）

## Duration
预计 **4 周** · 每周 **15-20 小时** · 合计约 **60-80 小时**

## Success Criteria
- [ ] 完成所有 Week 的学习任务
- [ ] Milestone Project 达到 [具体标准]
- [ ] GitHub repo 公开，README 完整 + 安装包链接
- [ ] [职业资产]：博客 X 篇 / 演示视频
- [ ] **关键**：能在 5 分钟内讲清楚 tutor 对应模块的设计思路

## Career Asset
本月产出如何放入简历 / 求职作品集：
- [具体说明]
```

### tasks.md

```markdown
# Phase N · Week-level Tasks

## Week 1: <主题>

> 依赖：无 / Phase N-1
> 目标：[本周学完能做什么]
> 对应 tutor 源码锚点：`platforms/.../xxx.ts`（学习时务必边看 tutor 源码边练习）

### 学习
- [ ] 1.1 [具体学习任务]（资源链接）
- [ ] 1.2 阅读 `tutor-electron-student/platforms/.../xxx.ts`，理解其设计

### 练习 / 小 Demo
- [ ] 1.3 编码练习：[题目]，存入 `src/phase-N/week-1/code/`
- [ ] 1.4 小 Demo：[演示目标]，存入 `src/phase-N/week-1/demo/`

### 产出
- [ ] 1.5 撰写笔记 `src/phase-N/week-1/notes/01-<slug>.md`
  - 必含：与 tutor 源码的对照（粘贴关键片段并加注释）

⚠️ **PITFALL**: [本周最常见错误，桌面端独有的坑]

---

## Week 4: 🎯 Milestone Project

> 详见 `milestone.md`

- [ ] M.1 项目初始化
- [ ] M.2 核心功能 A
- [ ] M.3 核心功能 B
- [ ] M.4 打包 + 安装包 + 演示视频
- [ ] M.5 写一篇复盘博客

---

## 月度验收

- [ ] V.1 所有 Week 1-3 任务完成
- [ ] V.2 Milestone Project 达到验收标准
- [ ] V.3 GitHub repo 公开，README 含截图 + 安装包链接 + 架构图
- [ ] V.4 至少 1 篇技术博客发布
- [ ] V.5 整理月度心得到 `src/phase-N/retrospective.md`
```

### spec.md

```markdown
# Spec: <知识点名称>

## 一句话定义
[15 字以内]

## 与前端已知概念的对比（如适用）
| 前端概念 | 对应的 Electron 概念 | 关键差异 |
|---|---|---|
| `window.postMessage` | `ipcRenderer.invoke` / `webContents.send` | 跨进程 / 序列化限制 / 安全模型 |

## 完整解释
[3-5 段：从概念 → 原理 → 使用场景]

## tutor-electron-student 源码对照（必含！）
> 来自 `/Users/leo/codeSpace/work/tutor-electron-student/platforms/.../xxx.ts`

[粘贴关键代码片段 + 行号 + 解释 tutor 这样写的原因]

## 关键代码示例
[必须可运行 + 逐块解释]

## ⚠️ 常见坑点
[2-3 条，桌面端独有]

## 推荐资源
- [官方文档] — 必读
- [优质教程] — 推荐
```

### milestone.md

```markdown
# Milestone: <项目名>

## 目标
[一段话：这个项目证明了你掌握什么技能，对应 tutor-electron-student 的哪个功能切片]

## 对齐 tutor-electron-student 的功能切片
| tutor 功能 | tutor 路径 | 本 Milestone 如何对齐 |
|---|---|---|
| [功能名] | `src/app/.../xxx` | [对齐说明：1:1 / 简化 / 替换技术] |

## 范围边界
- ✅ 做：[功能清单]
- ❌ 不做：[排除]

## 验收标准
- [ ] 功能 A: [可量化]
- [ ] 功能 B: [可量化]
- [ ] 能产出 macOS + Windows 安装包（或至少 macOS）
- [ ] README 含截图 + 安装包链接 + 架构图
- [ ] 已录制演示视频/GIF

## 技术栈锁定
- Electron：[锁定版本]
- 前端：[React 19 + Vite + ...]
- 关键依赖：[...]

## 迭代计划
- v0.1 Week X: MVP
- v0.2 Week Y: 加功能
- v1.0 Week Z: 打包 + 安装包 + 博客

## 求职资产标签
- 简历位置：[放在哪个项目栏]
- 面试故事点：[这个项目能讲哪些技术深度]
- 对 Phase 6 整合的贡献：[本 Milestone 在最终复刻中扮演什么角色]
```

---

## 核心原则

| 原则 | 说明 |
|------|------|
| **每周有产出** | 每周不允许只"学了"，必须有代码/笔记/Demo 落地 |
| **每月有里程碑** | 每个 Phase 必有 Milestone Project，独立 repo 级别 |
| **复刻贯穿全程** | 每个 Milestone 对应 tutor 的一个功能切片，Phase 6 整合 |
| **架构优先** | 桌面端坑都在架构层，每个知识点要追问"为什么这样设计" |
| **源码反推** | 知识点必须能在 tutor-electron-student 源码中找到锚点 |
| **安全意识** | 每周都要思考"我的写法是否泄漏 Node 能力到 Renderer" |
| **跨平台思维** | 即使只用 macOS，每个 API 也要思考 Win 差异 |
| **求职资产优先** | 产出要能直接写进简历、GitHub 作品集 |
| **前端类比优先** | 所有新概念尽量用前端已知概念类比解释 |
| **坑点前置** | 每个 Week 必须标注 ⚠️ PITFALL |
| **阶段门控** | 规划须审核，执行须验收，归档须有完整产出 |
| **单阶段聚焦** | 同时只有一个月份的 change 进行中 |
| **抗规划腐化** | 每 3 个月强制 Refresh，依赖 Web 证据不凭印象 |

---

## 快速触发词对照表

| 用户说 | AI 执行动作 |
|--------|------------|
| 「初始化项目」 | 生成 `openspec/project.md` 骨架 |
| 「开始 Phase N」/「开始月 N」 | 进入规划阶段，生成 proposal + tasks + milestone + specs |
| 「开始执行」/「apply」 | 进入实施阶段，按 tasks.md 逐条完成 |
| 「下一个」/「继续」 | 执行下一条未完成任务 |
| 「查看进度」 | 展示当前月的完成情况 |
| 「开始 Milestone」 | 进入月末 Milestone 项目迭代 |
| 「归档」/「archive」 | 归档当前月，更新 project.md |
| 「检查更新」/「refresh」/「同步前沿」 | 进入阶段四：Web 调研 + refresh-log + 分级应用 |
| 「对照 tutor」 | 主动打开 `/Users/leo/codeSpace/work/tutor-electron-student/` 找对应模块的源码 |
