# Spec: BrowserWindow 全生命周期 + WindowManager 模式

## 一句话定义

`BrowserWindow` 是 Electron 主进程创建的窗口实例，有完整生命周期事件流；多窗口应用必须用 **WindowManager 模式** 中心化管理。

## 与前端已知概念的对比

| 前端概念 | 对应的 Electron 概念 | 关键差异 |
|---|---|---|
| `window.open(url, target)` | `new BrowserWindow({...})` | Electron 完全控制窗口（边框 / 大小 / 显示策略） |
| `window.onload` | `'ready-to-show'` / `'did-finish-load'` | Electron 有更多颗粒度（DOM ready / 资源加载完 / 首屏可显示）|
| `window.close()` | `BrowserWindow.close()` | Electron 还有 `destroy()`（强杀，跳过 beforeunload）|
| 单页应用路由 | 多窗口 = 多 BrowserWindow（独立进程）| 跨窗口通信必须走 IPC |
| Browser History | 窗口位置状态由你自己管理 | 没有内置持久化，要用 electron-store |

## 完整解释

### BrowserWindow 生命周期事件全图

```
new BrowserWindow({...})
   ↓
loadURL() / loadFile()
   ↓
'did-start-loading'        ← 开始加载
   ↓
'page-title-updated'       ← 标题变化（loadURL 之前已有标题就触发）
   ↓
'dom-ready'                ← DOM 解析完成（JS 还没跑完）
   ↓
'did-finish-load'          ← 所有资源加载完（包括图片）
   ↓
'ready-to-show'            ← 内容首帧渲染完，可以显示了 ⭐
   ↓
（用户操作中）
   ↓
'close' (event 可 preventDefault)  ← 用户点 X / app.quit
   ↓
'closed'                   ← 窗口已关闭，资源即将释放
```

**关键决策点**：
- 显示窗口的时机：**`ready-to-show` 优于 `did-finish-load`**（消除白屏闪烁）
- 安全保存数据：**`close` 中 `event.preventDefault()` + 异步保存 + `destroy()`** 模式（防止保存中关闭丢数据）

### `webPreferences` 必懂参数（按安全优先级）

| 参数 | 默认值 | 推荐值 | 说明 |
|---|---|---|---|
| `contextIsolation` | **true**（Electron 12+） | **true** | 必须 true，main world 隔离 |
| `nodeIntegration` | **false** | **false** | 必须 false，渲染进程不能 require Node |
| `sandbox` | false | **true** | 推荐 true，进一步限制 preload 能力 |
| `webSecurity` | true | **true** | 必须 true（除非加载本地资源跨域）|
| `allowRunningInsecureContent` | false | **false** | 必须 false |
| `experimentalFeatures` | false | **false** | 除非确实需要 |
| `preload` | `null` | **'/preload.js'** | 你的 preload 入口 |
| `backgroundColor` | `#000` | `#fff` 或主题色 | 影响白屏闪烁 |
| `show` | true | **false** | false + `ready-to-show` 时再 show |

### 多窗口管理：WindowManager 模式

**反面案例**（散落式管理）：
```typescript
// ❌ 反例
let mainWindow: BrowserWindow | null
let editorWindow: BrowserWindow | null
let toolWindow: BrowserWindow | null
// ... 越来越多变量散落各处
// 难以集中查询、易内存泄漏、不可扩展
```

**正面方案**（WindowManager 模式）：
```typescript
// ✅ 正例
class WindowManager {
  private windows = new Map<WindowName, BrowserWindow>()
  
  create(name: WindowName, options: BrowserWindowConstructorOptions): BrowserWindow {
    const existing = this.windows.get(name)
    if (existing && !existing.isDestroyed()) {
      existing.focus()
      return existing
    }
    const win = new BrowserWindow(options)
    win.on('closed', () => this.windows.delete(name))
    this.windows.set(name, win)
    return win
  }
  
  get(name: WindowName) { return this.windows.get(name) }
  getAll() { return Array.from(this.windows.values()) }
  broadcast(channel: string, payload: any) {
    this.windows.forEach(w => w.webContents.send(channel, payload))
  }
}
```

### 窗口状态持久化（位置 / 大小 / 最大化）

```typescript
import Store from 'electron-store'

const store = new Store<{ mainWindow: WindowState }>()

interface WindowState {
  x?: number
  y?: number
  width: number
  height: number
  isMaximized?: boolean
}

function createMainWindow() {
  const saved = store.get('mainWindow', { width: 1200, height: 800 })
  
  // ⚠️ 防"上次最大化在 4K，这次只有 1080p"问题
  const bounds = ensureInScreen(saved)
  
  const win = new BrowserWindow({
    x: bounds.x,
    y: bounds.y,
    width: bounds.width,
    height: bounds.height,
    show: false,
    webPreferences: { /* ... */ }
  })
  
  if (saved.isMaximized) win.maximize()
  
  // 关闭时持久化
  win.on('close', () => {
    if (win.isDestroyed()) return
    store.set('mainWindow', {
      ...win.getBounds(),
      isMaximized: win.isMaximized()
    })
  })
  
  return win
}
```

