# macOS 从零搭建 Electron 开发环境

> 面向 macOS（Apple Silicon / Intel 均适用）、从零开始的完整环境搭建手册。
>
> **预计时间**：1-1.5 小时（顺利情况下）

---

## 0. 先检测你当前的系统

打开"终端"（Terminal）或"iTerm"，粘贴下面整段命令，按回车：

```bash
echo "=== 系统信息 ==="
sw_vers
echo ""
echo "=== Mac 架构 ==="
uname -m    # arm64 = Apple Silicon (M1/M2/M3/M4), x86_64 = Intel
echo ""
echo "=== Shell ==="
echo $SHELL
echo ""
echo "=== 已安装的开发工具 ==="
echo -n "brew: "; command -v brew && brew --version | head -1 || echo "❌ 未安装"
echo -n "git: "; command -v git && git --version || echo "❌ 未安装"
echo -n "node: "; command -v node && node -v || echo "❌ 未安装"
echo -n "pnpm: "; command -v pnpm && pnpm -v || echo "❌ 未安装"
echo -n "python3: "; command -v python3 && python3 --version || echo "❌ 未安装（node-gyp 需要）"
echo -n "xcrun: "; xcrun --version 2>/dev/null && echo "✅" || echo "❌ Xcode Command Line Tools 未安装"
```

根据结果跳到对应步骤。什么都没有？没关系，按 Stage 1-7 一步步来。

---

## Stage 1：安装 Xcode Command Line Tools（必装）

**为什么**：编译 native 模块（如 better-sqlite3）必须有 C++ 工具链。

```bash
xcode-select --install
```

弹窗确认即可，约 1-2 GB 下载。完成后验证：

```bash
xcrun --version
```

---

## Stage 2：安装 Homebrew（macOS 万能包管理器）

**为什么**：后面装的 90% 工具都通过它来装，最省心。

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

安装过程中会提示输入开机密码（不显示字符，正常），回车继续。

### 安装后必做：把 brew 加入 PATH

**Apple Silicon (M1/M2/M3/M4)**：

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
source ~/.zshrc
```

**Intel Mac**：

```bash
echo 'eval "$(/usr/local/bin/brew shellenv)"' >> ~/.zshrc
source ~/.zshrc
```

验证：

```bash
brew --version
```

---

## Stage 3：安装 Node.js + pnpm

### 方案 A（推荐）：用 fnm 管理 Node 版本

```bash
brew install fnm
echo 'eval "$(fnm env --use-on-cd)"' >> ~/.zshrc
source ~/.zshrc

# 安装最新 LTS（当前推荐 Node 20，Electron 34 兼容）
fnm install 20
fnm use 20
fnm default 20

node -v   # 应该是 v20.x.x
npm -v
```

### 方案 B：直接 brew install node

```bash
brew install node@20
brew link node@20 --force
```

### 安装 pnpm（强烈推荐，对应 tutor 用的包管理器）

```bash
brew install pnpm
pnpm -v   # >= 10.0
```

---

## Stage 4：安装 Python（node-gyp 编译需要）

```bash
brew install python@3.12
python3 --version
```

> 即使你不写 Python，编译 better-sqlite3 / native addon 时 node-gyp 会调用 python3。

---

## Stage 5：安装 Git + GitHub CLI（推荐）

```bash
# git 已经在 Xcode Command Line Tools 里
git --version

# 安装 GitHub CLI（方便后续推 release / PR）
brew install gh
gh auth login   # 跟随提示登录 GitHub
```

---

## Stage 6：编辑器配置（Cursor / VSCode）

### Cursor 配置

如果你已经在用 Cursor（基于 VSCode），下面这些插件也适用：

| 插件 | 用途 |
|---|---|
| ESLint | 代码 lint |
| Prettier | 格式化 |
| GitLens | git 增强 |
| Error Lens | 错误高亮 |
| TS / JS importer | 自动 import |
| Console Ninja | 控制台日志可视化（强烈推荐） |
| Path Intellisense | 路径自动补全 |
| Code Spell Checker | 拼写检查 |
| Tailwind CSS IntelliSense（如用 Tailwind）| - |
| UnoCSS（如用 UnoCSS）| - |
| MDX / Markdown All in One | 笔记编辑 |

### 启用 VSCode / Cursor 调试 Electron（重要！）

在你的项目根创建 `.vscode/launch.json`（项目级，每个 Electron 项目都加）：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Electron Main",
      "type": "node",
      "request": "launch",
      "cwd": "${workspaceFolder}",
      "runtimeExecutable": "${workspaceFolder}/node_modules/.bin/electron",
      "runtimeArgs": ["--remote-debugging-port=9223", "."],
      "windows": {
        "runtimeExecutable": "${workspaceFolder}/node_modules/.bin/electron.cmd"
      }
    },
    {
      "name": "Electron Renderer",
      "type": "chrome",
      "request": "attach",
      "port": 9223,
      "webRoot": "${workspaceFolder}",
      "timeout": 30000
    }
  ],
  "compounds": [
    {
      "name": "Electron All",
      "configurations": ["Electron Main", "Electron Renderer"]
    }
  ]
}
```

