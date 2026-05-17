# 6 个月周计划路线图

> 按「每周学什么 + 做什么 + 看什么资源 + 对齐 tutor 哪个模块」细化到周粒度。每周约 15-20 小时投入。
>
> **使用原则**：每周必须有产出，"学会"的唯一标准是"做出来"。所有项目代码放 GitHub，这是简历最硬的资产。
>
> **复刻锚点**：每周都标注 `📎 tutor 锚点` — 对应 `/Users/leo/codeSpace/work/tutor-electron-student/` 中的相关源码路径，**学习时务必边看 tutor 源码边练习**。

---

## 📅 月 1（Week 1-4）：Electron 基础架构 & 多进程模型

> **本月目标**：理解 Electron 多进程模型，能从零搭建一个**双进程通信安全**的桌面应用，并产出 tutor 复刻的骨架 v0。
>
> 📎 tutor 锚点（本月通读这些文件）：
> - `platforms/electron/main.ts`（主进程入口）
> - `platforms/electron/app/application.ts`（应用类）
> - `platforms/electron/init.ts`（初始化）
> - `src/app/preload/preload.service.ts`（preload 桥）

### Week 1：Electron 工程脚手架 + 多进程心智模型

**学什么**
- Electron 是什么、为什么用它（vs Tauri / Wails / NW.js）
- 多进程模型：Main / Renderer / Preload / Utility / GPU
- Chromium 渲染原理 + V8 主线程
- electron-vite 工程化（推荐）vs electron-forge vs 自研 esbuild（tutor 路线）
- TypeScript 多 tsconfig 配置（主 / preload / shared / renderer）

**做什么**
- 用 **electron-vite** 起一个项目（React 19 + TS + Vite 6）
- 跑通主进程 + 渲染进程 + preload 的 Hello World
- 调通主进程 + 渲染进程的 DevTools 调试
- 阅读 tutor 的 `platforms/electron/main.ts` 第 22-50 行，理解它启动时做了什么