### 单实例锁 + 多产品形态

```typescript
const gotLock = app.requestSingleInstanceLock()

if (!gotLock) {
  app.quit()
} else {
  app.on('second-instance', (event, argv, workingDirectory) => {
    // 第二份启动时聚焦已有窗口
    const main = windowManager.get('main')
    if (main) {
      if (main.isMinimized()) main.restore()
      main.focus()
    }
    
    // Windows 协议唤起会通过 argv 传 URL
    if (process.platform === 'win32') {
      const protocolArg = argv.find(arg => arg.startsWith('notebook://'))
      if (protocolArg) handleProtocol(protocolArg)
    }
  })
}

// macOS 协议唤起走 open-url
app.on('open-url', (event, url) => {
  event.preventDefault()
  handleProtocol(url)
})

// USER_ROLE 多产品
const USER_ROLE = process.env.USER_ROLE || 'student'  // student / teacher
const themeConfig = USER_ROLE === 'teacher' 
  ? { titleSuffix: '教师端', primary: '#dc2626' }
  : { titleSuffix: '学生端', primary: '#2563eb' }
```

## tutor-electron-student 源码对照

### tutor 的 WindowManager（核心实现）

> 来自 `/Users/leo/codeSpace/work/tutor-electron-student/platforms/electron/app/window/window-manager.ts`

tutor 的 WindowManager 采用了**枚举 + Map**的中心化设计。窗口枚举集中定义在 `window-name.ts`：

```typescript
// platforms/electron/app/window/window-name.ts
export enum WindowName {
  Main = 'main',
  SignIn = 'signin',
  Shared = 'shared',
  Crash = 'crash',
  Update = 'update'
}
```

WindowManager 负责所有窗口的创建、获取、销毁、状态查询。整个应用**只持有一个 WindowManager 实例**，任何模块要操作窗口都通过它。

### tutor 的单实例锁 + 协议唤起处理

> 来自 `/Users/leo/codeSpace/work/tutor-electron-student/platforms/electron/main.ts` 第 138-159 行

```typescript
app.on('second-instance', (event, argv) => {
  log.info(`[Protocol] [${productType}] second-instance, argv: ${argv}`);
  if (!application) return;
  
  if (process.platform !== 'darwin') {  // 非 macOS 走 argv
    switch (productType) {
      case ProductType.TutorAdmin:
        searchAuxiliaryToolParam(argv);
        break;
      case ProductType.TutorStudent:
      case ProductType.TutorCollie:
      case ProductType.TutorHusky:
        searchSchemeLaunchStrParam(argv);
        break;
    }
  }
  application.reloadMainWindow();
  application.focus();
});

app.on('open-url', (event, urlStr) => {  // macOS 走 open-url
  log.info(`[Protocol] [${productType}] open-url:`, urlStr);
  switch (productType) {
    case ProductType.TutorAdmin:
      setAuxiliaryToolParam(urlStr);
      break;
    case ProductType.TutorStudent:
    case ProductType.TutorCollie:
    case ProductType.TutorHusky:
      setSchemeLaunchStrParam(urlStr);
      break;
  }
});
```

**解读**：
1. **5 种产品形态**通过 `ProductType` 枚举 + 同一份代码区分
2. **协议唤起的双重处理**：macOS 走 `open-url`，Windows / Linux 走 `second-instance + argv`，这是教科书级 cross-platform 写法
3. **`application.reloadMainWindow()` + `focus()`**：唤起时主动刷新内容（防止旧状态）+ 聚焦
4. **`searchSchemeLaunchStrParam` 命名**：可以看出 tutor 工程化非常重视代码可读性

### tutor 的多产品启动脚本

> 来自 `/Users/leo/codeSpace/work/tutor-electron-student/package.json`

```json
{
  "scripts": {
    "serve": "pnpm clean && pnpm copy-static && cross-env USER_ROLE='student' pnpm serve:dev",
    "serve:student": "pnpm clean && pnpm copy-static && cross-env USER_ROLE='student' pnpm serve:dev",
    "serve:mentor":  "pnpm clean && pnpm copy-static && cross-env USER_ROLE='mentor' pnpm serve:dev",
    "serve:admin":   "pnpm clean && pnpm copy-static && cross-env USER_ROLE='admin' pnpm serve:dev",
    "serve:collie":  "pnpm clean && pnpm copy-static && cross-env USER_ROLE='collie' pnpm serve:dev",
    "serve:husky":   "pnpm clean && pnpm copy-static && cross-env USER_ROLE='husky' pnpm serve:dev"
  }
}
```

