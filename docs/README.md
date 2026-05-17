# Electron 高级开发学习项目 · 文档总览

> 本文档目录是 Phase 无关的**常驻知识库**。
>
> Phase 相关的提案 / 任务 / 规格在 `openspec/changes/` 下。

---

## 项目一句话定位

**从"会写 Electron Hello World"到"能独当一面复刻 `tutor-electron-student` 这种企业级直播教育桌面应用"** 的 6 个月系统化学习项目。

---

## 学习者背景

- **出发点**：前端开发工程师（TS / React 熟练），写过 Electron Hello World 但不懂 IPC 安全模型
- **目标**：6 个月内成为 Electron 高级开发工程师，能独立 owner 一个完整桌面端产品
- **学习强度**：每周 15-20 小时（业余 + 周末）
- **总时长**：6 个月（26 周）

---

## 文档导航

| 文档 | 作用 | 何时读 |
|---|---|---|
| [`01-knowledge-map.md`](./01-knowledge-map.md) | **Electron 完整知识地图**（按层级 + 优先级） | 想看全景 / 找某个知识点位置 |
| [`02-roadmap-6months.md`](./02-roadmap-6months.md) | **6 个月周计划详细路线**（含 tutor 模块对齐） | 月初规划 / 想知道某周学什么 |
| [`03-resources.md`](./03-resources.md) | **优质资源清单**（官方文档 / 教程 / 书 / 博客 / 开源仓库） | 想学某主题时查这里 |
| [`04-tips.md`](./04-tips.md) | **桌面端避坑指南 + 学习方法论** | 卡住 / 心态崩 / 不知道怎么取舍时 |
| [`05-setup-macos.md`](./05-setup-macos.md) | **macOS 环境搭建** | 项目刚开始 / 换电脑时 |
| [`CHANGELOG.md`](./CHANGELOG.md) | **Refresh 产生的文档变更历史** | 想知道规划是怎么演进的 |

---

## 设计原则速览

1. **以复刻 `tutor-electron-student` 为主线** —— 每个 Milestone 都对齐它的一个功能切片
2. **从源码反推知识** —— 别学一堆用不上的 API
3. **架构优先于 API** —— 桌面端坑都在架构层
4. **每周必有产出** —— 代码 + 笔记 + Demo
5. **每月必有 Milestone** —— 可展示的独立项目
6. **安全意识贯穿** —— 每个写法都要问"是否泄漏 Node 能力"
7. **跨平台思维** —— 即使只在 Mac 开发也要考虑 Win 差异

---

## 与 ai-agent 学习项目的关系

本项目结构 fork 自 `/Users/leo/codeSpace/learns/ai-agent/`，但针对桌面端做了如下调整：

| 维度 | ai-agent | electron（本项目） |
|---|---|---|
| Refresh 频率 | 2 个月 | **3 个月**（桌面端稳定） |
| Phase 数 | 6 × 4 周 | **5 × 4 周 + 1 × 6 周** |
| 复刻基线 | 无 | **`tutor-electron-student`** 贯穿 |
| 终极交付 | 5 个独立项目 | 5 个独立项目 + **1 个 tutor-electron-student-pro v1.0** |

---

## 入口顺序推荐

1. 第一次接触：先读 `../README.md`（操作手册）
2. 想了解技术全貌：读 `01-knowledge-map.md`
3. 想知道每周学什么：读 `02-roadmap-6months.md`
4. 环境从零搭建：读 `05-setup-macos.md`
5. 开始干活：去 Cursor 说`查看进度`
