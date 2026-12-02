# kc#5738 Windows 真实构建与非整数缩放截图覆盖层实拍验证日志

- **验证结论**：**通过（PASS）**。在固定 commit `d9284c04e219b06c94dd627815940672811c23c7` 真实 Windows 构建下，开启「辅助功能 → 文本大小 **117%**」（`devicePixelRatio = 1.17`）后，截图覆盖层无 `startup-failed`，按显示器物理像素 `1920×1080` **1:1 冻结对齐、无偏移/无黑边/无缩放错位**；框选区域导出的截图尺寸与物理像素逐位一致。
- **中文图注建议**：Windows 11「文本大小 117%」（devicePixelRatio=1.17）下，Kimi Code 截图覆盖层按 1920×1080 物理像素 1:1 无偏移冻结对齐，框选 960×540 区域像素级精确添加到对话（kc#5738）。

## 1. 环境与构建
| 项目 | 值 |
|---|---|
| 机器 | DESKTOP-F3H7JHH |
| 系统 | Microsoft Windows 11 Pro Build 26300 Version 10.0.26300 |
| 仓库 / Commit | `MoonshotAI/kimi-code` @ `d9284c04e219b06c94dd627815940672811c23c7`（detached HEAD，路径 `D:\kc-pr5738\repo`） |
| Desktop 版本 | 1.5.1（未打包 dev 构建，Electron 45.1.0 / Chromium 156.0.8078.49） |
| 显示器 | 单屏 PHL 272S9（`\\.\DISPLAY1`），物理 `1920×1080` @ 60Hz，显示缩放 100% |
| 非整数缩放设置 | 「设置 → 辅助功能 → 文本大小 → **117%**」（UIA 滑块设置并点击「应用」，注册表 `TextScaleFactor=117`） |
| Electron 实测缩放 | `scaleFactor = 1.1699999570846558`，`devicePixelRatio = 1.17`，逻辑 bounds `1642×924` |
| 构建方式 | PowerShell 直跑 `corepack pnpm -r --filter './packages/*' run build`（exit=0）；便携 MSVC 编译 `screenshot-window-list.exe`（281,088 B，exit=0）、`clamshell`（exit=0）；`build:renderer`（exit=0）；`tsdown`（exit=0）；`prepare:windows-bash`（exit=0） |
| 隔离与免登录 | `KIMI_CODE_HOME` / `LOCALAPPDATA` / `APPDATA` / `TEMP` / `--user-data-dir` 全部指向 `D:\kc-pr5738\...`；`KIMI_DESKTOP_E2E=1`（不弹 DevTools）；独立 CDP `19538` / 主进程 inspector `19539`；本机 mock OpenAI provider `127.0.0.1:18993`（显示名 `Local Mock E2E`），零真实账号/会话/凭证 |

## 2. 原生 `screenshot-window-list.exe configure` 输出与启动日志
主进程在 117% 缩放下多次预热与实拍均成功，共 6 次 `configure` 全部返回 `ok:true`、物理 `monitor: 1920×1080`；全量日志中 `startup-failed` / `native setup failed` / `overlay-placement-unreadable` 命中数 = **0**。

实拍轮（UTC `2026-12-01T18:53:44` ~ `18:53:51`）关键日志：
```text
2026-12-01T18:53:44.556Z INFO  [m10444] [screenshot] phase=capturing elapsed_ms=0 screens=1
2026-12-01T18:53:44.861Z INFO  [m10444] [screenshot] phase=sources-ready elapsed_ms=305 screens=1
2026-12-01T18:53:44.891Z INFO  [m10444] [screenshot] phase=captured elapsed_ms=335 screens=1
2026-12-01T18:53:44.891Z INFO  [m10444] [screenshot] phase=frames-encoded elapsed_ms=335 screens=1
2026-12-01T18:53:44.925Z INFO  [m10444] [screenshot] phase=frame-ready elapsed_ms=369 screens=1
2026-12-01T18:53:44.950Z INFO  [m10444] [screenshot] phase=visible elapsed_ms=394 screens=1
2026-12-01T18:53:49.906Z INFO  [m10444] [screenshot] phase=ok elapsed_ms=5350 screens=1
2026-12-01T18:53:51.540Z INFO  [m10444] [screenshot] native-window=1442598 {"ok":true,"style":67108864,"transitionResult":0,"fullscreenResult":0,"monitor":{"x":0,"y":0,"width":1920,"height":1080}}
2026-12-01T18:53:51.571Z INFO  [m10444] [screenshot] overlay-painted display=281035379 elapsed_ms=115 bounds={"x":0,"y":0,"width":1642,"height":924}
```

