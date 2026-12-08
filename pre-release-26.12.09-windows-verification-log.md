# pre-release-26.12.09 Windows 真机构建与实拍验证日志

- **工单**：#1582976（父工单 #1582964）
- **机器**：`DESKTOP-F3H7JHH`（c2），Windows 11 Pro 25H2（10.0.26300），i7-14700F，32GB RAM，RTX 4060 Ti，单物理屏 1920×1080@100%（DPI 96）
- **快照**：`MoonshotAI/kimi-code` main **`e4497597fbb5a88d72e512a540e57d5ddd5620dd`**（`git rev-parse HEAD` 实测一致）
- **构建目录**：`D:\kc-pr-261209\repo`（detached worktree，C: 未拉仓、未构建）
- **演示项目**：`D:\kc-pr-261209\demo-project`（+ worktree）、`D:\KcDemo\MyProject`
- **交付目录**：`D:\kc-pr-261209\deliver`

---

## 1. 工具链与构建记录

| 组件 | 版本 / 路径 |
| --- | --- |
| Node.js | **v24.23.0**（24.x LTS Krypton，便携版 `D:\kc-pr-261209\tools\node-v24.23.0-win-x64`，满足 `.nvmrc` / `engines >=24.16.0`；未使用旧 24.15.0） |
| pnpm | **10.33.0**（corepack，store `D:\kc-e2e-20261028\tools\pnpm-store\v10`） |
| Electron | 45.1.0（命中既有 electron zip 缓存解包到 D 盘） |
| C/C++ 工具链 | D 盘免 UAC 便携 MSVC 14.44 + Win11 SDK（`D:\kc-screenshot-dpi-work\msvc-env.ps1`） |
| 产品版本 | CLI `2.9.1`（`node apps/kimi-code/dist/main.mjs --version`）、Desktop `1.6.1`（dev） |

### 构建步骤（全部在 D 盘执行，未运行全仓 `pnpm lint` / `oxlint --type-aware`）
1. `corepack pnpm install --store-dir D:\kc-e2e-20261028\tools\pnpm-store\v10 --frozen-lockfile` → 成功。
2. `corepack pnpm -r --filter './packages/*' run build`（PowerShell 直跑，规避 cmd 单引号不剥离问题）→ 成功。
3. `corepack pnpm --filter '@moonshot-ai/kimi-code' run build` → 成功（`dist\main.mjs` 20.36 MB，Web assets 783 entries OK）。
4. `corepack pnpm --filter kimi-code-app run prepare:windows-bash` → 首次直连 `mirror.msys2.org` 的 `gawk-5.4.1-1` 返回 HTTP 403；因 `windows-bash-packages.lock.json` 与既有 `D:\kc-pr5738` 完全一致，复用其 `windows-bash-cache` 后由脚本 SHA256 校验通过：`[windows-bash] prepared 6161 files, 192 executables, 43.5 MiB`。
5. `build:native:screenshot`（`cl.exe` 编译 `main.cpp`）、`build:native:clamshell`、`build:renderer`（vite）、`tsdown`（main/preload，23 files / 8.26 MB）→ 全部 exit=0。
6. 日志：`D:\kc-pr-261209\logs\build-all.log`、`build-desktop-rest.log`、`prepare-windows-bash-retry.log`。

---

## 2. 隔离环境、屏幕状态与实拍方式

