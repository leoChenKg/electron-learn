# Refresh Log · 知识刷新记录

> 本目录存放每次"知识刷新"的记录，用于对抗 Electron / Chromium / 工具链演进带来的规划腐化。

## 为什么 Electron 项目需要定期 Refresh

Electron 是**节奏稳定**的桌面端领域（不像 AI Agent 月月新模型），但仍持续演进：

- **Electron 大版本**：约 4 个月一次（每年 3 个主版本）
- **Chromium**：6 周一次（Electron 跟随）
- **electron-builder / electron-updater**：季度迭代
- **行业最佳实践**：VSCode / Slack / Figma / 飞书等大厂半年一次重要分享
- **生态工具**：electron-vite / electron-forge / napi-rs / better-sqlite3 不定期重要更新

**如果规划静态，6 个月后你可能在学过时的 API**（比如 BrowserView 在 Electron 30+ 已被 WebContentsView 取代）。

## 机制概览

| 维度 | 说明 |
|---|---|
| **频率** | **每 3 个月** 或 每次 Phase 归档后（比 AI Agent 的 2 个月更慢） |
| **触发** | 强制（到期 / 归档） · 定期 · 按需 · Electron 主版本跨越 |
| **方法** | 必须使用 WebSearch/WebFetch，不凭印象 |
| **等级** | L1 小改自动应用 / L2 需确认 / L3 需讨论 |
| **影响范围** | **只影响未来 Phase**，已归档的不动 |

## 完整工作流

详见 `.claude/skills/spec-driven-learning/SKILL.md` 的"阶段四：知识刷新（Refresh）"。

## 本目录文件

- `refresh-template.md` — 刷新报告模板
- `YYYY-MM-DD-refresh.md` — 每次刷新产出

## Electron 专属的调研信息源清单

每次 Refresh 至少覆盖以下信息源：

### 官方发布（季度变化）
- [Electron Releases](https://github.com/electron/electron/releases)
- [Electron Blog](https://www.electronjs.org/blog)
- [Chromium Release Notes](https://chromereleases.googleblog.com/)
- [Node.js Releases](https://nodejs.org/en/about/previous-releases)

### 构建工具 / 工具链 Changelog
- [electron-vite Releases](https://github.com/alex8088/electron-vite/releases)
- [electron-forge Releases](https://github.com/electron/forge/releases)
- [electron-builder Releases](https://github.com/electron-userland/electron-builder/releases)
- [electron-updater Releases](https://github.com/electron-userland/electron-builder/releases?q=electron-updater)
- [@electron/asar Releases](https://github.com/electron/asar/releases)
- [@electron/notarize Releases](https://github.com/electron/notarize/releases)
- [napi-rs Releases](https://github.com/napi-rs/napi-rs/releases)
- [better-sqlite3 Releases](https://github.com/WiseLibs/better-sqlite3/releases)
- [Drizzle ORM Releases](https://github.com/drizzle-team/drizzle-orm/releases)

### 安全公告
- [Electron Security Advisories](https://github.com/electron/electron/security/advisories)
- [GitHub Advisory Database - Electron](https://github.com/advisories?query=ecosystem%3Anpm+package%3Aelectron)

### 行业最佳实践（半年一次）
- VSCode Blog: <https://code.visualstudio.com/blogs>
- Slack Engineering: <https://slack.engineering/>
- Figma Engineering: <https://www.figma.com/blog/section/engineering/>
- Linear Engineering: <https://linear.app/blog/category/engineering>
- 1Password Engineering: <https://blog.1password.com/category/engineering/>

### 国内桌面端实践
- 飞书技术团队: <https://lark-tech.feishu.cn/>
- 字节跳动技术团队
- 知乎「Electron」话题热门回答
- 掘金「Electron」标签热门文章

### 招聘市场信号
- BOSS 直聘 / LinkedIn 的 "Electron 高级开发 / 桌面端开发" JD 采样
- 大厂公开 JD（字节 / 腾讯 / 阿里 / 美团 / 快手 / 网易 / 字节飞书 / 大疆 / 小红书）

### 复刻基线（必查）
- `/Users/leo/codeSpace/work/tutor-electron-student/` 的依赖是否升级
- tutor 是否有新模块 / 新最佳实践需要纳入

---

## 强制刷新触发条件

只要任一条件满足，就必须执行 Refresh：

1. `next_refresh_due` 已到期（每 3 个月）
2. Phase 归档后准备开启下一 Phase（如果距离上次 ≥ 3 个月）
3. **Electron 发布主版本**（如 34 → 35）
4. **Chromium 发现重大安全漏洞**（影响所有 Electron 用户）
5. **关键依赖发布破坏性更新**（如 electron-builder 大版本）
6. 用户主动触发

---

## 历史 Refresh 记录

| 日期 | 触发原因 | L1 数 | L2 数 | L3 数 | 文件 |
|---|---|---|---|---|---|
| 2026-05-18 | 项目初始化（不算真实 Refresh） | - | - | - | - |
