# CHANGELOG

按版本记录改动，方便下次反查。每一版固定四栏：**现象 / 根因 / 改动文件 / 验证方式**；另有 **未验证项**，用于标明没有实机或真实 Key 验证过的部分。

决策原因不写在这里，写在 [`ADR-001-技术选型.md`](../ADR-001-技术选型.md)。

反查路径：
- 想知道"哪一版改的" → 本文件
- 想知道"为什么这么改、放弃了哪些方案" → ADR
- 想知道"怎么发版" → `发布操作手册.md`（本地，未入库）

---

## 1.0.1 — 托盘图标与退出路径（已并入 1.1.0）

> 状态：已实现并完成打包验证（2026-10-30）。原计划单独发布，最终未单独发版，改动随 1.1.0 一起发布。

### 现象
1. 程序启动后系统托盘没有图标，找不到退出入口，只能任务管理器结束进程。
2. 关闭设置窗口后程序仍在后台运行，但没有任何可见入口。

### 根因
- `main.js` 的 `createTrayIcon()` 用内联 SVG 生成图标；Electron `nativeImage` 不支持 SVG，实测 `isEmpty: true`、尺寸 `0×0`。
- `new Tray(空图标)` 不抛异常，失败被静默吞掉，日志里也没有痕迹。
- 主窗口 `close` 被拦截改为 `hide()`，托盘菜单成为唯一退出路径，而它不可见。
- 没有单实例锁，多开会生成多个隐形托盘，并同时跑定时任务。

### 改动文件
- `main.js`
  - 托盘图标改为 `loadTrayIcon()`：优先 `build/icon.ico`（打包进 asar），逐个降级 `build/icon.png`、内置 base64 PNG；每一步成功/失败都写日志
  - 托盘菜单改为 `buildTrayMenu()`，右键现算：喜欢 / 不喜欢 / 下一个 / 设置 / 退出；当前图已 liked/disliked 时对应项置灰
  - `trayRateImage()` / `trayNextWallpaper()` 复用 `rateImage()` / `changeWallpaper()`，结果通过 `float-hint` 推到悬浮窗，行为与按钮完全一致
  - `requestSingleInstanceLock()`：二次启动唤出已有实例的设置窗口，新进程退出
  - `setupLogging()`：`console.*` 统一落到 `dataRoot/logs/app-YYYY-MM-DD.log`，保留 7 天，Key 脱敏（`sk-*` / `Bearer *` / `?key=*` / `api_key:` 值）
  - 新增 IPC：`open-log-dir` / `get-log-dir`
- `preload.js`：`openLogDir` / `getLogDir` / `onFloatHint`
- `renderer/float.html`：监听 `float-hint`，与按钮点击同一条提示通道
- `renderer/index.html` + `renderer/app.js`：窗口底部"打开日志目录"链接
- `package.json`：`build.files` 加入 `build/icon.ico`、`build/icon.png`，保证 asar 内有图标

### 验证方式
- 开发模式（`npm start`）实跑（Win11，2026-10-30）：
  - 日志：`[托盘] 图标已加载: build\icon.ico (256x256)` → `[托盘] 创建完成`
  - 单实例：先起一个再起第二个 → 新进程退出；日志 `[单实例] 收到第二次启动请求` 一条
  - 日志脱敏：`api_key` 值以 `sk-*` 形式出现时已被替换为 `***`
- 打包产物（`dist\win-unpacked\Driftwall.exe`）实跑：
  - stdout：`[托盘] 图标已加载: ...app.asar\build\icon.ico (256x256)`，图标在 asar 内加载成功
  - `logs\app-YYYY-MM-DD.log` 生成在 exe 同目录；`db/` 落在 `dataRoot`（绿色迁移路径正常）
  - 二次启动：新进程 `second_alive=False`，日志 `[单实例] 收到第二次启动请求，唤出设置窗口` 一条

### 未验证项
- `dist\Driftwall-1.0.0-portable.exe`（portable 外壳）本身尚未双击跑通，验证的是 unpacked exe
- Windows 10 实机
- 托盘图标在 125% / 150% 缩放下的清晰度
- Explorer 重启后托盘图标是否恢复
- 托盘菜单"喜欢/不喜欢/下一个"点击反馈行为（代码层面已确认与悬浮窗按钮复用同一通道，未实机点击验证）

---

## 1.2.0 — 轮流换显示器

> 状态：已随 1.2.0 发布（2026-11-01）。轮换逻辑已用断言验证，多显示器实机交替待用户确认。

### 现象
多显示器用户希望每换一次壁纸就换到下一台屏幕（显示器 1 → 2 → 1 …），而不是固定只更新某一台。