**资源**
- [Electron 官方 Quick Start](https://www.electronjs.org/docs/latest/tutorial/quick-start)
- [electron-vite 官方文档](https://electron-vite.org/)
- [Electron Process Model](https://www.electronjs.org/docs/latest/tutorial/process-model)

📎 tutor 锚点：
- `platforms/electron/main.ts`：主进程入口（教科书级）
- `platforms/electron/tsconfig.json` vs `tsconfig.shared.json` vs `tsconfig.app.json`：3 套 tsconfig 怎么拆

---

### Week 2：BrowserWindow 全生命周期 + 多产品形态

**学什么**
- BrowserWindow 创建参数全集（`webPreferences` 重点）
- 生命周期事件：`ready-to-show` vs `did-finish-load` vs `did-stop-loading`
- 窗口状态持久化（位置 / 大小 / 最大化）
- 多窗口管理模式（WindowManager 中心化）
- 单实例锁 + `second-instance` 事件 + 命令行参数处理
- 多产品启动：用环境变量切换不同入口（对齐 tutor 的 `USER_ROLE`）

**做什么**
- 实现 WindowManager 类（创建 / 单例 / 销毁 / 跨窗口通信）
- 添加单实例锁，启动第二份时聚焦已有窗口
- 实现 `USER_ROLE=student/teacher` 切换不同 UI
- 持久化窗口位置大小，下次启动还原

**资源**
- [BrowserWindow API](https://www.electronjs.org/docs/latest/api/browser-window)
- [app.requestSingleInstanceLock](https://www.electronjs.org/docs/latest/api/app#apprequestsingleinstancelock)

📎 tutor 锚点：
- `platforms/electron/app/window/window-manager.ts`：WindowManager 模式
- `platforms/electron/app/window/main-window/`：主窗口
- `platforms/electron/main.ts` 第 138-159 行：`second-instance` 处理
- `package.json` 的 `serve:student/mentor/admin/collie/husky`：多产品启动脚本

---

### Week 3：IPC 完整模型 + Preload 桥 + contextBridge 安全

**学什么**
- IPC 三种 pattern：`send`（单向）/ `invoke + handle`（Promise）/ `webContents.send`（主动推送）
- `MessagePort` 高性能双向通道（新场景）
- Preload 是什么、为什么必须有
- `contextBridge.exposeInMainWorld` 暴露 API 的正确姿势
- 反模式：暴露万能 `ipcRenderer` / 暴露原始 `fs`
- `contextIsolation: true` + `nodeIntegration: false` + `sandbox: true` 三件套
- 跨窗口通信（主进程中转）

**做什么**
- 实现一个完整的 IPC 桥：preload 暴露 `window.api.openFile()` / `readFile()` / `saveFile()`
- 实测 contextIsolation 关闭的攻击场景（理解为什么必须开）
- 设计一个 IPC channel 命名规范（按业务分组）
- 实现跨窗口广播（主窗发消息给所有打开的工具窗）

**资源**
- [IPC 官方教程](https://www.electronjs.org/docs/latest/tutorial/ipc)
- [contextBridge API](https://www.electronjs.org/docs/latest/api/context-bridge)
- [Process Sandboxing](https://www.electronjs.org/docs/latest/tutorial/sandbox)
- 必读：[Electron Security Tutorial](https://www.electronjs.org/docs/latest/tutorial/security)

📎 tutor 锚点：
- `src/app/preload/preload.service.ts`：preload 服务化设计
- `src/app/preload/preload.interface.ts`：preload 暴露接口契约
- `platforms/electron/app/globalListener/`：主进程全局 IPC handler

---

### Week 4：🎯 Milestone — Markdown 笔记本桌面应用（tutor 骨架 v0）

**目标**：完成一个**多窗口 + 文件持久化 + 多产品形态启动**的 Markdown 笔记本应用，同时它是 tutor-electron-student-pro 的**骨架 v0**（Phase 2-6 会在它上面加功能）。

详细规格见 `openspec/changes/add-phase-1-electron-foundation/milestone.md`。

**核心功能**
- 多窗口（主窗 + 笔记编辑窗）
- 单实例锁
- IPC 完整：新建 / 打开 / 保存 / 删除笔记
- Preload 安全暴露 `window.notebook.api`
- `USER_ROLE=student / teacher` 启动不同 UI（teacher 版本能看到学生的笔记列表）
- 窗口状态持久化
- 笔记存到 `app.getPath('userData')` 下

**资源**
- [react-markdown](https://github.com/remarkjs/react-markdown)
- [@uiw/react-md-editor](https://github.com/uiwjs/react-md-editor)

---

## 📅 月 2（Week 5-8）：系统集成 & 数据持久化 & 后门配置

> **本月目标**：让你的应用"长在操作系统里"——托盘常驻、协议唤起、本地数据库。同时实现 tutor 的"后门配置中心"模式。
>
> 📎 tutor 锚点：
> - `platforms/common/persistent/`（持久化）
> - `platforms/common/backdoor/`（后门配置）
> - `platforms/electron/init.ts`（初始化）
> - 协议唤起：`main.ts` 中 `setAsDefaultProtocolClient` / `open-url`

### Week 5：系统集成（Tray + Menu + globalShortcut + Notification + 协议）

**学什么**
- Tray：图标 + 上下文菜单 + 闪烁 / 数字角标
- Menu：应用菜单（macOS 全局）/ 上下文菜单 / Dock 菜单
- globalShortcut：全局热键（冲突检测）
- Notification：跨平台桌面通知（含点击回调）
- 自定义协议唤起：`myapp://open?id=xxx`
- macOS `open-url` vs Windows `second-instance + argv` 双重处理
- 文件关联（双击 .md 启动）
- 剪贴板高级（图片 / HTML / 文件）

**做什么**
- 给上周笔记应用加：托盘常驻 + 全局快捷键 `Cmd+Shift+N` 新建笔记
- 实现 `notebook://open?id=xxx` 协议唤起，从浏览器点击打开特定笔记
- 实现文件关联：双击 .md 文件用你的笔记应用打开

**资源**
- [Tray API](https://www.electronjs.org/docs/latest/api/tray)
- [globalShortcut API](https://www.electronjs.org/docs/latest/api/global-shortcut)
- [Notifications](https://www.electronjs.org/docs/latest/tutorial/notifications)
- [Custom Protocol](https://www.electronjs.org/docs/latest/api/protocol)

📎 tutor 锚点：
- `platforms/electron/main.ts` 第 33-50 行：协议注册
- `platforms/electron/main.ts` 第 161-175 行：`open-url`
- `platforms/electron/app/globalListener/`：全局监听器

---

### Week 6：数据持久化（electron-store + better-sqlite3 + Drizzle ORM）

**学什么**
- `electron-store`：JSON KV 存储、加密、schema 校验、迁移
- 用户数据目录约定 `app.getPath('userData')`
- 嵌入式 SQLite：**better-sqlite3**（同步 API + 极致性能）
- Drizzle ORM：TS-first、类型推导、迁移工具
- 渲染进程为什么**不能直接用** SQLite（必须主进程或 Utility Process）
- IPC 数据库代理层设计

**做什么**
- 把笔记应用的笔记列表从 JSON 文件迁移到 SQLite
- 用 Drizzle 定义 schema：`notes(id, title, content, tags, created_at, updated_at)`
- 实现数据库迁移机制
- 主进程包装数据库 CRUD，渲染进程通过 IPC 调用

**资源**
- [electron-store](https://github.com/sindresorhus/electron-store)
- [better-sqlite3](https://github.com/WiseLibs/better-sqlite3)
- [Drizzle ORM](https://orm.drizzle.team/)

📎 tutor 锚点：
- `platforms/common/persistent/electronStoreExt.ts`：electron-store 扩展
- `platforms/common/persistent/persistentStoreKey.ts`：key 集中管理（防字符串散落）

---

### Week 7：后门配置系统（hjson + 环境变量 + 多环境）

**学什么**
- 什么是"后门配置"：开发期 / 测试期 / QA 期通过文件覆盖运行时配置的能力
- hjson 是什么、相对 JSON 的优势（带注释 + 宽容语法）
- 桌面文件读取 + 环境覆盖优先级（CLI > env > 后门文件 > 默认值）
- 多环境（dev / staging / prod）切换
- 后门 UI 入口（开发者菜单）

**做什么**
- 实现读取 `~/Desktop/notebook.hjson` 作为运行时配置覆盖
- 配置项：API_BASE_URL / FEATURE_FLAGS / LOG_LEVEL
- 在应用内做一个"后门入口"（连续点击 logo 5 次弹出）查看 / 编辑当前配置
- 实现配置热加载（不重启应用即生效）

**资源**
- [hjson](https://hjson.github.io/)
- 阅读 tutor 的后门设计

📎 tutor 锚点：
- `platforms/common/backdoor/`：完整后门系统
- `script/tutor-electron-student.hjson`：后门配置示例
- `package.json` 的 `pnpm serve` 描述："会优先读取桌面上的后门配置文件"

---

### Week 8：🎯 Milestone — GTD 任务管理器

**目标**：构建一个**托盘常驻 + SQLite 持久化 + 协议唤起 + 后门切换**的 GTD（Getting Things Done）任务管理器。

详细规格在 Phase 2 的 milestone.md（Phase 2 启动后会生成）。

**核心功能**
- 托盘常驻（点击展开 / 右键退出）
- 全局快捷键 `Cmd+Shift+T` 快速添加任务
- SQLite 持久化任务 + 标签 + 优先级
- 协议唤起 `gtd://add?title=xxx&due=tomorrow`
- 后门切换 API 地址（mock / staging / prod）
- 桌面通知提醒到期任务
- macOS + Windows 安装包

**对齐 tutor 的功能切片**
- 协议唤起 = tutor 的 `notebook://` 唤起登录跳转
- SQLite + IPC 代理 = tutor 的本地缓存机制
- 后门配置 = tutor 的 `tutor-electron-student.hjson`
- 托盘常驻 = tutor 的常驻进程能力

---

## 📅 月 3（Week 9-12）：现代化 UI & 多窗口架构 & WebView

> **本月目标**：建立可扩展的多窗口架构 + 现代化 UI 体验 + 嵌入第三方网页能力，对齐 tutor 的窗口/Webview 体系。
>
> 📎 tutor 锚点：
> - `platforms/electron/app/window/*`（5 套窗口）
> - `src/app/webview/`（Webview 模块）
> - `src/app/tutor-webview/`（自研 Webview 容器）

### Week 9：electron-vite 高级配置 + React 19 工程化

**学什么**
- electron-vite 的 main / preload / renderer 三套配置精细化
- 别名 / 资源处理 / 多入口
- HMR 在 preload 和 main 的边界
- React 19 新特性（Server Components 不适用、Actions / useOptimistic 适用）
- 测试 Vite 6 的关键变化

**做什么**
- 重构上月项目到完整 electron-vite 工程
- 实现主进程的"热重启"（修改主进程代码后自动重启 electron）
- 跑通 React 19 + TypeScript 严格模式

**资源**
- [electron-vite 完整文档](https://electron-vite.org/)
- [Vite 6 升级指南](https://vite.dev/guide/migration)
- [React 19 Blog](https://react.dev/blog/2024/12/05/react-19)

---

### Week 10：状态管理 + UnoCSS + 主题 + 路由

**学什么**
- Zustand 状态管理（推荐）
- 跨窗口状态同步策略：
  - 方案 A：单一 source of truth 在主进程，渲染进程订阅
  - 方案 B：electron-store 作为共享存储，多窗口监听
  - 方案 C：MessagePort 直连
- UnoCSS（性能 + DX）/ Tailwind CSS（生态）二选一
- 跟随系统主题（`nativeTheme`）
- React Router 7 / TanStack Router

**做什么**
- 把笔记应用的状态从 useState 迁移到 Zustand
- 实现主窗 + 笔记编辑窗的状态同步（修改一个，另一个自动更新）
- 应用主题切换（light / dark / system）

**资源**
- [Zustand](https://zustand-demo.pmnd.rs/)
- [UnoCSS](https://unocss.dev/)
- [nativeTheme API](https://www.electronjs.org/docs/latest/api/native-theme)

📎 tutor 锚点：
- `src/app/react/components/`：React 组件库（看 tutor 怎么做 React 集成）
- `unocss.config.mts`：UnoCSS 配置

---

### Week 11：多窗口架构 + BrowserView / WebContentsView / WebView 嵌入

**学什么**
- 完整多窗口架构设计（tutor 模式）：
  - main-window（业务主体）
  - signin-window（登录独立窗）
  - shared-window（共享渲染层 / 看不见的工作窗）
  - tool-window（悬浮工具窗）
  - update-window（升级提示窗）
  - crash-window（崩溃恢复窗）
- **WebContentsView** vs BrowserView vs `<webview>` 三选一
- 嵌入第三方网页的安全策略
- 父子页面通信（postMessage + preload）

**做什么**
- 实现完整 5 套窗口（用 mock 内容填充）
- 实现一个嵌入第三方网页的容器（如嵌入 GitHub trending 页面）
- 实现父页面与嵌入页面的通信（如父页面调用嵌入页面的 `scrollToTop()`）

**资源**
- [WebContentsView API](https://www.electronjs.org/docs/latest/api/web-contents-view)
- [`<webview>` Tag](https://www.electronjs.org/docs/latest/api/webview-tag)

📎 tutor 锚点：
- `platforms/electron/app/window/window-manager.ts`：核心
- `platforms/electron/app/window/window-name.ts`：窗口枚举
- `src/app/webview/fenbi-webview/`：嵌入第三方网页的容器
- `src/app/webview/web-app/`：嵌入业务网页

---

### Week 12：🎯 Milestone — 截图工具 + 多窗口图床

**目标**：构建一个**多窗口（主窗 + 悬浮工具栏 + 设置窗）+ Webview 嵌入第三方图床**的截图上传工具。

**核心功能**
- 主窗：截图历史画廊
- 悬浮工具栏（小窗）：快速截屏 / 录屏占位 / 设置入口
- 设置窗：账号 / 上传配置 / 主题
- Webview 嵌入：嵌入 sm.ms / 图床后台（用户可在应用内管理）
- 跨窗口同步（截图完成后通知主窗刷新）
- macOS + Windows 安装包

**对齐 tutor 的功能切片**
- 多窗口架构 = tutor 的 5 套窗口模式
- 悬浮工具窗 = tutor 的 `tool-window`
- Webview 嵌入 = tutor 的 `tutor-webview` / `fenbi-webview`

---

## 📅 月 4（Week 13-16）：多媒体 & WebRTC & Native Addon & 性能

> **本月目标**：掌握 Electron 多媒体能力 + 自写第一个 Native Addon + 系统化性能优化，为复刻 tutor 的"直播教室"功能切片做准备。
>
> 📎 tutor 锚点：
> - `platforms/electron/app/screenShot/`（截屏）
> - `src/app/inroom-video/` / `src/app/videoroom/`（直播教室）
> - `@fenbi/tutor-engine-addon-mac/win`（Native Addon）
> - `script/memory/memory-monitor/`（内存监控）

### Week 13：屏幕截图 + 录屏 + 高级剪贴板

**学什么**
- `desktopCapturer.getSources` 拿屏幕源
- 屏幕选择器 UI（自实现）
- 高 DPR 截图（macOS Retina）
- MediaRecorder + 视频编码 / 帧率 / 比特率
- 剪贴板高级：图片 buffer / HTML / 文件路径列表
- 拖拽文件到窗口外（drag-out）

**做什么**
- 实现"全屏 / 选区 / 窗口" 三种截屏模式
- 实现简单录屏（输出 webm）
- 把上周截图工具升级为支持录屏

**资源**
- [desktopCapturer API](https://www.electronjs.org/docs/latest/api/desktop-capturer)
- [MediaRecorder MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder)

📎 tutor 锚点：
- `platforms/electron/app/screenShot/`

---

### Week 14：WebRTC + 音视频通话 + 屏幕共享

**学什么**
- `getUserMedia` 摄像头 + 麦克风
- `RTCPeerConnection` 点对点
- 信令服务器（自实现 ws）
- 屏幕共享集成（desktopCapturer + WebRTC）
- 音视频质量优化（码率 / 分辨率 / 抗丢包）

**做什么**
- 实现"两个 electron 实例视频通话" Demo（本机左右开俩窗口模拟）
- 自实现极简信令服务器（Node ws）
- 加上屏幕共享按钮

**资源**
- [WebRTC Samples](https://webrtc.github.io/samples/)
- [Coding with John WebRTC 系列教程](https://www.youtube.com/watch?v=DvlyzDZDEq4)

📎 tutor 锚点：
- 直播教室相关代码（业务私有，但架构思路可参考）

---

### Week 15：Native Addon（N-API + napi-rs）+ 性能优化

**学什么**
- N-API vs node-addon-api vs napi-rs（Rust）
- electron-rebuild 与 ABI 兼容
- 自写一个 napi-rs Addon（推荐 Rust）
- 调用系统 API（如 macOS 截屏权限检测）
- 性能优化：
  - 启动时长分析（main / preload / first paint 三段）
  - V8 snapshot 加速
  - 主进程按需 require
  - IPC 高频通信批量化
- 内存监控（自实现 vs electron-log + sentry）
- CPU profiling

**做什么**
- 自写一个 napi-rs Addon：CRC64 校验 / 系统字体列表 任选其一
- 给截图工具加性能仪表盘（启动时长 + 内存占用 + IPC 频率）
- 跑一次完整 CPU profiling，找出 1-2 个优化点

**资源**
- [napi-rs](https://napi.rs/)
- [Electron Performance](https://www.electronjs.org/docs/latest/tutorial/performance)
- [V8 snapshot for Electron](https://github.com/electron/electron/blob/main/docs/tutorial/v8-snapshot.md)

📎 tutor 锚点：
- `script/memory/memory-monitor/`：完整内存监控实现
- `@fenbi/tutor-engine-addon-mac/win/win-x64`：多平台 native addon 加载示例

---

### Week 16：🎯 Milestone — 会议伴侣

**目标**：构建一个**屏幕共享 + 录制 + 性能仪表盘 + 自写 Native Addon**的会议伴侣应用。

**核心功能**
- 屏幕共享（带选区）
- 同步录制（视频 + 音频）
- 实时性能仪表盘（CPU / Memory / FPS）
- 自写 Native Addon：本地视频文件 CRC 校验（防上传错误）
- macOS + Windows 安装包

**对齐 tutor 的功能切片**
- 屏幕共享 + WebRTC = tutor 直播教室基础能力
- 性能仪表盘 = tutor `memory-monitor` 输出
- Native Addon = tutor `@fenbi/tutor-engine-addon` 加载

---

## 📅 月 5（Week 17-20）：日志 & 监控 & 自动更新 & 热更新 & 发布

> **本月目标**：建立完整的"线上运维"能力：能从 0 排查崩溃 / 灰度更新 / 自动构建签名发布。
>
> 📎 tutor 锚点：
> - `platforms/electron/log/` + `@tutor/electron-uni-logger-definition`
> - `platforms/common/crash-logger/` + `app/crashLogger/`
> - `platforms/electron/app/update/` 全套
> - `platforms/electron/app/hotupdater/` 全套
> - `package/build.sh` + `electron-builder` 配置

### Week 17：日志系统 + Sentry + 崩溃捕获

**学什么**
- `electron-log` 分级（error/warn/info/debug）
- 日志文件切片 + 大小限制 + 自动清理
- 主+渲染统一日志收集（preload 转发）
- 隐私脱敏（手机号 / token）
- `@sentry/electron`：开箱即用 + breadcrumbs + tags
- 三类崩溃捕获：
  - 主进程崩溃：自实现兜底（写文件 + 下次启动检测）
  - 渲染进程崩溃：`render-process-gone` 事件
  - GPU 进程崩溃：`gpu-process-crashed` 事件
- 用户反馈包（日志 + 截图 + 系统信息一键打包上传）

**做什么**
- 给截图工具集成 electron-log 完整方案
- 集成 Sentry（免费层就够练习）
- 模拟三种崩溃，确认都能捕获 + 上报
- 实现"反馈"按钮：一键打包近 7 天日志上传

**资源**
- [electron-log](https://github.com/megahertz/electron-log)
- [@sentry/electron](https://docs.sentry.io/platforms/javascript/guides/electron/)

📎 tutor 锚点：
- `platforms/electron/app/crashLogger/`
- `platforms/common/crash-logger/crash-logger.constant.ts`

---

### Week 18：自动更新（全量）+ 热更新（差量）

**学什么**
- `electron-updater` 完整工作流（S3 / GitHub / 自建 yml）
- 增量更新（Delta）
- 强制 vs 静默 vs 询问
- 失败回滚
- **热更新（按需 / 灰度）**：
  - 仅替换 asar 内的渲染层（无须重启）
  - 版本对比 + 差量包下载 + hash 校验
  - 灰度策略（uid 哈希 / 百分比 / channel）
  - 失败回滚（保留旧版本目录）
- 灰度发布平台设计

**做什么**
- 给截图工具接 electron-updater
- 自实现一个极简热更新：替换 `app.asar` 中的 renderer 部分
- 设计灰度规则（按 uid 末位）
- 实现"立即更新"和"下次启动更新"两种模式

**资源**
- [electron-updater](https://www.electron.build/auto-update.html)
- [autoUpdater API](https://www.electronjs.org/docs/latest/api/auto-updater)

📎 tutor 锚点：
- `platforms/electron/app/update/`（3 个 agent）
- `platforms/electron/app/hotupdater/`（7 个文件，工业级实现）
- `@tutor/electron-updater`：tutor 自研更新模块

---

### Week 19：打包发布 + 代码签名 + 多产品形态构建

**学什么**
- `electron-builder` 配置全套
- macOS 签名：Developer ID + 公证 + Hardened Runtime + Entitlements
- Windows 签名：EV 证书 / 普通证书 / Azure Trusted Signing
- 安装包格式：dmg / pkg（macOS）/ nsis / msi（Windows）/ AppImage / snap（Linux）
- 多产品构建（一套代码、多个产品 brand）
- 自定义安装界面 / 启动画面

**做什么**
- 用 electron-builder 打 macOS + Windows 安装包
- 申请 Apple Developer 账号（已有则跳过）或用 ad-hoc 签名跑通
- 实现"打 student 包" vs "打 teacher 包"（USER_ROLE 环境变量驱动）
- 自动化打包脚本（对齐 tutor 的 `package/build.sh`）

**资源**
- [electron-builder](https://www.electron.build/)
- [macOS 签名公证完整教程](https://github.com/electron/notarize)

📎 tutor 锚点：
- `package/build.sh` + `package/localBuild.sh`
- `package.json` 的 `build` 字段
- 多产品脚本：`build:student:mac` / `build:mentor:mac` 等

---

### Week 20：🎯 Milestone — 完整运维体系 + CI/CD

**目标**：把之前所有项目接入**完整运维 + 自动化 CI/CD**。

**核心功能**
- GitHub Actions 自动构建（macOS + Windows 矩阵）
- 自动签名 / 公证 / 上传 Release
- 自实现简易"灰度更新管理后台"（Cloudflare Workers / Vercel Edge Functions）
- 上线某个项目（之前任意 Milestone），跑一次完整发布流程
- 模拟"上线后发现 bug → 灰度回滚"

**对齐 tutor 的功能切片**
- CI/CD = tutor 的 `script/jenkins_remote_trigger.py`
- 多产品构建 = tutor 的 build 矩阵
- 灰度更新 = tutor `hotupdater` 完整链路

---

## 📅 月 6（Week 21-26）：🏆 tutor-electron-student 复刻整合（终极挑战）

> **本月目标（6 周）**：把前 5 个月学到的所有能力**整合**，产出 `tutor-electron-student-pro v1.0`：架构 100% 对齐 tutor，业务核心切片 70%+。
>
> 📎 tutor 锚点：**全部**

### Week 21：架构对齐 + 仓库初始化 + 核心架构搬运

**做什么**
- 在 `src/phase-6/tutor-electron-student-pro/` 新建独立 git repo
- 对齐 tutor 的目录结构：
  - `platforms/electron/`（主进程）
  - `platforms/common/`（共享）
  - `platforms/static/`（静态资源）
  - `platforms/sharedProcess/`（共享子进程）
  - `src/`（渲染进程，用 React 替代 Angular）
- 搭建多产品启动（student / mentor / admin 至少 2 个）
- 搭建多 tsconfig（main / shared / app）
- 搭建 esbuild 主进程编译（学习 tutor 的 esbuild 配置）

📎 tutor 必读：
- `package/esbuild/build-main.js`
- `tsconfig.json` / `tsconfig.shared.json` / `tsconfig.app.json` / `platforms/electron/tsconfig.json`

---

### Week 22：业务模块 1 - 登录流程 + 课程列表 + OSS 上传 + 协议唤起

**做什么**
- 登录窗（独立 BrowserWindow）+ 登录后跳转主窗
- 课程列表 UI（mock 数据，对齐 tutor 的 `book-catalogue` / `lesson-detail`）
- OSS 上传模块（`ali-oss` 集成，断点续传）
- 协议唤起完整链路：未登录 → 登录窗 → 已登录 → 跳转课程详情

📎 tutor 必读：
- `src/app/signin/` / `src/app/admin-signin/`
- `src/app/lesson-detail/`
- `platforms/common/oss/`
- `src/app/common/scheme-launch/`

---

### Week 23：业务模块 2 - 简化直播教室 + 工具窗 + 多 Webview

**做什么**
- 简化直播教室（WebRTC 一对一 + 工具栏 + 黑板）
- 工具窗（悬浮的工具按钮组）
- 同时打开多个 Webview（聊天 + 题目 + 视频流），实现父子通信
- 接入 Phase 4 写的 Native Addon

📎 tutor 必读：
- `src/app/inroom-video/` / `src/app/videoroom/`
- `src/app/tool-window/`
- `src/app/webview/fenbi-webview/`

---

### Week 24：业务模块 3 - 录课回放 + 文件下载 + Markdown/题目 Webview 嵌入

**做什么**
- 录课回放（HLS 播放 + 进度同步）
- 文件下载（带断点续传 + 多任务队列 + 进度通知）
- Markdown 笔记 Webview 嵌入（学生端边看视频边记笔记）
- 题目 Webview 嵌入（边看视频边答题）

📎 tutor 必读：
- `src/app/one-to-one-replay-list/` / 录课相关
- `@tutor/download-electron-extension`
- `src/app/webview/web-app/`

---

### Week 25：集成测试 + 性能调优 + 自动+热更新 + 崩溃监控 + CI/CD

**做什么**
- 把 Phase 5 学的全部接入：electron-log + Sentry + 崩溃捕获 + 自动更新 + 热更新
- 性能调优：启动时长 < 3s / 内存 < 300MB（空闲态）
- E2E 测试（Playwright）跑通登录 + 课程列表 + 进入直播间流程
- GitHub Actions：自动构建 student / mentor 两个安装包 + 签名 + 公证 + Release
- 灰度更新跑通

---

### Week 26：🎯 Final Milestone — tutor-electron-student-pro v1.0 发布

**做什么**
- 完整 README（架构图 + 演示视频 + 安装包下载 + 对照 tutor 的差异表）
- 录制 5-10 分钟产品演示视频（学生端登录 → 选课 → 进入直播间 → 工具栏使用 → 录课回放 → 笔记）
- 写一篇求职博客（任选 1 个角度深挖）：
  - 「从零复刻一个企业级 Electron 应用的 6 个月」
  - 「企业级 Electron 应用的 10 个架构决策」
  - 「Angular → React：tutor-electron-student 现代化重构」
  - 「Electron 热更新工程化实践」
- 发布到 GitHub Release（macOS + Windows）
- 整理简历项目栏（① 号位）

---

## 月度验收清单（每月通用）

每月归档前必须全部通过：

- [ ] **V.1** Week 1-3 所有 task 全部 `[x]`，笔记产出齐全（含 tutor 源码对照）
- [ ] **V.2** Milestone 达到 `milestone.md` 所有验收标准
- [ ] **V.3** GitHub repo 公开，README 含截图 + 安装包链接 + 架构图
- [ ] **V.4** 至少 macOS 安装包（Phase 5 后必须 Win + Mac 双平台）
- [ ] **V.5** 月度复盘 `src/phase-N/retrospective.md`：
  - 实际花费时间 vs 预计 60-80 小时的差距
  - Top 3 知识点（理解最深的）
  - Top 3 卡点（理解最浅的，需后续 Phase 补回）
  - 对下一 Phase 的预热准备建议
- [ ] **V.6** 至少 1 篇技术博客（Phase 6 升级为 1 篇求职级别长文）

---

## 附录 A：每周时间分配模板

> 15-20 小时 / 周（Phase 6 建议 25+ 小时）

| 时间 | 内容 | 占比 |
|---|---|---|
| 学 + 笔记 | 阅读官方文档 + 看 tutor 源码 + 写笔记 | 40% |
| 编码练习 + 小 Demo | 当周练习题 + 小 Demo | 35% |
| Milestone 推进 | 提前为月末 Milestone 铺垫 | 15% |
| 通勤 / 碎片 | 听播客 / 看技术博客 | 10% |

---

## 附录 B：替代路线（如时间不足）

如果 6 个月做不完（很正常），可以按以下顺序砍：

1. **必保**：Phase 1 / 2 / 3 / 5（架构 + 工程化）
2. **次保**：Phase 4（多媒体 + Native Addon，业务相关弱可砍）
3. **最后保**：Phase 6（如果前面来不及，6 周整合压缩到 4 周，业务只做登录 + 课程列表）

但**Phase 1 + Phase 5 + Phase 6 是绝对不能省的三个核心 Phase**。
