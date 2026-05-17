# Milestone: Markdown 笔记本（tutor 骨架 v0）

## 目标

证明你已具备「**Electron 多进程架构 + 安全 IPC 桥 + 多产品启动 + 多窗口管理**」的最小闭环能力。

**一句话定位**：用 electron-vite + React 19 + TypeScript 实现一个**多产品形态**的 Markdown 笔记本桌面应用，**架构 1:1 对齐 `tutor-electron-student` 的目录与多产品启动模式**，作为最终 `tutor-electron-student-pro v1.0` 的**骨架 v0**。

> 🎯 **核心约束**：这个项目不是一次性 Demo，它是 Phase 2-6 持续叠加功能的**长期基线**。所以：
> - **目录结构 100% 对齐 tutor**（`platforms/electron/` + `platforms/common/` + `src/`）
> - **命名风格对齐 tutor**（如 `window-manager.ts` 而非 `WindowManager.ts`）
> - **代码风格对齐 tutor**（ESLint 规则尽量贴近，便于 Phase 6 复刻时无缝衔接）

---

## 对齐 tutor-electron-student 的功能切片

| tutor 功能 | tutor 路径 | 本 Milestone 如何对齐 |
|---|---|---|
| 主进程入口 | `platforms/electron/main.ts` | 1:1 复刻骨架（命令行参数、单实例、protocol 占位、生命周期） |
| 应用类 | `platforms/electron/app/application.ts` | 1:1 复刻类设计（模块化 init / activate / clear） |
| WindowManager | `platforms/electron/app/window/window-manager.ts` | 1:1 复刻中心化窗口管理 |
| 主窗口 | `platforms/electron/app/window/main-window/` | 复刻目录结构（先只实现 main-window，editor 作为新增） |
| Preload 桥 | `src/app/preload/preload.service.ts` | 复刻服务化设计 + 接口契约（`preload.interface.ts`）|
| 多产品启动 | `package.json` 的 `serve:student/mentor/admin` | 复刻 `USER_ROLE` 环境变量驱动模式 |
| 三套 tsconfig | `tsconfig.json` / `tsconfig.shared.json` / `tsconfig.app.json` / `platforms/electron/tsconfig.json` | 1:1 复刻拆分（用 electron-vite 简化但保留拆分逻辑） |

---

## 范围边界

### ✅ 做

- **多进程架构**：main / preload / renderer 严格分离
- **多窗口**：主窗（列表）+ 编辑窗（独立 BrowserWindow，按需创建）
- **WindowManager 模式**：中心化窗口管理
- **单实例锁**：第二份启动聚焦已有
- **安全 IPC 桥**：`window.notebook.api` 完整 6 个方法 + preload 参数校验
- **多产品形态**：`USER_ROLE=student / teacher` 启动不同 UI
- **窗口状态持久化**：位置 + 大小 + 最大化（用 electron-store，Phase 2 迁 SQLite）
- **笔记 CRUD**：列表 / 新建 / 编辑 / 删除 / 搜索
- **跨窗口同步**：主窗删除时编辑窗自动关闭
- **Markdown 编辑 + 预览**（用 `@uiw/react-md-editor`）
- **基础 UI**：简洁现代风格（Tailwind 或 UnoCSS）
- **macOS 安装包**（不签名，ad-hoc）

### ❌ 不做（明确排除）

- ❌ 系统托盘 / 全局快捷键（→ Phase 2）
- ❌ 完整协议唤起（→ Phase 2，本 Phase 只占位 `setAsDefaultProtocolClient`）
- ❌ SQLite 持久化（→ Phase 2，本 Phase 用 JSON）
- ❌ Zustand 跨窗口状态同步（→ Phase 3，本 Phase 用 IPC 广播）
- ❌ 自动更新 / 热更新（→ Phase 5）
- ❌ 代码签名 / 公证（→ Phase 5）
- ❌ Windows 安装包（→ Phase 5 接 CI/CD 时再加）
- ❌ E2E 测试 / 性能基准（→ Phase 4-5）
- ❌ 国际化（除非有富余时间）

---

## 验收标准

### 功能性

- [ ] **F.1** 启动后看到主窗，显示笔记列表（初次启动展示 1 条"欢迎"示例笔记）
- [ ] **F.2** 点击"新建"创建新笔记，自动打开**独立编辑窗**
- [ ] **F.3** 编辑窗内输入 Markdown，**自动保存**（500ms 防抖），主窗列表同步更新标题
- [ ] **F.4** 主窗"删除"按钮删除笔记，**如果该笔记的编辑窗正在打开，自动关闭并提示"笔记已被删除"**
- [ ] **F.5** 关闭主窗后再启动，**窗口位置、大小、最大化状态被还原**
- [ ] **F.6** 启动第二份 electron-notebook，**已有窗口被聚焦**（而非新开实例）
- [ ] **F.7** `USER_ROLE=student pnpm dev`：显示"📘 学生端"标题 + 蓝色主题，只能看自己的笔记
- [ ] **F.8** `USER_ROLE=teacher pnpm dev`：显示"📕 教师端"标题 + 红色主题，能看到 3 个 mock 学生的笔记（用文件夹分组）
- [ ] **F.9** 主窗搜索框：输入关键词过滤笔记标题

