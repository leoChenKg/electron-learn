# Electron 高级开发完整知识地图

> 本文列出 **Electron 桌面端开发**所需掌握的全部知识点，按层级组织，按优先级标注。
>
> 以 2025-2026 年国内外主流团队（VSCode、Slack、Linear、Figma Desktop、飞书、钉钉、网易云音乐、`tutor-electron-student`）真实工程实践为基础。

## 优先级说明

- **【★必学】**：JD 高频、不掌握无法独立交付桌面端产品
- **【◆重要】**：工程化必须、中高级工程师分水岭
- **【◇加分】**：热门深度方向，挑 1-2 个深入

---

## 第 0 层：前置基础（约 1-2 周补齐）

> 假设你已是前端工程师（TS / React 熟练）。下面是桌面端特有的前置补齐。

### 0.1 Node.js 核心【★必学】

- `fs` / `path` / `os` / `child_process` / `stream`
- Buffer 与编码（涉及读写文件 / 加解密）
- EventEmitter 模式（Electron 的 IPC / app / window 都基于它）
- Worker Threads（多线程 CPU 密集任务）
- N-API 概念（Native Addon 加载机制）

### 0.2 操作系统基础

- 进程 vs 线程（Electron 是多进程架构）
- 文件权限（Mac 沙盒 / Windows ACL）
- 系统目录约定（`~/.config` / `%APPDATA%` / `Application Support`）
- 协议处理（自定义 URL Scheme 跨平台差异）
- 命令行参数与环境变量

### 0.3 构建工具基础

- ESM vs CommonJS（Electron 主进程长期 CJS，渲染进程 ESM）
- esbuild / vite / webpack 基础（Electron 工程化要会其一）
- TypeScript Project References（多 tsconfig 多进程编译）
- 源码 sourcemap 在打包后的处理

---

## 第 1 层：Electron 基础架构【★必学】

> Electron 学习的"水电煤"。错过这一层之后什么都搞不定。

### 1.1 多进程模型

- **主进程（Main Process）**：Node.js 环境，控制窗口生命周期、菜单、原生交互
- **渲染进程（Renderer Process）**：Chromium 环境，跑 HTML/CSS/JS（React 应用）
- **Preload 脚本**：在渲染进程加载页面之前运行，**Node 能力的安全隔离层**
- **Utility Process** 🆕：Electron 22+ 引入，主进程衍生的子进程，用于 CPU 密集任务
- **GPU Process**：Chromium 内部，无须感知（除非崩溃监控）

> tutor 对照：`platforms/electron/main.ts` 是主进程入口，`src/app/preload/` 是 preload，`src/app/` 下的 Angular 应用是渲染进程

### 1.2 BrowserWindow 全生命周期【★必学】

- 创建 / 显示 / 隐藏 / 最小化 / 最大化 / 关闭 / 销毁
- `ready-to-show` vs `did-finish-load` 的差异
- 多窗口管理模式（单例 / 工厂 / Pool）
- 窗口状态持久化（位置、大小、最大化）
- 透明窗口 / 无边框 / 永远置顶
- 父子窗口、模态窗口

> tutor 对照：`platforms/electron/app/window/` 全套（main-window / signin-window / shared-window / crash-window / update-window / window-manager）

### 1.3 IPC（Inter-Process Communication）【★必学】

- `ipcMain` / `ipcRenderer` 配对
- `send` 单向 / `invoke` Promise / `handle` 注册
- `webContents.send` 主进程主动推送
- `MessagePort` 高性能双向通道 🆕
- 跨窗口通信（通过主进程中转）
- IPC 序列化限制（不能传函数 / DOM / Buffer 注意点）

### 1.4 Preload + contextBridge 安全模型【★必学】

- `contextIsolation: true`（默认且必须）
- `nodeIntegration: false`（默认且必须）
- `sandbox: true`（推荐，进一步收紧 preload 能力）
- `contextBridge.exposeInMainWorld` 暴露 API 的正确姿势
- Preload 是渲染进程能"看到 Node 能力"的唯一通道
- 攻击面：`exposeInMainWorld('ipc', { send: ipcRenderer.send })` 是反模式（万能注入 channel）

### 1.5 应用生命周期【★必学】

- `app.whenReady()` / `before-quit` / `will-quit` / `window-all-closed`
- macOS dock 行为（关闭最后窗口不退出）
- 单实例锁 `app.requestSingleInstanceLock()` + `second-instance` 事件
- 命令行参数处理（协议唤起场景）
- 启动性能（首屏前要做什么、不该做什么）