### 改动文件
- `main.js`
  - 新增 `getDisplayRotationOrder()`：按屏幕从左到右、从上到下排序，得到轮换顺序
  - 新增 `readRotationCursor()` / `saveRotationCursor()` / `nextRotateDisplayIndex()`：游标存 `wallpaper_display_cursor`，重启后继续接着轮；显示器数量变化导致游标越界时自动复位
  - `setWallpaper()`：`rotate` 模式下先推进游标，再把本次壁纸设置到对应显示器，并把轮换信息返回给调用方
  - `getDisplayRatio()`：`rotate` 模式只读游标指向的下一台显示器比例（不推进），保证生成的图片比例和目标屏幕一致
  - `changeWallpaper()`：两种来源（预生成库 / 现场生成）都返回 `rotation` 信息
  - 新增 IPC：`get-display-rotation`（下一次换到哪台、顺序列表）、`reset-display-rotation`（游标复位）
  - `set-wallpaper-display`：切到 `rotate` 时把游标归零
- `preload.js`：暴露 `getDisplayRotation` / `resetDisplayRotation`
- `renderer/index.html`：显示器下拉新增「轮流更换」，并加轮流状态区与「从第一台重新开始」按钮
- `renderer/app.js`：轮换状态渲染、复位按钮、换壁纸成功提示带上本次显示器编号
- `test/rotation.check.js`（新增）：轮换游标断言（2 台 / 3 台 / 越界 / 单台 / 进度编号）
- `README.md`：补充 `wallpaper_display_cursor` 与轮流模式说明

### 验证方式
- `node test/rotation.check.js`：2 台交替 `0→1→0→1`、3 台 `0→1→2→0`、越界复位、单台重复、进度编号 `1,2` 全部通过
- `node --check` 三个文件通过；`npm test` 12 项通过

### 未验证项
- 实机连续换壁纸观察两台显示器是否严格交替
- 程序重启后游标是否接着上一次继续
- 拖拽显示器排列顺序改变后的轮换顺序

---

## 1.2.0 — 壁纸按显示器设置

> 状态：已随 1.2.0 发布（2026-11-01）。已实机验证（双显示器，Win + PowerShell）。

### 现象
在「生成与换壁」页把「壁纸生成显示器」设为显示器 2 后，换壁纸仍然只改变显示器 1 的桌面。

### 根因
- 该设置此前只用于 `getDisplayRatio()` 决定生成图片的长宽比，从未参与真正设置壁纸
- `setWallpaper()` 统一调用 `wallpaper` 包，而该包在 Windows 下把 screen 硬编码为主显示器（readme 明确写 "On Linux and Windows it's hard-coded to `'main'`"），所以永远只改主屏
- 启动时识别当前壁纸也用主屏路径，与目标显示器不一致

### 改动文件
- `lib/windows-wallpaper.ps1`（新增）：调用 `IDesktopWallpaper` COM，支持 `list` / `set -Index` / `setall` / `get -Index`，仅依赖系统自带 powershell.exe
- `main.js`
  - 新增 `ensureWindowsWallpaperScript()`：打包后脚本在 asar 内，先释放到 `temp/` 再执行
  - 新增 `listWindowsMonitors()` / `matchWindowsMonitor()`：Electron 显示器是 DIP 坐标，COM 是物理像素，按 `scaleFactor` 换算后匹配（精确位置 →
    唯一尺寸 → 排序位置兜底）
  - 新增 `applyWallpaperToDisplay()`：`all` 走 `setall`，其余只设置目标显示器；任何失败都回退 `wallpaper` 包并写日志
  - `setWallpaper()` 读取 `wallpaper_display` 并按显示器设置，进度提示带上目标显示器名
  - 新增 `getCurrentWallpaperPath()`：启动识别改读目标显示器上的壁纸
  - `generateImage()` 默认值改为 `all`，与设置页保持一致
- `renderer/index.html`：显示器下拉新增「所有显示器（同一张壁纸，默认）」并调整说明
- `renderer/app.js`：保存/回填默认值改为 `all`

### 验证方式
- `lib\windows-wallpaper.ps1 -Action list` 正确枚举 2 台显示器（0: 0,0 1920×1080；1: 1920,303 1920×1080）
- `-Action get` 读回两台显示器各自的壁纸路径，确认两者本就不同
- 对 `-Index 1` 执行 `-Action set` 后：显示器 1 壁纸路径不变，显示器 2 变为新图片 ✅
- `node --check` 三个文件通过；`npm test` 12 项通过

### 未验证项
- 打包产物（asar）内释放脚本并设置壁纸
- 不同缩放比例（125% / 150%）下的显示器匹配
- 显示器热插拔后索引变化

---

## 1.2.0 — 调用频率限制

> 状态：已随 1.2.0 发布（2026-11-01）。界面交互已实跑，触顶拦截与重启保持待用户确认。

