# SYMI 远程协助（symi-remote-assist）

[← 返回总目录](../README.md)

- **一句话**：面向中枢网关自动化配置的远程协助系统——客户用 Android App 发起协助，师傅通过中继控制台接入，再用 Chrome 插件 + Agent 技能包在极客版页面里按规范创建自动化；V1.2.22 新增 3D 展厅数据只读导出。
- **状态**：未开源（闭源）｜对合作师傅及其服务的客户免费开放
- **版权与许可**：版权归 亖米科技（SYMI）所有；免费授权合作师傅及其客户自用，无付费门槛，禁止转售、出租、付费分发、二次分发和反向工程。
- **视频关键词**：远程协助、远程调试、米家远程调试、极客版、极客版自动化、中枢网关、自动化配置、3D 展厅导出、SYMI 远程协助、geek
- **支持平台**：客户：Android 手机 / 平板 / 电视盒子；师傅：Windows / macOS 的 Chrome（>= 116）
- **当前版本**：V1.2.22
- **V1.2.22 更新要点**：新增《3D 展厅数据导出规范 v1.0》——桥新增 `showroom-export` 模块，工作台顶栏新增「导出展厅数据」按钮，可一键导出 `mijia-showroom-export-YYYYMMDD-HHmm.md`（YAML frontmatter + 唯一 JSON 代码块 + 变更 / 待确认 + 自检结果）；覆盖全量设备（含虚拟灯组与成员）、5 个固定房间、10 个展厅分区、全部手动场景与动作目标值、13 个基线场景匹配；只读家庭云、不写云端；按 96 台设备 / 13 场景名册匹配，不能确定时标 `NEW-xx` / `SC-xxx` / `UNKNOWN`，不猜测、不伪造；DID 仅保留 `***` 加尾 4–6 位且同文件唯一，不输出 token / cookie / 账号 / 手机号 / 家庭 ID / IP / MAC，并做敏感信息零泄漏自检；Agent 可调 `workspace {action:"export_showroom"}`，本机接口 `GET /api/showroom-export?homeId=…`。
- **V1.2.21 更新要点**：安卓前台服务合规（移除 `dataSync`，改为 `connectedDevice` / 投屏时 `connectedDevice|mediaProjection`，新增 `onTimeout` 双载重兜底，避免 Android 15+ 长时协助被系统中断）；日志降噪——逐块转发日志默认关闭（排障可临时开启且只记字节数），入站文本帧不再写协议原文，只记字符数。
- **V1.2.19–V1.2.20 要点**：Agent 统一结果状态机 `nextAction` 与 MCP 错误契约（保留 `code/details`）；工作台刷新失败保留上次设备清单并标记 `devicesStale`；户型点位快捷键 `Ctrl/⌘+S` 保存、`Ctrl/⌘+Z` 撤销、`Esc` 取消拖动；`home_hubs` 返回缓存来源 `freshness`；修复安卓真机手机极客版 WebView `outerWidth=0` 白屏；取消发起协助时清理本地会话并作废云端协助码；设置页检查更新增加进行中 / 最新 / 失败 / 冷却四种可见反馈。

---

## 1. 下载（二选一）

### A. 本文件夹直接下载（V1.2.22，与官网同版本镜像，点击即可下载）

| 文件 | 给谁用 | 用途 |
|---|---|---|
| [SYMI-remote-assist-V1.2.22.apk](./SYMI-remote-assist-V1.2.22.apk) | 客户手机 / 平板 / 电视盒子 | 发起远程协助、接收授权与投屏 |
| [SYMI-Geek-Bridge-1.2.22.zip](./SYMI-Geek-Bridge-1.2.22.zip) | 师傅 / 客户电脑 | Chrome 插件 + MCP 桥（解压后含 `extension/` 与 `bridge/`） |
| [SYMI-Skills-V1.2.22.zip](./SYMI-Skills-V1.2.22.zip) | 师傅的 Agent | 完整技能包（4 个师傅技能：geek-agent / geek-automation / remote-assist / scene-sync） |

### B. 官网下载（始终最新，推荐）

- **官方下载总页（使用指南）**：https://relay.gw.cnsymi.cn/guide
- Android 安装包 APK：https://relay.gw.cnsymi.cn/guide/apk
- Chrome 插件（含 MCP 桥）：https://relay.gw.cnsymi.cn/guide/extension
- 完整技能包：https://relay.gw.cnsymi.cn/guide/skill.zip
- 单页 Skill：https://relay.gw.cnsymi.cn/guide/skill.md
- 客户版技能（客户自助，可选）：https://relay.gw.cnsymi.cn/guide/customer-skill.md
- 控制台：https://relay.gw.cnsymi.cn/console
- 演示：https://relay.gw.cnsymi.cn/demo/ ｜ 流程看板：https://relay.gw.cnsymi.cn/flow ｜ 条款与隐私政策：https://relay.gw.cnsymi.cn/legal
- 版本查询：https://relay.gw.cnsymi.cn/api/ota/latest
- SYMI 主站：https://cnsymi.cn/

