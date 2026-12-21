# SYMI HASSKIT（hasskit）

[← 返回总目录](../README.md)

- **一句话**：在 Android 手机 / 平板 / 电视盒子上用单个 APK 部署并守护 Home Assistant Core——首次打开自动解包运行环境，局域网访问 `http://<IP>:8123` 面板，内置 Matter 桥与小爱语音助手 · 语音桥，遥控器也能完成全部操作。
- **状态**：未开源（闭源）｜免费提供给伙伴与客户使用
- **版权与许可**：版权归 亖米科技（SYMI）所有；免费提供给伙伴与客户使用，无付费门槛，禁止出售、出租、付费分发、二次分发和反向工程。
- **视频关键词**：Home Assistant · HA · hasskit · HASSKIT · 手机装 HA · 电视盒子装 HA · 单 APK 部署 HA · Matter 桥 · 小爱语音助手 · 语音桥 · 语音控 HA · 原生静音 · 本地 TTS · dsh-go · 智能家居中枢
- **支持平台**：Android 8.0+（arm64-v8a）；手机 / 平板 / Android TV / 电视盒子；已真机验证 Android 17（Redmi / HyperOS）
- **当前版本**：0.1.17（官网当前可下载）｜最新迭代 0.1.18 已提交源码与本地构建，待官网上线
- **0.1.17 更新要点**：语音桥持续迭代——HA 自动发现并多选音箱、触发词扩展、唤醒触发链路修复；`mute_xiaoai` 式原生静音、原生播报持续压制与 L16A 截断修复；200ms 轮询、热连接直发 pause、pause/stop 并发提交、发现即守护；本地 TTS 超时 1.8s、同文本去重 2s；真机覆盖安装与语音链路验证通过。
- **0.1.18 迭代要点（待官网发布）**：MiniMax 默认预设升级为 `MiniMax-M3.1-Flash`，新增 `MiniMax-M4` 预设；M3.1 / M4 改用 `reasoning_effort`，旧 `MiniMax-M3` 仍兼容。

---

## 1. 下载（官网为准）

> APK 约 577 MB（550.8 MiB），超过 GitHub 单文件 100 MB 限制，**不在本仓库存放**——请从官网直链下载。

- **官网（下载总页）**：https://hasskit.cnsymi.cn/
- **直接下载 APK（0.1.17 官网服务器直链，已校验）**：https://hasskit.cnsymi.cn/download/symi-hasskit-0.1.17.apk
- **百度网盘**：0.1.17 暂未上传，请以官网直链为准（后续如上线会在官网页面同步）
- **Agent 技能包（本文件夹已镜像，与官网一致）**：[symi-hasskit-skill.zip](./symi-hasskit-skill.zip) ｜ 官网原链接：https://hasskit.cnsymi.cn/download/symi-hasskit-skill.zip

### 下载后核对（0.1.17）

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `symi-hasskit-0.1.17.apk` | 577,603,369 字节（550.8 MiB） | `fbb79f6b694d739ea83aa4b4b469b1229a6e70c82e1f4caa87fe20cf0e475cce` |
| `symi-hasskit-skill.zip` | 15,750 字节（15.4 KiB） | `98067778c30e836c68e59f9038b1f932e5ca513ba1585bb8c38441f3c8d76ea1` |

> 0.1.18 尚未在官网发布（`download/symi-hasskit-0.1.18.apk` 实测 404），为避免失效下载链接，本页下载入口继续指向官网当前 0.1.17；官网更新后同步切换。

---

## 2. 需要联系客服吗

**否。** 直接到官网下载安装即可。只有项目页标注「需客服」的项目（SYMI 远程协助）才需要私信客服。

---

## 3. 按用户角色执行

### 手机 / 电视盒子：一台 Android 设备就是 Home Assistant 主机
1. 从官网直链下载 `symi-hasskit-0.1.17.apk` 并安装（允许「未知来源安装」；微信内不能直接下，请点右上角「…」→ 在浏览器打开）。
2. 首次打开点「部署并启动」——等待解包运行环境与 Home Assistant 启动（约 40–60 秒，首次可能到 2–3 分钟），期间保持屏幕常亮。
3. 状态卡出现 `http://<IP>:8123` 后，三选一进入 HA 面板：点「打开 HA 面板」（应用内整屏，不依赖外部浏览器）、电脑浏览器输入同一地址、或装官方 Home Assistant App 后连接该地址。**进入后立即创建账户**。
4. 「系统保活设置」→ 省电策略改为「无限制」、允许自启动，最近任务里加锁（部分机型会强杀前台服务）。
5. 添加集成（含品牌官方集成）：面板内「设置 → 设备与服务 → 添加集成」。
6. （可选）Matter 桥：首页「Matter 桥」勾选「启用」→ 重启服务 →「打开 Matter 配置」→ 粘贴 HA 长期访问令牌（头像 → 安全 → 长期访问令牌 → 创建）→ 勾选要发布的设备 → 用 11 位配对码在家庭 App「添加配件 → 更多选项 → 手动输入代码」完成配对。
7. （可选，0.1.8 起；0.1.10–0.1.17 持续增强）小爱语音助手 · 语音桥：App 底部「Agent」→「小爱语音助手 · 语音桥」→ 选供应商预设（支持 OpenAI 兼容 / Anthropic / Gemini 协议与多家云模型 / 本地 Ollama）→ 在 API Key 密码框填写**你自己的** Key →「保存配置」→「测试当前配置」。支持 HA 自动发现多选音箱、触发词扩展、原生静音、200ms 轮询与本地 TTS；语音桥默认关闭；写操作需语音确认，密钥经 Android Keystore 加密只存本机。

