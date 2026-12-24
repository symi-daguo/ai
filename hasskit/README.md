# SYMI HASSKIT（hasskit）

[← 返回总目录](../README.md)

- **一句话**：在 Android 手机 / 平板 / 电视盒子上用单个 APK 部署并守护 Home Assistant Core——首次打开自动解包运行环境，局域网访问 `http://<IP>:8123` 面板，内置 Matter 桥、3D Home 桥（3D 展厅 / 场景绑定）、米家场景同步与小爱语音助手 · 语音桥，遥控器也能完成全部操作。
- **状态**：未开源（闭源）｜免费提供给伙伴与客户使用
- **版权与许可**：版权归 安徽肆米智能科技有限公司（SYMI）所有；免费提供给伙伴与客户使用，无付费门槛，禁止出售、出租、付费分发、二次分发和反向工程。
- **视频关键词**：Home Assistant · HA · hasskit · HASSKIT · 手机装 HA · 电视盒子装 HA · 单 APK 部署 HA · Matter 桥 · 3D Home · 3D 展厅 · 3D 空间包 · 米家场景同步 · symi_showroom · 小爱语音助手 · 语音桥 · 语音控 HA · 原生静音 · 本地 TTS · dsh-go · 智能家居中枢
- **支持平台**：Android 8.0+（arm64-v8a）；手机 / 平板 / Android TV / 电视盒子；已真机验证 Android 17（Redmi / HyperOS）
- **当前版本**：0.1.20（versionCode 56，官网当前可下载）
- **0.1.20 更新要点**：3D Home 桥接随 APK 发布——新增 `/symi/3d/*` 与 Agent 协作端点（集成导入、项目导入 / 查询 / 切换确认门禁、绑定提议 / 确认 / 批量设置、场景重建，`verify` 含 `three_d_ready`）；侧栏 `SYMI 3D Home`（`/symi-3d`）支持全屏；首次安装自动确保 `custom_components` 目录存在；新增客户技能 `symi-3d-home`（仅使用本地交付文件，不从云端下载）；`status` 合并真实 `symi_3d` 的对象 / 场景 / 绑定 / 面板状态并剔除本机路径。
- **0.1.19 更新要点**：HA 统一管理 + 3D 展厅桥——内置官方小米家庭集成作为设备控制面；新增 `symi_showroom` 1.0.0，把米家 App 手动场景同步为 HA `scene.*` 实体；扫码授权同时写入小爱语音与米家场景会话（应用私有目录 0600，不进入 HA 配置备份）；可导出脱敏 HA 拓扑（`symi-ha-showroom/1.0`，自动剔除 token / 密码 / cookie / DID 等敏感字段）供 3D 项目按 `area_id/device_id/entity_id` 匹配。
- **0.1.18 更新要点**：MiniMax 默认预设升级为 `MiniMax-M3.1-Flash`，新增 `MiniMax-M4` 预设；M3.1 / M4 改用 `reasoning_effort`，旧 `MiniMax-M3` 仍兼容；真机长时运行体检与公开文档脱敏。

---

## 1. 下载（官网为准）

> APK 约 577 MB（550.9 MiB），超过 GitHub 单文件 100 MB 限制，**不在本仓库存放**——请从官网直链或官方网盘下载。
> 本页所有版本、大小与 SHA-256 已于 2026-12-23 与官网页及下载文件逐项核对一致。

- **官网（下载总页）**：https://hasskit.cnsymi.cn/
- **直接下载 APK（0.1.20，官网服务器直链）**：https://hasskit.cnsymi.cn/download/symi-hasskit-0.1.20.apk
- **百度网盘（0.1.20，与服务器直链为同一构建）**：https://pan.baidu.com/s/1UCU6l72JXnW5xZq34WmNSQ?pwd=3fxv （提取码 `3fxv`，文件名 `symi-hasskit-0.1.20.apk`）
- **Agent 技能包（本文件夹已镜像，与官网逐字节一致）**：
  - 主技能：[symi-hasskit-skill.zip](./symi-hasskit-skill.zip) ｜ 官网：https://hasskit.cnsymi.cn/download/symi-hasskit-skill.zip
  - 3D Home 技能：[symi-3d-home-skill.zip](./symi-3d-home-skill.zip) ｜ 官网：https://hasskit.cnsymi.cn/download/symi-3d-home-skill.zip
  - 3D 展厅桥技能：[symi-ha-showroom-skill.zip](./symi-ha-showroom-skill.zip) ｜ 官网：https://hasskit.cnsymi.cn/download/symi-ha-showroom-skill.zip

