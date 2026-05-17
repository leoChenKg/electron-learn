# Spec: Electron 多进程架构

## 一句话定义

Electron = **1 个 Node.js 主进程** + **N 个 Chromium 渲染进程** + **N 个 Preload 隔离层** + **可选 Utility / GPU 子进程**，通过 IPC 通信。

## 与前端已知概念的对比

| 前端概念 | 对应的 Electron 概念 | 关键差异 |
|---|---|---|
| `Browser` 进程 + `Tab` 进程 | 主进程 + 渲染进程 | Electron 渲染进程能装 Node（默认禁用）|
| `Service Worker` | Utility Process | Utility Process 是 Node 环境，Service Worker 是浏览器环境 |
| `Web Worker` | Worker Threads（Node 内置）| Web Worker 不能访问 DOM/Node，Worker Threads 是纯 Node |
| `window.postMessage(targetOrigin)` | `ipcRenderer.send(channel)` | IPC 跨进程，postMessage 同进程 |
| `<iframe sandbox>` | `<webview>` 或 `WebContentsView` | 嵌入网页能力，但安全模型差异大 |
| `localStorage` | `electron-store` | localStorage 只在渲染层；electron-store 跨进程 |
| 单页应用 | 多窗口 = 多个独立渲染进程 | 每个 BrowserWindow 是独立 Chromium 实例 |

> **关键认知**：你写 React 应用只关心一个"渲染进程"，但 Electron 还有一个**幕后老板（主进程）+ 翻译官（preload）**。三者各管一摊，不能越界。

## 完整解释

### 为什么 Electron 是多进程

Electron = Chromium + Node.js。Chromium 本身就是多进程（每个 tab 独立进程隔离崩溃和安全），Electron 继承了这套架构。

| 进程 | 运行环境 | 能力 | 典型职责 |
|---|---|---|---|
| **Main（主进程）** | Node.js | 完整 Node API + Electron 主进程 API（app / BrowserWindow / Menu / Tray / globalShortcut） | 窗口生命周期、原生交互、文件 IO、网络请求（可选）|
| **Renderer（渲染进程）** | Chromium | 完整 DOM API + 受限的 Electron API（只读如 `process.versions`） | 跑 React 应用、UI、用户交互 |
| **Preload（预加载脚本）** | Chromium 但有 Node | 可访问 Node + Electron Renderer API + DOM | **安全桥**：把主进程能力通过 `contextBridge` 暴露给渲染层 |
| **Utility Process** 🆕 | Node.js | 完整 Node API，无 Electron API | CPU 密集任务（如 SQLite 操作 / 视频转码），主进程 fork 出来 |
| **GPU Process** | Chromium 内部 | 不可控 | GPU 渲染，崩溃要监听 `gpu-process-crashed` |

### 进程间通信（IPC）

进程之间通过 **序列化消息** 通信（不能传函数 / DOM）：

```
Renderer 想读文件
   ↓
通过 window.api.readFile(path)（preload 暴露）
   ↓
preload 把请求 ipcRenderer.invoke('file:read', path)
   ↓
Main 进程 ipcMain.handle('file:read', handler) 收到
   ↓
Main 用 fs.readFile 读完返回 Buffer/string
   ↓
经过序列化回到 Renderer
```

### 安全模型：为什么 Electron 这样设计

Electron 默认（**自 Electron 12 起强制**）：
- `contextIsolation: true` → main world 和 isolated world 隔离（防止页面脚本污染 preload）
- `nodeIntegration: false` → 渲染进程不能直接 require Node 模块
- `sandbox: true`（推荐）→ 进一步限制 preload 能用的 Node 模块

**为什么这么严**：因为 Electron 加载的是 HTML/JS，可能加载第三方网页（如嵌入图床），如果让渲染层直接访问 Node，等于让所有 XSS 漏洞都能 `fs.readFile('/etc/passwd')`。

**正确做法**：
1. preload 只暴露**具体功能的 API**（如 `readNoteById`），不暴露通用接口
2. 主进程在 IPC handler 里做**第二次参数校验**（防御性编程）

### 工程化挑战：3 套 TypeScript 配置

| tsconfig | 适用 | 关键配置 |
|---|---|---|
| `platforms/electron/tsconfig.json` | 主进程 + preload | `target: ES2022` + `module: commonjs` + 包含 `electron/main` 类型 |
| `tsconfig.shared.json` | 主+渲共享代码（如类型定义、纯函数）| `target: ES2022` + `module: ESNext` + 不依赖 DOM/Node 特有 API |
| `tsconfig.app.json` | 渲染进程 | `target: ES2022` + `module: ESNext` + 包含 `dom` + `electron/renderer` 类型 |

> tutor 对照：`/Users/leo/codeSpace/work/tutor-electron-student/` 根目录可以看到这 3 个 tsconfig 文件，是教科书级拆分。

## tutor-electron-student 源码对照

> 来自 `/Users/leo/codeSpace/work/tutor-electron-student/platforms/electron/main.ts`

```typescript
// 第 1-20 行：入口的初始化顺序极其讲究
import './init';                              // 1. 适配开发/生产、初始化 backdoor
import 'systeminfo';                          // 2. 系统信息收集
import 'access';                              // 3. 文件权限检查
import 'log';                                 // 4. electron-log 初始化
import { crashLogger } from 'app/crashLogger'; // 5. 崩溃日志
import { BrowserWindow, app } from 'electron';
import { ProductType, getProductProtocol, productType } from 'common/product.service';
import { addQuitEventListener, quitApp } from './app-quit';
import { environment } from './environments/environment';
import { error } from 'electron-log';
import * as log from 'electron-log';

type Application = import('./app/application').Application;

try {
  global.initToLoadedInfo.mainInitBefore = Date.now();
  addQuitEventListener();                     // 必须最先注册退出监听
  ...
```