- **隔离环境变量**：`HOME` / `USERPROFILE` = `D:\kc-pr-261209\demo-home`，`KIMI_CODE_HOME` = `D:\kc-pr-261209\demo-home\.kimi`，`KIMI_SHARE_DIR` = `D:\kc-pr-261209\legacy-kimi-cli`（避免 `KIMI_CODE_HOME == ~/.kimi` 触发 legacy migration 提示），`APPDATA` / `LOCALAPPDATA` / `TEMP` / `TMP` 均指向 `D:\kc-pr-261209\...`，`KIMI_SHELL_PATH=C:\Program Files\Git\bin\bash.exe`。
- **Desktop 隔离启动**：`electron.exe . --user-data-dir=D:\kc-pr-261209\desktop-user-data --remote-debugging-port=19604 --inspect=19605 --no-first-run`，`KIMI_DESKTOP_E2E=1`（抑制 detached DevTools）。首次启动因重定向后的 `USERPROFILE` 下缺少 `Downloads` Known Folder 导致 `app.getPath('downloads')` 抛错并触发 white-screen watchdog；补齐 `D:\kc-pr-261209\demo-home\Downloads` 后 `ui-ready at=+1489ms` 正常启动。
- **免登录模型**：隔离 `config.toml` 指向本机 OpenAI 兼容 SSE mock（`127.0.0.1:18997`，模型 `demo-local` / 显示名 `Demo Local`），不带入任何真实 token、账号或内部模型名。
- **屏幕与输入状态**：实拍前探针确认 `InputDesktop=Default`、前台为 `LockApp`（Windows 默认锁屏界面），光标探针 `SetCursorPos(960,540)` 成功且未被 GameViewer 泊在 `(47,1)`（无活跃远控输入锁）。实测在 `LockApp` 上点击会切入 `LogonUI` 安全桌面，中等完整性进程无法向安全桌面注入 `SendInput`；因此未强行解锁，改用已验证的锁屏可用通道完成真机实拍：
  - **TUI**：真实 Windows Terminal（`CASCADIA_HOSTING_WINDOW_CLASS`，最大化），按键经 `PostMessage`（可打印字符发 `WM_CHAR`，Tab/方向键/退格/回车发 `WM_KEYDOWN/WM_KEYUP` 至 `Windows.UI.Input.InputSite.WindowClass`）驱动；画面用 `PrintWindow(hwnd, hdc, 2)` 逐帧抓取并裁掉 DWM 8px 隐形边框（1920×1032）。GIF 由 110 个真实抓取帧按实际时间戳经 ffmpeg `palettegen` + `paletteuse` 编码。
  - **Desktop**：真实 Electron 窗口经 CDP（`Input.dispatchMouseEvent` / `Input.insertText` / `Input.dispatchKeyEvent`）交互，`Page.captureScreenshot` 截取 1920×1032 真实渲染画面。
- **副作用与清理**：仅新增 D 盘便携 Node 与上述演示目录；未改系统设置/注册表、未弹 UAC、未动睡眠/网络/飞连，未触碰机主 stable 日常实例；实拍结束后已退出演示 Electron、mock LLM 与 Windows Terminal 进程。

---

## 3. 条目 ①（#23 `[Windows·TUI]`）— kc#6048 / kc#6065

