# 桌面端避坑指南 + 学习方法论

> 学习路上的常见坑与建议，定期回看。

---

## ⚠️ Electron 学习的 7 个高频坑

### 1. 把 Electron 当作"浏览器套壳"

- **坑**：以为 Electron 只是把 React 应用塞进窗口
- **正解**：Electron 是**主进程 + 多个 Chromium 实例**的多进程架构。你必须思考"这段代码跑在哪个进程"
- **应对**：写每段代码前先问自己 → 这是主进程？渲染进程？preload？

### 2. 在渲染进程 require Node 模块

- **坑**：`import fs from 'fs'` 在 React 组件里
- **正解**：现代 Electron（contextIsolation: true + nodeIntegration: false）**禁止**渲染进程直接访问 Node。所有 Node 能力必须通过 preload + IPC
- **应对**：建立"渲染进程 → preload 暴露 API → 主进程 IPC handler"三层架构

### 3. 在 preload 里直接暴露 ipcRenderer

- **坑**：`contextBridge.exposeInMainWorld('ipc', ipcRenderer)`
- **正解**：这等于把整个 IPC 通道暴露给渲染层，任何 XSS 都能调用主进程的任何 handler，安全等于零
- **应对**：preload 只暴露**经过校验的具体 API**，例如 `window.api.readNote(id)`，参数在 preload 层校验后再 invoke

### 4. 忽略跨平台差异

- **坑**：在 Mac 开发完美，到 Windows 路径报错 / 窗口控件错位 / 通知不弹
- **正解**：每个 API 都有平台差异，但常见的有：
  - 路径分隔符（必须 `path.join`）
  - 大小写敏感（Mac 不敏感）
  - 窗口控件位置（红绿灯 vs 关闭按钮）
  - macOS dock 行为 vs Windows 任务栏
  - 协议唤起（`open-url` vs `second-instance` argv）
- **应对**：每周至少一次在 Win 虚拟机测试一遍

### 5. 不做单实例锁

- **坑**：用户双击图标启动两次，两个实例抢端口 / 抢文件锁
- **正解**：`app.requestSingleInstanceLock()` + `second-instance` 事件聚焦已有窗口
- **应对**：Phase 1 Week 2 必须打磨此模式

### 6. 一上来就追求"自动更新"

- **坑**：项目刚起就调 electron-updater，结果调试半天
- **正解**：自动更新依赖**签名 + 公开发布**，没签名永远跑不通
- **应对**：Phase 1-4 先不管更新，Phase 5 集中攻克

### 7. 忽视性能基线

- **坑**：Demo 跑起来很爽，业务复杂后启动 8 秒、内存 800MB，用户骂街
- **正解**：从 Phase 1 就建立"启动时长 + 空闲内存"基线，每个 Phase 末测一次
- **应对**：Phase 4 Week 15 专门攻克，但意识贯穿全程

---

## 💡 前端背景转 Electron 的优势与劣势

### 优势（你要突出的）

| 优势 | 怎么用 |
|---|---|
| TS / React 熟练 | Phase 1 直接跳过 React 部分，把精力放在主进程 |
| 浏览器原理 | 理解 Chromium 渲染过程 → 性能优化天然懂 |
| Web 调试经验 | DevTools 操作熟悉，渲染进程调试无门槛 |
| 异步编程 | Promise / async / await → IPC 的 invoke pattern 一学就会 |

### 劣势（你要补的）

| 劣势 | 怎么补 |
|---|---|
| Node 后端能力薄弱 | 集中 Phase 0/1 补 `fs / child_process / stream` |
| 操作系统知识少 | 学的同时查 Mac / Windows 系统目录约定 |
| 不熟悉 native 概念 | Phase 4 自写 Native Addon 强制接触 |
| 工程化经验偏前端单进程 | 学 tutor 的多进程工程化模式 |

---

## 🎯 学习方法论

### 1. **看 tutor 源码 → 学知识点 → 自己实现**

- **错误**：先看一堆文档，再想"哪些用得上"
- **正确**：先看 tutor 是怎么写的，倒推它为什么这样写，再去文档找对应 API