### 现象
预生成和定时换壁纸会持续调用 LLM 与文生图接口，长时间运行后容易被服务方限流或封禁；设置页没有任何节流配置。

### 根因
- 只有“失败退避”（预生成 60 秒 → 5 分钟 → 15 分钟），没有“成功调用次数”上限
- 预生成库存未满时会连续生成，LLM 与文生图调用频率完全由库存和空闲时间决定

### 改动文件
- `main.js`
  - 新增 `api_usage` 表记录每次调用（角色 / 时间 / 成功失败 / 错误信息），保留 7 天
  - 新增 `RATE_LIMIT_DEFAULTS`、`getRateLimitConfig()`、`saveRateLimitConfig()`、`checkRateLimit()`、`recordApiCall()`、`cleanApiUsage()`
  - LLM 与文生图独立统计：时间窗口内调用次数触顶后进入惩罚期，期间直接拒绝调用
  - `callPromptLLM()` / `generateImage()` 调用前检查额度，成功/失败后计数；解析失败不会重复记成功
  - `changeWallpaper()` 与 `generateImageMethodA()` 增加前置检查，避免文生图已被限制时还白白调用 LLM
  - 建表语句改为新旧数据库都执行，老库升级时自动补 `api_usage` 表
  - 新增 IPC：`get-rate-limit-config` / `set-rate-limit-config` / `check-rate-limit` / `get-api-usage-stats` / `reset-api-usage`
- `preload.js`：暴露上述频率限制接口
- `renderer/index.html`：新增「调用频率限制」页（LLM / 文生图两组开关、窗口、上限、惩罚时长，状态框与清空统计按钮）；预生成页补提示
- `renderer/app.js`：频率限制配置读写、状态刷新、清空统计、保存与定时刷新
- `README.md`：补充调用频率限制说明与 `llm_rate_limit` / `image_rate_limit` 设置项

### 验证方式
- `node --check main.js` / `preload.js` / `renderer/app.js` 通过
- `npm test`：12 项全部通过
- 待实机验证：界面保存后重启仍生效、触顶后预生成/立即换壁纸被拦截且提示等待时间、清空统计后立即恢复

---

## [1.1.0] — 多格式 API 适配层

> 状态：已发布（2026-10-31）。方案见 ADR-011。

### 现象
只有一种 OpenAI 兼容接法，且模型名、出图参数写死在代码里；换成别家（含同为 OpenAI 兼容但尺寸/模型名不同的服务）就会失败。

### 根因
- 协议写死：`Authorization: Bearer`、`choices[0].message.content`、`data[0].url`
- 模型名写死：`agnes-3.0-flash` / `agnes-image-2.5-flash`
- 出图参数写死：`size: "4K"`、`ratio`、`extra_body.response_format: "url"`

### 改动文件
- `lib/adapters.js`（新增）
  - 模板：`openai-compatible` / `azure-openai` / `sd-webui` / `custom-json`
  - Profile 归一化、请求体深合并、占位符替换（`{{model}}` / `{{prompt}}` / `{{messages}}` / `{{size}}` / `{{ratio}}` / `{{width}}` / `{{height}}`）
  - 4 种认证、JSON 路径取值、按屏幕比例选尺寸档位
  - 响应解析：url / b64_json / 二进制 / 异步轮询 / Chat 内嵌 Markdown
  - 按 `Content-Type` 与文件魔数判断扩展名；5xx/超时/网络错误可重试判定
- `main.js`
  - `migrateApiProfiles()`：旧 `model_url` / `api_key` / `image_url` / `image_key` 迁移为两份 Profile（保留 Agnes 的 4K + ratio + `extra_body` 参数），旧字段保留但不再读取
  - `callPromptLLM()` / `generateImage()` 改为走 Profile；文生图支持二进制响应、异步轮询、下载鉴权
  - `apiRequest()` 统一超时与重试；`describeApiError()` 输出可读错误（HTTP 状态 + 服务端 message），并对错误文本再做一次 Key 脱敏
  - `testConnection()`：LLM 发一条极短消息，文生图真实生成一张小图（不保存）
  - 预生成失败改为 60 秒 → 5 分钟 → 15 分钟退避，`preload-status` 推送暂停原因与下次尝试时间；修改模型配置或手动“立即重试”清除暂停
  - 修复预生成配置重启后不回读 `settings` 的问题（此前界面显示已关闭、后台仍按默认值运行）
  - 日志脱敏补上 Profile JSON 里的 `"key":"..."`（原规则只覆盖 `api_key` / `image_key`）
  - 主窗口尺寸 900×700 → 1000×720
  - 新增 IPC：`get-profile-meta` / `get-profile-defaults` / `get-profiles` / `save-profile` / `test-connection` / `get-preload-status` / `reset-preload-backoff`
