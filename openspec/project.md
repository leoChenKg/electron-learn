# Electron 高级开发学习项目 · 全局规划

> **OpenSpec 工作流入口文件。每次学习操作前必须先读此文件。**

---

## 🔄 Refresh 元数据（抗规划腐化机制）

| 字段 | 值 |
|---|---|
| `last_refresh_at` | 2026-05-18（项目初始化） |
| `next_refresh_due` | 2026-08-18 |
| `refresh_interval` | 3 个月（桌面端节奏稳定，但 Electron / Chromium / Node 主版本仍会演进） |
| `refresh_count` | 0 |

> **AI 每次对话开始时必须检查 `next_refresh_due`**。若超期或临近，应主动提醒用户执行 Refresh（触发词：「检查更新」「refresh」「同步前沿」）。
>
> **强制触发点**：每次 Phase 归档后 → 下一 Phase Propose 之前。
>
> **为什么 3 个月**：桌面端技术演进速度低于 AI Agent（Electron 大版本约 4 个月一次、Chromium 6 周一次但向下兼容、electron-builder / electron-updater 季度迭代），3 个月足以覆盖主流变化且不打断学习节奏。如果遇到 Electron 主版本跨越（如 30 → 35）可手动加塞一次 Refresh。

---

## 学习者档案

| 维度 | 内容 |
|---|---|
| **出发点** | 前端开发工程师 + 写过 Electron Hello World，但**不懂 IPC / Preload 安全模型 / 主进程生命周期** |
| **终极目标** | 6 个月内成为能**独当一面**的 Electron 高级开发者，能够**一比一复刻** `tutor-electron-student`（企业级直播教育桌面应用） |
| **主技术栈** | TypeScript + React 19 + Electron + Vite + Node 原生模块 |
| **技术定位** | **桌面端全栈应用工程师**：能从主进程架构 / IPC 设计 / Native Addon 集成到打包发布 / 自动更新 / 崩溃监控一手包办 |
| **基础水平** | TS/React 熟练；Electron 仅停留在"能起 hello world 但不理解多进程边界" |
| **学习强度** | 每周 15-20 小时（业余 + 周末） |
| **预计总时长** | 6 个月（26 周） |
| **最终交付物** | 5 个独立 Milestone Demo + 1 个 `tutor-electron-student` 复刻版（含安装包 + 演示视频 + 求职博客） |

---

## 阶段路线图（月级）

> 🎯 **设计原则**：每个 Phase 的 Milestone 都对应 `tutor-electron-student` 的一个**功能切片**，Phase 6 做整合冲刺，得到一个**架构 100% 对齐**的现代化复刻版（React 替代 Angular，其余全部对齐）。

| Phase | 月份 | 周 | 主题 | 对应 tutor 模块 | 状态 | Milestone 项目 |
|---|---|---|---|---|---|---|
| **Phase 1** | 月 1 | Week 1-4 | Electron 基础架构 & 多进程模型 | `platforms/electron/main.ts` · `init.ts` · `app/application.ts` | ⏳ **待规划（首次启动需执行 Propose）** | **Markdown 笔记本**（同时是 tutor 骨架 v0：多产品启动 + 单实例 + 主窗口） |
| **Phase 2** | 月 2 | Week 5-8 | 系统集成 & 数据持久化 & 后门配置 | `common/persistent` · `common/backdoor` · `init.ts` · 协议唤起 | ⏳ 待启动 | **GTD 任务管理器**（托盘 + 全局快捷键 + SQLite + 协议唤起 + 后门切换环境） |
| **Phase 3** | 月 3 | Week 9-12 | 现代化 UI & 多窗口架构 & WebView | `app/window/*` · `src/app/webview` · `tutor-webview` | ⏳ 待启动 | **截图工具 + 多窗口图床**（主窗 + 悬浮工具栏 + 设置窗 + Webview 嵌入） |
| **Phase 4** | 月 4 | Week 13-16 | 多媒体 & WebRTC & Native Addon & 性能 | `app/screenShot` · 直播教室 · `@tutor/tutor-engine-addon` · memory monitor | ⏳ 待启动 | **会议伴侣**（屏幕共享 + 录制 + 性能仪表盘 + 自写 Native Addon） |
| **Phase 5** | 月 5 | Week 17-20 | 日志 & 监控 & 自动更新 & 热更新 & 发布 | `hotupdater` · `update` · `crashLogger` · `sentry-electron` · `electron-builder` | ⏳ 待启动 | **完整运维体系 + CI/CD**（GitHub Actions 自动构建签名发布 + 灰度热更新） |
| **Phase 6** | 月 6 | Week 21-26 | 🏆 `tutor-electron-student` v1.0 复刻整合 | 全部 | ⏳ 待启动 | **tutor-electron-student-pro v1.0**（多产品形态 + 简化直播教室 + 录课回放 + OSS 上传 + 自动+热更新 + 安装包 + 演示视频） |

> ⚠️ **一次只能有一个 Phase 处于"进行中"状态**。下一 Phase 的规划在上一 Phase 归档后启动。
>
> ⚠️ Phase 6 是 **6 周**（不是 4 周），因为整合复刻工作量大。

---

## 设计原则（本项目特定）

