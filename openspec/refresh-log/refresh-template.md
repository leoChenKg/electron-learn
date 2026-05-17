# Refresh Log · YYYY-MM-DD

> 复制本文件重命名为 `YYYY-MM-DD-refresh.md` 使用。Electron 项目每 3 个月刷新一次。

## Meta

- **Trigger**: 强制（Phase N 归档后） / 定期（3 个月到期） / 按需 / Electron 主版本跨越
- **Last Refresh**: YYYY-MM-DD（N 天前）
- **Researcher**: AI (based on WebSearch/WebFetch)
- **Scope**: [本次调研覆盖的领域，例如"Electron 35 / electron-vite / 自动更新生态"]

## 调研信息源

| 信息源 | URL / 查询 | 关键信息摘要 |
|---|---|---|
| Electron Blog | `https://www.electronjs.org/blog` | [一句话] |
| Electron Releases | `https://github.com/electron/electron/releases` | [一句话] |
| Chromium Release Notes | `https://chromereleases.googleblog.com/` | [一句话] |
| electron-vite Releases | `https://github.com/alex8088/electron-vite/releases` | [一句话] |
| electron-builder Releases | `https://github.com/electron-userland/electron-builder/releases` | [一句话] |
| @electron/notarize Releases | `...` | [一句话] |
| napi-rs Releases | `...` | [一句话] |
| 安全公告 | `https://github.com/electron/electron/security/advisories` | [一句话] |
| VSCode Blog | `...` | [一句话] |
| Slack Engineering | `...` | [一句话] |
| 飞书技术团队 | `...` | [一句话] |
| 招聘 JD 采样 | `<query>` | [一句话] |
| tutor-electron-student | 本地路径 | [是否依赖升级 / 新模块] |

---

## 识别的增量

### 🆕 N - 新知识点 / 新技术（New）

#### N1. [技术名] · **L2**
- **描述**: [是什么 / 解决什么问题]
- **来源**: [URL]
- **影响位置**: `01-knowledge-map.md` 第 X 层 / `02-roadmap-6months.md` Phase Y Week Z
- **优先级**: ★必学 / ◆重要 / ◇加分
- **建议动作**: [具体修改]

### ⚙️ P - 优先级调整（Priority Shift）

#### P1. [知识点] · **L2**
- **当前**: ★必学
- **建议**: ◆重要（降级原因：已成基础常识 / 被新技术取代）
- **来源**: [证据]

### 📚 R - 资源更新（Resource）

#### R1. [资源名] · **L1**
- **类型**: 博客 / 课程 / 开源项目 / 文档
- **URL**: ...
- **替换/补充**: `03-resources.md` 中的 [旧资源] / 新增到 [章节]

### ⚠️ D - 过时内容（Deprecated）

#### D1. [条目] · **L2**
- **当前位置**: `02-roadmap-6months.md` Week X
- **过时原因**: [API 废弃 / 框架被淘汰 / 模型下线]
- **建议**: 标注 ⚠️ / 替换为 [新内容]

#### 典型例子（参考）
- BrowserView → WebContentsView（Electron 30+）
- `nodeIntegration: true` 反模式越来越多教程标注
- electron-rebuild 已被 `@electron/rebuild` 替换
- `remote` 模块彻底移除（Electron 14+）

### 💼 M - 市场信号（Market）

#### M1. [信号] · **L1**
- **来源**: [招聘 JD / 大厂博客 / 社区讨论]
- **观察**: [看到什么]
- **对规划启示**: [是否需要调整]

#### 典型例子（参考）
- 大量 JD 出现 "Tauri 对比能力" 要求
- "性能优化经验"在中高级岗成为硬指标
- 招聘要求"WebRTC 实战"频率上升

---

## 应用决策

| 编号 | 类型 | 等级 | 决定 | 应用位置 |
|---|---|---|---|---|
| N1 | New | L2 | ✅/❌ | ... |
| ... | | | | |

---

## 下次刷新建议焦点（3 个月后）

- [ ] 关注点 1：[如 Electron 35 是否带来新 API]
- [ ] 关注点 2：[如 napi-rs 是否有重要更新]
- [ ] 关注点 3：[如 招聘市场对 Tauri 替代 Electron 的趋势观察]

---

## 附：本次刷新统计

- WebSearch 次数：N
- 识别增量总数：N + P + R + D + M = 总数
- 实际应用数：X（L1: __ / L2: __ / L3: __）

---

## 与上次 Refresh 的对比（首次 refresh 跳过此节）

| 维度 | 上次 | 本次 | 变化原因 |
|---|---|---|---|
| 推荐 Electron 版本 | 34 | 35 | [新版发布 + 稳定 X 月] |
| 推荐脚手架 | electron-vite | electron-vite | - |
| 复刻基线状态 | 进行中 | 进行中 | - |