> tutor 对照：`platforms/electron/main.ts` 第 138-159 行的 `second-instance` 处理是教科书级实例

---

## 第 2 层：系统集成【★必学】

### 2.1 原生 UI

- **Tray（系统托盘）**：图标 + 菜单 + 通知
- **Menu**：应用菜单 / 上下文菜单 / Touch Bar（macOS）
- **Dialog**：原生文件选择 / 消息提示 / 错误对话框
- **Notification**：跨平台桌面通知
- **globalShortcut**：全局热键（注意冲突检测）

### 2.2 协议唤起【★必学】

- `app.setAsDefaultProtocolClient('myapp')`
- `open-url`（macOS）/ `second-instance` 命令行（Windows）双重处理
- URL 参数解析与安全校验（防注入）

> tutor 对照：`platforms/electron/main.ts` 协议处理 + `app/auth/` 登录唤起

### 2.3 文件系统集成

- 文件关联（双击 .md 启动）
- 拖放文件到窗口
- 剪贴板（文本 / 图片 / 文件 / HTML）
- 自定义协议（`protocol.registerFileProtocol` / `protocol.handle` 替代 file:// 加载本地资源）

### 2.4 系统信息

- `systeminformation` 库或自实现：CPU / 内存 / 网络 / 显示器
- 电源状态（`powerMonitor` 事件）
- 屏幕信息（`screen.getAllDisplays()`、缩放因子）

---

## 第 3 层：数据持久化【★必学】

### 3.1 配置存储

- **`electron-store`**：基于 JSON 的 KV 存储，最常用
- 多 store / 加密 / schema 校验
- 用户数据目录（`app.getPath('userData')`）

> tutor 对照：`platforms/common/persistent/electronStoreExt.ts`

### 3.2 嵌入式数据库

- **`better-sqlite3`**：同步 API，性能极佳（VSCode 在用）
- **Drizzle ORM** 🆕：TS-first，类型推导极强（推荐）
- LowDB / NeDB（轻量 JSON，不推荐生产）
- 与渲染进程的桥接（必须在主进程或 Utility Process 用，禁止在 Renderer 用 SQLite）

### 3.3 文件存储

- 用户文件（图片 / 视频 / 用户文档）：`app.getPath('downloads')` / `documents`
- 缓存（清理策略）
- 临时文件（`os.tmpdir()`）
- 大文件加密存储（涉及音视频场景）

---

## 第 4 层：渲染进程现代化【★必学】

### 4.1 工程化

- **electron-vite** 🆕（强烈推荐）：开箱即用，主+预加载+渲染三套配置
- electron-forge 7（官方）：插件生态丰富但配置重
- 自研 esbuild（tutor 走的路线，灵活但维护成本高）
- HMR：渲染进程 + preload + 主进程的热重载策略

### 4.2 UI 框架

- React 19（本项目锁定）
- 路由：React Router 7 / TanStack Router
- 状态管理：Zustand / Redux Toolkit / Jotai（多窗口同步是难点）
- 样式：UnoCSS / Tailwind CSS / CSS Modules
- 组件库：Radix UI / shadcn/ui / Ant Design（按需）

### 4.3 主题与国际化

- 跟随系统主题（`nativeTheme` 监听）
- CSS 变量 / Tailwind dark mode
- i18next / lingui（多语言）

---

## 第 5 层：高级窗口与嵌入【◆重要】

### 5.1 多窗口架构

- WindowManager 模式（中心化窗口管理）
- 窗口间状态同步（IPC 广播 / SharedWorker / electron-store 共享）
- 跨窗口拖拽

### 5.2 嵌入网页

- **`WebContentsView`** 🆕（Electron 30+ 推荐，取代 BrowserView）
- BrowserView（旧 API，仍可用但不推荐新项目）
- `<webview>` 标签（兼容方案，安全模型复杂）
- Preload 在嵌入场景的安全注意点
- 父子页面通信

> tutor 对照：`src/app/webview/` + `tutor-webview/` + `fenbi-webview/`

---

## 第 6 层：多媒体【◆重要 / ◇加分】

### 6.1 屏幕与截图

- `desktopCapturer` API
- 屏幕选择器 UI
- 高分辨率截图（DPR 处理）

> tutor 对照：`platforms/electron/app/screenShot/`

### 6.2 录屏

- MediaRecorder + desktopCapturer 流
- 编码 / 帧率 / 比特率控制
- 文件输出 + 中途暂停 / 继续

### 6.3 WebRTC

- `getUserMedia` 摄像头 / 麦克风
- `RTCPeerConnection` 点对点
- 屏幕共享（与 desktopCapturer 集成）
- 信令服务器（学习自实现）