> 版本号以官网后续发布为准；本文件夹里的 V1.2.22 三个文件与官网当前版本（`/guide/apk`、`/guide/extension`、`/guide/skill.zip`）SHA-256 已核对一致。

### 下载后核对（V1.2.22）

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `SYMI-remote-assist-V1.2.22.apk` | 10,335,013 字节（约 9.9 MiB） | `a15ed6a1c5429d3640576067483b73450396d3986239b89abb7adff1f9e1ab40` |
| `SYMI-Geek-Bridge-1.2.22.zip` | 245,371 字节（约 239.6 KiB） | `578d2b4c274540152f501735b99676870852d7d17729889fe5e534289c24e90b` |
| `SYMI-Skills-V1.2.22.zip` | 125,799 字节（约 122.9 KiB） | `0b955f5c515db1a0e56d565611c41de423f43a091733677a2a0c7ef5ef4e0bdb` |

---

## 2. 需要先联系客服（开通权限）

**是。** 师傅码、控制台账号、Agent 密钥均由管理员按人开通——先私信客服，再下载使用。

- 客服入口：用户在**哪个自媒体平台看到视频，就去那个平台**找对应账号客服——在该视频页 / 账号主页私信即可，不需要记账号名称。
- 话术：`你好，我在视频里看到「SYMI 远程协助」，想开通使用权限，请帮我分配师傅码 / 账号，谢谢。`

---

## 3. 按角色执行

### 客户（手机 / 电视盒子，需要远程协助）

1. 私信客服，拿「师傅码」（6 位数字）。
2. 下载并安装 APK（手机允许「未知来源安装」；微信里不能直接下，请点右上角「…」→ 在浏览器打开）。
3. 打开 SYMI App → 填「师傅码」+「客户名」→ 点「发起远程协助」。
4. 在网关极客版页面读取 6 位登录码，填入 App → 等待师傅接入。
5. 结束：点「结束协助」。

> 每次「发起远程协助」都是新会话，需要重新读一次 6 位登录码；单次会话最长 6 小时。升级到 V1.2.21+ 后，长时间协助不再受 Android `dataSync` 6 小时上限影响；升级安装后如系统关闭了无障碍开关，请在设置页重新开启。

### 师傅 / 工程师

1. 找管理员 / 客服开通控制台账号 → 登录 https://relay.gw.cnsymi.cn/console 获取自己的 Agent 密钥。
2. 下载 Chrome 插件 zip 解压到固定目录 → 打开 `chrome://extensions` → 开启「开发者模式」→「加载已解压的扩展程序」→ 选择 `extension/` 目录。旧版升级请解压覆盖原目录后在扩展页点击刷新；新电脑或新 Chrome 配置如提示配对不一致，点扩展 popup 的「重新配对（不清除本地项目数据）」。
3. 在 `bridge/` 目录执行 `npm ci --omit=dev`，然后 `npm start`（或由 Agent 拉起 MCP 桥）。
4. 下载完整技能包，解压到 Agent 的 skills 目录 → 新开一次会话生效。
5. 扩展角标显示 ON 后，让 Agent 用 `geek_status` / `geek_session` 开工。
6. （可选，V1.2.22）导出 3D 展厅数据：桥已登录家庭云后，在本地工作台顶栏点「导出展厅数据」，或让 Agent 调 `workspace {action:"export_showroom", homeId:"…"}`；导出只读、不写家庭云，文件内 DID 已脱敏，可直接交给 3D 展厅项目使用。

### 客户本人自助（自己有电脑，不找师傅）

下载 Chrome 插件 + 客户版技能（https://relay.gw.cnsymi.cn/guide/customer-skill.md），本机直连极客版页面；不需要师傅码、协助码或密钥。

---

## 4. 常见问题

