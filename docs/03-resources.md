# Electron 优质学习资源库

> 贯穿全程的资源清单，按类型组织。
>
> 🔄 每次 Refresh 都会更新此文件，新增资源标 🆕。

---

## 📚 必读官方文档（按学习顺序）

| 资源 | 阶段 | 用途 |
|---|---|---|
| [Electron Quick Start](https://www.electronjs.org/docs/latest/tutorial/quick-start) | Phase 1 Week 1 | 入门第一篇 |
| [Process Model](https://www.electronjs.org/docs/latest/tutorial/process-model) | Phase 1 Week 1 | **必读**，理解多进程架构 |
| [Inter-Process Communication](https://www.electronjs.org/docs/latest/tutorial/ipc) | Phase 1 Week 3 | **必读**，IPC 三种 pattern |
| [Context Isolation](https://www.electronjs.org/docs/latest/tutorial/context-isolation) | Phase 1 Week 3 | **必读**，安全模型基石 |
| [Process Sandboxing](https://www.electronjs.org/docs/latest/tutorial/sandbox) | Phase 1 Week 3 | **必读**，配合 contextIsolation |
| [Electron Security](https://www.electronjs.org/docs/latest/tutorial/security) | 贯穿全程 | **每个 Phase 重读** |
| [Performance](https://www.electronjs.org/docs/latest/tutorial/performance) | Phase 4 Week 15 | 性能优化第一手 |
| [Application Distribution](https://www.electronjs.org/docs/latest/tutorial/application-distribution) | Phase 5 Week 19 | 发布流程 |
| [Code Signing](https://www.electronjs.org/docs/latest/tutorial/code-signing) | Phase 5 Week 19 | **必读**，签名 |
| [Auto Updating Applications](https://www.electronjs.org/docs/latest/tutorial/updates) | Phase 5 Week 18 | 自动更新 |

---

## 🛠 核心工具链文档

| 资源 | 用途 |
|---|---|
| [electron-vite](https://electron-vite.org/) | 本项目主用脚手架（推荐）|
| [electron-builder](https://www.electron.build/) | 打包发布标准 |
| [electron-updater](https://www.electron.build/auto-update.html) | 自动更新事实标准 |
| [electron-log](https://github.com/megahertz/electron-log) | 日志方案首选 |
| [electron-store](https://github.com/sindresorhus/electron-store) | KV 配置存储 |
| [better-sqlite3](https://github.com/WiseLibs/better-sqlite3) | 嵌入式 SQLite，VSCode 在用 |
| [Drizzle ORM](https://orm.drizzle.team/) | TS-first ORM（推荐）|
| [@sentry/electron](https://docs.sentry.io/platforms/javascript/guides/electron/) | 崩溃监控开箱即用 |
| [Playwright Electron](https://playwright.dev/docs/api/class-electron) | E2E 测试 |
| [napi-rs](https://napi.rs/) | Rust 写 Native Addon 推荐 |
| [@electron/notarize](https://github.com/electron/notarize) | macOS 公证 |
| [@electron/asar](https://github.com/electron/asar) | asar 包操作 |
| [electron-builder Code Signing](https://www.electron.build/code-signing) | 签名配置 |

---

## 📖 书 / 长教程

### 中文

- **《Electron 实战：入门、进阶与性能优化》** —— 刘晓伦（系统性强，但版本略旧，看架构思路）
- **《深入浅出 Electron》** —— 适合作为入门 + 进阶过渡
- **掘金小册「Electron 跨平台桌面开发实战」** —— 短小精悍

### 英文

- **《Cross-Platform Desktop Applications with Node, Electron, and NW.js》** —— Manning 出版
- **Free**：[Electron Hands-On Workshop](https://github.com/codedependant/electron-workshop)

> ⚠️ 桌面端中文书出版周期长，**官方文档永远是第一手**。书只用来"建立体系感"。

---

## 🎥 视频课程

| 资源 | 时长 | 评价 |
|---|---|---|
| [Fireship: Electron in 100 Seconds](https://www.youtube.com/watch?v=ML743nrkMHw) | 2min | 1 分钟看完核心 |
| [Traversy Media: Electron Crash Course](https://www.youtube.com/watch?v=kN1Czs0m1SU) | 1.5h | 入门基础最佳之一 |
| [Coding with John: WebRTC Tutorial](https://www.youtube.com/watch?v=DvlyzDZDEq4) | 1h | Phase 4 必看 |
| [Electron.js Conf 2022/2023 演讲合集](https://www.youtube.com/@ElectronJS) | 各 30min | 行业最佳实践 |

---

## 📰 必订阅博客 / 公众号

### 官方博客（工程实践第一梯队）

- **Electron Blog**：<https://www.electronjs.org/blog>
  - 每月版本发布、Breaking Changes、安全公告
- **Chromium Blog**：<https://blog.chromium.org/>
  - Electron 跟随 Chromium 更新
- **VSCode Blog**：<https://code.visualstudio.com/blogs>
  - 桌面端工程化集大成
- **Slack Engineering Blog**：<https://slack.engineering/>
  - 多窗口架构 / 性能优化经典案例
- **Figma Engineering Blog**：<https://www.figma.com/blog/section/engineering/>
  - WebGL / 性能极限

### 国内桌面端实践

- **飞书技术团队**：<https://lark-tech.feishu.cn/>
  - 大厂桌面端实践
- **网易云音乐前端团队**：知乎专栏
- **微信 Windows 客户端**：偶有公开分享
- **掘金「Electron」标签**：<https://juejin.cn/tag/Electron>
- **知乎「Electron」话题**：<https://www.zhihu.com/topic/19601083>

### 个人技术博客

- **Felix Rieseberg**（前 Electron 维护者 / Slack 工程师）：<https://felixrieseberg.com/>
- **Sindre Sorhus**（electron-store / electron-util 作者）：<https://sindresorhus.com/>
- **Erick Zhao**（Electron 核心团队）：<https://erickzhao.com/>

---

## 🌟 必读优质开源项目（看架构）

| 项目 | 看什么 |
|---|---|
| [VSCode](https://github.com/microsoft/vscode) | 巅峰之作，Electron 架构教科书。重点看 `src/vs/code/electron-main/` |
| [Linear (closed)](https://linear.app/) | 设计 + 性能标杆 |
| [Logseq](https://github.com/logseq/logseq) | Markdown 笔记 + 多窗口（Phase 1 Milestone 参考）|
| [Obsidian (closed)](https://obsidian.md/) | Plugin 架构 |
| [Bitwarden Desktop](https://github.com/bitwarden/clients) | 安全加密 + 多平台 |
| [Chatbox](https://github.com/Bin-Huang/chatbox) | 现代化 Electron + React + 国内场景 |
| [Lossless Cut](https://github.com/mifi/lossless-cut) | 视频处理（FFmpeg + Electron）|
| [Hyper Terminal](https://github.com/vercel/hyper) | Plugin 系统 + WebRTC 远程协作 |
| [Mochi](https://github.com/mochi-mochi-0x01/mochi-mochi) | 学习卡片，UI 现代 |
| [ToDesktop 客户案例](https://www.todesktop.com/) | 大量 Electron 商业应用参考 |

---

## 🔥 Phase 6 复刻必读：tutor-electron-student

| 路径 | 用途 |
|---|---|
| `package.json` | 完整依赖清单 + 多产品脚本 |
| `platforms/electron/main.ts` | 主进程入口（教科书级）|
| `platforms/electron/app/application.ts` | 应用类 |
| `platforms/electron/init.ts` | 初始化顺序 |
| `platforms/electron/app/window/` | 5 套窗口管理 |
| `platforms/electron/app/hotupdater/` | 工业级热更新 |
| `platforms/electron/app/update/` | 全量自动更新 |
| `platforms/common/persistent/` | electron-store 扩展 |
| `platforms/common/backdoor/` | 后门配置系统 |
| `platforms/common/crash-logger/` | 崩溃捕获 |
| `script/memory/memory-monitor/` | 内存监控实现 |
| `package/esbuild/build-main.js` | 自研 esbuild 主进程编译 |
| `package/build.sh` | 多产品构建脚本 |
| `src/app/preload/` | preload 服务化设计 |
| `src/app/webview/` | Webview 嵌入完整方案 |

---

## 🧪 第三方学习资源（Phase 4 多媒体 / Phase 5 运维）

### WebRTC

- [WebRTC Samples](https://webrtc.github.io/samples/)
- [Pion WebRTC（Go 实现，看协议清晰）](https://github.com/pion/webrtc)
- [JanusGateway（流媒体网关）](https://github.com/meetecho/janus-gateway)

### 性能分析

- [Chrome DevTools Performance](https://developer.chrome.com/docs/devtools/performance/)
- [Node.js Performance Profiling](https://nodejs.org/en/docs/guides/simple-profiling)
- [V8 Snapshot for Electron](https://github.com/electron/electron/blob/main/docs/tutorial/v8-snapshot.md)

### 代码签名

- [Apple Developer Account 申请教程](https://developer.apple.com/programs/enroll/)
- [免费替代：Sigstore for Electron（不能上架商店）](https://www.sigstore.dev/)
- [Azure Trusted Signing（Windows，替代 EV 证书）](https://learn.microsoft.com/en-us/azure/trusted-signing/)

### CI/CD

- [GitHub Actions for Electron](https://github.com/marketplace/actions/electron-builder-action)
- [tagpr 自动版本发布](https://github.com/Songmu/tagpr)

---

## 💬 社区与交流

- **Electron Discord**：[discord.gg/electron](https://discord.gg/electron)（官方）
- **Reddit /r/electronjs**：<https://www.reddit.com/r/electronjs/>
- **Stack Overflow `electron` 标签**：<https://stackoverflow.com/questions/tagged/electron>
- **掘金「Electron」标签**：日活内容多
- **知乎「Electron」话题**：深度问答

---

## 📊 资源使用建议

| 类型 | 用法 |
|---|---|
| 官方文档 | **第一选择**，技术性问题永远先翻官方 |
| 优质开源项目 | **架构参考**，要看源码找模式 |
| 视频 | **入门 + 直觉建立**，不适合精学 |
| 中文书 | **建立体系感**，但版本要看清 |
| 个人博客 | **踩坑 + 实战**，往往是文档没写的细节 |
| `tutor-electron-student` | **复刻基线**，Phase 1-5 当词典，Phase 6 完整对照 |