### 3.1 底部栏 worktree 子目录反斜杠 + 双引号自定义状态栏（kc#6048）
- 在 `D:\kc-pr-261209\demo-project` 初始化 git 仓库（含 `packages\foo`、`packages\bar`），先按要求执行 `git worktree add ..\demo-wt -b feat/demo` 验证外部 worktree。
- **代码行为说明**：`footer.ts` 的 `worktree <name>\<subdir>` 徽标由 `IWorktreeService.locate()` 判定为 `managed` 的 worktree 触发（即 `kimi -w <name>` 创建、位于 `$KIMI_CODE_HOME\worktrees\wd_<repo>_<hash>\<name>` 下的工作树）；纯外部 `git worktree add ..\demo-wt` 在底部栏显示为 `…/demo-wt/packages/foo  feat/demo`。
- 因此在 `D:\kc-pr-261209\demo-project\packages\foo` 执行 `kimi -w demo-wt` 创建受管工作树并进入其 `packages\foo` 子目录，底部栏实测显示 **`worktree demo-wt\packages\foo`**（反斜杠 `\` 分隔，`footer.ts` 使用 `path.sep`）。
- **自定义状态栏配置位置说明**：2.9.1 中 `[status_line]` 位于 **`$KIMI_CODE_HOME\tui.toml`**（`config.toml` 仅存放 provider/model/runtime 配置；`kimi doctor tui` 校验通过）。写入含双引号的命令并通过 TUI 内 `/reload-tui` 热加载：
  ```toml
  [status_line]
  command = "node -e \"let s='';process.stdin.on('data',d=>s+=d).on('end',()=>{const j=JSON.parse(s);const p=require('path').relative('D:/kc-pr-261209/demo-home/.kimi/worktrees/wd_demo-project_66b38e034941/demo-wt',j.cwd);console.log('worktree demo-wt'+(p?'\\\\'+p:'')+'  |  custom statusline [quoted] OK  |  '+j.model)})\""
  ```
- 结果：界面输出绿色 `TUI config reloaded.`，底部栏首行实时变为该命令从 stdin JSON（`cwd`、`model`）计算出的 **`worktree demo-wt\packages\foo  |  custom statusline [quoted] OK  |  Demo Local`**，无报错、未静默回退（修复前 Node 转义 `\"` 会导致 cmd.exe 原样传递而失败）。
- **媒体**：`kc6048-item23-windows-footer-statusline.png`（图注：`Windows 底部栏 worktree 子目录使用反斜杠分隔，含双引号的自定义状态栏命令正常执行`）。