- `preload.js`：暴露上述 Profile、测试连接、预生成状态、`onApiError`、`onPreloadStatus`；`onProgress` 返回取消订阅函数
- `renderer/index.html`：改为左侧 5 页导航（模型接入 / 生成与换壁 / 预生成 / 悬浮按钮与显示器 / 主题外观），模型页含模板、地址、Key、模型名与可折叠高级区；顶部 API 错误横幅；窗口底部保留“打开日志目录”
- `renderer/app.js`：Profile 读写与模板默认值、测试连接结果、页面切换、错误横幅、预生成暂停状态、保存前 JSON 校验
- `package.json`：`build.files` 加入 `lib/**/*`；新增 `npm test`
- `test/adapters.test.js`（新增）：本地 mock 服务器，覆盖 4 种返回形态 × 4 种认证
- `.gitignore`：允许提交 `test/adapters.test.js`，其余本地测试文件继续忽略
- `README.md` / `ADR-001-技术选型.md` / `docs/CHANGELOG.md`：同步模板、Profile、测试与状态

### 验证方式
- `npm test`（Node 22）：12 项全部通过
  - 认证：bearer / x-api-key / api-key / query / none
  - 返回：url、b64_json、二进制流、异步轮询（pending → success）
  - Chat 内嵌 Markdown 图片链接、请求体深合并、尺寸就近选择、重试判定、JSON 路径
- 开发模式实跑（2026-10-31）：
  - 旧配置自动迁移成功，日志出现 `[配置] 已把旧的接口设置迁移为 Profile`
  - 5 页导航可切换，模板下拉与高级区默认值正确
  - 保存后重新读取 Profile，`size: "4K"`、`sizeMode: "none"`、轮询默认值均保持
  - **真实 Agnes 文生图跑通**：迁移后的 Profile 发出 `{model, prompt, size:"4K", n:1, ratio:"16:9", extra_body:{response_format:"url"}}`，从 `data[0].url` 取到图片，下载 1,813,631 字节，按 `Content-Type` 判定为 `png`（URL 本身无扩展名）
  - 「测试连接」对真实 Agnes 的 429 返回 `HTTP 状态：429` + 可读详情（Key 已脱敏），界面不崩
  - 保存时请求体填非法 JSON，界面提示具体 JSON 解析错误且不落库
- 打包产物（`dist-test\win-unpacked\Driftwall.exe`，输出目录与 `dist/` 隔离以免覆盖用户数据）实跑：
  - asar 内包含 `lib/adapters.js`，5 页界面与 Profile IPC 正常
  - 空配置下测试连接返回 `接口地址为空`，不抛异常
- 发布产物 `dist-release\Driftwall-1.1.0-portable.exe`（77,181,741 字节）实跑：
  - 双击启动成功，进程存活
  - 远程调试端口列出两个窗口：`index.html`（设置）与 `float.html`（悬浮按钮），均从临时解包的 `app.asar` 加载
  - `dataRoot` 仍落在 exe 同目录的临时解包路径下，未污染仓库内 `dist/`

### 未验证项
- Gemini / Anthropic / 豆包 / 通义 / ComfyUI 原生协议：无 Key，**未实测**
- Azure OpenAI：无订阅，**未实测**
- SD WebUI：本地未部署，**未实测**；其 base64 解析仅经 mock 验证
- 二进制响应、异步轮询、下载携带鉴权：仅经 mock 验证，未对接真实服务商
- Windows 10 实机、125% / 150% 缩放下的新设置页布局

---

## 2026-10-30 — 文档

### 现象
ADR 与代码不一致：ADR-008 描述的能力未实现；ADR-010 写了开机自启但代码无对应调用；文件末尾"后续开发计划"大部分已完成却仍标待开发。

### 改动
- ADR-008 标记为「已被 ADR-011 替代」，原文保留
- ADR-010 标记「部分内容未实现」，并注明 autoLaunch 未落地
- 新增 ADR-011（适配层）、ADR-012（托盘与退出路径）
- 删除 ADR 文件末尾的「后续开发计划」，进度改由本文件记录
- 新增本文件；README 的文档索引、目录结构、贡献约定同步
- GLOSSARY 增加：格式模板、Profile、异步轮询、托盘

### 验证方式
- 通读 ADR-011/012 与本次讨论结论逐条对照
- `git diff` 确认旧 ADR 正文除状态行外未被改写

---

## 1.3.0 — 图片最长保留时间

> 状态：已随 1.3.0 发布（2026-11-11）。沙箱实跑验证删除/保留分支，当前壁纸保护分支仅单测覆盖。