### 安全性

- [ ] **S.1** `contextIsolation: true` + `nodeIntegration: false` + `sandbox: true` 三件套全开
- [ ] **S.2** Preload 暴露的所有 API 都做了**参数类型校验 + 范围校验**（如 noteId 必须是 UUID 格式）
- [ ] **S.3** 主进程 IPC handler 做了**第二次参数校验**（防御性编程：不信任 preload）
- [ ] **S.4** 文件路径相关 IPC 做了**路径穿越校验**（防 `../../etc/passwd`）
- [ ] **S.5** 不存在任何 `contextBridge.exposeInMainWorld('ipc', ipcRenderer)` 类反模式

### 工程性

- [ ] **E.1** 仓库目录结构对齐 tutor：`platforms/electron/` + `platforms/common/` + `src/`
- [ ] **E.2** 三套 tsconfig 拆分（main + preload + renderer），各自类型隔离
- [ ] **E.3** ESLint + Prettier 配置完整，所有代码通过 lint
- [ ] **E.4** `git clone` 后 5 分钟内能本地跑起来（README 有完整步骤）
- [ ] **E.5** `pnpm build` 能打出 macOS DMG
- [ ] **E.6** README 包含：项目截图（≥ 2 张，学生 + 教师）+ 架构图 + 技术栈 + 启动步骤 + 安装包下载链接 + **对齐 tutor 的功能切片说明**

### 演示性

- [ ] **D.1** 录一段 30-60 秒 GIF 放进 README 顶部
- [ ] **D.2** 能在 5 分钟内白板讲清楚：
  - 主 / 预加载 / 渲染三个进程各自的职责
  - WindowManager 如何避免窗口管理混乱
  - 为什么 preload 不能直接暴露 ipcRenderer

---

## 技术栈锁定

> ⚠️ **不允许中途换栈**。Phase 1 重点是把已知栈走完闭环，不是探索新栈。

### 基础

| 组件 | 选型 | 版本 | 备注 |
|---|---|---|---|
| Electron | electron | **34.x** | 当前最新稳定版（避开 35 beta）|
| 脚手架 | electron-vite | latest | 主+预+渲三套配置开箱即用 |
| 前端框架 | React | **19.x** | 锁定 |
| 构建工具 | Vite | **6.x** | electron-vite 自带 |
| 语言 | TypeScript | **5.x** | 严格模式 |
| 包管理 | pnpm | **10.x** | 对齐 tutor |

### 渲染层

| 组件 | 选型 | 备注 |
|---|---|---|
| 样式 | Tailwind CSS 4 或 UnoCSS | 二选一，**首选 UnoCSS**（性能 + 对齐 tutor）|
| Markdown 编辑器 | `@uiw/react-md-editor` | 内置预览 + 工具栏 |
| 状态管理 | React useState / useReducer | 不引入 Zustand（留到 Phase 3）|
| 路由 | 不引入（窗口即页面）| - |
| 图标 | lucide-react | 现代 SVG 图标 |

### 主进程

| 组件 | 选型 | 备注 |
|---|---|---|
| 配置存储 | `electron-store` | 窗口状态用 |
| 笔记数据 | 自实现 JSON 文件 | Phase 2 迁 SQLite |
| 日志 | `console.log` | Phase 5 接 electron-log |
| ID 生成 | `crypto.randomUUID()` | Node 内置 |

### 打包

| 组件 | 选型 | 备注 |
|---|---|---|
| 打包工具 | `electron-builder` | 标准选择 |
| 签名 | ad-hoc（不签名）| Phase 5 学习正式签名 |
| 平台 | macOS（DMG）| Windows 留到 Phase 5 |

---

## 迭代计划

> Week 4 共 ~ 20 小时，按下面节奏分配。

| Day | 任务 | 预计耗时 |
|---|---|---|
| **D1 (周一)** | 项目初始化 + 目录结构对齐 tutor + 三套 tsconfig + lint 配置 | 3h |
| **D2 (周二)** | 主进程：`main.ts` + `Application` 类 + WindowManager（搬迁 Week 2 代码）| 4h |
| **D3 (周三)** | 主窗 UI：列表 + 新建 + 删除 + 搜索（React + UnoCSS）| 4h |
| **D4 (周四)** | 编辑窗 UI：Markdown 编辑器 + 自动保存 + 跨窗口同步 | 3h |
| **D5 (周五)** | Preload 桥：`window.notebook.api` 完整方法 + 参数校验 | 2h |
| **D6 (周六)** | 多产品形态（USER_ROLE）+ 窗口状态持久化 + electron-builder 打包 | 2h |
| **D7 (周日)** | README + 架构图 + 截图 + GIF + 博客 | 2h |

