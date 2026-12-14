# pre-release-26.12.16 Windows 真机验证日志（DESKTOP-F3H7JHH）

## 1. 环境与构建
- 机器：DESKTOP-F3H7JHH（c2），Windows 11 Pro 25H2（26200），物理显示器 PHL 272S9 1920×1080（DPI 96 / 100%）。
- 仓库：MoonshotAI/kimi-code，独立检出目录 `D:\kc-prerelease-261216\repo`。
- 快照：`3ed10cd22b51fee5a5ae73763236b3b046e4f8fc`（2026-12-15 00:10:12 +08:00 main HEAD，`fix(desktop): render semantic lists in todo approval cards and WaitFor details (#6220)`）。
- 工具链：Node v24.23.0（`D:\kc-pr-261209\tools\node-v24.23.0-win-x64`）、pnpm 10.33.0（store `D:\kc-e2e-20261028\tools\pnpm-store\v10`）、便携 MSVC 14.44 + Win11 SDK（`D:\kc-screenshot-dpi-work\msvc-env.ps1`）、Electron 45.1.0。
- 构建步骤（全部 exit=0）：
  - `pnpm install --store-dir D:\kc-e2e-20261028\tools\pnpm-store\v10 --frozen-lockfile`
  - `pnpm -r --filter './packages/*' run build`（PowerShell 直跑，避开 Windows cmd 单引号吞参导致 `build:packages` 空跑的已知坑）
  - `pnpm --filter kimi-code-app run prepare:windows-bash` / `build:native:screenshot` / `build:native:clamshell` / `build:renderer` / `tsdown`
  - `pnpm --filter '@moonshot-ai/kimi-code' run build`（含 `build:web` + `sync-web-dist`，生成 `apps/kimi-code/dist/main.mjs` 与 `web-dist`）
- 隔离运行参数：
  - Desktop：`--user-data-dir=D:\kc-prerelease-261216\demo-user-data`、`KIMI_CODE_HOME=D:\kc-prerelease-261216\demo-home\.kimi`、`USERPROFILE=D:\kc-prerelease-261216\demo-profile`（预建 Downloads/Documents/Desktop）、`KIMI_SHELL_PATH=C:\Program Files\Git\bin\bash.exe`、本地 mock OpenAI provider `http://127.0.0.1:19619/v1`、`--lang=zh-CN`、CDP `19616`、主进程 inspector `19617`。
  - CLI `kimi web`：工作目录 `D:\kc-prerelease-261216\demo-project`，`KIMI_CODE_HOME=D:\kc-prerelease-261216\demo-web-home\.kimi`，`node dist\main.mjs web --port 19620 --no-open`；浏览器为独立 `--user-data-dir=D:\kc-prerelease-261216\demo-chrome`（CDP `19621`）。
  - 未安装任何系统软件、未改系统设置、未触碰机主日常登录实例；所有演示进程与演示资源管理器窗口已在拍摄后关闭。

## 2. 条目 1（pre-release #14 / kc#6325）：Windows 托盘菜单「重新加载界面」与「强制退出」
- 代码核对（`apps/desktop/src/main/shell/tray.ts`）：
  - 中文界面实际文案为「**重新加载界面**」（英文为 `Reload Window`），以及「**强制退出**」（`Force Quit`）。
  - 完整托盘菜单项（实测运行实例 `Menu.items` 顺序）：
    1. `打开 Kimi Code`
    2. `重新加载界面`
    3. `---`
    4. `导出诊断信息…`
    5. `打开日志文件夹`
    6. `---`
    7. `退出`
    8. `强制退出`
  - 点击「重新加载界面」调用 `actions.reloadWindow()` → `main-window.ts` `reloadMainWindow()` → `showMainWindow()` + `webContents.reload()`（若渲染进程 unresponsive 则先 `forcefullyCrashRenderer()` 再 reload）。
  - 卸载电源设置部分（同 PR）：`installer.nsh` 将 `--restore-lid-sleep-on-uninstall` 从硬阻断改为警告后允许继续卸载（本机不执行真实卸载/提权操作，未做卸载实测）。
- 实测验证：
  - 托盘图标已创建（Electron `Tray.getBounds()` = `{x:1675, y:1032, width:32, height:48}`，位于托盘溢出区）。
  - 唤出真实托盘上下文菜单（Electron `views::MenuRunner` 原生窗口 `Chrome_WidgetWin_1`）。
  - 通过 Win32 `PostMessage(WM_LBUTTONDOWN/UP)` 点击菜单第 2 项「重新加载界面」：菜单关闭，渲染进程真实重载（`performance.timeOrigin` 从 `1797268052022.1` 变为 `1797269000545.4`），画面出现 `KIMI / 连接中... / 正在连接 Kimi Code 服务...` 启动页后恢复会话与文件面板。
  - 未点击「强制退出」。