### 现象
喜欢过的图片会永久留在图库里、权重还更高，时间一长图库几乎被旧图占满，"换壁纸"反复换到同一批图，桌面很难再换到新图；用户也没有任何手段强制淘汰旧图。

### 根因
- 抽取逻辑（`pickFromLibrary`）只排除 `disliked`，`liked` / `normal` 永不过期，图库只进不出
- 设置里只有 `temp_clean_interval`（不喜欢 → temp 目录的清理），没有针对整个图库的保留期

### 改动文件
- `lib/retention.js`（新增）：`selectExpiredImages()` 纯函数——按 cutoff 挑出该删的行；受保护路径跳过；年龄无法判断的宁可漏删不误删
- `main.js`
  - 新设置项 `image_max_age_days`（`0` = 永久保留，默认），`getMaxAgeDays()` 读取
  - `cleanExpiredImages()`：先删文件、成功后再删记录（文件删不掉就保留记录，避免下次抽到空路径）
  - `getProtectedWallpaperPaths()`：当前图片记录 + 各显示器真实壁纸路径（轮流模式逐台读），保证正在显示的壁纸不被删，等换下去之后由下一轮再删
  - `runStorageCleanup()`：临时文件 + 过期图片的统一入口，加锁防重入，接替原 `cleanTempFiles` 的"启动 30 秒后 / 每小时"定时
  - 新增 IPC `cleanup-images`，设置页改完天数后立即清一次
- `preload.js`：暴露 `cleanupImages()`
- `renderer/index.html`：「图片最长保留时间」下拉（永久保留 / 7 / 15 / 30 / 90 / 180 / 365 天）+ 说明
- `renderer/app.js`：`SETTINGS_KEYS` 加入 `image_max_age_days`；保存后若天数变化立即清理，成功提示带上删除张数
- `test/retention.test.js`（新增）；`package.json` 的 `npm test` 纳入新测试
- `README.md` 设置项表补 `image_max_age_days`；`.gitignore` 放行新测试文件

### 验证方式
- `npm test`（Node 22）：18 项全部通过，其中 6 项覆盖保留期判断（三种状态都删、边界值、受保护路径、年龄不可判、`getAgeMs` 兜底、非法入参）
- `node --check` 通过：`main.js` / `preload.js` / `renderer/app.js` / `lib/retention.js`
- **沙箱实跑（2026-11-11）**：用 `PORTABLE_EXECUTABLE_DIR` + `--user-data-dir` 指向临时目录（不碰本机真实 `db/`、`images/`，也不影响本机正在运行的 Driftwall 实例），预置 `image_max_age_days=3` 与 6 条记录后启动，启动 30 秒的那轮清理日志 `[过期清理] 已删除 5 张超过 3 天的图片`，结果逐条符合预期：
  - 超期 `normal` / `liked` / `disliked`（在 temp 里）→ 文件与记录都删除
  - 超期但文件已被手动删掉 → 记录删除
  - 超期且 `created_at` 为空（文件 mtime 为 10 天前）→ 按 mtime 兜底删除
  - 未超期、以及 `created_at` 为空且 mtime 为今天 → 保留
  - `temp/` 里的非图片文件（`windows-wallpaper.ps1`）不受影响（只删 `images` 表记录对应的文件）

### 未验证项
- 多显示器「轮流」模式下逐台读取壁纸路径的耗时与单台失败回退；**「正在显示的壁纸被跳过」这一保护分支未实跑**（需要指向本机真实桌面壁纸路径才测得到，风险大于收益），仅由 `test/retention.test.js` 的受保护路径用例覆盖
- 图片文件被占用（正设为壁纸）时 `unlinkSync` 失败 → 保留记录的分支
- 设置页下拉的 UI 观感（未在窗口内实点）；保存后「已清理 N 张过期图片」提示未实点
- 打包产物（portable exe）实跑

---

## 1.4.0 — 开机自启（ADR-010 落地）

> 状态：代码已实现并完成沙箱实跑验证（2026-11-20，开发模式）；便携版打包产物与真实重启电脑流程未验证。

### 现象
启动电脑后程序不会自动运行，每次都要手动双击 exe；ADR-010 早已采纳"开机自启"决策，但代码里没有任何 `app.setLoginItemSettings` 调用，设置页也没有对应开关（文档与实现长期不一致）。

### 根因
- 功能只写进了 ADR / 方案文档，从未实现；`随机壁纸_方案.md` 规划的 `auto_start` 设置项也一直没落地