**解读**：
1. `import './init'` 必须放在所有 electron 相关代码之前，因为它初始化了一些"上下文"（如 backdoor 文件、环境变量解析）
2. 用了 `type Application = import('./app/application').Application` 而非直接 import：这是**延迟加载**技巧，避免应用类在 electron ready 之前加载
3. `try-catch` 包裹整个文件：主进程未捕获异常会导致应用闪退，必须兜底
4. `appReadyEventEmit = Date.now()` + `mainInitBefore = Date.now()`：tutor 在做**启动性能埋点**（Phase 4 性能优化会用到）

### 主进程关键启动代码（第 80-106 行）

```typescript
app.on('ready', async () => {
  global.initToLoadedInfo.appReadyEventEmit = Date.now();
  
  if (global.backdoor.devtool) {
    const { default: debug } = await import('electron-debug');
    debug({ devToolsMode: 'detach' });
    app.on('web-contents-created', (event, webContents) => {
      webContents.once('did-finish-load', () => {
        webContents.openDevTools({ mode: 'detach', activate: false });
      });
    });
  }
  
  const { Application } = await import('./app/application');  // 动态导入
  application = new Application();
  application.init();
});
```

**解读**：
1. `await import(...)` 动态导入 Application 类：进一步延迟模块加载，让 app ready 事件尽快触发
2. `web-contents-created` + `did-finish-load`：每个 webContents（包括嵌入的 BrowserView）加载完都自动开 DevTools，开发体验拉满
3. 主进程的 `await import` 不影响渲染进程，但能让"开应用时"的内存占用更平滑

## 关键代码示例

### 项目最小骨架（基于 electron-vite）

**`electron.vite.config.ts`**

```typescript
import { defineConfig, externalizeDepsPlugin } from 'electron-vite'
import react from '@vitejs/plugin-react'
import { resolve } from 'path'

export default defineConfig({
  main: {
    plugins: [externalizeDepsPlugin()],
    resolve: {
      alias: {
        '@platforms': resolve('platforms')
      }
    }
  },
  preload: {
    plugins: [externalizeDepsPlugin()]
  },
  renderer: {
    resolve: {
      alias: {
        '@': resolve('src')
      }
    },
    plugins: [react()]
  }
})
```

**主进程入口 `platforms/electron/main.ts`**（精简版）

```typescript
import { app, BrowserWindow } from 'electron'
import { join } from 'path'

let mainWindow: BrowserWindow | null = null

app.whenReady().then(() => {
  mainWindow = new BrowserWindow({
    width: 1200,
    height: 800,
    show: false,                                // 等内容 ready 再 show，避免白屏
    webPreferences: {
      preload: join(__dirname, '../preload/index.js'),
      contextIsolation: true,                   // 必须 true
      nodeIntegration: false,                   // 必须 false
      sandbox: true                             // 推荐 true
    }
  })

  mainWindow.once('ready-to-show', () => {
    mainWindow?.show()
  })

  // 开发环境加载 vite dev server，生产环境加载本地 html
  if (process.env.ELECTRON_RENDERER_URL) {
    mainWindow.loadURL(process.env.ELECTRON_RENDERER_URL)
  } else {
    mainWindow.loadFile(join(__dirname, '../renderer/index.html'))
  }
})

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit()
  }
})
```

**Preload `src/preload/index.ts`**

```typescript
import { contextBridge, ipcRenderer } from 'electron'

const api = {
  hello: () => 'Hello from preload!',
  ping: (): Promise<string> => ipcRenderer.invoke('app:ping')
}

if (process.contextIsolated) {
  try {
    contextBridge.exposeInMainWorld('api', api)
  } catch (error) {
    console.error(error)
  }
} else {
  // @ts-ignore (define in dts)
  window.api = api
}
```

**渲染进程 `src/renderer/src/App.tsx`**

```tsx
import { useState } from 'react'

declare global {
  interface Window {
    api: {
      hello: () => string
      ping: () => Promise<string>
    }
  }
}

export function App() {
  const [pong, setPong] = useState('')

  return (
    <div>
      <h1>{window.api.hello()}</h1>
      <button onClick={async () => setPong(await window.api.ping())}>
        Ping main
      </button>
      <p>{pong}</p>
    </div>
  )
}
```

**主进程注册 IPC handler**

```typescript
import { ipcMain } from 'electron'

ipcMain.handle('app:ping', () => 'pong')
```

## ⚠️ 常见坑点

1. **主进程的 `import` 是同步的，影响启动速度**：tutor 用 `await import(...)` 把 Application 类延迟加载，让 app ready 事件先触发
2. **renderer 进程没有 Node 全局**：`__dirname` / `process.versions.node` / `require` 都不能用（除非你**故意**开 `nodeIntegration: true`，这是反模式）
3. **preload 里的 `require('fs')` 能用但不要暴露原始 fs**：必须包装成具体功能 API
4. **`window.api` 是 contextBridge 暴露的，没有类型提示**：必须自己写 `declare global { interface Window { api: ... } }`
5. **electron-vite 的 dev 模式下，preload 改动需要刷新窗口才生效**：HMR 只对 renderer 工作

## 推荐资源

- [Electron Process Model](https://www.electronjs.org/docs/latest/tutorial/process-model) — 必读
- [Context Isolation](https://www.electronjs.org/docs/latest/tutorial/context-isolation) — 必读
- [Sandbox](https://www.electronjs.org/docs/latest/tutorial/sandbox) — 必读
- [electron-vite](https://electron-vite.org/) — 脚手架文档
- [Electron Security](https://www.electronjs.org/docs/latest/tutorial/security) — **每个 Phase 重读一次**
