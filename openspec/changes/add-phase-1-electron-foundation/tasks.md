# Phase 1 · Week-level Tasks

> 每周必有产出：代码 / 笔记 / 小 Demo 三选三（不接受"这周在学没产出"）。
> 每条 task 完成立即把 `[ ]` 改为 `[x]`。
>
> 📎 每周都标注了 **tutor 源码锚点**，学习时务必边看 tutor 源码边练习。

---

## Week 1: Electron 工程脚手架 + 多进程心智模型

> **依赖**：无（起点周）
> **目标**：能用 electron-vite 起一个工程，理解主 / 渲染 / preload 三个进程的边界，能在三个进程都打出 Hello。
> **tutor 锚点**：`platforms/electron/main.ts`、`platforms/electron/tsconfig.json`、`package.json` 的 scripts、`package/esbuild/build-main.js`

### 学习

- [ ] 1.1 通读 [Electron Quick Start](https://www.electronjs.org/docs/latest/tutorial/quick-start)
- [ ] 1.2 精读 [Process Model](https://www.electronjs.org/docs/latest/tutorial/process-model)（必读 ⭐）
- [ ] 1.3 通读 [electron-vite 官方文档](https://electron-vite.org/)（重点：Quick Start + Guide）
- [ ] 1.4 精读 spec `specs/electron-architecture/spec.md` 并实操所有示例
- [ ] 1.5 阅读 `tutor-electron-student/platforms/electron/main.ts` 的第 1-50 行，记录"它启动时做了哪些事 / 顺序为什么这样排"
- [ ] 1.6 阅读 `tutor-electron-student/package.json`，重点关注 `scripts` 段、`main` 字段、`dependencies` vs `devDependencies` 的拆分逻辑

### 练习

- [ ] 1.7 用 `pnpm create @quick-start/electron@latest electron-notebook --template react-ts` 起项目，跑通 `pnpm dev`
- [ ] 1.8 把启动后看到的 React 默认页面替换成你写的"3 个进程打招呼"页面：
  - 主进程在终端打 `[Main] Hello`
  - Preload 在浏览器 console 打 `[Preload] Hello`（注意：preload 在渲染进程的 console 输出）
  - Renderer 在浏览器 console 打 `[Renderer] Hello`
- [ ] 1.9 故意做一个"反面教材"实验：在 React 组件里 `import fs from 'fs'`，观察报错信息，记录现代 Electron 默认的安全策略

### 产出

- [ ] 1.10 笔记 `src/phase-1/week-1/notes/01-multi-process-model.md`
  - 必含：3 个进程各自的运行环境、能力边界、典型职责
  - 必含：**至少 5 条「前端 → Electron」类比表**（如 `Web Worker ≈ Utility Process`、`window.postMessage ≈ IPC.send`）
  - 必含：tutor `main.ts` 第 22-50 行的伪代码 + 你的解读注释
- [ ] 1.11 笔记 `src/phase-1/week-1/notes/02-electron-vite-vs-self-built.md`
  - electron-vite vs electron-forge vs 自研 esbuild（tutor 路线）对比表
  - 三套 tsconfig 各自配什么、为什么必须拆开
- [ ] 1.12 小 Demo `src/phase-1/week-1/demo/three-process-hello/` —— 完整能跑的脚手架 + README

⚠️ **PITFALL**：
1. **preload 是渲染进程的子集，不是独立进程**：preload 跑在渲染进程的隔离上下文，能访问 Node 但不能直接操作 DOM
2. **vite HMR 只对 renderer 生效**：修改主进程代码需要重启 electron。electron-vite 自动处理，但你要理解原理
3. **不要在 main.ts 里 `import './styles.css'`**：主进程没有 webpack/vite 的 css loader，会报错。CSS 只能在 renderer

---

## Week 2: BrowserWindow 全生命周期 + 多产品形态启动

> **依赖**：Week 1 完成
> **目标**：能用 WindowManager 模式管理多窗口、做单实例锁、用环境变量驱动多产品形态（对齐 tutor 的 USER_ROLE 模式）。
> **tutor 锚点**：`platforms/electron/app/window/window-manager.ts`、`platforms/electron/app/window/main-window/`、`platforms/electron/main.ts` 第 138-159 行（second-instance）、`package.json` 的 `serve:student/mentor` 脚本

### 学习

- [ ] 2.1 精读 spec `specs/window-lifecycle/spec.md`，把所有示例敲一遍
- [ ] 2.2 精读 [BrowserWindow API](https://www.electronjs.org/docs/latest/api/browser-window) 的 `webPreferences` 部分（每个参数都要懂用途和默认值）
- [ ] 2.3 精读 [app.requestSingleInstanceLock](https://www.electronjs.org/docs/latest/api/app#apprequestsingleinstancelock)
- [ ] 2.4 阅读 `tutor-electron-student/platforms/electron/app/window/window-manager.ts`，理解它的中心化窗口管理设计
- [ ] 2.5 阅读 `tutor-electron-student/platforms/electron/main.ts` 第 138-159 行（second-instance + searchSchemeLaunchStrParam），理解多产品 + 命令行参数处理

### 练习

- [ ] 2.6 实现一个 `WindowManager` 类（参考 tutor 但用 TS class + 现代 API）：
  - `create(name, options)` / `get(name)` / `getAll()` / `close(name)` / `closeAll()`
  - 支持单例窗口（已存在则聚焦而非新建）
- [ ] 2.7 给主窗口加上**位置/大小持久化**（electron-store 临时用，Phase 2 再换 SQLite）
- [ ] 2.8 加单实例锁，启动第二份 electron-notebook 时聚焦已有窗口而非新开
- [ ] 2.9 实现 `USER_ROLE` 驱动的多产品形态：
  - `USER_ROLE=student pnpm dev` → 学生 UI（蓝色主题 + 标题"学生端"）
  - `USER_ROLE=teacher pnpm dev` → 教师 UI（红色主题 + 标题"教师端"）
- [ ] 2.10 实现 `ready-to-show` 优化：窗口创建后不立即显示，等内容 ready 才 show，消除"白屏闪烁"

### 产出

- [ ] 2.11 笔记 `src/phase-1/week-2/notes/01-browser-window-deep.md`
  - 必含：BrowserWindow 完整生命周期事件图（state machine 风格）
  - 必含：`webPreferences` 每个安全相关参数的说明
  - 必含：ready-to-show vs did-finish-load 差异 + 何时用哪个
- [ ] 2.12 笔记 `src/phase-1/week-2/notes/02-window-manager-pattern.md`
  - 必含：WindowManager 模式的 4 种实现（singleton / factory / pool / 工厂+map）
  - 必含：tutor `window-manager.ts` 的代码片段 + 你的解读
- [ ] 2.13 笔记 `src/phase-1/week-2/notes/03-multi-product-bootstrap.md`
  - 必含：环境变量 + 编译时常量 + 运行时配置 三种多产品策略
  - 必含：tutor 的 `USER_ROLE` 实现方案
- [ ] 2.14 小 Demo `src/phase-1/week-2/demo/window-manager/` —— 完整能跑 + 双产品启动 + README + GIF

⚠️ **PITFALL**：
1. **不要在 `app.on('ready')` 之前 new BrowserWindow**：会报 "Electron not ready"
2. **`webPreferences.preload` 必须是绝对路径**：用 `path.join(__dirname, 'preload.js')`
3. **单实例锁的回调时机**：`second-instance` 事件的 argv 在 Win 上包含完整路径 + 参数，在 Mac 上通常是空数组（Mac 走 `open-url`）
4. **窗口状态持久化要防"被屏幕外"**：上次最大化在 4K 显示器，这次只有 1080p，要做边界校正

---

## Week 3: IPC 完整模型 + Preload 桥 + contextBridge 安全

> **依赖**：Week 2 完成
> **目标**：能设计一个**安全的** preload 桥架构，理解 IPC 三种 pattern 适用场景，能讲清楚 contextBridge 设计哲学，能识别 5 种常见 IPC 安全反模式。
> **tutor 锚点**：`src/app/preload/preload.service.ts`、`src/app/preload/preload.interface.ts`、`platforms/electron/app/globalListener/`

### 学习

- [ ] 3.1 精读 spec `specs/ipc-preload/spec.md`，把所有示例敲一遍
- [ ] 3.2 精读 [IPC 官方教程](https://www.electronjs.org/docs/latest/tutorial/ipc)
- [ ] 3.3 精读 [Context Isolation](https://www.electronjs.org/docs/latest/tutorial/context-isolation)
- [ ] 3.4 精读 [Process Sandboxing](https://www.electronjs.org/docs/latest/tutorial/sandbox)
- [ ] 3.5 精读 [Electron Security Tutorial](https://www.electronjs.org/docs/latest/tutorial/security)（**重要 ⭐⭐⭐**）
- [ ] 3.6 阅读 `tutor-electron-student/src/app/preload/preload.service.ts`，理解它的"服务化 preload"设计
- [ ] 3.7 阅读 `tutor-electron-student/src/app/preload/preload.interface.ts`，理解它的接口契约
- [ ] 3.8 阅读 `tutor-electron-student/platforms/electron/app/globalListener/` 下的文件，理解主进程如何注册 IPC handler

### 练习

- [ ] 3.9 实现 3 种 IPC pattern 各一个 demo：
  - `ipcRenderer.send` + `ipcMain.on` 单向（适合 fire-and-forget）
  - `ipcRenderer.invoke` + `ipcMain.handle` Promise（适合请求响应）
  - `webContents.send` + `ipcRenderer.on` 主动推送（适合主进程主动通知）
- [ ] 3.10 设计一个 `window.api` 接口（preload 暴露），完整 4 个方法：
  - `api.notes.list(): Promise<Note[]>`
  - `api.notes.create(input: CreateNoteInput): Promise<Note>`
  - `api.notes.update(id: string, input: UpdateNoteInput): Promise<void>`
  - `api.notes.delete(id: string): Promise<void>`
  - **要求**：参数在 preload 层做类型 + 范围校验后再 invoke 主进程，主进程 handler 再做一次校验
- [ ] 3.11 **安全实验**（写到笔记里）：
  - 反例 A：`contextBridge.exposeInMainWorld('ipc', ipcRenderer)` 的攻击场景
  - 反例 B：`contextBridge.exposeInMainWorld('readFile', fs.readFile)` 的攻击场景
  - 反例 C：开 `nodeIntegration: true` + 加载第三方网页的攻击场景
- [ ] 3.12 实现跨窗口通信：主窗发"通知"，所有打开的工具窗都收到（通过主进程广播）
- [ ] 3.13 探索 MessagePort：用 `webContents.postMessage` 在主+渲染建立一个高性能双向通道，对比 invoke/handle 的性能

### 产出

- [ ] 3.14 笔记 `src/phase-1/week-3/notes/01-ipc-three-patterns.md`
  - 必含：3 种 pattern 的对比表 + 适用场景 + 代码示例
  - 必含：IPC 序列化限制（不能传函数 / DOM / Buffer 大对象）
  - 必含：tutor `globalListener/` 中 handler 注册模式的解读
- [ ] 3.15 笔记 `src/phase-1/week-3/notes/02-preload-context-bridge.md`
  - 必含：preload 在 Electron 安全模型中的角色（**渲染进程能看 Node 能力的唯一通道**）
  - 必含：`contextIsolation: true` 的实现原理（V8 Context 隔离）
  - 必含：tutor `preload.service.ts` 的服务化设计 + 你的对比代码
- [ ] 3.16 笔记 `src/phase-1/week-3/notes/03-electron-security-checklist.md`
  - 必含：Electron 官方 17 条 Security Checklist + 你的中文解读
  - 必含：5 种常见 IPC 反模式的具体攻击代码 + 修复方案
- [ ] 3.17 小 Demo `src/phase-1/week-3/demo/secure-ipc-bridge/` —— 完整能跑的安全 IPC 桥 + README + 攻击场景重现说明

⚠️ **PITFALL**：
1. **`contextBridge.exposeInMainWorld` 暴露的对象必须是 Plain Object**：不能直接传 class instance（会被冻结成普通对象）
2. **preload 中 `require('fs')` 可以，但暴露到 renderer 必须包装**：直接暴露原始 `fs.readFile` 等于把 Node 文件系统暴露给任意 XSS
3. **`ipcRenderer.on` 必须配对 `ipcRenderer.removeListener`**：组件卸载时不清理会导致内存泄漏
4. **不要用 `webContents.executeJavaScript(userInput)`**：相当于在你的应用里跑 eval(用户输入)，等同 XSS
5. **IPC channel 命名规范**：建议 `<domain>:<action>` 如 `notes:list` `notes:create`，避免 channel 散落
6. **sandbox: true 会限制 preload 能用的 Node 模块**：只能用 `electron / events / timers / url`，不能 `require('fs')`。如需 fs 要走主进程 IPC

---

## Week 4: 🎯 Milestone Project — Markdown 笔记本（tutor 骨架 v0）

> 详细定义见 `milestone.md`。本周仅列高层任务清单，每项里程碑的具体验收标准在 `milestone.md`。
>
> 📎 本 Milestone 同时是最终 `tutor-electron-student-pro v1.0` 的**骨架 v0**，Phase 2-6 会在它上面叠加功能。所以**目录结构和命名要预先对齐 tutor 习惯**。

### 项目推进

- [ ] M.1 项目初始化（独立 git repo）：
  - 仓库结构对齐 tutor：`platforms/electron/` + `platforms/common/` + `src/` 三大目录
  - 工程化：electron-vite + React 19 + TypeScript 严格模式 + ESLint + Prettier
  - 三套 tsconfig：`platforms/electron/tsconfig.json`（主 + preload）/ `tsconfig.shared.json`（共享）/ `tsconfig.app.json`（渲染）
  - 复用 Week 1-3 写的 WindowManager + IPC 桥代码
- [ ] M.2 主进程：完整 `main.ts`（参考 tutor 但精简），含：
  - 命令行参数解析
  - 单实例锁
  - `app.whenReady()` 后启动 Application
  - 协议占位（`app.setAsDefaultProtocolClient('notebook')`，但完整唤起留到 Phase 2）
  - 崩溃捕获兜底（写本地文件，Phase 5 接 Sentry）
- [ ] M.3 主进程：实现 `Application` 类（参考 tutor `app/application.ts`），含：
  - 模块化初始化（init / log / persistent 三个模块占位）
  - WindowManager 管理主窗 + 编辑窗
  - 应用生命周期钩子
- [ ] M.4 渲染进程：React 19 + UnoCSS 或 Tailwind CSS + react-router 实现笔记 UI：
  - 主窗：笔记列表 + 新建按钮 + 删除按钮 + 搜索框
  - 编辑窗（独立 BrowserWindow）：Markdown 编辑器（`@uiw/react-md-editor` 或 `react-markdown`）+ 自动保存
  - 状态管理：React useState / useReducer（暂不引入 Zustand，留到 Phase 3）
- [ ] M.5 Preload 桥：`window.notebook.api`，含：
  - `api.notes.list()` / `create()` / `update(id, input)` / `delete(id)` / `get(id)`
  - `api.window.openEditor(noteId)` 打开编辑窗
  - `api.window.closeEditor()` 关闭当前编辑窗
- [ ] M.6 数据持久化：电子表暂用 JSON 文件（`app.getPath('userData')/notes.json`），Phase 2 再迁 SQLite
- [ ] M.7 多产品形态：
  - `USER_ROLE=student` → 学生端：能看自己的笔记
  - `USER_ROLE=teacher` → 教师端：能看所有"学生"的笔记（mock 多个虚拟学生）
- [ ] M.8 跨窗口同步：在主窗删除笔记时，正在打开该笔记的编辑窗自动关闭并提示
- [ ] M.9 macOS 安装包（用 electron-builder 简单配置，不签名 ad-hoc 即可）

### 求职资产产出

- [ ] M.10 README 完整（独立 repo）：
  - 项目截图（学生端 + 教师端 各 1 张）
  - 架构图（Mermaid / Excalidraw）：主进程 + WindowManager + IPC 桥 + 渲染层
  - 技术栈说明
  - 本地启动步骤
  - **对齐 tutor 哪些功能切片的说明**（写一段：本项目复刻了 tutor 的 X / Y / Z 模块）
  - GitHub Release 安装包下载链接（macOS DMG）
- [ ] M.11 撰写 1 篇技术博客（**任选其一**）：
  - 「前端转 Electron：第一周踩坑实录」
  - 「为什么 Electron 设计了 contextBridge：从一个反面教材说起」
  - 「复刻企业级 Electron 应用：第一个月的架构决策」

---

## 月度验收（Acceptance）

- [ ] **V.1** Week 1-3 所有 task 全部 `[x]`，笔记产出齐全（含 tutor 源码对照）
- [ ] **V.2** Milestone 达到 `milestone.md` 所有验收标准
- [ ] **V.3** GitHub repo 公开，README 含截图 + macOS 安装包链接 + 架构图
- [ ] **V.4** 至少 1 篇技术博客发布（掘金 / 知乎 / 个人博客 / GitHub Gist 均可）
- [ ] **V.5** 月度复盘 `src/phase-1/retrospective.md`：
  - 实际花费时间 vs 预计 60-80 小时的差距
  - Top 3 收获（理解最深的）
  - Top 3 卡点（理解最浅的，需 Phase 2 补回）
  - 对 Phase 2 的预热准备建议
- [ ] **V.6** **关键自检**：能在 5 分钟内白板讲清楚 `tutor-electron-student/platforms/electron/main.ts` 第 22-50 行的设计思路，特别是：
  - 为什么 `addQuitEventListener` 必须最先调用
  - 为什么 `setAsDefaultProtocolClient` 要判断 `app.isPackaged`
  - `commandLine.appendSwitch` 各项的作用
  - `before-quit` 的两阶段退出（`event.preventDefault()` + `quitApp()`）设计动机

---

## 给下一周（Week 2）的预热

完成 Week 1 后，开 Week 2 前 1 小时浏览以下文件（不需要写代码）：
- `tutor-electron-student/platforms/electron/app/window/window-manager.ts`
- `tutor-electron-student/platforms/electron/app/window/window-name.ts`
- `tutor-electron-student/platforms/electron/app/window/main-window/`（看目录结构即可）

记录 3 个"我看不懂、想问"的问题，Week 2 学习时主动解答。