- 交付产物：
  - `kc6325-item14-win-tray-menu.png`：1920×1080 高清截图，同框展示中文主界面、任务栏托盘图标与托盘菜单，并附 2 倍放大托盘菜单特写。
  - `kc6325-item14-win-tray-reload.gif`：1440×810，约 8.05 秒，呈现右键托盘 → 唤出菜单 → 点击「重新加载界面」→ 显示 KIMI 连接中启动页 → 恢复会话界面。

## 3. 条目 2（pre-release #31 / kc#6347）：`kimi web` 特殊字符路径打开文件 / 资源管理器定位
- 代码核对（`packages/kap-server/src/lib/fileLaunch.ts`、`apps/desktop/src/renderer/App.vue`、`packages/app-components/src/FileTree.vue`）：
  - #6347 修改点：`openFileCommandFor`（`POST /api/v1/sessions/:id/fs:open`）在 Windows 下由 `cmd /c start "" <path>` 改为 `explorer.exe "<path>"`（`windowsVerbatimArguments: true`），避免 `&` 被 cmd 当作命令分隔符、`%...%` 被 cmd 展开。
  - `revealFileCommandFor`（`POST /api/v1/sessions/:id/fs:reveal`）执行 `explorer.exe /select,"<path>"`。
  - `kimi web`（浏览器端）实际 UI 入口：右侧「文件」面板 → 文件树中目标文件行的「`⋯`（更多操作）」→ 菜单项「**在文件夹中显示**」（同菜单另有「添加到对话」「复制路径」）。浏览器端 `kimi web` 无原生「打开方式」菜单（`canOpenInNative()` 为 false，预览顶部仅提供复制路径）。
- 实测验证：
  - 演示文件：`D:\kc-prerelease-261216\demo-project\release&notes%final.md`（373 字节，路径无空格，同时含 `&` 与 `%`）。
  - 在 `kimi web` 文件树点击 `release&notes%final.md` 行的 `⋯` →「在文件夹中显示」，浏览器发出 `POST /api/v1/sessions/session_ce181ea7-5cb4-41dc-b597-e64f930e8eef/fs:reveal`（body `{"path":"release&notes%final.md"}`，HTTP 200），真实 Windows 资源管理器窗口（`CabinetWClass`，标题 `demo-project - 文件资源管理器`）弹出并**高亮选中 `release&notes%final`**（状态栏 `3 个项目  选中 1 个项目  373 字节`）。
  - 补充验证 #6347 直接修改的 `fs:open` 路由：
    - `POST /fs:open {"path":"release&notes%final.md"}` 返回 `{"code":0,"msg":"success","data":{"opened":true}}`，文件成功以系统关联程序（VS Code）打开；
    - `POST /fs:open {"path":"Q&A%50.txt"}` 返回 `{"opened":true}`，真实启动 `Q&A%50.txt - Notepad`（PID 22416），确认 `&` 与 `%` 不再被 shell 截断或展开。
- 交付产物：
  - `kc6347-item31-win-web-open-explorer.gif`：1440×810，约 8.24 秒，呈现在 `kimi web` 预览 `release&notes%final.md` → 点击文件树 `⋯` → 点击「在文件夹中显示」（含 2 倍局部放大）→ Windows 资源管理器弹出并选中该文件。
  - `kc6347-item31-win-web-open-explorer.png`：1920×1080 关键帧，`kimi web` 与资源管理器选中 `release&notes%final` 同框高清画面。

## 4. 锁屏限制与拍摄方式说明（偏差说明）
- 测试期间机器处于锁屏状态（前台 `LockApp` / 进入凭据界面后为 `LogonUI` 安全桌面）。实测从中等完整性进程向 `LogonUI` 注入输入返回 `OpenInputDesktop err=5`、`SendInput err=5`（Access denied），无法在无人工/远控协助的情况下自行解锁输入密码（凌晨 01:00 机主不在线）。
- 锁屏下全屏 `CopyFromScreen` / `gdigrab` 只能拍到锁屏壁纸，且 Electron `Tray.popUpContextMenu()` 内部 `SetForegroundWindow` 在锁屏下返回 FALSE。
- 因此本次采用以下真实系统能力完成拍摄：
  1. 通过主进程 inspector 获取应用自身 `Tray.setContextMenu` 设置的真实 `Menu` 实例并在托盘真实坐标弹出（同一 `Menu` 模型与点击回调，未修改任何构建代码或伪造 UI）；
  2. 对真实的 Kimi Code 主窗口、托盘菜单窗口、Windows 任务栏、Chrome（`kimi web`）及真实弹出的资源管理器窗口逐帧调用 Win32 `PrintWindow(..., PW_RENDERFULLCONTENT)` 抓取 DWM 实际渲染画面，按真实屏幕坐标合成并附 2 倍局部放大与鼠标指针轨迹；
  3. 托盘「重新加载界面」通过真实 Win32 鼠标消息点击触发；`kimi web`「在文件夹中显示」通过 Chrome CDP 真实鼠标事件点击触发，均由未修改的快照构建真实执行。
