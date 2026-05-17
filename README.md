# Electron 高级开发学习项目 · 使用指南

> 从"会写 Hello World"到"能独当一面复刻企业级 Electron 应用"的 6 个月系统学习项目。
>
> 本仓库使用 **Spec 驱动学习工作流**（OpenSpec 改造版）配合 AI Agent（Cursor / Claude）协同推进。
>
> **核心主线**：以 `/Users/leo/codeSpace/work/tutor-electron-student`（企业级直播教育桌面应用）为复刻目标，每个 Phase 的 Milestone 都对应它的一个功能切片，Phase 6 整合发布。

---

## 目录

- [一、这是什么](#一这是什么)
- [二、5 分钟快速上手](#二5-分钟快速上手)
- [三、核心心智模型：四阶段工作流](#三核心心智模型四阶段工作流)
- [四、6 个月路线全景图](#四6-个月路线全景图)
- [五、日常使用：触发词速查表](#五日常使用触发词速查表)
- [六、典型场景化操作手册](#六典型场景化操作手册)
- [七、目录结构速览](#七目录结构速览)
- [八、关键约束：做 / 不做](#八关键约束做--不做)
- [九、常见问题 FAQ](#九常见问题-faq)
- [十、当前状态与下一步行动](#十当前状态与下一步行动)

---

## 一、这是什么

一个**结构化、有产出、抗腐化**的 Electron 学习项目。它解决三个常见痛点：

| 学习常见痛点 | 本工作流的对策 |
|---|---|
| 学了就忘 / 没产出 | 每周强制产出代码 + 笔记 + Demo |
| 半年下来没作品 | 每月强制 1 个 Milestone Project（独立 GitHub repo 级，对齐 tutor 一个功能切片） |
| 学了一堆 API 但不会架构 | **每个知识点都对照 `tutor-electron-student` 真实源码反推**，6 个月后能产出 1:1 复刻版 |

**三层结构**：`Phase（月）` → `Week（周）` → `Task（任务）`

**核心入口文件**：`openspec/project.md`（每次操作 AI 必先读）

**复刻基线**：`/Users/leo/codeSpace/work/tutor-electron-student/` —— 不需要修改它，只读它

---

## 二、5 分钟快速上手

### 第 1 步：让 AI 加载工作流

在 Cursor 聊天里随便发一句包含「学习 / 复习 / Phase / 提案 / 归档」的话，AI 会自动加载本仓库的 skill：

```
.claude/skills/spec-driven-learning/SKILL.md
```

> SKILL.md 是 AI 的"行为说明书"，定义了它如何回应你的指令。

### 第 2 步：查看当前进度

任何时候说：

```
查看进度
```

AI 会读 `openspec/project.md` 和当前活跃的 `openspec/changes/add-phase-N-*/tasks.md`，告诉你目前在第几月、第几周、下一条任务是什么。

### 第 3 步：开始学习

最高频的一句话（**90% 时间你只需要这一句**）：

```
开始执行
```

或：

```
继续
```

AI 会自动找到 `tasks.md` 里第一条未完成的任务，逐条推进，并把代码、笔记、Demo 落到 `src/phase-N/week-M/` 对应目录。

完成一条立即在 `tasks.md` 标记 `[x]`，**整月任务全部完成时主动停下等你验收**。

---

## 三、核心心智模型：四阶段工作流

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   ① Propose ──→ ② Apply ──→ ③ Archive ──┐                    │
│   规划         实施         归档        │                    │
│   ↑                                     │                    │
│   │            ④ Refresh（每 3 个月）   │                    │
│   └─────────────────────────────────────┘                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

| 阶段 | 何时触发 | AI 做什么 | 你做什么 |
|---|---|---|---|
| **① Propose 规划** | 每月开始 | 在 `openspec/changes/add-phase-N-<slug>/` 生成 proposal / tasks / milestone / specs。**必读 tutor 源码作为锚点** | **审核**月度计划 |
| **② Apply 实施** | 每周日常 | 按 tasks.md 逐条推进，落地代码 / 笔记 / Demo。**笔记必须含 tutor 源码对照** | **验收**单条任务 |
| **③ Archive 归档** | 每月末 | 移到 `archive/`，更新 `project.md` | 检查产出完整 + Milestone 安装包 |
| **④ Refresh 刷新** | 每 3 个月 / 归档后 / Electron 主版本跨越 | Web 调研 Electron / Chromium / 构建工具前沿，写 `refresh-log/`，分级更新 docs | **审核** L2/L3 变更 |

> **黄金法则**：同时只有一个 Phase 处于"进行中"。下一 Phase 在上一个归档后才能 Propose。

### 关于 Refresh（为什么是 3 个月，比 AI 项目慢）

Electron 是桌面端**节奏稳定**的领域（不像 AI Agent 月月新模型），但仍有持续演进：
- Electron 大版本约 4 个月一次发布
- Chromium 6 周一次更新（Electron 跟随）
- electron-builder / electron-updater 季度迭代
- 行业最佳实践（VSCode / Slack / 飞书）半年一次大变

**3 个月刷新一次** 是兼顾"稳定"与"不脱节"的甜蜜点。如果你遇到 Electron 主版本跨越（如 30 → 35），可以手动触发一次额外 Refresh。

---

## 四、6 个月路线全景图

> 🎯 **每个 Milestone 都是 `tutor-electron-student` 的一个功能切片**，Phase 6 整合冲刺得到完整复刻版。

| Phase | 月 | 主题 | Milestone 项目 | 对齐 tutor 模块 |
|---|---|---|---|---|
| **1** | 1 | Electron 基础架构 & 多进程模型 | **Markdown 笔记本**（含 tutor 骨架 v0） | `platforms/electron/main.ts` · `init.ts` · `app/application.ts` |
| **2** | 2 | 系统集成 & 数据持久化 & 后门配置 | **GTD 任务管理器**（托盘 + SQLite + 协议唤起 + 后门切换） | `common/persistent` · `common/backdoor` · 协议唤起 |
| **3** | 3 | 现代化 UI & 多窗口 & WebView | **截图工具 + 多窗口图床** | `app/window/*` · `src/app/webview` · `tutor-webview` |
| **4** | 4 | 多媒体 & WebRTC & Native Addon & 性能 | **会议伴侣**（屏幕共享 + 录制 + 性能仪表盘 + 自写 Native Addon） | `app/screenShot` · 直播教室 · `@tutor/tutor-engine-addon` · memory monitor |
| **5** | 5 | 日志 & 监控 & 自动更新 & 热更新 & 发布 | **完整运维体系 + CI/CD**（自动构建签名发布 + 灰度热更新） | `hotupdater` · `update` · `crashLogger` · `sentry-electron` · `electron-builder` |
| **6** | 6（6 周）| 🏆 **tutor-electron-student** 复刻整合 | **tutor-electron-student-pro v1.0**（多产品形态 + 简化直播教室 + 录课回放 + OSS 上传 + 自动+热更新 + 安装包 + 演示视频） | **全部** |

> 详情见 [`docs/02-roadmap-6months.md`](docs/02-roadmap-6months.md)

---

## 五、日常使用：触发词速查表

> 直接复制下面的话发给 AI 即可。AI 会按 SKILL.md 定义的行为响应。

| 你说 | AI 会做 | 使用频率 |
|---|---|---|
| `查看进度` | 汇报当前 Phase / Week / 下一条任务 | 高 |
| `开始执行` / `继续` / `下一个` | 推进 tasks.md 下一条未完成任务 | **最高** |
| `开始 Phase N` / `开始月 N` | 进入规划阶段，生成 proposal + tasks + milestone + specs | 月初 1 次 |
| `开始 Milestone` | 进入月末 Milestone 项目迭代模式 | 每月 1 次 |
| `归档` / `归档 Phase N` / `完成本月` | 把当前 change 移到 `archive/`，更新 project.md | 月末 1 次 |
| `检查更新` / `refresh` / `同步前沿` | Web 调研 → 写 refresh-log → 分级更新 docs | 3 个月 1 次 |
| `对照 tutor` | 主动打开 `/Users/leo/codeSpace/work/tutor-electron-student/` 找对应模块的源码 | 学习时高频 |
| `初始化项目` | 生成全新 project.md 骨架 | 仅最开始 1 次 |

---

## 六、典型场景化操作手册

### 场景 A：日常推进（最高频）

**情境**：今天有 2 小时学习时间，想推进当前 Phase。

```
1. 你：查看进度
2. AI：当前在 Phase 1 Week 1，下一条任务是 1.6 用 electron-vite 起项目
3. 你：开始执行
4. AI：完成 1.6 → 落代码到 src/phase-1/week-1/code/01-bootstrap + 标记 [x]
5. 你：继续
6. AI：完成 1.7 → ……
```

**关键点**：你不需要手动指定文件路径。AI 会按 `tasks.md` 写明的位置落地。

### 场景 B：开启新一个月

**前置**：上一个 Phase 已归档（`openspec/project.md` 里该 Phase 已标记 ✅）。

```
1. 你：开始 Phase 2
2. AI：（如果距离上次 refresh > 3 个月，强制先做 Refresh）
3. AI：阅读 tutor-electron-student 对应模块的源码（persistent / backdoor / 协议唤起）
4. AI：在 openspec/changes/add-phase-2-<slug>/ 创建：
       - proposal.md（本月 Why / What / Milestone / 对应 tutor 模块）
       - tasks.md（Week 1-4 Task 列表，每条任务都标注 tutor 源码锚点）
       - milestone.md（月末项目验收标准，对齐 tutor 哪个功能切片）
       - specs/<topic>/spec.md（核心知识点详解 + tutor 源码对照）
5. AI：列出提案摘要，等你审核
6. 你：审核后说「确认 / 开始执行」即进入 Apply 阶段
```

> ⚠️ **规划阶段 AI 不会写代码**。它只做计划，你审核通过后再开始写代码。

### 场景 C：周末做月末 Milestone

**情境**：本月 Week 1-3 学习任务都完成了，进入 Week 4 集中做 Milestone Project。

```
1. 你：开始 Milestone
2. AI：读 milestone.md 验收标准 + tasks.md M.* 任务
3. AI：进入项目迭代模式（v0.1 MVP → v0.2 加功能 → v1.0 打包 + 安装包）
4. 产出落到 src/phase-N/milestone/（独立 repo 级，README + 截图 + 演示视频 + 安装包链接）
```

**Milestone 特别约定**：

- 用独立 `git init`（之后可拆出去做单独 GitHub repo）
- README **必须**含：架构图 / 演示 GIF / **安装包下载链接（如 GitHub Release）** / 本地启动步骤 / 对齐 tutor 哪个功能切片的说明
- 必须打出 macOS 安装包（Windows 安装包可选，Phase 5 后强烈建议双平台）
- 不要把学习笔记 / 练习代码混进 milestone 目录

### 场景 D：月底归档

**情境**：本月所有任务（含 Milestone）完成。

```
1. 你：归档 Phase N
2. AI：
   - 把 openspec/changes/add-phase-N-*/ 整体移入 archive/YYYY-MM-DD-add-phase-N-*/
   - 在 openspec/project.md 把该 Phase 标记 ✅，记录 GitHub / 安装包 / 演示视频 / 博客链接
   - 检查 src/phase-N/milestone/ 必有 README + 安装包
   - 提醒你：下个 Phase Propose 前建议先 Refresh（如果距离上次 ≥ 3 个月）
```

### 场景 E：每 3 个月知识刷新

**情境**：`project.md` 里 `next_refresh_due` 到期，或 AI 主动提醒。

```
1. 你：refresh
2. AI：
   - 读 project.md / 01-knowledge-map.md / 02-roadmap-6months.md / 03-resources.md
   - 并行 Web 调研（Electron Releases / Chromium 更新 / electron-vite / electron-builder / 飞书 / Slack / VSCode 公开博客）
   - 识别 5 类增量（N/P/R/D/M）+ 3 级影响（L1/L2/L3）
   - 产出 openspec/refresh-log/YYYY-MM-DD-refresh.md
   - L1 自动应用；L2 列建议等你确认；L3 详细讨论
   - 更新 docs/CHANGELOG.md + project.md 的 last_refresh_at / next_refresh_due
3. 你：审核 L2/L3 建议，确认或拒绝
```

> 🚫 Refresh **不能修改已归档 Phase**，只影响当前活跃 Phase 之后的内容。
>
> 🚫 Refresh **不能凭印象**，每条建议必须有可追溯的外部 URL 证据。

### 场景 F：对照 tutor 源码

**情境**：学某个知识点时想直接看 tutor 是怎么写的。

```
1. 你：对照 tutor 的 hotupdater 模块
2. AI：
   - 打开 /Users/leo/codeSpace/work/tutor-electron-student/platforms/electron/app/hotupdater/
   - 列出关键文件 + 摘要其设计
   - 把关键代码片段贴到你正在写的笔记里
   - 解释"tutor 为什么这样设计"
```

---

## 七、目录结构速览

```
electron/
├── README.md                          ← 你正在读的这份指南
│
├── docs/                              # 全局常驻文档（Phase 无关）
│   ├── README.md                      # 项目总览
│   ├── 01-knowledge-map.md            # Electron 完整知识地图
│   ├── 02-roadmap-6months.md          # 6 个月周计划详细路线
│   ├── 03-resources.md                # 书单 / 教程 / 优质博客 / 开源仓库
│   ├── 04-tips.md                     # 学习方法论 + 桌面端避坑指南
│   ├── 05-setup-macos.md              # macOS 环境搭建
│   └── CHANGELOG.md                   # Refresh 产生的文档变更历史
│
├── openspec/                          # OpenSpec 工作流目录
│   ├── project.md                     # ⭐ 入口文件，AI 每次操作前必读
│   ├── changes/
│   │   ├── add-phase-N-<slug>/        # 当前进行中的月份（同时只能有 1 个）
│   │   │   ├── proposal.md            # 本月 Why / What / Milestone / 对应 tutor 模块
│   │   │   ├── tasks.md               # Week → Task 两级任务清单
│   │   │   ├── milestone.md           # 本月 Milestone 项目验收标准
│   │   │   └── specs/<topic>/spec.md  # 核心知识点详细规格（含 tutor 源码对照）
│   │   └── archive/                   # 已归档月份
│   └── refresh-log/                   # 每 3 个月一次的前沿调研记录
│       ├── README.md
│       ├── refresh-template.md
│       └── YYYY-MM-DD-refresh.md
│
├── src/                               # 各月学习产出
│   └── phase-N/
│       ├── week-1/
│       │   ├── code/                  # 编程练习
│       │   ├── notes/                 # 学习笔记（含原理 + 前端类比 + tutor 源码对照 + 坑点）
│       │   └── demo/                  # 每周小 Demo（带 README）
│       ├── week-2/ … week-4/
│       ├── milestone/                 # 🎯 月度 Milestone（独立 repo 级，对应 tutor 一个功能切片）
│       ├── blogs/                     # 技术博客草稿
│       └── retrospective.md           # 月度复盘
│
├── electron-student/                  # 预留：最终 tutor-electron-student-pro 复刻产出
│
└── .claude/skills/
    └── spec-driven-learning/
        └── SKILL.md                   # AI 的行为说明书（项目级 skill）
```

---

## 八、关键约束：做 / 不做

### ✅ 必须做

- **每周必有产出**：每个 Week 结尾至少有 代码 + 笔记 + Demo 三件套
- **每月必有 Milestone**：月末必须有可展示的独立项目（GitHub repo + README + 演示视频 + 安装包）
- **笔记必含原理 + tutor 对照**：每个知识点都要回答"tutor 是怎么写的、为什么这样设计"
- **前端类比优先**：新概念尽量用前端已知概念解释（如 `IPC ≈ window.postMessage 跨进程版`）
- **安全意识贯穿**：每周问自己"我有没有不小心把 Node 能力泄露给 Renderer"
- **跨平台思维**：即使只用 macOS，每个 API 也要思考 Win 差异
- **每周标注 PITFALL**：tasks.md 每个 Week 必须有 `⚠️ PITFALL` 区块
- **求职资产标签**：每个产出考虑"能否写进简历 / 放进 GitHub 作品集"

### 🚫 严禁做

- 同时启动多个 Phase（只能一个进行中）
- 跳过 Propose 直接写代码（规划必须先审核）
- 跳过 Refresh 直接进下一 Phase（除非距离上次 < 3 个月）
- 修改已归档的 Phase（archive 是只读的）
- Refresh 时凭印象，不查 Web（必须有 URL 证据）
- 把笔记 / 练习代码混进 `milestone/` 目录
- **修改 `/Users/leo/codeSpace/work/tutor-electron-student/`**（这是只读复刻基线）
- 跳过 macOS 安装包 / 代码签名（Phase 5+ 必须有）

---

## 九、常见问题 FAQ

**Q1: 我可以跳过某个 Week 吗？**
A: 不建议。任务有依赖（如"IPC + Preload"必须在"BrowserWindow"之后）。如确需调整，让 AI 改 `tasks.md` 而不是默默跳过。

**Q2: 我这周时间不够，只完成了 50%，怎么办？**
A: 不需要"补齐"也不需要追赶。下次说`继续`即可，AI 从断点接着推进。每周 15-20 小时是建议值，不是硬约束。

**Q3: 我学到一半发现某个知识点 SKILL 里没规划，但我想加？**
A: 让 AI 在当前 `tasks.md` 末尾追加任务，标注「计划外补充」。如果是大方向调整，等下次 Refresh 走 L3 流程。

**Q4: 我可以不做 Milestone Project 吗？**
A: **不可以**。Milestone 是这个工作流的核心交付物，6 个月最终就是靠 6 个 Milestone 撑起作品集，特别是 Phase 6 整合是求职敲门砖。

**Q5: AI 没自动检查 `next_refresh_due`，我该怎么办？**
A: 主动说`检查更新`即可。AI 也会在每次 Propose 之前检查。

**Q6: 我没有 Apple Developer 账号 / Windows 开发证书，怎么做代码签名？**
A: Phase 5 之前都不会强制签名，可以用 ad-hoc 签名跑通流程；Phase 5 学习时再决定是否申请。免费替代方案见 `docs/04-tips.md` 的"签名与公证"章节。

**Q7: 复刻 tutor-electron-student 真的能在 6 个月做到 1:1 吗？**
A: 严格意义上**架构 1:1，业务 70%+**（不复刻所有 @fenbi/@tutor 业务私有 SDK，但保留架构）。剩余的业务模块可以在 Phase 6 之后继续 Phase 7+ 自由扩展。

**Q8: 我可以把 Angular 换成 React 复刻吗？**
A: **已确认换 React**。tutor 自身也在用 React 增量替换 Angular，所以 React 复刻反而是更现代化的版本。

**Q9: tutor-electron-student 用的是 Electron 10（很老）, 学习项目用什么版本？**
A: 学习项目使用 **最新稳定版 Electron**（当前推荐 Electron 34/35）。Phase 6 复刻时也用新版，并在博客中记录"从 Electron 10 升级到 34 的关键 Breaking Changes"作为面试加分项。

**Q10: 触发词必须一字不差吗？**
A: 不需要。AI 会语义匹配。`继续 / 下一个 / 接着干` 都等同于`开始执行`。

---

## 十、当前状态与下一步行动

### 你目前在哪

| 项 | 值 |
|---|---|
| 当前 Phase | **Phase 1（月 1）— Electron 基础架构 & 多进程模型** ⏳ **待规划** |
| 当前活跃 change | `openspec/changes/add-phase-1-electron-foundation/`（已生成提案待审核） |
| 上次 Refresh | 2026-05-18（项目初始化基线，不算真实 Refresh） |
| 下次 Refresh 到期 | 2026-08-18 |
| 整体进度 | 0 / 6 Phase（项目刚搭建完，等待 Phase 1 审核+启动） |

### 现在最该做的事（按优先级排序）

1. **打开** `openspec/project.md` 浏览整体路线图（约 5 分钟）
2. **打开** `openspec/changes/add-phase-1-electron-foundation/proposal.md` 审核第一个月计划（约 5 分钟）
3. **打开** `openspec/changes/add-phase-1-electron-foundation/tasks.md` 看具体任务清单（约 10 分钟）
4. **环境就绪**：跟着 `docs/05-setup-macos.md` 装好 Node / pnpm / Xcode Command Line Tools / VSCode Electron 调试环境
5. **正式开干**：在 Cursor 里发一句 `开始执行`，让 AI 推进 Week 1 的第一条任务

### 长期看（6 个月后）你应该具备

- ✅ **6 个可公开展示的 GitHub 项目**：Markdown 笔记本 / GTD / 截图工具 / 会议伴侣 / 运维体系 Demo / **tutor-electron-student-pro**
- ✅ **`tutor-electron-student-pro` v1.0**：架构 100% 对齐 tutor，业务核心切片 70%+
- ✅ **3-4 篇高质量技术博客**（IPC 安全 / 多窗口 / 热更新 / Native Addon / 性能优化）
- ✅ **核心技术栈扎实**：多进程模型 · contextBridge · WebView · WebRTC · Native Addon · 自动+热更新 · 代码签名 · 崩溃监控
- ✅ **能独立讲清**：渲染进程的安全边界 / 自定义协议设计 / 热更新工程权衡 / preload 攻击面 / Native Addon 跨平台陷阱
- ✅ **求职窗口打开**：投递 Electron / 桌面端 / 全栈高级方向，目标 1-2 个 offer

---

## 附：本指南与其他文档的关系

| 文档 | 角色 | 何时读 |
|---|---|---|
| **README.md（本文档）** | "怎么用这套工作流"的操作手册 | **首次接触项目时通读 1 遍** |
| `.claude/skills/spec-driven-learning/SKILL.md` | AI 的行为说明书 | 通常不用读，AI 自动加载 |
| `openspec/project.md` | 当前阶段状态 | **每次开始学习前快速扫一眼** |
| `docs/README.md` | 项目背景与文档导航 | 第一次了解项目时 |
| `docs/01-knowledge-map.md` | Electron 完整知识地图 | 想看全景时 |
| `docs/02-roadmap-6months.md` | 6 个月周计划详情 | 月初规划时参考 |
| `docs/03-resources.md` | 书单 / 教程 / 博客 / 开源仓库 | 缺资源时查 |
| `docs/04-tips.md` | 学习方法论 + 桌面端避坑 | 卡住时翻翻 |
| `docs/05-setup-macos.md` | macOS 环境搭建 | 首次启动时按步骤做 |
| `docs/CHANGELOG.md` | Refresh 引起的文档变更 | 想知道路线图变化历史时 |

---

> **一句话总结这份指南**：
>
> 90% 的时间，你只需要对 AI 说`继续`；月初说一次`开始 Phase N`，月末说一次`归档`，每 3 个月说一次`refresh`。其余的事 AI 会按本指南定义的规则自己处理。
>
> 现在去 Cursor 里发一句 `查看进度` 试试。