### 改动文件
- `main.js`
  - 新增 `autoStartTarget()`：按运行形态算出要注册的登录项路径——便携版用 `PORTABLE_EXECUTABLE_FILE`（`process.execPath` 指向 NSIS 解压的临时目录，注册它会失效），安装版用 `process.execPath`，开发模式用 `electron.exe` + 项目路径；启动参数统一带 `--hidden`
  - 新增 `applyAutoStart()`：读设置项 `auto_start` 后调用 `app.setLoginItemSettings` 写/删系统登录项；同时用 `auto_start_path` 记录上次注册路径，便携版升级改名后自动注销旧的失效启动项
  - `set-setting` IPC：保存 `auto_start` 时立即同步登录项，不用等重启
  - 启动流程：`createMainWindow({ show })` 支持隐藏创建；`--hidden` 启动时只驻留托盘和悬浮按钮；`initDatabase()` 后调用一次 `applyAutoStart()` 对齐系统状态
- `renderer/index.html`：「生成与换壁」页顶部新增「开机启动」卡片与 `auto_start` 复选框（默认关闭）
- `renderer/app.js`：`SETTINGS_KEYS` 加入 `auto_start`
- `ADR-001-技术选型.md`：ADR-010 状态改为已实现
- `README.md`：设置项表补 `auto_start`

### 验证方式
- `node --check` 通过：`main.js` / `preload.js` / `renderer/app.js`
- `npm test`：18 项全部通过
- **沙箱实跑（2026-11-20，Win11，开发模式）**：用 `PORTABLE_EXECUTABLE_DIR` 指向临时目录（不碰本机真实 `db/`），种子 `auto_start=true` 后 `electron . --hidden` 启动：
  - 注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 出现 `electron.app.Electron = <electron.exe> <项目路径> --hidden`；日志 `[启动] 模式: 后台驻留（--hidden，开机自启）`、`[自启] 开机自启已开启，登录项: ...`
  - 窗口枚举确认：主窗口 `Driftwall · 随机壁纸` `visible=False`，唯一可见窗口是 100×180 的悬浮按钮（预期显示），托盘图标窗口存在
  - 种子 `auto_start=false` 重启后：日志 `[自启] 开机自启已关闭`，注册表条目被删除
  - 验证后沙箱目录、种子脚本已删除，注册表无残留

### 未验证项
- 便携版（portable exe）实跑：登录项指向便携 exe、开机经 NSIS 外壳带 `--hidden` 参数转发
- 真实重启电脑后的开机拉起流程；Windows 10 实机
- 升级换名后旧启动项自动注销的分支（代码已处理，未构造复现）

---

## 1.5.0 — 悬浮面板收起 bug 与界面重做

> 状态：已实现并完成打包验证（2026-12-06）。视觉改动以人工目检为主，未做多主题全覆盖截图回归。

### 现象
1. 悬浮窗贴边并收起后，鼠标移到"展开前面板所在的隐形区域"（没有碰到收起后那条窄边），四个按钮的面板仍会弹出。
2. 悬浮面板用四个高饱和色块 + emoji 按钮，观感偏模板化；设置窗口是清一色白底卡片 + 蓝色整块导航，且顶部还挂着 File / Edit / View / Window / Help 这些对本项目无用的原生菜单。

### 根因
- 悬浮窗始终是 100×180 的透明窗口，收起时只把 `.content` 设为透明，但 `body` 仍然接收 `mouseenter`，所以隐形区域内任意位置都会触发展开。
- Electron 默认应用菜单未显式关闭。

### 改动文件
- `renderer/float.html`
  - 收起时 `body` 设为 `pointer-events: none`，只有可见触发条接收鼠标；展开监听从 `body` 改到 `triggerBar`，展开后恢复 `pointer-events: auto` 以保留移开自动收起
  - 面板改为中性深灰 + 细线 + SVG 线性图标，主题色只用于悬停细线与图标着色，不再铺满按钮
  - 触发条换成朝展开方向的细箭头，去掉 `»`
- `main.js`
  - `app.whenReady()` 开头 `Menu.setApplicationMenu(null)`，移除默认菜单栏
  - 悬浮按钮默认强调色改为低饱和配色
- `renderer/index.html` + `renderer/app.js`
  - 设置窗口重做：深色侧栏 + 编号导航 + 编辑式页头 + 轻阴影卡片；表单 / 按钮 / 折叠面板 / 消息提示统一细节
  - 主题色派生侧栏强调色，换主题时保持协调；默认强调色同步调整
- `docs/CHANGELOG.md`：补充本节

### 验证方式
- `npm test`：18/18 通过；`node --check` 通过 `main.js` / `renderer/app.js` / `preload.js`
- 独立 Electron 窗口渲染 + `elementFromPoint` 命中测试：隐形区域不触发展开、触发条悬停正常展开；新面板与设置页截图人工目检正常
- 打包产物：`npm run pack` 生成 `Driftwall-1.5.0-portable.exe`

### 未验证项
- 多主题（dark / green / pink / custom）下侧栏强调色对比度的实机截图回归
- Windows 10 实机、125% / 150% 缩放下的排版