### 3.2 输入框 `@` 与 `/add-dir` 盘符绝对路径补全（kc#6065）
- 在同一 TUI 输入框输入 `@D:\kc-pr-261209\`，输入至盘符路径时即弹出目录补全菜单（`tmp/`、`logs/`、`repo/`、`tools/`、`deliver/`，右侧显示 `D:/kc-pr-261209/...`），按 `↓` 高亮 `logs/`、`Tab` 选中补全为 `@D:/kc-pr-261209/logs/` 并继续展开子项。
- 清空后输入 `/add-dir D:\kc-pr-261209\`，`/add-dir` 参数补全同样识别盘符绝对路径并弹出目录列表（`deliver/`、`demo-home/`、`demo-project/`、`demo-wt/` 等），按 `↓` + `Tab` 选中补全为 `/add-dir D:/kc-pr-261209/demo-home/`。
- **媒体**：`kc6065-item23-windows-drive-path-completion.gif`（1440×774，111 帧，8.80s，314,175 B；图注：`Windows TUI 输入框 @ 与 /add-dir 支持盘符绝对路径补全`）。

---

## 4. 条目 ②（#25 `[Windows·Desktop]`）— kc#6048

### 4.1 项目级 MCP 配置路径保留真实字母大小写
- 准备混合大小写项目 **`D:\KcDemo\MyProject`**，写入项目级配置 `D:\KcDemo\MyProject\.kimi-code\mcp.json`（注册真实 stdio MCP server `demo-project-tools`）。
- **重要 UI 差异（如实说明）**：本快照 `e4497597f` 的 Desktop「设置」中**没有独立的「MCP」页签**。实测设置页签为：`通用 / 账户 / 智能体与会话 / 模型供应商 / SSH / 远程控制 / 浏览器 / 工作树 / 插件 / 快捷键 / 关于 / 实验室 / 已归档的会话`；「插件」页仅有 `插件市场 / 我的插件 / 安装自定义插件`，composer `/` 菜单亦无 `/mcp` 命令。项目级 `.kimi-code/mcp.json` 在信任项目后由 Desktop 内置 kap 服务加载。
- **真实验证**：通过 `POST /api/v1/workspaces` 注册并在 UI 点击「信任此项目」后，查询运行中的 Desktop 服务 `GET /api/v1/mcp/servers?cwd=D:\KcDemo\MyProject`，返回（`logs\item25-mcp-servers-api.json`）：
  ```json
  {
    "name": "demo-project-tools",
    "config": { "transport": "stdio", "command": "D:\\kc-pr-261209\\tools\\node-v24.23.0-win-x64\\node.exe", "args": ["D:\\kc-pr-261209\\scripts\\demo-mcp-server.mjs"] },
    "source": "global",
    "origin": "D:/KcDemo/MyProject/.kimi-code/mcp.json",
    "mutable": false
  }
  ```
  `origin` 完整保留 **`KcDemo` / `MyProject`** 大小写（修复前 `canonicalProjectRoot` → `workspaceRootKey` 会将其转为全小写 `d:/kcdemo/myproject/.kimi-code/mcp.json`）。同时进程列表实测 `demo-mcp-server.mjs`（PID 31988）已由 Desktop 会话真实拉起。
- **媒体**：`kc6048-item25-windows-mcp-case.png` 为真实 Desktop `MyProject` 本地会话 + 右侧内置 PowerShell 终端（`PS D:\KcDemo\MyProject>`）实时查询本实例 kap API 的输出：`origin : D:/KcDemo/MyProject/.kimi-code/mcp.json`。另附 `kc6048-item25-windows-settings-tabs-reference.png` 佐证本快照设置页签结构。

### 4.2 工作树列表显示所属项目 + 已删除目录工作树清理
- 在 `MyProject` 下通过 composer「运行环境 → 工作树（基于 main）」创建 2 个真实工作树会话。
- 打开「设置 → 工作树」，实测按所属项目分组显示 **`MyProject`（2 个工作树）**，列出 `Worktree B for inventory`（`kimi/1208-5cbb`）与 `win-path-demo Please confirm this skill is active.`（`kimi/1208-c838`），每行带打开会话与删除按钮。`GET /api/v1/worktrees` 中每项均含 `workspace_id` 与 `workspace_name: "MyProject"`（修复前 `projectByRoot.get(listing.repoRoot)` 因路径形态不一致丢失所属项目）。
- **已删除目录工作树清理实测**：在 `D:\KcDemo\MyProject` 下 `git worktree add ../MyProject-orphan -b feat/orphan`，随后直接删除磁盘目录（`git worktree list` 标记为 `prunable`）；调用 `POST /api/v1/worktrees:remove` `{"path":"D:/KcDemo/MyProject-orphan","delete_branch":true}` 返回 **`{"removed": true, "branch_deleted": true}`**（`logs\item25-orphan-worktree-remove.json`），`git worktree list` 与 `feat/orphan` 分支均被清理干净（验证 `canonical()` 在 `realpath` 失败时回退 `resolve(path)` 的修复）。
- **媒体**：`kc6048-item25-windows-worktree-inventory.png`（图注：`Windows 工作树列表显示所属项目，并支持清理目录已删除的工作树`）。

### 4.3 工作树会话 `@` 查找并激活主仓技能
- 主仓 `D:\KcDemo\MyProject\.agents\skills\win-path-demo\SKILL.md` 准备项目技能 `win-path-demo`（`.agents/skills/win-path-demo` 本身被 git 忽略，不会自动复制进新工作树）。
- 在工作树会话（`kimi/1208-c838`）输入框输入 `@win-path`，补全菜单「技能」分组实时命中主仓技能 **`win-path-demo`（项目）**；回车选中并发送。
- 结果：界面显示 `已创建工作树`，模型正常完成回复，**无 40415 报错**。会话 `wire.jsonl` 实测记录（`logs\item25-skill-activation-wire.json`）：
  - `origin.kind = "skill_activation"`，`skillName = "win-path-demo"`，`skillSource = "project"`；
  - composer mention 路径为斜杠形式 `D:/KcDemo/MyProject/.agents/skills/win-path-demo/SKILL.md`，成功匹配技能目录并重定位至 `.../1208-c838/.agents/skills/win-path-demo/SKILL.md`；
  - 完整 `<skill-loaded name="win-path-demo" trigger="user-slash" source="project">` 指令正文已注入本轮 prompt（对应 `sessionWorktreeState.ts` 的 `checkoutRelocation` 保持输入分隔符风格修复）。
- **媒体**：`kc6048-item25-windows-worktree-skill.png`（图注：`Windows 工作树会话可正常查找并激活主仓技能`）。

---

## 5. Windows 本机定向单测结果（Node v24.23.0）

| 测试套件 | 结果 | 说明 |
| --- | --- | --- |
| `apps/kimi-code`：`footer.test.ts`、`footer-status-line.test.ts`、`registry.test.ts` | **69 passed / 69** | 覆盖 worktree `\` 分隔、双引号 statusline、`/add-dir` 盘符补全 |
| `packages/kap-server`：`worktreeInventory.test.ts`、`worktrees.test.ts` | **44 passed / 1 skipped** | 含已删目录 worktree 清理、所属项目识别、工作树技能激活 |
| `packages/agent-core-v2`：`mcpManagement.test.ts`、`mcpRegistry.test.ts` | **92 passed / 92** | 覆盖项目 MCP 配置路径真实大小写 |
| `packages/node-sdk`：`worktree-session-move.test.ts` | **6 passed / 6** | 会话迁入工作树 |
| `packages/pi-tui`：`test/autocomplete.test.ts`（`node --test`） | **46 passed / 3 failed** | #6065 `native absolute path completion` 等盘符用例全部通过；3 个失败均为本机非管理员无 `SeCreateSymbolicLinkPrivilege`（未开开发者模式）导致 `symlink EPERM` |
| `apps/kimi-code`：`file-mention-provider.test.ts` | **71 passed / 1 failed** | #6065 `completes absolute paths written with native separators or forward slashes` 等用例通过；唯一失败同样为 `symlink EPERM` |

---

## 6. 交付媒体清单与脱敏核查

| 文件 | 尺寸 (px) | 帧数 / 时长 | 字节数 | SHA256 |
| --- | --- | --- | --- | --- |
| `kc6065-item23-windows-drive-path-completion.gif` | 1440×774 | 111 帧 / 8.80s | 314,175 | `03c04da3226b0d4a6f6613123a2b7eb3bfdcff94d94b2067a7b572f305495864` |
| `kc6048-item23-windows-footer-statusline.png` | 1920×1032 | — | 40,251 | `f9b04e79f54518875f8780576b3c8a45477c43ce232ba32012a6b4385af4ba17` |
| `kc6048-item25-windows-mcp-case.png` | 1920×1032 | — | 102,239 | `a71c349f681ec60ad4018bd42cb892f530faad6a75626ceb068b518c3944a6d7` |
| `kc6048-item25-windows-worktree-inventory.png` | 1920×1032 | — | 112,286 | `07f490e795cc90ecb9293a365213dc2136bf1713a037e248e2e5b5b9a6b38232` |
| `kc6048-item25-windows-worktree-skill.png` | 1920×1032 | — | 75,649 | `ed7930c5a3acb5d52686475c21b2a91eb6d5e42bb0c399159b8fff05edeb6dec` |
| `kc6048-item25-windows-settings-tabs-reference.png`（补充参考） | 1920×1032 | — | 93,843 | `e2edd642524482d9c1f57910338a4dac25ffff8b33ebf442013cb1b748b5b522` |

**脱敏核查**：已逐张目视检查全部 PNG 及 GIF 关键帧：
- 无 `Coding Model` 全系、`free-tokens` 等任何内部模型名（模型仅显示隔离 mock 的 `Demo Local`）；
- 无真实个人路径（无 `C:\Users\...`）、无真实账号/邮箱/token/密钥、无隐私会话内容；
- 画面路径仅为演示目录 `D:\kc-pr-261209\...` 与 `D:\KcDemo\MyProject`；终端中的 Bearer 读取命令仅显示环境变量/文件读取表达式，未打印 token 值。
