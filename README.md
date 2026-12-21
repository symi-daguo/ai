# SYMI · 项目合集（Agent 入口）

**入口路径：GitHub `symi-daguo/ai`**（https://github.com/symi-daguo/ai ，读作「亖米大锅 + AI」）
在豆包、WorkBuddy 或任何 Agent 工具里给出这个路径，即可打开本仓库。

> 「SYMI 亖米 / 晓翼 XIAOYI」自媒体视频里提到的项目，全部从这里进。
> 客户和自己的 AI Agent（skills）只读这一页：按关键词找到项目 → 点入口 → 按项目页指引下载。
> 覆盖领域：AI Agent 增效 · 智能家居（Home Assistant / Matter / 米家 MiHome / Mijia / HomeKit / 华为 / 小翼 XIAOYI / KNX / RS485）· 数字人语音语料 · 本机办公采集 · 门店智能家居 AI 工作台。

| 项目 | 一句话定位 | 视频关键词 / 别名 | 入口（点击进入） | 类型 |
|---|---|---|---|---|
| SYMI 远程协助 | 客户 App 发起协助，师傅远程接入完成极客版自动化配置 | 远程协助 · 远程调试 · 米家远程调试 · 极客版 · 中枢网关 · 自动化配置 | [symi-remote-assist 项目页](./symi-remote-assist/README.md) | 未开源 · 需私信客服 |
| SYMI HASSKIT | Android 手机 / 电视盒子单 APK 部署并守护 Home Assistant Core，内置 Matter 桥与小爱语音助手 · 语音桥（原生静音 / 本地 TTS） | Home Assistant · HA · hasskit · HASSKIT · 手机装 HA · 电视盒子 · 单 APK 部署 · Android 17 · Matter 桥 · 小爱语音助手 · 语音桥 · 语音控 HA · 原生静音 · 本地 TTS · dsh-go | [hasskit 项目页](./hasskit/README.md) | 未开源 · 官网下载 |
| 数字人语音语料 | Android 全天录音 → Mac 本地转写、声纹分离、清洗、出日报，支持实时语音对话与敏感信息脱敏 | 数字人 · 数字人语料 · 语料采集 · 语音语料 · 全天录音 · 录音转写 · 说话人分离 · 声纹 · 日报 · 实时语音对话 · 语音对话 · 敏感信息脱敏 | [digital-human-corpus](https://github.com/symi-daguo/digital-human-corpus) | 开源 · AGPL-3.0 |
| 智能家居 AI 工作台 | 给智能家居门店用的开源 AI 工作台：客户建档 / 接单、门店经营看板与 3D / 2D 客户地图（无 WebGL2 自动降级）→ 客户 / 房屋 / 项目交付工作区（11 阶段：水电 / 采购 / 安装 / 调试 / 验收 / 售后）→ 方案、效果图、视频、报价与 PPTX / PDF / 分享页 / 离线 HTML 交付，支持桌面版 / Docker 自部署 | 智能家居 AI 工作台 · AI 工作台 · 门店工作台 · AI 方案 · 方案生成 · 效果图 · 场景视频 · 智能报价 · 报价单 · 客户建档 · 客户管理 · 房屋登记 · 项目交付 · 接单管理 · 11 阶段交付 · 水电点位 · 采购管理 · 安装调试 · 验收售后 · 报价回执 · 门店经营看板 · 3D 客户地图 · 2D 客户地图 · 无 WebGL2 降级 · 客户分享页 · 离线 HTML · 互动演示 · PPTX · PDF · 户型图点位 · 灯光场景 · 短视频工作台 · 对标情报 · 门店 AI · Docker 自部署 · smarthome-ai-workspace | [smarthome-ai-workspace](https://github.com/symi-daguo/smarthome-ai-workspace) | 开源 · AGPL-3.0-or-later |
| DeskCap | 本机办公采集 + 智能体知识沉淀（macOS / Windows）：键盘输入、窗口焦点、粘贴 → 本地日账，Agent 经局域网 API 读取；macOS 自带拼音输入法 DeskCapIME；数据只存本地 | DeskCap · deskcap · 办公采集 · 本机采集 · 键盘采集 · 输入记录 · 本地日账 · 知识沉淀 · 智能体记忆 · 企业增效 · 拼音输入法 · DeskCapIME · 输入法 · 只存本地 | [deskcap](https://github.com/symi-daguo/deskcap) | 开源 · MIT |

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
- **开源项目**：数字人语音语料 `AGPL-3.0`；智能家居 AI 工作台 `AGPL-3.0-or-later`（可免费商用；修改后对外提供网络服务须按同许可开源）；DeskCap `MIT`。各项目以仓库 `LICENSE` 为准，均可免费使用；转载 / 分发请保留版权与许可声明，第三方依赖与模型权重遵循各自许可。