---

## 1.6.0 — 开始菜单快捷方式与数据库容错

> 状态：已实现并完成本机实跑验证（2026-12-25）。

### 现象
1. 开机自启注册表项存在，但指向旧版 `Driftwall-1.4.0-portable.exe`，且 `dist/db/wallpaper.db` 被写成全零文件，程序启动即因 `Error: file is not a database` 崩溃；加上 `--hidden` 无窗口，用户既看不到程序也找不到入口。
2. 便携版没有安装程序，开始菜单里没有 Driftwall，用户无法搜索启动。

### 根因
- `saveDatabase()` 直接 `fs.writeFileSync` 覆盖主库，写入中断会把数据库留成损坏文件；`initDatabase()` 未校验文件，损坏后抛出未捕获异常直接终止启动。
- 便携版本身不注册开始菜单快捷方式，旧版只做了登录项。

### 改动文件
- `main.js`
  - `SCHEMA_SQL` / `openDatabaseFile()` / `initDatabase()`：校验 SQLite 文件头与建表，主库损坏时自动回退 `.bak`，都不可用则隔离损坏文件并重建，不再静默崩溃
  - `saveDatabase()`：改为「写 `.tmp` → 备份旧库为 `.bak` → 原子替换」三步写入
  - 新增 `startMenuShortcutPath()` / `startMenuShortcutTarget()` / `applyStartMenuShortcut()`：用 `shell.writeShortcutLink` 在当前用户开始菜单创建/更新/删除 `Driftwall.lnk`，指向用户实际双击的 exe，不带 `--hidden`
  - `set-setting` 与启动流程同步调用 `applyStartMenuShortcut()`；`applyAutoStart()` 关闭时也清理失效的 `auto_start_path`
- `renderer/index.html`：「开机启动」卡片新增 `start_menu_shortcut` 复选框与说明
- `renderer/app.js`：`SETTINGS_KEYS` 加入 `start_menu_shortcut`
- `README.md` / `ADR-001-技术选型.md` / `docs/CHANGELOG.md`：同步说明
- `package.json`：版本升至 1.6.0

### 验证方式
- `node --check main.js` / `node --check preload.js` / `node --check renderer/app.js`、`npm test` 全过
- `npm run pack` 生成 `Driftwall-1.6.0-portable.exe`，实跑确认：
  - 损坏数据库自动隔离并从备份恢复，程序正常驻留托盘与悬浮按钮
  - 勾选 `start_menu_shortcut` 后 `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Driftwall.lnk` 生成且目标正确，取消勾选后删除
  - 开启 `auto_start` 后注册表登录项更新为新版 exe + `--hidden`

### 未验证项
- Windows 10 实机、非管理员多点登录场景下的开始菜单路径
- 真实重启电脑后的开机拉起流程

---

## 1.7.0 — 浏览壁纸（缩略图 / 批量删除 / 打开目录）

> 状态：已实现并完成本机实跑验证（2026-12-25）。

### 现象
用户无法在设置界面直接查看已生成的壁纸，只能到资源管理器里手动翻目录、删图。

### 改动文件
- `main.js`
  - 新增图库 IPC：`list-wallpapers`（按修改时间倒序列出 `image_dir` 下的图片）、`get-wallpaper-thumbnail`（用 `nativeImage.resize` 生成 260px 缩略图并缓存，避免把 4K 原图传给渲染进程）、`open-wallpaper-dir`、`delete-wallpapers`
  - 删除时限定路径在图片目录内，跳过当前桌面正在使用的壁纸，并同步删除 `images` 表记录
- `preload.js`：暴露 `listWallpapers` / `getWallpaperThumbnail` / `openWallpaperDir` / `deleteWallpapers`
- `renderer/index.html`：侧栏新增「07 浏览壁纸」菜单与缩略图网格、工具栏（刷新 / 全选 / 取消全选 / 打开目录 / 删除所选）
- `renderer/app.js`：图库加载、缩略图并发加载与选择态维护、删除确认与结果提示
- `README.md` / `docs/CHANGELOG.md` / `package.json`（版本升至 1.7.0）

### 验证方式
- `node --check` 三个脚本、`npm test` 18 项全过
- `npm run pack` 生成 `Driftwall-1.7.0-portable.exe`，实跑确认缩略图加载、打开目录、批量删除与数据库同步

### 未验证项
- 自定义 `image_dir` 指向网络盘或大量图片（数百张）时的首屏加载耗时

---

## 1.8.0 — 大图预览、关键词检索、吸顶工具栏与收藏夹

> 状态：已实现并完成本机实跑验证（2026-12-25）。

