# Spec: 多产品形态启动模式

## 一句话定义

**一套代码 + 多个产品 brand**：通过环境变量 / 编译时常量 / 运行时配置驱动启动不同 UI、功能集、品牌资源的能力（对齐 tutor 的 `student / mentor / admin / collie / husky` 模式）。

## 与前端已知概念的对比

| 前端概念 | 对应的 Electron 多产品概念 | 关键差异 |
|---|---|---|
| Next.js 多 site（`apps/web` + `apps/admin`）| `USER_ROLE=student` 启动 + 共享 main 进程 | Web 多 site 通常完全独立部署；Electron 共享主进程 |
| 环境变量 `NEXT_PUBLIC_*` | `cross-env USER_ROLE='xxx'` + `process.env.USER_ROLE` | 思路一致 |
| 多主题（dark / light）| 多产品差异远超主题（含功能、菜单、协议名）| 多产品需重启切换 |
| Build target（`--app=admin`）| `pnpm build:admin:mac` 多构建脚本 | Electron 还要打不同安装包 |

## 完整解释

### 为什么要"多产品形态"

`tutor-electron-student` 是个绝佳例子，它一套代码服务 5 种角色：

| ProductType | 用户群 | UI 主题 | 功能集 |
|---|---|---|---|
| **TutorStudent** | 学生 | 蓝色 | 上课 / 看回放 / 答题 |
| **TutorMentor** | 跟课老师 | 绿色 | 看课 / 评价 / 教研 |
| **TutorAdmin** | 内部管理 | 灰色 | 后台操作 / 审核 |
| **TutorCollie** | 班主任 | 橙色 | 管理学生 |
| **TutorHusky** | 销售/运营 | 紫色 | 联系学生 |

**为什么不拆 5 个独立项目**：
- 90% 主进程代码相同（窗口管理、自动更新、协议唤起、IPC、Native Addon）
- 30% 渲染层组件可共享（UI 组件库、登录、设置）
- 拆分维护 5 套 = 5 倍工作量

**怎么实现**：
- **运行时**：`USER_ROLE` 环境变量
- **编译时**：vite `define` / `import.meta.env` 注入常量
- **构建时**：`build:student:mac` 等脚本生成不同安装包（含不同 protocol 名、icon、app name）

### 三层多产品策略

```
┌────────────────────────────────────────────────────────┐
│  1. 运行时层（USER_ROLE 环境变量）                     │
│     - 主进程读 env → 加载不同模块                       │
│     - 渲染进程读 env → 切换 UI 主题                     │
│  ↓                                                     │
│  2. 编译时层（vite define）                            │
│     - 编译时把 __USER_ROLE__ 替换为字符串字面量          │
│     - 配合 tree-shaking 去除其他产品代码                │
│  ↓                                                     │
│  3. 构建时层（electron-builder 配置）                  │
│     - 不同 productName / appId / protocol / icon       │
│     - 输出不同安装包                                    │
└────────────────────────────────────────────────────────┘
```

### Product Service 设计模式

主+渲共享的 `product.service.ts`，集中处理"我是哪个产品"：

```typescript
// platforms/common/product.service.ts
export enum ProductType {
  Student = 'student',
  Teacher = 'teacher',
}

const productConfig = {
  [ProductType.Student]: {
    appName: 'Notebook Student',
    protocol: 'notebook-student',
    primaryColor: '#2563eb',
    titleSuffix: '学生端',
    features: { canEditOthersNotes: false }
  },
  [ProductType.Teacher]: {
    appName: 'Notebook Teacher',
    protocol: 'notebook-teacher',
    primaryColor: '#dc2626',
    titleSuffix: '教师端',
    features: { canEditOthersNotes: true }
  }
} as const

export const productType: ProductType = (process.env.USER_ROLE as ProductType) || ProductType.Student

export function getProductConfig() { return productConfig[productType] }

export function getProductProtocol() { return getProductConfig().protocol }
```

### 多产品 + 协议唤起的协同

tutor 的关键观察：**不同产品有不同的协议名**（如 `tutor-student://` vs `tutor-admin://`）。这样做的好处：

- 同一台电脑可以同时装多个产品，互不干扰
- 协议唤起精确定位到对应产品（不会"我点学生链接结果打开了教师端"）
- 卸载时各管各的注册表

## tutor-electron-student 源码对照

### tutor 的 ProductType 枚举

> 来自 `/Users/leo/codeSpace/work/tutor-electron-student/platforms/common/product.service.ts`

```typescript
export enum ProductType {
  TutorStudent = 'student',
  TutorMentor = 'mentor',
  TutorAdmin = 'admin',
  TutorCollie = 'collie',
  TutorHusky = 'husky',
}

export const productType: ProductType = process.env.USER_ROLE as ProductType

export function getProductProtocol(): string {
  switch (productType) {
    case ProductType.TutorStudent: return 'tutor-student'
    case ProductType.TutorMentor: return 'tutor-mentor'
    case ProductType.TutorAdmin: return 'tutor-admin'
    // ...
  }
}
```

### tutor 主进程协议注册（针对当前产品）

> 来自 `/Users/leo/codeSpace/work/tutor-electron-student/platforms/electron/main.ts` 第 33-50 行

```typescript
const protocol = getProductProtocol();
if (protocol && app.isPackaged) {
  // 检查清除旧协议名（用于历史迁移）
  const isOldProtocolSet = app.isDefaultProtocolClient('tutor-electron-student');
  if (isOldProtocolSet) {
    log.info(`[Protocol] old protocol is set: tutor-electron-student, remove it`);
    app.removeAsDefaultProtocolClient('tutor-electron-student');
  }

  const protocolSet = app.isDefaultProtocolClient(protocol);
  log.info(`[Protocol] ${protocol} protocol is set: ${protocolSet}`);
  if (!protocolSet) {
    log.info(`[Protocol] set protocol: ${protocol}`);
    app.setAsDefaultProtocolClient(protocol);  // 注册协议
  }
}
```

