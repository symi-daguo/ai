# SYMI · 项目合集（Agent 入口）

**入口路径：GitHub `symi-daguo/ai`**（https://github.com/symi-daguo/ai ，读作「亖米大锅 + AI」）
在豆包、WorkBuddy 或任何 Agent 工具里给出这个路径，即可打开本仓库。

> 「SYMI 亖米 / 晓翼 XIAOYI」自媒体视频里提到的项目，全部从这里进。
> 客户和自己的 AI Agent（skills）只读这一页：按关键词找到项目 → 点入口 → 按项目页指引下载。
> 覆盖领域：AI Agent 增效 · 智能家居（Home Assistant / Matter / 米家 MiHome / Mijia / HomeKit / 华为 / 小翼 XIAOYI / KNX / RS485）· 数字人语音语料 · 本机办公采集 · 门店智能家居 AI 工作台。

| 项目 | 一句话定位 | 视频关键词 / 别名 | 入口（点击进入） | 类型 |
|---|---|---|---|---|
| SYMI 远程协助 | 客户 App 发起协助，师傅远程接入完成极客版自动化配置 | 远程协助 · 远程调试 · 米家远程调试 · 极客版 · 中枢网关 · 自动化配置 | [symi-remote-assist 项目页](./symi-remote-assist/README.md) | 未开源 · 需私信客服 |
| SYMI HASSKIT | Android 手机 / 电视盒子单 APK 部署并守护 Home Assistant Core，内置 Matter 桥、3D Home 桥（3D 展厅 / 场景绑定）、米家场景同步与小爱语音助手 · 语音桥（原生静音 / 本地 TTS） | Home Assistant · HA · hasskit · HASSKIT · 手机装 HA · 电视盒子 · 单 APK 部署 · Android 17 · Matter 桥 · 3D Home · 3D 展厅 · 3D 空间包 · 米家场景同步 · symi_showroom · 小爱语音助手 · 语音桥 · 语音控 HA · 原生静音 · 本地 TTS · dsh-go | [hasskit 项目页](./hasskit/README.md) | 未开源 · 官网下载 |
| 数字人语音语料 | Android 全天录音 → Mac 本地转写、声纹分离、清洗、出日报，支持实时语音对话与敏感信息脱敏（当前最新 0.0.26；GitHub 最新桌面版 Release 为 desktop-v0.0.20） | 数字人 · 数字人语料 · 语料采集 · 语音语料 · 全天录音 · 录音转写 · 说话人分离 · 声纹 · 日报 · 实时语音对话 · 语音对话 · 敏感信息脱敏 · 手机 ASR 内存回收 · 声纹匹配 | [digital-human-corpus](https://github.com/symi-daguo/digital-human-corpus) | 开源 · AGPL-3.0 |
| 智能家居 AI 工作台（Open Smart Space） | 面向智能家居与门店连锁的开源一体化运营平台（当前最新 1.0.13）：客户 / 产品 / 方案设计与 3D 演示（HTML 交互 PPT、数字孪生）→ 电子合同 → 项目施工 / 库存 / 采购 / 财务 / 售后 → 设备 IoT / 知识库 / Agent 授权与数据看板；支持方案设计专业分析（照度模拟、WiFi 热力图、自动回路规划、尺寸标注、3D 剖切、中文 PDF 分析报告）、分享回执与方案确认率、分享活动时间线、设计器 50 步撤销重做 / 自动保存 / 409 冲突处理、MCP 39 工具、白标品牌、Docker 自部署 | 智能家居 AI 工作台 · AI 工作台 · Open Smart Space · open-smart-space · 门店工作台 · AI 方案 · 方案生成 · 3D 演示 · 数字孪生 · 户型设计器 · 照度模拟 · WiFi 热力图 · 自动回路规划 · 尺寸标注 · 3D 剖切 · 分析报告 · 交互 PPT · 电子合同 · 客户管理 · 产品库 · 方案报价 · 项目管理 · 库存管理 · 采购管理 · 财务管理 · 售后管理 · 设备 IoT · 知识库 · Agent 授权 · MCP · 数据看板 · 白标品牌 · 分享回执 · 方案确认率 · 活动时间线 · AI 用量账本 · Docker 自部署 | [open-smart-space](https://github.com/symi-daguo/open-smart-space) | 开源 · AGPL-3.0 |
| 智能家居 AI 工作台（原桌面版 / 3D 地图版） | 原 1.7.x 版本（当前最新 1.7.20）：客户需求 → 方案、效果图、视频、报价单；门店经营看板与 3D / 2D 客户地图（无 WebGL2 自动降级）、11 阶段项目交付、PPTX / PDF / 分享页 / 离线 HTML；支持桌面版 / Docker 自部署 | 智能家居 AI 工作台旧版 · 桌面版 AI 工作台 · 3D 客户地图 · 2D 客户地图 · 无 WebGL2 降级 · 客户分享页 · 离线 HTML · 互动演示 · 效果图 · 场景视频 · 智能报价 · 11 阶段交付 · smarthome-ai-workspace | [smarthome-ai-workspace](https://github.com/symi-daguo/smarthome-ai-workspace) | 开源 · AGPL-3.0-or-later |
| DeskCap | 本机办公采集 + 智能体知识沉淀（macOS / Windows，当前 1.0.4 / DeskCapIME 1.0.2）：键盘输入、窗口焦点、粘贴 → 本地日账，Agent 经局域网 API 读取；macOS 自带拼音输入法 DeskCapIME；数据只存本地 | DeskCap · deskcap · 办公采集 · 本机采集 · 键盘采集 · 输入记录 · 本地日账 · 知识沉淀 · 智能体记忆 · 企业增效 · 拼音输入法 · DeskCapIME · 输入法 · 只存本地 | [deskcap](https://github.com/symi-daguo/deskcap) | 开源 · MIT |

**入口规则**
- **开源项目**：入口直达真实的 GitHub 仓库，点击即可进入源码 / Issues / Releases；部署与使用方法以仓库内 README 为准。
- **未开源项目**：入口是本仓库内的同名项目文件夹；文件夹里的 `README.md` 写清下载与使用方式。能放进仓库的文件（APK、Chrome 插件、技能包等）直接放在文件夹里点击即可下载；超过仓库限制的大文件给出官网下载地址（官网永远是最新版本）。
- 下载前先核对项目页标注的版本号与 SHA-256（项目页提供时）；开源项目请同时阅读仓库 `LICENSE`。

**Agent 60 秒流程**
1. 用用户的话在上表「视频关键词 / 别名」列模糊匹配，命中后点「入口」。
2. 打开项目页（或开源仓库 README）→ 按里面的「快速开始 / 下载」指引操作（APK / Chrome 插件 / 技能包 / 桌面安装包（Releases）/ Docker 部署 / 源码）。
3. 未命中：不要猜。回复用户「这个项目暂未收录，请发一下视频标题 / 链接，或私信客服确认」。
4. 红线：不伪造下载链接；不绕过需客服授权的项目；不二次分发未开源资源；不删除开源项目的版权与许可声明。

**客服**：仅项目页标注「需客服」的项目需要联系客服（当前：SYMI 远程协助），其余项目不用。用户在哪个自媒体平台看到视频，就在那个平台找对应客服（视频页 / 账号主页私信即可，不需要提供账号名称）。

**许可与免费使用**
- **未开源项目**（SYMI 远程协助、SYMI HASSKIT）：版权归 亖米科技（SYMI）所有；免费授权伙伴与客户自用，无付费门槛，禁止转售、出租、付费分发、二次分发和反向工程。
- **开源项目**：Open Smart Space（智能家居 AI 工作台）`AGPL-3.0`；原智能家居 AI 工作台 `smarthome-ai-workspace` `AGPL-3.0-or-later`；数字人语音语料 `AGPL-3.0`；DeskCap `MIT`。以上均可免费使用与商用；AGPL 项目修改后对外提供网络服务须按同许可开源；各项目以仓库 `LICENSE` 为准，转载 / 分发请保留版权与许可声明，第三方依赖与模型权重遵循各自许可。