### 下载后核对（0.1.20）

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `symi-hasskit-0.1.20.apk` | 577,631,131 字节（550.9 MiB） | `8122b6c40c953b0e98fe9032b94f2968131577fa7d3a97f9be598f3d1fdf9fd0` |
| `symi-hasskit-skill.zip` | 18,844 字节（18.4 KiB） | `52c8ddecfa1a1fc8a80dde08e94dc916c3ff43094763e9faaef128372e6d5549` |
| `symi-3d-home-skill.zip` | 5,840 字节（5.7 KiB） | `1ef799a61f7ce9d01bad827f14bba267fc2b15bf312180636f0fa74213cd94b3` |
| `symi-ha-showroom-skill.zip` | 5,405 字节（5.3 KiB） | `91a1e96cd4850a66606075600b757b0a86822481e5fbec16a81b2b8b4efb940a` |

> 安装包采用固定签名证书，覆盖安装可保留 `state/` 中的 HA 配置、Matter 配对、token 与运行数据；**不要卸载旧版**。官网已移除 0.1.18 / 0.1.19 直链（实测 404），请下载 0.1.20。

---

## 2. 需要联系客服吗

**否。** 直接到官网下载安装即可。只有项目页标注「需客服」的项目（SYMI 远程协助）才需要私信客服。

---

## 3. 按用户角色执行

### 手机 / 电视盒子：一台 Android 设备就是 Home Assistant 主机

1. 从官网直链或网盘下载 `symi-hasskit-0.1.20.apk` 并安装（允许「未知来源安装」；微信内不能直接下，请点右上角「…」→ 在浏览器打开）。
2. 首次打开点「部署并启动」——等待解包运行环境与 Home Assistant 启动（约 40–60 秒，首次可能到 2–3 分钟），期间保持屏幕常亮。
3. 状态卡出现 `http://<IP>:8123` 后，三选一进入 HA 面板：点「打开 HA 面板」（应用内整屏，不依赖外部浏览器）、电脑浏览器输入同一地址、或装官方 Home Assistant App 后连接该地址。**进入后立即创建账户**。
4. 「系统保活设置」→ 省电策略改为「无限制」、允许自启动，最近任务里加锁（部分机型会强杀前台服务）。
5. 添加集成（含品牌官方集成）：面板内「设置 → 设备与服务 → 添加集成」。
6. （可选）Matter 桥：首页「Matter 桥」勾选「启用」→ 重启服务 →「打开 Matter 配置」→ 粘贴 HA 长期访问令牌（头像 → 安全 → 长期访问令牌 → 创建）→ 勾选要发布的设备 → 用 11 位配对码在家庭 App「添加配件 → 更多选项 → 手动输入代码」完成配对。
7. （可选）小爱语音助手 · 语音桥：App 底部「Agent」→「小爱语音助手 · 语音桥」→ 选供应商预设（支持 OpenAI 兼容 / Anthropic / Gemini 协议与多家云模型 / 本地 Ollama）→ 在 API Key 密码框填写**你自己的** Key →「保存配置」→「测试当前配置」。支持 HA 自动发现多选音箱、触发词扩展、原生静音、200ms 轮询与本地 TTS；语音桥默认关闭；写操作需语音确认，密钥经 Android Keystore 加密只存本机。
8. （可选，0.1.20）3D Home 桥：HA 启动后在侧栏打开 `SYMI 3D Home`（`/symi-3d`），导入 SYMI 本地交付的 `symi_3d` 集成 zip 与 3D 项目包；项目切换与绑定确认需要显式 `confirm:true`；状态与 `verify` 可检查 `three_d_ready`。配套安装 `symi-3d-home` 技能，让 Agent 按规范调用 `/symi/3d/*`。
9. （可选，0.1.19+）米家场景同步：App 扫码授权一次，同时获取小爱语音凭据与米家场景会话；内置 `symi_showroom` 会把米家 App 手动场景同步为 HA `scene.*` 实体，并支持导出脱敏后的 HA 区域 / 设备 / 实体 / 场景数据。会话写入应用私有目录（0600），不进入 HA 配置备份；「清除本机授权」会同时清除两套凭据与场景会话。

### 覆盖升级（保留数据）

- 直接覆盖安装即可（系统安装器或 `adb install -r`），**不要卸载**——卸载会清空 `state/` 里的 HA 配置、Matter 配对、token 与会话数据。
- 小米 / HyperOS 若弹「验证身份」或禁止安装，由机主在手机上确认一次后继续覆盖安装；0.1.20 已通过 Android 17 真机覆盖安装验证，首装时间保持不变。

### 电视 / 盒子开机自启（固件支持时）

```bash
adb shell settings put system boot_auto_play 0
adb shell settings put system start_3rd_app com.symi.hasskit
```

### Agent（技能包 + 局域网接口）

- 把对应技能 zip 解压到 Agent 的 skills 目录：
  - 主技能 `symi-hasskit-skill.zip` → `symi-hasskit/SKILL.md`
  - 3D Home 技能 `symi-3d-home-skill.zip` → `symi-3d-home/SKILL.md`
  - 3D 展厅桥技能 `symi-ha-showroom-skill.zip` → `symi-ha-showroom/SKILL.md`