之后在 Cursor 里按 F5 即可同时调试主进程和渲染进程。

---

## Stage 7：可选但推荐 — 跨平台开发准备

### 7.1 Parallels Desktop 装 Windows 虚拟机

桌面端必须双平台测试。Parallels Desktop（付费）+ Windows 11 ARM（Apple Silicon 可用）是最舒服的方案。

替代：
- **UTM**（免费 / 开源）：性能差但能用
- **VMware Fusion**（个人免费）：稳定但配置麻烦

### 7.2 Apple Developer 账号（Phase 5 用到，可缓申请）

- 个人 $99/年
- 申请 → 等 1-3 天审核 → 在 https://developer.apple.com/account 看到 Team ID

---

## Stage 8：测试 Electron 是否能跑

新建一个目录，跑下面命令验证整套环境：

```bash
mkdir ~/electron-sanity-check && cd ~/electron-sanity-check

# 用 electron-vite 起项目
pnpm create @quick-start/electron@latest my-app --template react-ts
cd my-app
pnpm install

# 启动
pnpm dev
```

应该看到：
- 终端有 vite 启动日志
- 一个 Electron 窗口弹出来，显示 React 默认页面

如果有错：
- `node-gyp` 错 → 回 Stage 1 / Stage 4 检查
- `Cannot find module 'electron'` → 重 `pnpm install`
- 窗口不弹 → 看终端是否报错，常见是 sandbox 权限问题，按报错搜索

---

## Stage 9：克隆 tutor-electron-student（仅作为参考，不修改）

```bash
# 如果你公司有 gerrit 访问权限：
git clone ssh://gerrit.zhenguanyu.com:29418/tutor-electron-student ~/codeSpace/work/tutor-electron-student

# 已经 clone 到 /Users/leo/codeSpace/work/tutor-electron-student/ 的话直接跳过
```

⚠️ **本学习项目期间，你不需要修改 tutor-electron-student，只用它作为复刻参考**。

---

## Stage 10：克隆本学习项目（如果还没）

```bash
cd ~/codeSpace/learns/electron

# 当前目录已就绪，验证一下
ls openspec docs README.md
```

应看到：
- `openspec/project.md`
- `docs/` 下 6 个文件
- `README.md`

---

## 常用别名建议（可选）

加到 `~/.zshrc`：

```bash
alias pd='pnpm dev'
alias pb='pnpm build'
alias pi='pnpm install'
alias prn='pnpm run'

# 进入本学习项目
alias cdele='cd ~/codeSpace/learns/electron'

# 看 tutor 参考
alias tutor='cd ~/codeSpace/work/tutor-electron-student'
```

`source ~/.zshrc` 即生效。

---

## 验证 Checklist

完成后回答全部 yes：

- [ ] `node -v` ≥ v20
- [ ] `pnpm -v` ≥ 10.0
- [ ] `xcrun --version` 输出版本号
- [ ] `python3 --version` 输出 3.x
- [ ] 能从 `pnpm create @quick-start/electron` 起一个项目并 `pnpm dev` 看到窗口
- [ ] Cursor / VSCode 装了至少 5 个推荐插件
- [ ] 项目根有 `.vscode/launch.json`，按 F5 能调试
- [ ] 能访问 `/Users/leo/codeSpace/work/tutor-electron-student/`

全部 yes → 你已经准备好开始 Phase 1 Week 1 了。

去 Cursor 里发一句 `开始执行` 即可。

---

## 常见问题

**Q: 我装了 nvm，能用吗？**
A: 能，但 fnm 比 nvm 快 10 倍以上。不强求换，但下次重装可以考虑。

**Q: 我之前装了 yarn，必须用 pnpm 吗？**
A: 学习项目你愿意可以用 yarn。但 tutor 是 pnpm，Phase 6 复刻时强烈建议保持一致。

**Q: 我的 Node 是 18，需要升 20 吗？**
A: 推荐升。Electron 34+ 内置 Node 20，开发环境最好对齐。

**Q: 装 better-sqlite3 报 node-gyp 错？**
A: 99% 是 Xcode Command Line Tools 没装或 python3 缺失。回 Stage 1/4。

**Q: Apple Silicon Mac 能跑 tutor-electron-student 吗？**
A: 能，但 tutor 用 Electron 10（古老）+ 一些 win-x64 包，install 时可能要折腾。学习时只用它作为代码参考，不必跑起来。

**Q: 我在公司电脑，brew 装不上 / npm 慢？**
A: 公司内网设置代理：
```bash
npm config set registry https://registry.npmmirror.com
pnpm config set registry https://registry.npmmirror.com
```
brew 用清华镜像。