### 2. **每个知识点都问"为什么"**

- 别只学"怎么用 contextBridge"
- 要问"为什么 Electron 设计了 contextBridge 这种机制"
- 答案在 [Context Isolation 设计文档](https://www.electronjs.org/docs/latest/tutorial/context-isolation) 和 historical issues

### 3. **小 Demo 必须能跑能演示**

- 别做"代码片段"
- 每个小 Demo 都要：能 clone + 能 install + 能 run + 有 README + 有截图

### 4. **博客是最好的复习**

- 一个知识点学完，能写出 1500 字博客 = 真懂了
- 写不出来 = 还没懂，回去补
- Phase 6 整合时博客是简历的"加分项"

### 5. **少看视频，多读官方文档 + 源码**

- 视频适合建立直觉
- 系统学习靠文档
- 桌面端最权威的：electron.org 官方文档 + VSCode 源码 + tutor-electron-student 源码

### 6. **英文是硬门槛**

- Electron 中文资料 80% 都过期或浅
- 官方文档强迫自己看英文
- 每天读一篇英文技术博客（VSCode / Slack / Felix Rieseberg 等）

### 7. **每周复盘 30 分钟**

- 写在 `src/phase-N/week-M/notes/00-weekly-review.md`
- 三问：
  - 本周哪些"卡了 30 分钟以上"？（这些是真坑）
  - 本周哪些"超出预期"？（这些是认知突破）
  - 下周想优先攻克什么？

---

## 🧠 心态管理

### 1. 6 个月不是 "速成"

- Electron 高级开发者通常需要 1-2 年沉淀
- 6 个月能让你"独当一面 + 能投高级岗"，但不会让你"无所不知"
- 学完后继续做 1-2 个真实业务项目才能真正进阶

### 2. 失败 Milestone 不丢人

- 某个 Milestone 没做完，比"假装完成"好 10 倍
- 在 retrospective 里诚实记录"我没做到的部分"
- 下个月可以补做

### 3. 别比较

- 别和"全职学的人"比
- 别和"已经在做桌面端的人"比
- 只和"6 个月前的自己"比

### 4. 求职焦虑

- Phase 4 后开始投递（不要等到 Phase 6 完美）
- 简历项目栏先放最强的 Milestone
- 面试是最好的"漏洞检测"，被问到不会的就回去补

---

## 🛡 安全意识 Checklist（每周自检）

每写完一段代码，回答以下问题：

- [ ] 我的 preload 暴露的 API 是否做了参数校验？
- [ ] 我的 IPC handler 是否做了路径校验（防 `../../etc/passwd`）？
- [ ] 我的 BrowserWindow 是否开了 contextIsolation + sandbox？
- [ ] 我加载的 URL 是否在白名单内？
- [ ] 我的 webContents.executeJavaScript 是否用了用户输入？（高危！）
- [ ] 我的自定义协议是否做了 origin 校验？
- [ ] 我的 CSP 是否设置了 `default-src 'self'`？

---

## 🌍 跨平台开发 Checklist

每个 Phase 末检查：

- [ ] 在 Win 虚拟机 / Parallels 跑过一遍
- [ ] 路径全用 `path.join`
- [ ] 文件读写考虑大小写敏感
- [ ] 窗口控件位置在两平台都对
- [ ] 通知能弹（需要权限申请）
- [ ] 全局快捷键不与系统冲突
- [ ] 协议唤起在 Win 走 `second-instance` 流程

---

## 📦 签名与公证（Phase 5 提前准备）

### macOS

| 方案 | 费用 | 适用 |
|---|---|---|
| Apple Developer ID ($99/年) | 是 | **首选**，能上架 Mac App Store / 通过 Gatekeeper |
| Ad-hoc 签名 | 免费 | 仅本地开发学习 |
| 不签名 | 免费 | 用户首次打开需要右键打开 + 系统设置允许（差体验） |

### Windows

| 方案 | 费用 | 适用 |
|---|---|---|
| EV 证书 | ~$300/年 | **首选**，无 SmartScreen 警告 |
| 普通 OV 证书 | ~$80/年 | 有 SmartScreen 警告但能签 |
| Azure Trusted Signing | 按调用 | **新选择**，性价比高 |
| 不签名 | 免费 | 用户会看到红色警告（很难看）|

### 建议

- 学习阶段（Phase 1-4）：不签名也无所谓
- Phase 5 学习时：用 ad-hoc 签名 + 公证流程跑通
- 准备求职 / 上线时：买 Apple Developer + Azure Trusted Signing

---

## 🚀 Phase 6 复刻冲刺前的准备清单

进入 Phase 6 前 1 周，回头检查：

- [ ] Phase 1-5 所有 Milestone 都有完整 README + 安装包链接
- [ ] 至少 2 篇技术博客已发布
- [ ] 你能在 5 分钟内白板讲清楚：IPC 安全 / 多窗口架构 / 自动更新流程
- [ ] 你能离线写出 tutor `main.ts` 的伪代码
- [ ] 阅读 tutor 完整目录结构 1 次，能复述每个文件夹的作用

如果以上不能全部 yes，回头补 1-2 周再进 Phase 6。

---

## 💼 求职准备（Phase 6 期间同步）

### 简历模板

```
项目栏 ①号位：tutor-electron-student-pro v1.0
- 技术栈：Electron 34 · React 19 · TypeScript · electron-vite · better-sqlite3 · WebRTC · ali-oss
- 核心实现：
  · 1:1 复刻企业级直播教育桌面应用的多产品形态架构（student / mentor），共享主进程能力，UI 差异化
  · 实现多窗口管理（main / signin / shared / tool / crash / update），通过 IPC + MessagePort 跨窗口通信
  · 实现 OSS 断点续传 + 协议唤起 + 自定义热更新（差量包 + 灰度回滚）
  · 集成简化直播教室（WebRTC 一对一 + 屏幕共享 + 工具栏）+ 录课回放（HLS）
- 工程实践：
  · 完整 CI/CD（GitHub Actions 多平台矩阵 + 自动签名公证 + Release 自动发布）
  · electron-log + Sentry 完整监控（主 / 渲染 / GPU 三类崩溃捕获 + 用户反馈包）
  · 自写 napi-rs Native Addon 处理本地 CRC 校验
- 链接：GitHub · 安装包 · 演示视频 · 架构博客
```

### 面试故事点（必须能讲）

1. **多进程模型**：为什么 Electron 是多进程 / 进程边界在哪 / 如何安全跨进程通信
2. **contextBridge 设计哲学**：为什么不能直接暴露 ipcRenderer / 攻击场景
3. **多窗口架构**：WindowManager 模式如何避免窗口管理混乱 / 跨窗口同步的 3 种方案
4. **热更新 vs 全量更新**：工程权衡 / 差量包生成 / hash 校验 / 灰度策略
5. **Native Addon**：ABI 兼容性 / electron-rebuild / napi-rs 选型理由
6. **签名公证**：Mac/Win 签名差异 / 公证常见失败原因 / Azure Trusted Signing 新选择
7. **性能优化**：从 8s 启动优化到 3s 的具体手段（V8 snapshot / preload 拆分 / 按需 require）
8. **崩溃捕获**：主 / 渲染 / GPU 三类崩溃的捕获机制 / 用户反馈包设计

---

## 📅 月末复盘模板

每月归档时填写 `src/phase-N/retrospective.md`：

```markdown
# Phase N 复盘

## 实际投入
- 预计：60-80 小时
- 实际：__ 小时
- 差距原因：[超出 / 不足 / 持平]

## Top 3 收获
1. [最有价值的认知突破]
2. [...]
3. [...]

## Top 3 卡点
1. [理解最浅、需要后续补的]
2. [...]
3. [...]

## Milestone 完成度
- [ ] 全部完成
- [ ] 核心完成，非核心未做
- [ ] 部分完成（具体见 milestone.md 勾选）

## 给下一 Phase 的预热建议
- [建议 1]
- [建议 2]

## 给未来自己的话
[一段话总结这一个月的体验]
```