- 局域网 Agent 用首页「Agent 接入」卡片复制的 Bearer 令牌访问：`/symi/agent/info`、`/symi/agent/log`、`/symi/ha/states`、`/symi/ha/integrations`、`/symi/ha/service`、`/symi/matter`、`/symi/tts`、`/symi/voice/status`、`/symi/voice/ask`、`/symi/voice/audio/<id>` 等。
- 3D 相关端点（0.1.20）：`GET /symi/3d/status`、`GET /symi/3d/verify`、`GET /symi/3d/projects`、`GET /symi/3d/project`、`POST /symi/3d/integration/import`、`POST /symi/3d/project/import`、`POST /symi/3d/project/select`（必须 `confirm:true`）、`POST /symi/3d/bindings/propose`、`POST /symi/3d/bindings/confirm`、`POST /symi/3d/bindings/set`、`POST /symi/3d/scenes/create`。
- 展厅桥相关端点（0.1.19+）：`/symi/showroom/status|export|sync|run` 与 `/api/symi_showroom/*`（`run` 必须 `confirm:true`）。

---

## 4. 设备要求与安全

- ABI：`arm64-v8a`（32 位设备不支持）
- Android 8.0（API 26）及以上；可用存储约 2 GB（解包后约 2.0 GB）
- 内存：HA 稳态占用 350–550 MB，建议设备总内存 ≥ 3 GB
- WebView：需要 Chromium 90+（老固件 66 会白屏）
- 面板默认监听 `0.0.0.0:8123`，**首次启动后请立即创建账户**；只在可信局域网使用，不要把 8123 端口映射到公网
- 语音桥模型 API Key / TTS Token 只在 App 内填写，由 Android Keystore 加密保存到应用私有目录，不进入日志、配置备份、APK、仓库或站点；APK 不预置任何 Key
- 3D Home 桥与展厅桥沿用 Bearer 鉴权；导入、项目切换、绑定确认、场景变更等写操作要求 `confirm:true`；`symi-3d-home` 技能只使用 SYMI 本地交付文件，不从云端下载集成或项目
- 米家场景会话仅保存在应用私有路径（0600），不进入 HA 配置备份；导出的 HA 拓扑自动剔除 token / 密码 / cookie / DID / 唯一标识等敏感字段

---

## 5. 常见问题

- **为什么仓库里没有 APK？** → APK 约 577 MB，超过 GitHub 单文件 100 MB 限制；请从官网直链或百度网盘下载。
- **百度网盘有吗？** → 有，0.1.20 已上传：https://pan.baidu.com/s/1UCU6l72JXnW5xZq34WmNSQ?pwd=3fxv （提取码 `3fxv`）。
- **小米 / HyperOS 覆盖安装被拦截？** → 不要在系统设置里卸载旧版；按提示完成「验证身份」后继续覆盖安装即可保留 `state/` 数据。
- **有源码吗？** → 未开源（私有仓库 `https://github.com/symi-daguo/hasskit`，仅授权可见）。
- **3D Home 桥怎么用？** → 升级到 0.1.20，HA 就绪后打开侧栏 `SYMI 3D Home`（`/symi-3d`），导入 SYMI 本地交付的集成 zip 与项目包；同时把 `symi-3d-home-skill.zip` 装到 Agent；切换项目与确认绑定需显式确认。
- **米家场景同步是什么？** → 0.1.19+ 内置 `symi_showroom`：扫码授权后把米家 App 手动场景同步成 HA `scene.*`，可由 HA 原生服务、`/symi/showroom/run` 与 3D Home 的 `ha/actions` 触发；不会写入或改动米家设备本身。
- **官网还有哪些内容？** → 快速开始、Matter 桥步骤、3D Home 桥、小爱语音桥、Agent 接入（含 dsh-go）、下载与校验、技能包、版本记录。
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
| 0.1.17 | 2026-12-19 | pause/stop 并发提交、发现即守护、本地 TTS 1.8s、同文本去重 2s；APK 与技能包哈希已核对 |
| 0.1.18 | 2026-12-21 | MiniMax 默认预设升级 M3.1-Flash / 新增 M4 预设，思考参数改用 `reasoning_effort`（旧 M3 兼容）；真机运行体检与公开文档脱敏 |
| 0.1.19 | 2026-12-22 | HA 统一管理 + 3D 展厅桥：内置 `symi_showroom` 1.0.0、米家手动场景同步为 HA `scene.*`、扫码同时获取米家场景会话、脱敏 HA 拓扑导出、`/symi/showroom/*` 与 `/api/symi_showroom/*`；新增 `symi-ha-showroom` 技能 |
| 0.1.20 | 2026-12-22 | 当前官网版本：3D Home 桥接随包发布（`/symi/3d/*`、集成 / 项目导入、项目切换确认门禁、绑定提议 / 确认 / 批量设置、场景重建、侧栏全屏 `SYMI 3D Home`、`verify` 含 `three_d_ready`）；新增 `symi-3d-home` 技能；APK 与三个技能包哈希已与官网核对一致 |