### 现象
1. 缩略图太小，看不清壁纸细节。
2. 列表滚动到底部后，全选/删除按钮滚出视野，选中后还得滚回顶部操作。
3. 想按 AI 生成时的关键词筛掉一类图片，但图片卡片上看不到关键词，也没有检索入口。
4. 好看的壁纸会随保留期或批量删除被清掉，希望能收藏起来永久保留并分类管理。

### 改动文件
- `main.js`
  - `SCHEMA_SQL` 新增 `favorite_albums`（相册）与 `favorite_items`（相册-图片路径）两张表
  - `list-wallpapers` 关联 `images` 表返回 `keywords` / `prompt` / `status` / `albumIds`；`get-wallpaper-thumbnail` 支持指定宽度的悬停大图预览（1000px，独立缓存限 30 张）
  - 新增收藏夹 IPC：`list-albums` / `create-album` / `update-album` / `delete-album` / `list-album-images` / `add-favorite` / `remove-favorite`；相册仅维护收藏关系，删相册不动磁盘文件
  - 收藏图片受保护：`runStorageCleanup`（过期图片与临时文件）与 `delete-wallpapers` 均跳过已收藏路径；收藏夹视图里显式「从磁盘删除」才允许删除（`allowFavorite`）
  - 删除图片时同步清理 `favorite_items`；读取相册时清理已不存在的悬空记录
- `preload.js`：暴露收藏夹与宽度参数相关 IPC
- `renderer/index.html`：吸顶工具栏、关键词标签与搜索框、悬停大图预览层、★ 收藏按钮、底部「★ 收藏夹」入口、收藏夹视图与新建/编辑/收藏选择弹窗
- `renderer/app.js`：悬停延迟预览、关键词多条件筛选与点击标签筛选、跨筛选保持勾选、收藏夹相册增删改查与图片移出/删除
- `README.md` / `docs/CHANGELOG.md` / `package.json`（版本升至 1.8.0）

### 验证方式
- `node --check` 三个脚本、`npm test` 18 项全过
- `npm run pack` 生成 `Driftwall-1.8.0-portable.exe`，CDP 实跑确认：悬停大图、吸顶工具栏、关键词筛选与标签点击、收藏保护、新建/重命名/删除相册、图片收藏与移出

### 未验证项
- 单收藏夹内图片数量极大（数百张）时的加载耗时
- 中英文混合关键词模糊匹配的分词效果（当前为子串匹配）

---

## 1.8.0 修订 — 收藏交互重构（一键收藏 + 独立收藏夹页）

> 2026-12-26，针对「收藏要点两次选分类、查看收藏难找、从收藏夹返回图片目录无效」的反馈重做整个流程。

### 新交互
1. **一键收藏**：卡片右上角 ☆ 直接收藏到默认「我的收藏」，不再弹窗选分类；已收藏显示 ★，再点一次取消收藏（保留磁盘文件）。
2. **入口醒目**：侧边栏新增独立「08 ★ 收藏夹」导航并显示收藏总数角标；「浏览壁纸」工具栏也有「★ 收藏夹」直达按钮。
3. **默认看到全部收藏**：进入收藏夹页即显示「全部收藏」，顶部胶囊分类标签（全部收藏 / 各分类 / + 新建分类）一键切换，不用先点进某个相册。
4. **返回可靠**：收藏夹页工具栏「← 返回浏览壁纸」与侧边栏「07 浏览壁纸」统一走 `showPage()`，同步导航高亮、页面切换、滚动复位与图库刷新。
5. **分类管理**：在收藏夹页可新建/重命名/删除分类；勾选图片后「加入分类…」可归类到多个分类（保留原分类），「移出收藏」只删收藏关系，「从磁盘删除」需二次确认。默认收藏夹不允许删除（可重命名），保证一键收藏始终可用。

### 改动文件
- `main.js`：`ensureDefaultAlbum()` 自动创建并记住默认收藏夹 ID（`default_favorite_album_id`），`add-favorite` 未指定相册时写入默认相册；禁止删除默认收藏夹
- `renderer/index.html`：新增「08 ★ 收藏夹」独立页面、分类标签栏、收藏角标、归类弹窗；移除收藏选择弹窗与嵌套视图
- `renderer/app.js`：`showPage()` 统一切页；`toggleFavorite()` 一键收藏/取消；`refreshCurrentView()` 浏览壁纸与收藏夹共用一份目录数据（含 `albumIds`）；`openAssignModal()` 图片归类
- `README.md` / `docs/CHANGELOG.md`

### 验证方式
- `node --check main.js / preload.js / renderer/app.js`、HTML 结构核验（单 head/body/style/script、8 个页面）
- `npm run pack` 后 CDP 实跑：一键收藏与取消、侧边栏/工具栏互跳、默认全部收藏展示、新建/重命名/删除分类、勾选图片加入分类、返回浏览壁纸 17 张卡片正常