- **为什么要联系客服？** → 师傅码、控制台账号、Agent 密钥均由管理员按人开通。
- **Chrome 插件怎么装？** → 解压 zip → `chrome://extensions` → 开发者模式 → 加载已解压的扩展程序 → 选 `extension/` 目录。
- **Chrome 正式版加载旧插件失败 / 配对不一致？** → 升级到 V1.2.22；在 `chrome://extensions` 刷新后重新打开扩展 popup，必要时点「重新配对（不清除本地项目数据）」。
- **手机 App 极客版白屏？** → 升级到 V1.2.20+（V1.2.22 已包含修复）；Android 升级安装后如系统关闭了无障碍开关，请在设置页重新开启。
- **长时间协助被系统中断？** → 升级到 V1.2.21+：前台服务类型改为 `connectedDevice` / `connectedDevice|mediaProjection`，并加入 `onTimeout` 兜底清理。
- **怎么导出 3D 展厅数据？** → 先把桥登录家庭云；工作台顶栏点「导出展厅数据」会下载 `mijia-showroom-export-YYYYMMDD-HHmm.md`；Agent 可调 `workspace export_showroom`；若当前账号不是 96 台展厅布局，导出仍成功但会标记 `warn` 并把未匹配项列入 `NEW-xx` / `SC-xxx` / `UNKNOWN`，按文件内「变更与待确认」人工核对即可。
- **导出会泄露隐私吗？** → 导出只读家庭云；DID 只保留 `***` 加尾 4–6 位，不输出 token / cookie / 账号 / 手机号 / 家庭 ID / IP / MAC，并执行敏感信息零泄漏自检；仍建议只把导出文件发给可信的 3D 项目维护者。
- **App 怎么升级？** → App 内「检查更新」走 OTA；或回官网下载最新 APK。
- **安全边界** → 不采集客户数据、不保存屏幕截图与输入正文、不碰客户账号密码；客户点「结束协助」即断开。V1.2.22 展厅导出只读家庭云、不修改设备 / 场景 / 项目。
- **还有源码吗？** → 源码仓库为私有（仅授权可见）：https://github.com/symi-daguo/symi-remote-assist

---

## 5. 版本记录

| 版本 | 日期 | 说明 |
|---|---|---|
| V1.2.10 | 2026-12-17 | 首次收录：APK、Chrome 插件、技能包（与官网 V1.2.10 哈希一致） |
| V1.2.11 | 2026-12-17 | 可见 Chrome 两标签页快路径、重新配对、真实场景 / 极客写入验收与工作台响应式加固（未单独收录） |
| V1.2.12 | 2026-12-17 | 正式版 Chrome 159 兼容、新 Chrome 配置重新配对恢复、极客规则启停同步；三个文件与官网 V1.2.12 哈希一致 |
| V1.2.13 | 2026-12-17 | 网关极客入口等待页样式与已结束协助码状态修复、桥工作流注入修复（未单独收录） |
| V1.2.14 | 2026-12-17 | 工作台多键子通道逻辑折叠、设备总览条与「全选当前筛选 / 清空选择」；三个文件与官网 V1.2.14 哈希一致 |
| V1.2.15 | 2026-12-17 | 工作台通知中心、户型点位辅助线 / 撤销、脱敏诊断、MCP 结构化输出（未单独收录） |
| V1.2.16 | 2026-12-18 | 控制台登录页视觉改版与登录安全加固、师傅账号编辑 / 改密踢会话 / 原子持久化、列表分页筛选与租户隔离收紧；三个文件与官网 V1.2.16 哈希一致 |
| V1.2.17 | 2026-12-20 | Agent 结果状态机 `nextAction`、MCP 错误契约、工作台刷新失败保留清单并标记 `devicesStale`、户型点位快捷键、`home_hubs freshness`（未单独收录） |
| V1.2.18 | 2026-12-20 | 公开 HTML 讲解同步 V1.2.17+ Agent 契约，控制台新增客户版 Skill 导出入口（未单独收录） |
| V1.2.19 | 2026-12-21 | 固化契约静态断言、脱敏诊断回归、断连恢复 RUNBOOK 与现场事实边界（未单独发布，并入 V1.2.20） |
| V1.2.20 | 2026-12-21 | 手机极客版 WebView 白屏修复、取消协助清理本地会话并作废协助码、检查更新可见反馈；三个文件与官网 V1.2.20 哈希一致 |
| V1.2.21 | 2026-12-21 | 安卓前台服务类型合规（去 `dataSync`）+ `onTimeout` 兜底、逐块 / 协议原文日志降噪；三个文件与官网 V1.2.21 哈希一致（未单独收录） |
| V1.2.22 | 2026-12-22 | 当前收录：3D 展厅数据导出规范 v1.0（`showroom-export` 模块、`workspace export_showroom`、工作台导出按钮、脱敏与不猜测校验）；三个文件与官网 V1.2.22 哈希一致 |