### 6.4 音视频播放

- HTML5 video / audio（基础）
- HLS / DASH 流媒体（hls.js / dash.js）
- 自定义协议优化（避免每次都走 HTTP）

---

## 第 7 层：Native Addon【◆重要】

### 7.1 集成已有 Native Addon

- `electron-rebuild` 重新编译
- ABI 兼容性（Electron 版本 vs Node 版本）
- 加载机制（CommonJS require + .node 文件）

> tutor 对照：`@fenbi/tutor-engine-addon-mac/win` 系列

### 7.2 自写 Native Addon

- **node-addon-api**（C++）：稳定但学习成本高
- **napi-rs** 🆕（Rust）：现代推荐，TS 类型自动生成
- 跨平台编译（node-gyp / cmake-js）
- 异步任务（避免阻塞 V8 主线程）

### 7.3 调用系统 API

- macOS：Cocoa / Objective-C++ Bridge
- Windows：Win32 / COM
- 跨平台抽象（如音频驱动、USB 设备）

---

## 第 8 层：性能优化【◆重要】

### 8.1 启动性能

- V8 snapshot 加速（Electron 自带 v8 snapshot 钩子）
- preload 体积优化
- 主进程 import 拆分（按需 require）
- 首屏 ready-to-show 优化

### 8.2 运行时性能

- 内存监控（`process.getProcessMemoryInfo()`）
- CPU profiling（Chrome DevTools / `node --inspect`）
- 渲染进程主线程不阻塞（Web Worker / Utility Process）
- IPC 高频通信优化（批量 / 节流 / MessagePort）

> tutor 对照：`script/memory/memory-monitor/`

### 8.3 包体积优化

- esbuild tree-shaking
- 资源压缩（image / audio 优化脚本）
- ASAR 打包
- 按需加载（动态 import）

> tutor 对照：`script/image-optimizer/` + `script/audio-optimizer/`

---

## 第 9 层：日志与监控【★必学】

### 9.1 日志

- **`electron-log`**：分级 / 文件输出 / 远程上传
- 日志切片 / 大小限制 / 隐私脱敏
- 主+渲染统一日志收集

> tutor 对照：`platforms/electron/log/` + `@tutor/electron-uni-logger-definition`

### 9.2 崩溃捕获

- 主进程崩溃（自捕获 + 写盘 + 上次启动检测）
- 渲染进程崩溃（`render-process-gone` 事件）
- GPU 进程崩溃（`gpu-process-crashed`）
- Native 崩溃（minidump / breakpad）

> tutor 对照：`platforms/common/crash-logger/` + `platforms/electron/app/crashLogger/`

### 9.3 Sentry / 远程监控

- **`@sentry/electron`**：开箱即用
- 上下文打标（用户 / 环境 / 版本）
- 性能监控（事务追踪）
- 错误聚合与告警

> tutor 对照：`@tutor/sentry-electron`

---

## 第 10 层：自动更新与热更新【★必学】

### 10.1 自动更新（全量）

- **`electron-updater`**（builder 出品）：S3 / GitHub / 自建服务器
- 增量更新（Delta）
- 强制更新 vs 静默更新
- 回滚策略

> tutor 对照：`@tutor/electron-updater` + `platforms/electron/app/update/`

### 10.2 热更新（按需 / 灰度）

- 仅替换 asar 内的渲染层资源（无须重启应用）
- 版本号对比 + 差量包下载 + 完整性校验（hash）
- 灰度策略（uid / 百分比 / channel）
- 失败回滚

> tutor 对照：`platforms/electron/app/hotupdater/` 全套

### 10.3 灰度发布平台

- 自建后端 / Cloudflare Workers
- 灰度规则配置
- 上线/回滚 UI

---

## 第 11 层：打包与发布【★必学】

### 11.1 electron-builder

- 配置 `build` 字段（target / mac / win / linux）
- 多 channel / 多产品（如 tutor 的 student / mentor / admin）
- 自定义安装包（dmg / nsis / msi）
- 资源签名

### 11.2 代码签名

- **macOS**：Apple Developer ID + 公证（notarize）+ Hardened Runtime + Entitlements
- **Windows**：EV 证书 / 普通证书 / SignPath / azure-trusted-signing
- 时间戳服务器（避免证书过期失效）

### 11.3 CI/CD

- GitHub Actions 自动构建（多平台矩阵）
- 自动签名 / 公证 / 上传 Release
- 多渠道分发（公司内分发 / 官网 / Mac App Store / Microsoft Store）

---

## 第 12 层：安全【★必学】