### 覆盖升级（保留数据）
- 直接覆盖安装即可（系统安装器或 `adb install -r`），**不要卸载**——卸载会清空 `state/` 里的 HA 配置、Matter 配对与 token。
- 小米 / HyperOS 若弹「验证身份」或禁止安装，由机主在手机上确认一次后继续覆盖安装；0.1.17 已真机验证覆盖安装保留数据。

### 电视 / 盒子开机自启（固件支持时）

```bash
adb shell settings put system boot_auto_play 0
adb shell settings put system start_3rd_app com.symi.hasskit
```

### Agent（技能包 + 局域网接口）
- 把 [symi-hasskit-skill.zip](./symi-hasskit-skill.zip) 解压到 Agent 的 skills 目录（内含 `symi-hasskit/SKILL.md`）。
- 局域网 Agent 用首页「Agent 接入」卡片复制的 Bearer 令牌访问：`/symi/agent/info`、`/symi/agent/log`、`/symi/ha/states`、`/symi/ha/integrations`、`/symi/ha/service`、`/symi/matter`、`/symi/tts`、`/symi/voice/status`、`/symi/voice/ask`、`/symi/voice/audio/<id>` 等。

---

## 4. 设备要求与安全

- ABI：`arm64-v8a`（32 位设备不支持）
- Android 8.0（API 26）及以上；可用存储约 2 GB（解包后约 2.0 GB）
- 内存：HA 稳态占用 350–550 MB，建议设备总内存 ≥ 3 GB
- WebView：需要 Chromium 90+（老固件 66 会白屏）
- 面板默认监听 `0.0.0.0:8123`，**首次启动后请立即创建账户**；只在可信局域网使用，不要把 8123 端口映射到公网
- 语音桥模型 API Key / TTS Token 只在 App 内填写，由 Android Keystore 加密保存到应用私有目录，不进入日志、配置备份、APK、仓库或站点；APK 不预置任何 Key

---

## 5. 常见问题

- **为什么仓库里没有 APK？** → APK 约 577 MB，超过 GitHub 单文件 100 MB 限制；请从官网直链下载。
- **百度网盘有吗？** → 0.1.17 暂未上传百度网盘，请以官网下载页为准；后续如上线会在官网页面同步。
- **小米 / HyperOS 覆盖安装被拦截？** → 不要在系统设置里卸载旧版；按提示完成「验证身份」后继续覆盖安装即可保留 `state/` 数据。
- **有源码吗？** → 未开源（私有仓库 `https://github.com/symi-daguo/hasskit`，仅授权可见）。
- **官网还有哪些内容？** → 快速开始、Matter 桥步骤、小爱语音桥、Agent 接入（含 dsh-go）、下载与校验、技能包、版本记录。
- **免费吗？** → 免费提供给伙伴与客户使用，不存在销售行为；禁止作为商品出售、出租、付费分发、二次分发或反向工程。
- **HA 面板打不开 / 白屏？** → 检查 WebView 版本（需 Chromium 90+）以及设备是否在同一局域网；更多排障见官网与技能包。

---

## 6. 版本记录

| 版本 | 日期 | 说明 |
|---|---|---|
| 0.1.7 | 2026-12-17 | 首次收录：官网 / 网盘下载入口与校验值、技能包镜像；对应官网 0.1.7（HA 2026.12.2 等） |
| 0.1.8 | 2026-12-19 | 新增小爱语音助手 · 语音桥（OpenAI 兼容 / Anthropic / Gemini、工具确认门、本地 TTS 与 dsh-go 交接） |
| 0.1.9 | 2026-12-19 | 技术栈升级（matterbridge 3.11.8、PRoot 5.1.107.105、zxing 3.5.4、Go 1.27.5、compileSdk 37.2 / targetSdk 36、Gradle 9.9.4）+ MIUI / HyperOS 覆盖安装自动化 |
| 0.1.10 | 2026-12-19 | 语音桥：HA 自动发现多选音箱 + 触发词扩展 |
| 0.1.11 | 2026-12-19 | 唤醒触发链路修复、诊断与 TTS / 架构边界核实 |
| 0.1.12 | 2026-12-19 | `mute_xiaoai` 式原生静音、等待语、快速设备查询与延迟优化 |
| 0.1.13 | 2026-12-19 | L16A 原生播报截断修复、HA 数据快速路径与本地 TTS 冷却 |
| 0.1.14 | 2026-12-19 | 原生播报持续压制、低思考 Gemini Flash-Lite 与更快反馈 |
| 0.1.15 | 2026-12-19 | 轮询提速、静音链路去阻塞与 MiniMax-M3 关闭思考 |
| 0.1.16 | 2026-12-19 | 200ms 轮询、热连接直发 pause、快答跳过等待语与总耗时压缩 |
| 0.1.17 | 2026-12-19 | 当前官网版本：pause/stop 并发提交、发现即守护、本地 TTS 1.8s、同文本去重 2s；APK 与技能包哈希已核对 |
| 0.1.18 | 2026-12-21 | 最新迭代，待官网上线：MiniMax 预设升级 M3.1-Flash / 新增 M4 预设，思考参数改用 `reasoning_effort`（旧 M3 兼容） |