> 总计 **20h**，有 ~ 4h buffer 应对意外。

---

## 仓库结构（建议，对齐 tutor）

```
electron-notebook/                       # 独立 git repo
├── package.json                         # scripts 对齐 tutor 命名风格（serve / serve:student / serve:teacher / build / build:student:mac）
├── electron.vite.config.ts              # electron-vite 总配置
├── tsconfig.json                        # 根 tsconfig（extends + references）
├── tsconfig.shared.json                 # 共享类型
├── tsconfig.app.json                    # 渲染进程
├── README.md
├── platforms/
│   ├── electron/                        # 主进程代码（对齐 tutor）
│   │   ├── tsconfig.json
│   │   ├── main.ts                      # 入口
│   │   ├── init.ts                      # 初始化（暂时简单）
│   │   ├── environments/
│   │   │   └── environment.ts           # 产品/环境配置
│   │   └── app/
│   │       ├── application.ts           # 应用类
│   │       ├── window/                  # 窗口管理（对齐 tutor）
│   │       │   ├── window-manager.ts
│   │       │   ├── window-name.ts       # 窗口枚举
│   │       │   ├── main-window/
│   │       │   │   └── main-window.ts
│   │       │   └── editor-window/       # 新增（tutor 没有，但目录风格对齐）
│   │       │       └── editor-window.ts
│   │       └── global-listener/         # IPC handler 集中地
│   │           ├── notes.listener.ts
│   │           └── window.listener.ts
│   └── common/                          # 主+渲共享代码（对齐 tutor）
│       ├── product.service.ts           # USER_ROLE 解析
│       ├── persistent/
│       │   └── electron-store-ext.ts    # electron-store 扩展
│       └── note.types.ts                # 笔记类型定义
├── src/                                 # 渲染进程代码（对齐 tutor）
│   ├── main.tsx                         # React 入口
│   ├── index.html
│   ├── preload/                         # preload 代码（对齐 tutor）
│   │   ├── preload.ts                   # preload 主文件
│   │   ├── preload.interface.ts         # 接口契约
│   │   └── preload.service.ts           # 服务化封装
│   ├── app/
│   │   ├── App.tsx
│   │   ├── pages/
│   │   │   ├── notes-list/
│   │   │   └── note-editor/
│   │   ├── components/
│   │   └── hooks/
│   └── styles/
│       └── global.css
└── build/                               # electron-builder 配置
    └── icon.icns
```

---

## 求职资产标签

**简历位置**：项目栏 ① 号位（Phase 2-6 的 Milestone 上线后逐步往后挪 → 最终 Phase 6 的 tutor-pro 顶到 ① 号位）

**简历写法模板**：

> **Markdown 笔记本桌面应用**（2026.05 - 2026.06，个人项目）
> - **技术栈**：Electron 34 · electron-vite · React 19 · TypeScript · UnoCSS · electron-store
> - **核心实现**：
>   - 基于 contextIsolation + sandbox 的安全 IPC 桥设计，preload + main 双层参数校验
>   - WindowManager 中心化窗口管理模式，主窗 + 编辑窗 + 跨窗口状态同步
>   - 单实例锁 + USER_ROLE 环境变量驱动的多产品形态启动（学生 / 教师）
>   - 三套 TypeScript 配置（main / shared / renderer）严格类型隔离
> - **工程实践**：仓库目录结构对齐企业级 `tutor-electron-student` 项目，为后续完整复刻打底
> - **链接**：GitHub · 安装包 · 博客复盘

**面试可讲深度**：

1. **Electron 多进程模型 vs 浏览器多进程模型**：渲染进程之间 Electron 默认不隔离 cookie / cache，安全模型更需主动设计
2. **contextBridge 设计哲学**：V8 Context Isolation 隔离了 main world 和 isolated world，preload 必须用 contextBridge 才能跨 world 暴露 API
3. **IPC 三种 pattern 选型**：`send`（fire-and-forget 日志）/ `invoke`（请求响应数据）/ `webContents.send`（主动推送通知）
4. **单实例锁的跨平台陷阱**：macOS 通常走 `open-url`，Windows 走 `second-instance + argv`，必须双重处理
5. **WindowManager 模式 vs 散落式窗口管理**：中心化管理避免"找不到窗口引用" / "窗口意外被 GC" / "跨窗口通信混乱"

**对 Phase 6 整合的贡献**：

- 本 Milestone 是 `tutor-electron-student-pro v1.0` 的**骨架 v0**
- Phase 2 在它上面加 Tray / 协议唤起 / SQLite
- Phase 3 加多窗口扩展 / Webview
- Phase 4 加多媒体能力
- Phase 5 加自动更新 / 监控 / CI/CD
- Phase 6 加业务模块（登录 / 课程 / 直播教室）
