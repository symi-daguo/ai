# SYMI HASSKIT（hasskit）

[← 返回总目录](../README.md)

- **一句话**：在 Android 手机 / 平板 / 电视盒子上用单个 APK 部署并守护 Home Assistant Core——首次打开自动解包运行环境，局域网访问 `http://<IP>:8123` 面板，内置 Matter 桥、3D Home 桥（3D 展厅 / 场景绑定）、米家场景同步与小爱语音助手 · 语音桥，支持遥控器操作。
- **状态**：未开源（闭源）｜免费提供给伙伴与客户使用
- **版权与许可**：版权归 安徽肆米智能科技有限公司（亖米 / SYMI）所有；免费提供给伙伴与客户使用，不进行销售；允许个人或企业内部部署、二次开发、教学演示与非商业原样转发（需保留来源与声明）；禁止出售、出租、付费分发或隐瞒来源的收费服务；不授予商标使用许可。完整条款见 [官网免费使用与合规声明](https://hasskit.cnsymi.cn/compliance.html)。
- **视频关键词**：Home Assistant · HA · hasskit · HASSKIT · 手机装 HA · 电视盒子装 HA · 单 APK 部署 HA · Matter 桥 · 3D Home · 3D 展厅 · 3D 空间包 · 米家场景同步 · symi_showroom · 小爱语音助手 · 语音桥 · 语音控 HA · 扫码授权 · 账号音箱多选 · 原生静音 · 本地 TTS · dsh-go · 外部 Agent · HA 2026.12.4 · 智能家居中枢 · UI 设计规范 · 无障碍 · 44px 触控目标
- **支持平台**：Android 8.0+（arm64-v8a）；手机 / 平板 / Android TV / 电视盒子；已真机验证 Android 17（Redmi / HyperOS）
- **当前版本**：0.1.24（官网当前可下载，versionCode 60）。
- **0.1.24 更新要点**：HASSKIT Android APK 与官网完成 UI 设计规范落地（新增 `DESIGN.md`、`site/tokens.css` 与 Android dimens / colors / themes Token 单一来源）——最小字号 12sp / 12px、触控目标 ≥44px/dp、主按钮深墨色对比度 ≥4.5:1、菜单键盘 Esc / 点击外部关闭与焦点归还、诊断按钮纵向全宽、卡片与按钮间距修复；运行环境与 0.1.23 一致（Home Assistant 2026.12.4 / matterbridge 3.11.9 / matterbridge-hass 1.7.2），覆盖安装保留数据。
- **0.1.23 更新要点**：运行环境升级到 Home Assistant 2026.12.4、matterbridge 3.11.9 / matterbridge-hass 1.7.2（Xiaomi Home 保持 v0.5.0、Node.js 26.15.1）；Agent 页新增第三方可选入口「高级 Agent（可选）· DSH Go」——不内置、不打包、不修改，已安装则打开，未安装跳转官方 GitHub Releases；覆盖安装保留配置与数据。
- **0.1.22 更新要点**：米家扫码授权体验优化——扫码成功后自动切换为「已授权」，不再停留在旧二维码页；页面直接展开当前小米账号下的音箱列表，按友好名称与型号多选保存，不再需要填写序列号；返回语音桥页面后自动刷新已选音箱。
- **0.1.21 更新要点**：重启恢复更稳定：设备或应用重启后自动恢复 3D Home 场景与侧栏面板，无需手动重新加载；补充访问令牌自动恢复、配置写入保护与异常处理；升级覆盖安装保留数据。
- **0.1.20 更新要点**：新增 3D Home 桥接：支持导入 3D 空间工程、绑定家中设备与米家场景，并在侧栏打开全屏 3D 面板；支持场景重建与本地项目包导入，覆盖升级保留原有数据。

---

## 官网与在线预览（2027-01-02 复核）

> 下表 URL 均于 2027-01-02 复核：状态码、Content-Type 与大小已核对；官网首页、能力页与合规页与仓库 `site/` 下对应文件逐字节一致；`tokens.css` 与 `app.js` 也已核对（11,188 字节 / 1,591 字节）。

### 官网与页面锚点

| 入口 | 地址 | 实测状态 |
|---|---|---|
| 官网首页（下载总页，当前 0.1.24） | https://hasskit.cnsymi.cn/ | 200 · text/html · 36,506 字节 |
| 能力与优势（在线讲解页） | https://hasskit.cnsymi.cn/capabilities.html | 200 · text/html · 72,677 字节；小爱接入、Matter、两种 Agent 联动、实测数据与边界 |
| 免费使用与合规声明 | https://hasskit.cnsymi.cn/compliance.html | 200 · text/html · 26,967 字节；免费许可、第三方组件（含 DSH Go 外部可选与 AGPL-3.0 说明）、商标独立性、隐私与免责声明 |
| 能力介绍 | https://hasskit.cnsymi.cn/#features | 200（首页锚点 `#features`） |
| 使用要求 | https://hasskit.cnsymi.cn/#requirements | 200（首页锚点 `#requirements`） |
| 快速开始 | https://hasskit.cnsymi.cn/#quickstart | 200（首页锚点 `#quickstart`） |
| Matter 桥步骤 | https://hasskit.cnsymi.cn/#matter | 200（首页锚点 `#matter`） |
| dsh-go 说明 | https://hasskit.cnsymi.cn/#dshgo | 200（首页锚点 `#dshgo`） |
| 配套项目 | https://hasskit.cnsymi.cn/#repos | 200（首页锚点 `#repos`） |
| Agent 接入 | https://hasskit.cnsymi.cn/#agent | 200（首页锚点 `#agent`） |
| 下载 | https://hasskit.cnsymi.cn/#download | 200（首页锚点 `#download`） |
| 技能包 | https://hasskit.cnsymi.cn/#skills | 200（首页锚点 `#skills`） |
| 版本记录 | https://hasskit.cnsymi.cn/#releases | 200（首页锚点 `#releases`） |

### 下载入口

| 文件 | 官网直链 | 本仓镜像 |
|---|---|---|
| APK（0.1.24，578,891,155 字节） | https://hasskit.cnsymi.cn/download/symi-hasskit-0.1.24.apk | 不在仓库（超过 GitHub 单文件限制） |
| 主技能包 | https://hasskit.cnsymi.cn/download/symi-hasskit-skill.zip | [symi-hasskit-skill.zip](./symi-hasskit-skill.zip) |
| 3D Home 技能包 | https://hasskit.cnsymi.cn/download/symi-3d-home-skill.zip | [symi-3d-home-skill.zip](./symi-3d-home-skill.zip) |
| 3D 展厅桥技能包 | https://hasskit.cnsymi.cn/download/symi-ha-showroom-skill.zip | [symi-ha-showroom-skill.zip](./symi-ha-showroom-skill.zip) |
| 百度网盘（0.1.24） | 官网已标注「待上传」，暂无 0.1.24 分享链接；请优先使用服务器直链 | — |

### Agent / API 入口（设备局域网内）

- 装好并启动后，HA 面板与 Agent 接口在同一局域网：`http://<设备IP>:8123/`；Agent 令牌从 App 首页「Agent 接入」卡片复制。
- 常用端点：`/symi/agent/info`、`/symi/agent/log`、`/symi/ha/states`、`/symi/ha/integrations`、`/symi/ha/service`、`/symi/matter`、`/symi/tts`、`/symi/voice/status`、`/symi/voice/ask`；3D Home 与展厅桥端点见下文「Agent（技能包 + 局域网接口）」。
- 配套容器化方案：[symi-ha-stack](https://github.com/symi-daguo/symi-ha-stack)（v1.1.8：Home Assistant 2026.12.4 / Matter Hub 2.2.0，[Release v1.1.8](https://github.com/symi-daguo/symi-ha-stack/releases/tag/v1.1.8)）。
- dsh-go（第三方通用 Android Agent）：GitHub Releases https://github.com/ccch1mneyyy/dsh-Go/releases/latest 。

### 图片与图标

| 资源 | 地址 | 实测状态 |
|---|---|---|
| 品牌图标（页面图标与 `og:image` 同图） | https://hasskit.cnsymi.cn/icon-512.png | 200 · image/png · 286,878 字节 · 512×512 RGBA |

> 备注：`/download/` 目录列表已关闭（403），请使用上表直链；dsh-go 的下载入口见官网「dsh-go」区块的 GitHub Releases 链接。

---

## 1. 下载（官网为准）

> APK 约 552.1 MiB（578,891,155 字节），超过 GitHub 单文件 100 MB 限制，**不在本仓库存放**——请从官网直链下载。
> 本页版本、大小与 SHA-256 已于 2027-01-02 与官网页面复核一致；三个技能包镜像与官网下载文件逐字节一致。0.1.23 旧直链已 404；0.1.24 的百度网盘链接待上传，官网页面已标注，避免误下旧版。

- **官网（下载总页）**：https://hasskit.cnsymi.cn/
- **直接下载 APK（0.1.24，官网服务器直链）**：https://hasskit.cnsymi.cn/download/symi-hasskit-0.1.24.apk
- **百度网盘（0.1.24）**：官网当前标注「待上传」，暂无新分享链接；请优先使用上面的服务器直链，待官方上传后再以官网页面为准。
- **配套容器化方案**：[symi-ha-stack](https://github.com/symi-daguo/symi-ha-stack)（v1.1.8，面向家用服务器与 N100 的 Home Assistant + Matter Hub 容器化方案，与本 App 使用同一套 Matter 发布思路）。
- **Agent 技能包（本文件夹已镜像，与官网逐字节一致）**：
  - 主技能：[symi-hasskit-skill.zip](./symi-hasskit-skill.zip) ｜ 官网：https://hasskit.cnsymi.cn/download/symi-hasskit-skill.zip
  - 3D Home 技能：[symi-3d-home-skill.zip](./symi-3d-home-skill.zip) ｜ 官网：https://hasskit.cnsymi.cn/download/symi-3d-home-skill.zip
  - 3D 展厅桥技能：[symi-ha-showroom-skill.zip](./symi-ha-showroom-skill.zip) ｜ 官网：https://hasskit.cnsymi.cn/download/symi-ha-showroom-skill.zip

### 下载后核对（0.1.24）

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `symi-hasskit-0.1.24.apk` | 578,891,155 字节（552.1 MiB） | `0fdffd3db74be82ce37c613bff5037df81724d0783cda2a7cbec18c099035d94` |
| `symi-hasskit-skill.zip` | 21,749 字节（21.2 KiB） | `f7fddf0488e76006926e41a70f135a64becb09d6475584d1f186b43773c3cea9` |
| `symi-3d-home-skill.zip` | 6,190 字节（6.0 KiB） | `f5c9506f12da25f6de9914875eab047e0024e68d8a11374967dada6daed0e8c1` |
| `symi-ha-showroom-skill.zip` | 5,781 字节（5.6 KiB） | `49be4eb45390164ec4a77a5436253d780e0c5c5f21a5851f44f47e98fc9404f7` |

> 安装包采用固定签名证书（SHA-256 指纹前缀 `ba74e891…0f504`，与上一版一致），覆盖安装可保留 `state/` 中的 HA 配置、Matter 配对、token 与运行数据；**不要卸载旧版**。当前官网提供 0.1.24 下载，旧版直链已移除。

---

## 2. 需要联系客服吗

**否。** 直接到官网下载安装即可。只有项目页标注「需客服」的项目（SYMI 远程协助）才需要私信客服。

---

## 3. 按用户角色执行

### 手机 / 电视盒子：一台 Android 设备就是 Home Assistant 主机

1. 从官网直链下载 `symi-hasskit-0.1.24.apk` 并安装（允许「未知来源安装」；微信内不能直接下，请点右上角「…」→ 在浏览器打开）。
2. 首次打开点「部署并启动」——等待解包运行环境与 Home Assistant 启动（约 40–60 秒，首次可能到 2–3 分钟），期间保持屏幕常亮。
3. 状态卡出现 `http://<IP>:8123` 后，三选一进入 HA 面板：点「打开 HA 面板」（应用内整屏，不依赖外部浏览器）、电脑浏览器输入同一地址、或装官方 Home Assistant App 后连接该地址。**进入后立即创建账户**。
4. 「系统保活设置」→ 省电策略改为「无限制」、允许自启动，最近任务里加锁（部分机型会强杀前台服务）。
5. 添加集成（含品牌官方集成）：面板内「设置 → 设备与服务 → 添加集成」。
6. （可选）Matter 桥：首页「Matter 桥」勾选「启用」→ 重启服务 →「打开 Matter 配置」→ 粘贴 HA 长期访问令牌（头像 → 安全 → 长期访问令牌 → 创建）→ 勾选要发布的设备 → 用 11 位配对码在家庭 App「添加配件 → 更多选项 → 手动输入代码」完成配对。0.1.24 沿用 0.1.23 内置的 matterbridge 3.11.9 / matterbridge-hass 1.7.2，默认关闭。
7. （可选）小爱语音助手 · 语音桥：App 底部「Agent」→「小爱语音助手 · 语音桥」→ 选供应商预设（支持 OpenAI 兼容 / Anthropic / Gemini 协议与多家云模型 / 本地 Ollama）→ 在 API Key 密码框填写**你自己的** Key →「保存配置」→「测试当前配置」。支持 HA 自动发现多选音箱、触发词扩展、原生静音、200ms 轮询与本地 TTS；语音桥默认关闭；写操作需语音确认，密钥经 Android Keystore 加密只存本机。
8. （可选，0.1.22+）扫码授权选择账号音箱：在「Agent」页或语音桥页点「扫码授权 / 从账号拉取音箱」，用厂商 App 扫码；扫码成功后页面自动进入「已授权」态并隐藏二维码，下方列出当前小米账号下的音箱（友好名称 + 型号，同名设备以尾号区分），勾选需要的一台或多台（支持刷新列表 / 全选 / 清空），点「保存并返回」；未勾选任何音箱时不会保存。返回语音桥页面后自动刷新已选音箱；HA 尚未发现的已选账号音箱会标注为「来自扫码选择的账号音箱」。**页面不再提供序列号 / DID 输入框，也不需要手填。**
9. （可选，0.1.20+）3D Home 桥：HA 启动后在侧栏打开 `SYMI 3D Home`（`/symi-3d`），导入 SYMI 本地交付的 `symi_3d` 集成 zip 与 3D 项目包；项目切换与绑定确认需要显式 `confirm:true`；状态与 `verify` 可检查 `three_d_ready`。0.1.21 起设备或应用重启后会自动加载 3D Home，无需手动重新导入。配套安装 `symi-3d-home` 技能，让 Agent 按规范调用 `/symi/3d/*`。
10. （可选，0.1.19+）米家场景同步：App 扫码授权一次，同时获取小爱语音凭据与米家场景会话；内置 `symi_showroom` 会把米家 App 手动场景同步为 HA `scene.*` 实体，并支持导出脱敏后的 HA 区域 / 设备 / 实体 / 场景数据。会话写入应用私有目录（0600），不进入 HA 配置备份；「清除本机授权」会同时清除两套凭据与场景会话。
11. （可选，0.1.23+）第三方外部 Agent：App「Agent」页提供「高级 Agent（可选）· DSH Go」入口；检测到已安装 `io.github.ccch1mneyyy.dsh_app` 时打开应用，未安装时跳转官方 GitHub Releases。DSH Go 不内置、不打包、不修改（核心 AGPL-3.0），HASSKIT 不读取其私有数据或令牌；不安装它不影响主功能。

### 覆盖升级（保留数据）

- 直接覆盖安装即可（系统安装器或 `adb install -r`），**不要卸载**——卸载会清空 `state/` 里的 HA 配置、Matter 配对、token 与会话数据。
- 小米 / HyperOS 若弹「验证身份」或禁止安装，由机主在手机上确认一次后继续覆盖安装；覆盖安装后首装时间保持不变，HA 配置、Matter 配对、授权与会话数据均保留。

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
- 3D 相关端点（0.1.20+）：`GET /symi/3d/status`、`GET /symi/3d/verify`、`GET /symi/3d/projects`、`GET /symi/3d/project`、`POST /symi/3d/integration/import`、`POST /symi/3d/project/import`、`POST /symi/3d/project/select`（必须 `confirm:true`）、`POST /symi/3d/bindings/propose`、`POST /symi/3d/bindings/confirm`、`POST /symi/3d/bindings/set`、`POST /symi/3d/scenes/create`。
- 展厅桥相关端点（0.1.19+）：`/symi/showroom/status|export|sync|run` 与 `/api/symi_showroom/*`（`run` 必须 `confirm:true`）。

---

## 4. 安装后怎么验证

- **版本号核对**：安装后在系统设置「应用 → HASSKIT」查看版本，应为 `0.1.24`（versionCode 60）；覆盖升级时首装时间保持不变即说明数据保留成功。HA 面板「设置 → 关于」应显示 Home Assistant Core `2026.12.4`。
- **运行状态**：局域网 Agent 带 Bearer 令牌访问 `GET /symi/agent/info`，`ha_state` 应为 `RUNNING`；首页状态卡显示「运行中」并给出 `http://<IP>:8123`。
- **3D Home 就绪检查**：`GET /symi/3d/status` 查看加载状态与对象 / 场景 / 绑定计数；`GET /symi/3d/verify` 校验安装、加载、实体、面板等就绪项（含 `three_d_ready`）。
- **技能包校验**：解压前按本页「下载后核对」表核对三个技能 zip 的大小与 SHA-256；解压后目录内为对应 `SKILL.md`（`symi-hasskit/`、`symi-3d-home/`、`symi-ha-showroom/`）。
- **APK 校验**：安装前按核对表核对 APK 大小与 SHA-256；签名为固定证书，覆盖安装可保留数据。

---

## 5. 设备要求与安全

- ABI：`arm64-v8a`（32 位设备不支持）
- Android 8.0（API 26）及以上；可用存储约 2 GB（解包后约 2.0 GB）
- 内存：HA 稳态占用 350–550 MB，建议设备总内存 ≥ 3 GB
- WebView：需要 Chromium 90+（老固件 66 会白屏）
- 面板默认监听 `0.0.0.0:8123`，**首次启动后请立即创建账户**；只在可信局域网使用，不要把 8123 端口映射到公网
- 语音桥模型 API Key / TTS Token 只在 App 内填写，由 Android Keystore 加密保存到应用私有目录，不进入日志、配置备份、APK、仓库或站点；APK 不预置任何 Key
- 3D Home 桥与展厅桥沿用 Bearer 鉴权；导入、项目切换、绑定确认、场景变更等写操作要求 `confirm:true`；`symi-3d-home` 技能只使用 SYMI 本地交付文件，不从云端下载集成或项目
- 米家场景会话仅保存在应用私有路径（0600），不进入 HA 配置备份；导出的 HA 拓扑自动剔除 token / 密码 / cookie / DID / 唯一标识等敏感字段
- 第三方 DSH Go 仅作外部可选客户端，不随 APK 分发；HASSKIT 不读取其私有目录、账号或令牌，也不修改其代码

---

## 6. 常见问题

- **为什么仓库里没有 APK？** → APK 约 552.1 MiB（578,891,155 字节），超过 GitHub 单文件 100 MB 限制；请从官网服务器直链下载。
- **百度网盘有吗？** → 0.1.24 当前在官网标注「待上传」，暂无新分享链接；请优先使用官网服务器直链，不要使用旧版 0.1.23 网盘链接。
- **小米 / HyperOS 覆盖安装被拦截？** → 不要在系统设置里卸载旧版；按提示完成「验证身份」后继续覆盖安装即可保留 `state/` 数据。
- **有源码吗？** → 未开源，代码仓库为私有；仅提供编译好的 APK 与配套技能包。允许个人 / 企业内部部署、二次开发（配置、集成、自动化与场景扩展）、教学演示与非商业原样转发（保留来源与声明）；完整边界见 [官网免费使用与合规声明](https://hasskit.cnsymi.cn/compliance.html)。
- **扫码后停在二维码页、或要求填写序列号 / DID？** → 这是 0.1.21 及更早版本的交互；升级到 0.1.22 或更高（当前 0.1.24）后，扫码成功会自动进入「已授权」并直接列出账号音箱供多选保存。若音箱列表为空，先确认扫码的是绑定音箱的小米账号，再点「刷新列表」。
- **3D Home 桥怎么用？** → 升级到 0.1.24，HA 就绪后打开侧栏 `SYMI 3D Home`（`/symi-3d`），导入 SYMI 本地交付的集成 zip 与项目包；同时把 `symi-3d-home-skill.zip` 装到 Agent；切换项目与确认绑定需显式确认。0.1.21 起重启后 3D Home 自动加载。
- **米家场景同步是什么？** → 0.1.19+ 内置 `symi_showroom`：扫码授权后把米家 App 手动场景同步成 HA `scene.*`，可由 HA 原生服务、`/symi/showroom/run` 与 3D Home 的 `ha/actions` 触发；不会写入或改动米家设备本身。
- **DSH Go 是内置的吗？** → 不是。0.1.23 起只在 Agent 页提供外部可选入口，不打包、不内置、不修改 DSH Go（第三方，核心 AGPL-3.0）；已安装则打开，未安装跳转官方 GitHub Releases。
- **0.1.24 改了什么？** → 仅做 UI 设计规范与可访问性收敛：`DESIGN.md` 与 Token 单一来源、网页与 Android 最小字号 12px/12sp、触控目标 ≥44px/dp、按钮对比度与状态反馈、菜单键盘操作与焦点归还、诊断按钮纵向排布等；运行环境、接口契约与 0.1.23 相同，可直接覆盖安装。
- **官网还有哪些内容？** → [能力与优势在线讲解页](https://hasskit.cnsymi.cn/capabilities.html)、[免费使用与合规声明](https://hasskit.cnsymi.cn/compliance.html)、快速开始、Matter 桥步骤、3D Home 桥、小爱语音桥、Agent 接入（含 dsh-go 外部可选说明）、下载与校验、技能包、版本记录。
- **免费吗？** → 免费提供给伙伴与客户使用，不进行销售；允许个人 / 企业内部部署、二次开发、教学演示与非商业原样转发；请勿出售、出租、付费分发，或隐瞒来源提供收费服务；不授予商标使用许可。
- **HA 面板打不开 / 白屏？** → 检查 WebView 版本（需 Chromium 90+）以及设备是否在同一局域网；更多排障见官网与技能包。

---

## 7. 版本记录

| 版本 | 日期 | 说明 |
|---|---|---|
| 0.1.24 | 2027-01-02 | 当前官网版本：HASSKIT Android 与官网 UI 设计规范落地（DESIGN.md、Token 单一来源、无障碍与 44px/44dp 触控、对比度与布局修复）；versionCode 60；运行环境与接口契约同 0.1.23；覆盖安装保留数据 |
| 0.1.23 | 2027-01-01 | Home Assistant 2026.12.4 / matterbridge 3.11.9 / matterbridge-hass 1.7.2；Agent 页新增第三方可选「高级 Agent（可选）· DSH Go」外部入口（不内置、不打包）；覆盖安装保留数据 |
| 0.1.22 | 2026-12-25 | 米家扫码授权体验优化——扫码成功后自动切换为「已授权」，不再停留旧二维码；直接列出当前小米账号下的音箱，按名称与型号多选保存，不再填写序列号；返回语音桥页面后自动刷新已选音箱 |
| 0.1.21 | 2026-12-25 | 重启恢复更稳定：设备或应用重启后自动恢复 3D Home 场景与侧栏面板，无需手动重新加载；补充访问令牌自动恢复、配置写入保护与异常处理；升级覆盖安装保留数据 |
| 0.1.20 | 2026-12-22 | 新增 3D Home 桥接：支持导入 3D 空间工程、绑定家中设备与米家场景，并在侧栏打开全屏 3D 面板；支持场景重建与本地项目包导入，覆盖升级保留原有数据 |