**解读**：
1. **5 种产品共享同一个 `serve:dev` 脚本**，仅通过 `USER_ROLE` 环境变量区分
2. `cross-env`：跨平台设置环境变量（Win 上 `USER_ROLE=xxx command` 语法不对）
3. 每次启动都先 `clean + copy-static`：保证产物干净

## 关键代码示例

完整的 WindowManager + 多产品 + 状态持久化骨架：

```typescript
// platforms/electron/app/window/window-name.ts
export enum WindowName {
  Main = 'main',
  Editor = 'editor'
}

// platforms/electron/app/window/window-manager.ts
import { BrowserWindow, type BrowserWindowConstructorOptions, screen } from 'electron'
import { WindowName } from './window-name'

interface WindowState {
  x?: number; y?: number; width: number; height: number; isMaximized?: boolean
}

export class WindowManager {
  private windows = new Map<WindowName, BrowserWindow>()

  /** 创建或聚焦窗口 */
  createOrFocus(name: WindowName, options: BrowserWindowConstructorOptions, urlOrFile: { url?: string; file?: string }): BrowserWindow {
    const existing = this.windows.get(name)
    if (existing && !existing.isDestroyed()) {
      if (existing.isMinimized()) existing.restore()
      existing.focus()
      return existing
    }
    return this.create(name, options, urlOrFile)
  }

  private create(name: WindowName, options: BrowserWindowConstructorOptions, urlOrFile: { url?: string; file?: string }): BrowserWindow {
    const win = new BrowserWindow({
      show: false,
      webPreferences: {
        contextIsolation: true,
        nodeIntegration: false,
        sandbox: true,
        ...options.webPreferences,
      },
      ...options,
    })
    win.once('ready-to-show', () => win.show())
    win.on('closed', () => this.windows.delete(name))
    if (urlOrFile.url) win.loadURL(urlOrFile.url)
    else if (urlOrFile.file) win.loadFile(urlOrFile.file)
    this.windows.set(name, win)
    return win
  }

  get(name: WindowName) { return this.windows.get(name) }
  getAll() { return Array.from(this.windows.values()) }
  
  /** 跨窗口广播 */
  broadcast(channel: string, payload?: unknown) {
    this.windows.forEach(w => {
      if (!w.isDestroyed()) w.webContents.send(channel, payload)
    })
  }
}

/** 边界校正：防止窗口出现在屏幕外 */
export function ensureInScreen(state: WindowState): WindowState {
  const display = screen.getPrimaryDisplay()
  const { width: sw, height: sh } = display.workAreaSize
  return {
    x: typeof state.x === 'number' ? Math.max(0, Math.min(state.x, sw - state.width)) : undefined,
    y: typeof state.y === 'number' ? Math.max(0, Math.min(state.y, sh - state.height)) : undefined,
    width: Math.min(state.width, sw),
    height: Math.min(state.height, sh),
    isMaximized: state.isMaximized
  }
}
```

## ⚠️ 常见坑点

1. **`ready-to-show` 在 `loadURL` 之前注册**：否则可能错过事件（虽然实际上 Electron 会延迟触发）
2. **`closed` 事件后窗口对象不能用**：所有 `.send` / `.focus` 都会报错。要 `if (!win.isDestroyed())` 校验
3. **多 BrowserWindow 不共享 storage / cookie**：每个是独立 Chromium 实例。共享要用同一个 `session.defaultSession`
4. **macOS dock 行为**：关闭主窗后 app 不退出（点 dock 还能恢复），要在 `activate` 事件里重建窗口
5. **窗口位置持久化要考虑多显示器拔插**：上次在副屏，这次副屏没了，要校正到主屏
6. **`hide()` vs `close()` 在 Mac 上不一样**：很多 macOS app 点 X 是 hide（保留在 dock），需要 `before-quit` 才真退出。tutor 用了 `addQuitEventListener` 区分这两种场景

## 推荐资源

- [BrowserWindow API](https://www.electronjs.org/docs/latest/api/browser-window) — 完整 API 必查
- [Window Customization](https://www.electronjs.org/docs/latest/tutorial/window-customization) — 无边框 / 透明 / 永远置顶
- [app.requestSingleInstanceLock](https://www.electronjs.org/docs/latest/api/app#apprequestsingleinstancelock) — 单实例锁
- [Application Lifecycle](https://www.electronjs.org/docs/latest/api/app#events) — 完整生命周期事件