1. **每周必有产出**：每个 Week 结尾至少有代码 + 笔记 + 小 Demo 落地，不接受"这周在学没产出"
2. **每月必有 Milestone**：每个 Phase 必须有可展示的独立项目（GitHub repo + README + 演示视频/GIF + 安装包）
3. **复刻贯穿全程**：每个 Phase 的 Milestone 都是 `tutor-electron-student` 的一个垂直功能切片，Phase 6 整合
4. **架构优先**：理解"为什么这样设计"远比"会用某个 API"重要 —— 桌面端坑都在架构层
5. **从工程实践反推知识**：所有知识点从 `tutor-electron-student` 的真实代码切片反推，避免学一堆用不上的 API
6. **安全意识贯穿**：每个 Phase 都必须思考"这个写法是否泄漏 Node 能力到 Renderer"
7. **跨平台优先**：所有功能必须考虑 Win / macOS 差异（即使日常只用 macOS 开发）

---

## 产出形态约定

| 形态 | 存放位置 | 用途 |
|---|---|---|
| 代码练习 | `src/phase-N/week-M/code/` | 知识点掌握验证 |
| 学习笔记 | `src/phase-N/week-M/notes/NN-<slug>.md` | 原理 + 前端类比 + 坑点 + 对照 tutor 源码 |
| 每周小 Demo | `src/phase-N/week-M/demo/` | 可运行演示 + README |
| 月度 Milestone | `src/phase-N/milestone/` | 独立 repo 级别，对应 tutor 的某个功能切片 |
| 月末复盘 | `src/phase-N/retrospective.md` | 实际花费 / 卡点 / 给下一 Phase 的建议 |
| 技术博客 | `src/phase-N/blogs/` 或外链 | 面试高分项（求职资产） |
| 最终交付 | `src/phase-6/tutor-electron-student-pro/` | 求职作品集 ① 号位 |

---

## 最终交付物（6 个月后应具备）

- [ ] **6 个可公开展示的 GitHub 项目**：Markdown 笔记本 / GTD / 截图工具 / 会议伴侣 / 运维体系 Demo / **tutor-electron-student-pro**
- [ ] **`tutor-electron-student-pro` v1.0**：架构 100% 对齐 tutor，业务核心切片 70%+
- [ ] **3-4 篇高质量技术博客**（掘金 / 知乎 / 个人博客）：IPC 安全 / 多窗口架构 / 热更新方案 / Native Addon 集成 / 性能优化等
- [ ] **核心技术栈扎实掌握**：BrowserWindow 多窗口 · contextBridge · electron-store / SQLite · WebView 嵌入 · WebRTC · Native Addon · electron-updater · electron-builder · 签名公证 · 崩溃监控
- [ ] **能独立讲清**：渲染进程为什么不能直接 require fs / 自定义协议 vs 文件协议的取舍 / 热更新 vs 全量更新的工程权衡 / preload 的攻击面 / Native Addon 跨平台陷阱
- [ ] **求职窗口打开**：能投递 Electron 高级 / 桌面端开发 / 全栈方向的高级岗位

---

## 文档导航

| 文档 | 用途 |
|---|---|
| [README.md](../README.md) | **新人必读**：操作手册 + 触发词速查 + 场景化流程 |
| [docs/README.md](../docs/README.md) | 项目总览 |
| [docs/01-knowledge-map.md](../docs/01-knowledge-map.md) | Electron 完整知识地图（按层级 + 优先级） |
| [docs/02-roadmap-6months.md](../docs/02-roadmap-6months.md) | 6 个月周计划详细路线 |
| [docs/03-resources.md](../docs/03-resources.md) | 书单 / 教程 / 优质博客 / 开源仓库 |
| [docs/04-tips.md](../docs/04-tips.md) | 学习方法论 + 桌面端避坑指南 |
| [docs/05-setup-macos.md](../docs/05-setup-macos.md) | macOS 环境搭建（Node / pnpm / Xcode / VSCode / Electron 调试） |
| [docs/CHANGELOG.md](../docs/CHANGELOG.md) | Refresh 产生的文档变更历史 |
| `changes/add-phase-1-electron-foundation/proposal.md` | **当前活跃阶段提案**（月 1） |
| `changes/add-phase-1-electron-foundation/tasks.md` | Week 1-4 任务清单 |
| `changes/add-phase-1-electron-foundation/milestone.md` | Milestone 项目定义 |
| `changes/add-phase-1-electron-foundation/specs/` | 4 个核心知识点 spec |

---

## 使用指令快查

| 说 | 我会 |
|---|---|
| 「开始执行」/「继续」 | 读当前 change 的 tasks.md，推进下一条任务 |
| 「查看进度」 | 汇报当前 Phase / Week / 下一条任务 |
| 「归档 Phase N」 | 将当前 change 归档并更新本文件 |
| 「开始 Phase N+1」 | 为下一阶段创建新 change（需上一阶段已归档） |
| 「开始 Milestone」 | 进入月末 Milestone 项目迭代模式 |
| 「检查更新」/「refresh」/「同步前沿」 | 执行 Web 调研，产出 refresh-log，分级更新文档 |

---

## 阶段完成记录

_归档时会在此追加各阶段的核心产出摘要（GitHub 链接 / 演示视频 / 博客链接）。_

| Phase | 归档日期 | Milestone 产出 | GitHub | 博客 |
|---|---|---|---|---|
| Phase 1 | _待归档_ | _-_ | _-_ | _-_ |