### 12.1 必做

- contextIsolation + sandbox + 禁用 nodeIntegration
- CSP（Content Security Policy）
- 校验所有 IPC 参数（防原型污染 / 路径穿越）
- 自定义协议白名单
- 永远不要 `<webview src={userInput}>`

### 12.2 加密通信

- 与后端的接口加密（TLS + Token + 请求签名）
- 本地敏感数据加密（`safeStorage` API）

### 12.3 防破解（按需）

- 代码混淆（bytenode / javascript-obfuscator）
- ASAR 签名校验
- 二进制完整性校验

---

## 第 13 层：测试【◆重要】

### 13.1 单元测试

- Jest + electron-mock-ipc
- Vitest（新项目推荐）
- 主进程测试需要 mock electron 模块

### 13.2 E2E 测试

- **Playwright + electron**（推荐，官方 1st-class）
- Spectron（已废弃，不要用）
- 截图回归（pixelmatch / Storybook 集成）

### 13.3 性能测试

- 启动时长基线 + CI 监控
- 内存泄漏检测（多窗口反复开关）
- IPC 压测

---

## 第 14 层：跨平台陷阱【★必学】

桌面端绕不开的"水土不服"清单：

### 14.1 文件系统

- 路径分隔符 `\` vs `/`（用 `path.join`）
- 大小写敏感（Mac 不敏感，Linux 敏感）
- 文件锁（Windows 独占 vs Unix 共享）

### 14.2 窗口

- macOS 红绿灯 vs Windows 三联按钮
- 无边框窗口的 drag 区域跨平台
- 系统菜单（macOS 全局菜单 vs Win 窗口内菜单）

### 14.3 进程

- Mac 沙盒（Mac App Store 强制）
- Windows UAC 提权
- Linux AppImage / Snap / Flatpak 差异

### 14.4 通知

- 通知中心交互差异
- 系统级权限弹窗（macOS 第一次会弹）

---

## 第 15 层：业务架构（综合应用）【◆重要】

> 综合上面所有层，应对真实复杂业务的架构能力。

### 15.1 多产品形态

- 一套代码 + 多个 brand（如 tutor 的 student / mentor / admin / collie / husky）
- 环境变量驱动 + 产品配置中心
- 不同产品共享主进程能力但 UI 差异化

> tutor 对照：`USER_ROLE` 环境变量 + `package/build.sh` 多产品构建

### 15.2 多 BrowserView / WebContentsView 编排

- 嵌入第三方 Web 应用（如题目网页 / 视频网页）
- 跨视图通信
- 资源共享（cookie / cache / preload）

### 15.3 复杂窗口编排

- 主窗 + 工具窗 + 悬浮窗 + 直播间窗
- 窗口间状态强一致
- 窗口崩溃恢复

### 15.4 完整运维体系

- 日志 → Sentry → 后端告警
- 灰度更新平台
- 用户反馈收集（FB 截图 + 日志打包上传）

---

## 知识地图与 Phase 路线映射

| 层 | 主要在哪个 Phase | tutor 对照 |
|---|---|---|
| 第 0 层（前置） | Phase 1 Week 1 内嵌补齐 | - |
| 第 1 层（基础架构） | Phase 1 | `main.ts` + `application.ts` + `window/` |
| 第 2 层（系统集成） | Phase 2 | 协议唤起 + Tray |
| 第 3 层（数据持久化） | Phase 2 | `common/persistent/` |
| 第 4 层（渲染现代化） | Phase 3 | （tutor 用 Angular，本项目用 React 替代） |
| 第 5 层（高级窗口） | Phase 3 | `app/window/` + `webview/` |
| 第 6 层（多媒体） | Phase 4 | 直播教室 + `screenShot/` |
| 第 7 层（Native Addon） | Phase 4 | `@fenbi/tutor-engine-addon` |
| 第 8 层（性能优化） | Phase 4-5 | `script/memory/` + `image-optimizer/` |
| 第 9 层（日志监控） | Phase 5 | `crashLogger/` + `@tutor/sentry-electron` |
| 第 10 层（自动+热更新） | Phase 5 | `hotupdater/` + `update/` |
| 第 11 层（打包发布） | Phase 5 | `package/build.sh` + `electron-builder` |
| 第 12 层（安全） | 贯穿全程 | preload 安全模型 |
| 第 13 层（测试） | Phase 5（按需） | `jest.config.js` + `e2e/` |
| 第 14 层（跨平台陷阱） | 贯穿全程 | `package/build.sh` 多平台脚本 |
| 第 15 层（业务架构） | Phase 6 整合 | tutor 整体 |