原生 `configure` 典型输出（物理像素 `rcMonitor`）：
```json
{"ok":true,"style":67108864,"transitionResult":0,"fullscreenResult":0,"monitor":{"x":0,"y":0,"width":1920,"height":1080}}
```

## 3. 对齐与框选像素核对
1. **冻结帧尺寸与逻辑映射**：`img.shot__frame` 实际像素 `naturalWidth=1920, naturalHeight=1080`；CSS 布局矩形 `1641.0256×923.0769 px`，乘 `1.17` 精确等于 `1920.0×1080.0` 物理像素。
2. **光学抓屏 vs 覆盖层冻结帧**：`System.Drawing.CopyFromScreen` 实抓屏幕（1920×1080）与覆盖层冻结帧逐像素比对：`MAE = 0.0041`，差异像素（通道差 >8）仅 `1055 / 2,073,600`（`0.0509%`），且全部位于右下角任务栏托盘新增 Kimi 图标的 `40×40` 区域，其余整屏像素完全一致（无偏移、无黑边、无缩放错位）。
3. **框选「复制」链路逐位核对**：物理坐标拖拽 `(320,180) → (1280,760)`，覆盖层 CSS 选区 `(273.5043, 153.8462, 820.5128×495.7265)`（×1.17 = 960×580）；点击工具栏「复制」后剪贴板图像为 **`960×580`**，与实拍原图在 `(320,180,960,580)` 裁剪结果逐像素比对：**差异像素 = 0，MaxChannelDiff = 0，MAE = 0**（逐位完全一致）。
4. **框选「添加到对话」实拍链路**：物理坐标拖拽 `(320,140) → (1280,680)`，尺寸徽标 `821 × 462 pt`，按 Enter「添加到对话」后 composer 中附件图像实际尺寸为 **`960×540`**，并显示缩略图与「图片 1」pill。热键触发至覆盖层可见 `493 ms`（主进程 `phase=visible elapsed_ms=394`）。

## 4. 交付物规格
| 文件 | 尺寸 / 规格 | 大小 | SHA-256 |
|---|---|---|---|
| `kc5738-win117-screenshot-overlay.gif` | **1280×720**，**98 帧**（12 fps 真实多帧动画，16:9 无拉伸），时长 **8.16 s** | **0.76 MiB**（799588 B） | `68be3df3d420529e7d68ff1c22e06b81b48d43349544e08cae48e94ce1c54d89` |
| `kc5738-win117-overlay-selection.png` | **1920×1080**（宽 ≥1200px，光学无损抓屏） | 181.0 KiB（185378 B） | `ac8a171257eb48d77552504b9e6ff03fc432ebe237c017ac4da23478afc24539` |
| `kc5738-win117-verification.json` | 结构化指标、日志原文、恢复回读 JSON | — | — |

GIF 动线：Kimi Code 桌面（117% 文本缩放）→ 物理 `Ctrl+Shift+S` 唤起覆盖层冻结全屏 → 放大镜与悬浮高亮 → 拖拽框选 `(320,140)→(1280,680)` → 工具栏与尺寸徽标稳定展示 → Enter「添加到对话」→ composer 出现截图缩略图与「图片 1」pill。

## 5. 收尾清理与系统恢复回读
- 隔离 Electron 经主进程 `app.quit()` 干净退出（`exit=0`），mock LLM 进程已停止；回读残留 Electron 进程数 = **0**，测试端口（18993/19538/19539）监听数 = **0**（仅 2 条内核 `TIME_WAIT`）。
- 临时隔离目录 `user-data` / `localappdata` / `appdata` / `tmp` / `frames` / `kimi-home`（日志已拷入 `D:\kc-pr5738\logs\`）已全部删除。
- **设置恢复回读**：
  - 文本大小：原 `TextScaleFactor = 100` → 实拍 `117` → 恢复回读 **`100`**（经「设置 → 辅助功能 → 文本大小」UIA 滑块恢复并点「应用」）；
  - 任务栏：原 `StuckRects3[8] = 0x02`（自动隐藏 `False`）→ 恢复回读 **`0x02`**（自动隐藏 `False`），全程未改动；
  - 窗口还原：关闭本次打开的「设置」窗口，Edge 恢复至前台；
  - 磁盘：全程未在 C: 拉仓/构建，C: 可用空间 `21.37 GB`（与开工前 `21.4 GB` 一致），D: 可用 `546.83 GB`。
- `D:\kc-pr5738` 保留说明：保留 `repo`（`d9284c04` 源码与构建产物，便于复核/复跑）、`scripts`、`logs`、`shots`、`deliver`、`workspace`；可随时整目录删除。
