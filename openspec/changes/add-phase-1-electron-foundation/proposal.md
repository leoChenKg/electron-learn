# Change: Phase 1 (月 1) — Electron 基础架构 & 多进程模型

## Why

前端工程师转 Electron 开发，**90% 的坑都在多进程架构层**。本月通过 4 周时间把 Electron 从"会写 Hello World"拉到"理解多进程边界 + 能搭建一个安全的双进程通信架构 + 能跑通多产品启动 + 能产出 tutor-electron-student-pro 骨架 v0"。

- **架构角度**：后续 5 个月所有功能（系统集成 / 数据持久化 / WebView / WebRTC / 自动更新）都建立在 `主进程 + Preload + 渲染进程`的安全通信模型之上
- **复刻角度**：本月产出的 Milestone 同时是最终 `tutor-electron-student-pro v1.0` 的**骨架 v0**，包含 `main.ts` + WindowManager + IPC 桥 + 多产品启动的核心能力
- **职业角度**：Electron 高级工程师面试必问"为什么 Electron 是多进程"、"contextBridge 设计哲学"、"如何安全跨进程通信"，本月学完能讲透

## 对应 tutor-electron-student 模块（核心！）

| tutor 模块 | 路径 | 本月学完能复刻其哪部分 |
|---|---|---|
| 主进程入口 | `platforms/electron/main.ts` | 完整的应用启动流程、命令行参数、`second-instance` 处理、协议占位 |
| 应用类 | `platforms/electron/app/application.ts` + `init.ts` | 模块化初始化、生命周期管理 |
| 主窗口 | `platforms/electron/app/window/main-window/` + `window-manager.ts` | 主窗口创建、状态持久化、WindowManager 模式 |
| Preload 桥 | `src/app/preload/preload.service.ts` + `preload.interface.ts` | 服务化 preload、IPC 接口契约 |
| 多产品启动 | `package.json` 的 `serve:student/mentor/admin/collie/husky` | USER_ROLE 驱动的多产品形态 |
| TypeScript 多 tsconfig | `tsconfig.json` / `tsconfig.shared.json` / `tsconfig.app.json` / `platforms/electron/tsconfig.json` | 主 / 共享 / 渲染分离编译 |

## Prerequisites

- ✅ TypeScript / React 19 熟练
- ✅ Node.js 基础（`fs` / `path` / `process` / EventEmitter）
- ✅ macOS 环境（已按 `docs/05-setup-macos.md` 完成搭建）
- ⛔ Electron 仅"写过 hello world，但不懂 IPC 安全模型"（本 Phase 起点假设）

## What

| Week | 主题 | 核心产出 |
|---|---|---|
| **Week 1** | Electron 工程脚手架 + 多进程心智模型 | electron-vite 项目 + 主+渲染+preload 三套 tsconfig + 多进程 Hello World |
| **Week 2** | BrowserWindow 全生命周期 + 多产品形态启动 | WindowManager 类 + 单实例锁 + USER_ROLE 切换 + 窗口状态持久化 |
| **Week 3** | IPC 完整模型 + Preload 桥 + contextBridge 安全 | 服务化 preload + IPC 三种 pattern + 跨窗口通信 + 安全攻击场景实测 |
| **Week 4** | 🎯 **Milestone**：Markdown 笔记本（tutor 骨架 v0） | 详见 `milestone.md` |

## Duration

预计 **4 周** · 每周 **15-20 小时** · 合计约 **60-80 小时**

| 时间分配 | 占比 | 说明 |
|---|---|---|
| 学习 + 笔记（含读 tutor 源码）| 45% | Electron 多进程 / IPC / Preload 文档精读 + tutor 源码对照 |
| 编码练习 + 小 Demo | 35% | 每周可运行小产物 |
| Milestone 项目（Week 4）| 20% | 集中冲刺 |

## Success Criteria

- [ ] Week 1-3 所有学习任务完成，每周至少 1 篇笔记 + 1 个小 Demo
- [ ] Milestone Markdown 笔记本达到 `milestone.md` 中定义的验收标准
- [ ] GitHub repo 公开（`<username>/electron-notebook` 或类似），README 含截图 + macOS 安装包链接
- [ ] 月末撰写 1 篇技术博客（题材任选）：
  - 「前端转 Electron：第一周踩坑实录」
  - 「为什么 Electron 设计了 contextBridge」
  - 「企业级 Electron 工程的 5 个架构决策（边学边复刻 tutor 心得）」
- [ ] 完成 `src/phase-1/retrospective.md`，记录"哪些超预期 / 哪些卡了"
- [ ] **关键**：能在 5 分钟内白板讲清楚 `tutor-electron-student/platforms/electron/main.ts` 第 22-50 行的设计思路

## Career Asset

**简历呈现位置**：项目栏第一位（之后会被 Phase 2-6 的 Milestone 逐步顶替）

**项目标签**（写进简历的关键词）：
- `Electron 34` · `electron-vite` · `React 19` · `TypeScript`
- `多进程架构` · `contextBridge` · `IPC` · `Preload 安全模型`
- `WindowManager 模式` · `单实例锁` · `多产品形态启动`

**面试故事点**（必须能讲清楚）：
1. Electron 多进程模型 vs 浏览器多进程模型的差异
2. 为什么必须 `contextIsolation: true` + `nodeIntegration: false` + `sandbox: true`
3. contextBridge 暴露 API 的正确姿势 vs 反模式（暴露万能 ipcRenderer）
4. 单实例锁的 macOS / Windows 双重处理（`open-url` vs `second-instance` argv）
5. WindowManager 模式如何避免多窗口管理混乱

**预期"硬通货"程度**：⭐⭐（基础项目，证明你具备 Electron 入门 + 安全意识，但需要后续 Phase 2-6 的项目作为加分项叠加。Phase 6 复刻作品才是 ⭐⭐⭐⭐⭐）

## Out of Scope（本月**不做**）

明确排除，避免范围爆炸：

- ❌ 系统托盘 / 全局快捷键 / 通知（→ Phase 2）
- ❌ 协议唤起 / 文件关联（→ Phase 2）
- ❌ SQLite / electron-store 高级用法（→ Phase 2）
- ❌ 高级 UI 框架集成（UnoCSS / Zustand 跨窗口同步等 → Phase 3）
- ❌ BrowserView / WebContentsView / WebView 嵌入（→ Phase 3）
- ❌ 任何多媒体功能（→ Phase 4）
- ❌ 自动更新 / 热更新 / 打包发布（→ Phase 5）
- ❌ 业务模块（登录 / 课程 / 直播教室 → Phase 6）

> 但 Week 4 Milestone 会把基础 UI（基于 React + 简单 CSS / TailwindCSS）跑通，作为后续 Phase 3 升级的入口。