**解读**：
1. **`app.isPackaged` 判断**：只在打包后注册（开发期不注册，避免污染系统）
2. **历史协议迁移**：把旧的统一协议 `tutor-electron-student` 卸载，换成精确的产品协议 `tutor-student` / `tutor-mentor` 等
3. **每次启动都校验**：用户可能手动改了系统协议关联，每次启动重新注册

### tutor 的多产品构建脚本

> 来自 `/Users/leo/codeSpace/work/tutor-electron-student/package.json`

```json
{
  "scripts": {
    "build": "sh package/build.sh",
    "build:student:win":  "pnpm build student win",
    "build:student:mac":  "pnpm build student mac",
    "build:mentor:win":   "pnpm build mentor win",
    "build:mentor:mac":   "pnpm build mentor mac",
    "build:admin:win":    "pnpm build admin win",
    "build:admin:mac":    "pnpm build admin mac",
    "build:collie:win":   "pnpm build collie win",
    "build:collie:mac":   "pnpm build collie mac",
    "build:husky:win":    "pnpm build husky win",
    "build:husky:mac":    "pnpm build husky mac"
  }
}
```

`build.sh` 内部根据 `$1`（product）和 `$2`（platform）：
1. 设置 `USER_ROLE` 环境变量
2. 跑 `pnpm build:main` + `ng build`
3. 用产品对应的 `electron-builder.<product>.json` 配置打包

## 关键代码示例

### 主进程根据产品加载模块（按需 require）

```typescript
// platforms/electron/main.ts
import { productType, ProductType } from '@common/product.service'

app.whenReady().then(async () => {
  // 动态导入：减少初始内存占用
  const { Application } = await import('./app/application')
  const application = new Application()
  await application.init()

  // 不同产品挂不同模块
  if (productType === ProductType.Teacher) {
    const { TeacherDashboardModule } = await import('./app/teacher/dashboard')
    application.register(TeacherDashboardModule)
  }
})
```

### 渲染进程根据产品切换主题

```typescript
// src/renderer/src/main.tsx
import { getProductConfig } from '@common/product.service'

const config = getProductConfig()

document.documentElement.style.setProperty('--primary-color', config.primaryColor)
document.title = config.appName

createRoot(document.getElementById('root')!).render(
  <ProductContext.Provider value={config}>
    <App />
  </ProductContext.Provider>
)
```

### electron-builder 多产品配置

不同产品打包配置 `build/student.config.js`：

```javascript
module.exports = {
  appId: 'com.zhenguanyu.notebook-student',
  productName: 'Notebook Student',
  protocols: [
    { name: 'notebook-student-protocol', schemes: ['notebook-student'] }
  ],
  mac: { icon: 'build/icons/student.icns' },
  win: { icon: 'build/icons/student.ico' }
}
```

构建脚本：

```bash
#!/bin/sh
# package/build.sh
PRODUCT=$1   # student | teacher
PLATFORM=$2  # mac | win

export USER_ROLE=$PRODUCT

# 1. 编译主进程
pnpm exec electron-vite build

# 2. 打包对应产品
pnpm exec electron-builder --$PLATFORM --config build/$PRODUCT.config.js
```

## ⚠️ 常见坑点

1. **`process.env.USER_ROLE` 在渲染进程默认拿不到**：渲染进程的 `process.env` 是 Chromium 的，没有 Node 注入。要用 vite `define` 编译时注入，或通过 preload IPC 读
2. **协议名不能跨产品共用**：否则用户装了 student 端后，再装 teacher 端会冲突
3. **共享 `userData` 目录会乱**：默认 `app.getPath('userData')` = `~/Library/Application Support/<productName>/`，不同产品的 productName 不同会自动隔离，但要确认 productName 配对
4. **多产品的自动更新元数据要分开**：student 用 `latest-student-mac.yml`，teacher 用 `latest-teacher-mac.yml`，不能混
5. **编译时常量 vs 运行时变量的取舍**：
   - 编译时（vite define）：tree-shaking 友好，最终产物干净；但要每个产品独立构建
   - 运行时（env）：一份构建多产品；但产物含所有产品代码（包大小 + 安全风险）
   - tutor 走的是**两者结合**：核心差异编译时，UI 文案运行时
6. **品牌资源（icon / 启动图 / 关于页面）必须分开**：不能"上线后再改"，发版前就要齐
7. **macOS 的 `Application Support` 路径包含 productName**：换 productName 会丢历史数据，必须做迁移逻辑

## 推荐资源

- [Electron Multi-Product 实践（社区文章）](https://medium.com/) — 搜 "electron multi product"
- [electron-builder configuration](https://www.electron.build/configuration/configuration) — 多配置文件
- [Vite define option](https://vite.dev/config/shared-options.html#define) — 编译时常量注入
- [cross-env](https://github.com/kentcdodds/cross-env) — 跨平台环境变量

---

## tutor-electron-student 多产品架构启发清单

阅读 tutor 时要回答这些问题：

- [ ] tutor 的 `ProductType` 在哪些文件被用到？（grep `productType`）
- [ ] tutor 怎么处理"5 套不同 icon"？（看 `build/icons/`）
- [ ] tutor 怎么处理"5 套不同协议名"？（看 `getProductProtocol`）
- [ ] tutor 的自动更新元数据是不是按产品分开的？（看 `electron-builder.*.json`）
- [ ] tutor 的渲染层怎么知道当前产品？（看 `src/app/` 中如何引用 `productType`）

回答完这 5 个问题，你就理解了"企业级 Electron 多产品形态"的全套设计。
