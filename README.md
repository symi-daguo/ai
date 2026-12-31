# SYMI · 项目合集（Agent 入口）

**入口路径：GitHub `symi-daguo/ai`**（https://github.com/symi-daguo/ai ，读作「亖米大锅 + AI」）
在豆包、WorkBuddy 或任何 Agent 工具里给出这个路径，即可打开本仓库。

> 「SYMI 亖米 / 晓翼 XIAOYI」自媒体视频里提到的项目，全部从这里进。
> 客户和自己的 AI Agent（skills）只读这一页：按关键词找到项目 → 点入口 → 按项目页指引下载或部署。
> 覆盖领域：AI Agent 增效 · 智能家居（Home Assistant / Matter / 米家 MiHome / Mijia / HomeKit / 华为 / 小翼 XIAOYI / KNX / RS485）· 数字人语音语料 · 本机办公采集 · 门店智能家居 AI 工作台。
> 联动专题：[语料采集 → 智能家居业务联动（2026-12-31 复核）](./docs/语料采集到智能家居业务联动.md)。
> 项目速读与云端页面：[全部项目云端 HTML 页面、免费许可、部署与二次开发入口（2026-12-31 复核）](./docs/项目速读与云端页面.md)。
> 商学院讲师课件：[从「个人提效」到「组织见效」· SYMI 智能家居商学院第二期](https://www.cnsymi.cn/lecturer/)（含 5 章课程、6 个项目门店增效地图、Agent 速读摘要与部署顺序）。

| 项目 | 一句话定位 | 视频关键词 / 别名 | 入口（点击进入） | 类型 |
|---|---|---|---|---|
| SYMI 远程协助 | 客户 App 发起协助，师傅远程接入完成极客版自动化配置（当前 V1.2.34：在工作台首屏「常用任务」设备改名 / 创建场景 / 创建自动化三入口、协助复盘与经验闭环 MVP、设备能力证据与写入快照基础上，完成真机复测修复——首屏场景 / 自动化自动读取并合并可写属性、自动化创建成功文案统一；Android 真机 + 真实家庭云完成三入口 / 复盘闭环 / 证据与快照 / 客户结束自动清理全链路实测；沿用 V1.2.32 起的隐私收口：客户点「结束本次协助」即断开隧道、作废协助码，师傅端自动退出客户家庭云登录并清空设备缓存，Chrome 扩展关闭极客页并清理该域 Cookie / 本地存储 / 存档登录码，单次协助 6 小时硬上限、师傅端离线 10 分钟自动结束；沿用工作台手工交付、客户 Skills、扫码快进登录、App 自动化与手动场景虚拟事件及语音别名、备份 2.0、KNX 房间同步、八步交付导航、命名体检、本机场景草稿、批量回检、脱敏交付档案与 3D 展厅数据只读导出） | 远程协助 · 远程调试 · 米家远程调试 · 极客版 · 中枢网关 · 自动化配置 · 常用任务 · 协助复盘 · 能力证据 · 写入快照 · 快进登录 · 虚拟事件 · 备份 2.0 · 声明式重建 · 离线设备提醒 · 八步交付 · 命名体检 · 场景草稿 · 批量回检 · 交付档案 · KNX 网关同步 · 房间同步 · 改名移房 · 同步回滚 · 3D 展厅导出 | [symi-remote-assist 项目页](./symi-remote-assist/README.md) · [使用指南](https://relay.gw.cnsymi.cn/guide) | 未开源 · 需私信客服 |
| SYMI HASSKIT | Android 手机 / 电视盒子单 APK 部署并守护 Home Assistant Core，内置 Matter 桥、3D Home 桥（3D 展厅 / 场景绑定）、米家场景同步与小爱语音助手 · 语音桥（原生静音 / 本地 TTS；当前 0.1.22：扫码授权后自动离开二维码页、账号音箱多选，0.1.21 重启自动加载 3D Home） | Home Assistant · HA · hasskit · HASSKIT · 手机装 HA · 电视盒子 · 单 APK 部署 · Android 17 · Matter 桥 · 3D Home · 3D 展厅 · 3D 空间包 · 米家场景同步 · symi_showroom · 小爱语音助手 · 语音桥 · 语音控 HA · 扫码授权 · 账号音箱多选 · 原生静音 · 本地 TTS · dsh-go | [hasskit 项目页](./hasskit/README.md) · [官网](https://hasskit.cnsymi.cn/) · [能力与优势](https://hasskit.cnsymi.cn/capabilities.html) · [免费使用与合规](https://hasskit.cnsymi.cn/compliance.html) | 未开源 · 官网下载 |
| 数字人语音语料 | Android 全天录音 → Mac 本地转写、声纹分离、清洗、出日报，本机 / 局域网离线处理、数据不上云，支持实时语音对话、敏感信息脱敏与 OpenAI 兼容本地 ASR 接口；0.1.11 起支持智能家居语料自动业务分流（日终终稿 → 本地 LLM 分类产品资料 / 客户需求 / 其他 → outbox 幂等投递工作台）；当前最新 0.2.0：日终 ASR 首选 Qwen3-ASR-0.6B int8（`auto` 模式下未装自动回退 Fun-ASR-Nano，零新增依赖、不依赖 PyTorch），TTS 改为 Ming 常驻 worker 子进程（连续合成 1.4–2.5 秒、空闲 120 秒自动退出释放约 1.9GB 内存，支持声音参考克隆），修复热词分隔符与模型子进程热切换（不提供训练脚本、训练数据或模型权重；0.1.0–0.1.4 的 3D 数字人头模 POC 已撤出主线；Releases：`android-v0.2.0` 与 `desktop-v0.2.0`） | 数字人 · 数字人语料 · 语料采集 · 语音语料 · 全天录音 · 录音转写 · 说话人分离 · 声纹 · 日报 · 实时语音对话 · 语音对话 · 敏感信息脱敏 · 手机 ASR 内存回收 · 声纹匹配 · 本机离线 ASR · OpenAI 兼容 ASR · 本地 ASR 接口 · 自动业务分流 · 业务联动 · 智能家居语料 | [digital-human-corpus](https://github.com/symi-daguo/digital-human-corpus) · [在线预览与下载](https://www.cnsymi.cn/digital-human-corpus/) | 开源 · AGPL-3.0 |
| 智能家居 AI 工作台（Open Smart Space） | 面向智能家居与门店连锁的开源一体化运营平台（当前版本 1.1.8）：客户 / 产品（系列、规格、套餐、调价） / 方案设计与 3D 演示（HTML 交互 PPT、数字孪生、照度模拟、WiFi 热力图、自动回路规划、尺寸标注、3D 剖切、中文 PDF 分析报告）→ 电子合同 → 项目施工（水电交底、调试、验收交付清单） / 库存 / 采购 / 财务 / 售后 → 设备 IoT / 知识库（引用溯源、混合检索）/ Agent 授权（MCP 61 工具、全业务可写）与经营看板；含智能接待 / 需求确认 / 客户旅程 / 接待复盘 / 销售提成 / 票据 OCR / AI 用量、获客活动 / 经营地图 / PWA、全局搜索 / 项目总览 / 任务看板 / 交付时间轴；v1.1.8 起已确认接待需求单可生成或复用方案草稿并跳转方案设计器（`POST /admin-api/saas/customer/requirement/{id}/plan-draft`、MCP `customer.requirement.planDraft`）；全链路（手机语音采集 → 本地或云端 ASR → 客户 / 项目上下文 → MCP 专业问答 → 问答归档长期溯源）、数据权限、内容合规与隐私治理、生产模板安全纵深、Docker 自部署 | 智能家居 AI 工作台 · AI 工作台 · Open Smart Space · open-smart-space · 门店工作台 · AI 方案 · 方案生成 · 方案草稿 · 生成方案草稿 · 需求确认 · 接待需求 · 3D 演示 · 数字孪生 · 户型设计器 · 照度模拟 · WiFi 热力图 · 自动回路规划 · 尺寸标注 · 3D 剖切 · 分析报告 · 交互 PPT · 电子合同 · 客户管理 · 产品库 · 产品套餐 · 调价 · 方案报价 · 项目管理 · 水电交底 · 验收交付 · 智能接待 · 客户旅程 · 接待复盘 · 销售提成 · 票据 OCR · 获客活动 · 经营地图 · PWA · 全局搜索 · 任务看板 · 交付时间轴 · 知识库 · 混合检索 · 引用溯源 · 问答归档 · 语音采集 · MCP · 数据看板 · 白标品牌 · 分享回执 · 方案确认率 · 活动时间线 · AI 用量账本 · 数据权限 · 隐私治理 · Docker 自部署 · 在线预览 · 真实界面 · 本地实拍 · 中性演示数据 | [open-smart-space](https://github.com/symi-daguo/open-smart-space) · [在线预览](https://www.cnsymi.cn/open-smart-space/) | 开源 · AGPL-3.0 |
| 智能家居 AI 工作台（原桌面版 / 3D 地图版） | 原桌面版 / 3D 地图版 AI 工作台（当前最新 1.8.3）：客户需求 → 方案、效果图、视频、报价单；门店经营看板与 3D / 2D 客户地图（无 WebGL2 自动降级）、8 段交付旅程 + 11 个完成节点、PPTX / PDF / 分享页 / 离线 HTML；1.7.24 起采集端入站闭环：内容提取幂等、`source=digital-human` 接单自动建档、需求单 → DRAFT 方案草稿（可选 `AUTO_DRAFT_PLAN=1`）与讲解音频；1.8.1 客户地图扩至全国 370 个城市（真实城市轮廓 + 小区检索）、新增 `/roadmap` 迭代路线图页与开源规范；1.8.2 新增首页看板按用户自定义布局（六张卡片上移 / 下移 / 隐藏，服务端持久化）、客户地图雷达扫描 / 城市覆盖圈 / 全量客户圆点；1.8.3 为依赖安全审计补丁（间接依赖通过 overrides 升级到修复版本，`pnpm audit` 0 条，无功能、接口与 schema 变化）；接口 240 条 / 21 组；1.8.0 起 macOS arm64 已签名公证；支持桌面版 / Docker 自部署 | 智能家居 AI 工作台旧版 · 桌面版 AI 工作台 · 3D 客户地图 · 2D 客户地图 · 全国城市 · 城市轮廓 · 小区检索 · 路线图 · 无 WebGL2 降级 · 客户分享页 · 离线 HTML · 互动演示 · 效果图 · 场景视频 · 智能报价 · 8 段交付旅程 · 11 个交付节点 · PPTX 导出 · smarthome-ai-workspace · 采集端入站 · 语料联动 · 入站幂等 · 需求单方案草稿 | [smarthome-ai-workspace](https://github.com/symi-daguo/smarthome-ai-workspace) · [在线预览与下载](https://www.cnsymi.cn/smarthome-ai-workspace/) | 开源 · AGPL-3.0-only |
| DeskCap | 本机办公采集 + 智能体知识沉淀（macOS / Windows x64，当前 1.0.8 / DeskCapIME 1.0.3）：键盘输入、语音转写文本（输入框文本增量采集，不开麦克风、不跑本地 ASR 模型）、剪贴板与输入法上屏汉字 → 本地 JSONL 日账（全文显示不截断），Agent 经局域网只读 API（Bearer 鉴权 + API/Skill 双层脱敏）读取；鼠标单击默认只聚合统计；macOS 端附 Rime（librime）内核拼音输入法 DeskCapIME；数据只存本地、不上传、无遥测 | DeskCap · deskcap · 办公采集 · 本机采集 · 键盘采集 · 语音输入采集 · 听写文本 · 输入框文本增量 · 输入记录 · 本地日账 · 知识沉淀 · 智能体记忆 · 企业增效 · 拼音输入法 · DeskCapIME · 输入法 · 局域网 API · 只存本地 | [deskcap](https://github.com/symi-daguo/deskcap) · [在线预览与下载](https://www.cnsymi.cn/deskcap/) | 开源 · 自研代码 MIT（Rime 词库 LGPL-3.0） |

**入口规则**
- **开源项目**：入口直达真实的 GitHub 仓库，点击即可进入源码 / Issues / Releases；部署与使用方法以仓库内 README 为准。
- **未开源项目**：入口是本仓库内的同名项目文件夹；文件夹里的 `README.md` 写清下载与使用方式。能放进仓库的文件（APK、Chrome 插件、技能包等）直接放在文件夹里点击即可下载；超过仓库限制的大文件给出官网下载地址（官网为最新版本的发布入口）。
- 下载前先核对项目页标注的版本号与 SHA-256（项目页提供时）；开源项目请同时阅读仓库 `LICENSE`。
- **云端 HTML 页面**：每个项目均提供云端静态展示 / 下载页（汇总见 [项目速读与云端页面](./docs/项目速读与云端页面.md)）；页面用于查看界面、版本、许可与下载入口，**不是在云端直接试用**；实际部署需按项目页 / 仓库 README 在本机或自有服务器完成。

**语料采集 → 智能家居业务联动（2026-12-31 已打通）**

- **自动链路（digital-human-corpus 0.2.0 → smarthome-ai-workspace 1.8.3）**：数字人日终终稿 → 本地 LLM 分类为 `product` / `customer_need` / `other` → `product` 投递工作台内容提取并同步产品库，`customer_need` 调用 `/api/orders/intake` 自动建档（开启 `AUTO_DRAFT_PLAN=1` 后异步生成未发布的 DRAFT 方案草稿），`other` 跳过。默认关闭：数字人需开启 `DH_AUTO_DISPATCH=1`，工作台按需开启 `AUTO_DRAFT_PLAN=1`。
- **Open Smart Space 1.1.8 独立链路**：已确认的接待需求单可点「生成方案草稿」（`POST /admin-api/saas/customer/requirement/{id}/plan-draft` 或 MCP `customer.requirement.planDraft`）并跳转方案设计器；当前由人工触发，不由数字人自动调用。
- **完整接口、配置、权限与排障**：见 [语料采集到智能家居业务联动](./docs/语料采集到智能家居业务联动.md)。

**云端 HTML 页面与在线预览（2026-12-31 实测）**

> 下表全部页面于 2026-12-31 复核 HTTP 200；均为静态或服务端 HTML 展示页，无第三方统计或追踪脚本，演示数据为虚构或中性数据，不含真实客户信息、密钥与生产数据。品牌主站 https://www.cnsymi.cn/ 已整合全部 6 个项目入口（4 个开源项目：Open Smart Space、smarthome-ai-workspace、数字人语音语料、DeskCap；2 个免费工具：SYMI HASSKIT、SYMI 远程协助），提供界面缩略图、版本 / 许可标签、项目页与 GitHub / 合规 / 流程看板 / 演示页入口，并保留 SYMI 应用的隐私政策、用户协议与技术支持入口；首页另设「第二期讲师课件」入口，页脚提供「商学院课件」链接指向 https://www.cnsymi.cn/lecturer/ 。主站与讲师课件页统一使用官方 SYMI 标识；主站页脚仅保留品牌、客服热线与 ICP 备案号，不显示公司法人主体。各项目独立页面继续维护详细内容。页面仅作**展示、下载与部署说明**。

| 项目 | 云端 HTML 页面 | 页面内容 / 下载入口 | 免费使用与许可要点 |
|---|---|---|---|
| 品牌主站（6 个项目总入口） | [www.cnsymi.cn](https://www.cnsymi.cn/) | 4 个开源项目 + 2 个免费工具的统一入口：界面缩略图、版本与许可标签、项目页主按钮，GitHub / 能力与合规 / 流程看板 / 演示页 / 条款与隐私次入口；另含 SYMI 应用隐私政策、用户协议、技术支持入口 | 入口汇总页；纯静态 HTML，无第三方统计或追踪脚本；演示截图均为虚构或中性演示数据；页脚仅保留品牌、客服热线与备案号 |
| SYMI 远程协助 V1.2.34 | [使用指南](https://relay.gw.cnsymi.cn/guide) · [流程看板](https://relay.gw.cnsymi.cn/flow) · [演示页](https://relay.gw.cnsymi.cn/demo/) · [条款与隐私](https://relay.gw.cnsymi.cn/legal) | 安装步骤、角色流程、6 张自绘 SVG 特色图、演示视频（录制于 2026-12-14，演示界面为旧版本，最新界面以使用指南为准）与下载入口；控制台 `/console` 需客服开通；`/health` 与 `/api/ota/latest` 均为 V1.2.34；`/learn` 为使用指南同页别名 | 未开源；对合作师傅及其服务的客户免费开放，无付费门槛；禁止转售、出租、付费分发、二次分发和反向工程 |
| SYMI HASSKIT 0.1.22 | [官网首页](https://hasskit.cnsymi.cn/) · [能力与优势](https://hasskit.cnsymi.cn/capabilities.html) · [免费使用与合规声明](https://hasskit.cnsymi.cn/compliance.html) | 0.1.22 APK 与三个技能包官网直链（项目页附 SHA-256）；在线能力讲解（小爱接入、Matter、两种 Agent 联动、实测与边界）；免费许可、第三方商标、隐私与免责声明；官网与仓库 `site/` 逐字节一致 | 未开源；免费提供给伙伴与客户，不销售；允许个人 / 企业内部部署、二次开发、教学演示与非商业原样转发（保留来源与声明）；禁止出售、出租、付费分发或隐瞒来源收费；不授予商标许可 |
| 数字人语音语料 0.2.0 | [在线预览与下载](https://www.cnsymi.cn/digital-human-corpus/) | 界面示意（虚构演示数据）、Android arm64 APK 与桌面端下载、`SHA256SUMS.txt` 与校验值、合规提示；下载提供 GitHub 官方源与第三方加速线路（页面已标注非官方托管，请核对 SHA-256） | 开源 AGPL-3.0；可免费使用与二次开发，对外提供网络服务须同许可开源 |
| Open Smart Space 1.1.8 | [在线预览](https://www.cnsymi.cn/open-smart-space/) | 11 张本地演示环境实拍 WebP，支持 Tab 切换与点击放大；展示 8 大业务板块、61 个 MCP 工具、241 张数据表；中性演示数据；仓库含本地 Docker 演示数据 | 开源 AGPL-3.0；可免费使用与二次开发，对外提供网络服务须同许可开源 |
| smarthome-ai-workspace 1.8.3 | [在线预览与下载](https://www.cnsymi.cn/smarthome-ai-workspace/) | 4 张按实际界面结构绘制的 SVG 示意（中性演示数据）；1.8.3 为依赖安全补丁（`pnpm audit` 0 条，无接口 / schema 变化）；1.8.2 首页看板可自定义布局、客户地图雷达扫描 / 城市覆盖圈 / 全量客户圆点；macOS arm64 已签名公证（dmg / mac zip）与 Windows x64 未签名（`-unsigned`）安装包、`SHA256SUMS.txt` 下载；页面写明免费使用、二次开发与 AGPL-3.0-only 义务 | 开源 AGPL-3.0-only；可免费使用与二次开发，对外提供网络服务须同许可开源 |
| DeskCap 1.0.8（DeskCapIME 1.0.3） | [在线预览与下载](https://www.cnsymi.cn/deskcap/) | 5 张脱敏界面 SVG 示意；国内服务器直链下载（[DMG](https://www.cnsymi.cn/deskcap/download/DeskCap_1.0.8_aarch64.dmg) / [EXE](https://www.cnsymi.cn/deskcap/download/DeskCap_1.0.8_x64-setup.exe) / [DeskCapIME.zip](https://www.cnsymi.cn/deskcap/download/DeskCapIME.zip) / [SHA256SUMS.txt](https://www.cnsymi.cn/deskcap/download/SHA256SUMS.txt)），GitHub Releases 为官方备用源；直链与 Release 逐字节一致 | 自研代码 MIT（Rime 词库 LGPL-3.0）；可免费使用与二次开发，保留版权与第三方许可声明 |
| 智能家居商学院 · 第二期讲师课件 | [讲师课件](https://www.cnsymi.cn/lecturer/) | 从「个人提效」到「组织见效」：5 章课程（诊断 / 流程 / 岗位 / 组织 / 开始）、6 个项目门店增效地图与部署顺序、Agent 速读摘要（一键复制）、30 秒多做账计算器、宽屏演示模式与来源合规声明；供伙伴、学员与 Agent 学习与部署参考 | 公开课程页，无报名、登录或付费入口；纯静态页面，无第三方统计或追踪脚本；示例与测算为中性演示口径 |

**Agent 部署速查（2026-12-31 已对齐当前版本）**
- **Open Smart Space 1.1.8**：在线预览 https://www.cnsymi.cn/open-smart-space/ ；部署 `git clone https://github.com/symi-daguo/open-smart-space.git` → 前置 Docker、JDK 25、Node ≥ 26、pnpm ≥ 12.18；按 README「快速开始（本地 Docker）」构建后端 / 前端后执行 `cd deploy/local && bash up.sh && bash verify.sh`（本地访问 `http://127.0.0.1:28081/`，演示账号 `admin / admin123`，生产必须改密）；生产部署按 `deploy/prod/README.md` 与 `docs/deployment.md`；二次开发（61 个 MCP 工具、业务模块）见 `docs/agent-mcp.md`、`docs/modules.md` 与 `docs/architecture.md`；1.1.8 数据库迁移为 `backend/sql/migrations/1.1.8.sql`（全库仍 241 张表）。
- **数字人语音语料 0.2.0**：在线预览与下载 https://www.cnsymi.cn/digital-human-corpus/ ；`git clone https://github.com/symi-daguo/digital-human-corpus.git` → 按 README「三、构建与安装」先装 Mac 端（模型清单与 `DH_ASR_BACKEND_FINAL=auto` / `DH_TTS_IDLE_SEC=120` 配置见 `docs/deployment.md`），再装 Android 手机端；Releases 提供 `desktop-v0.2.0`（AppImage / deb / Windows exe）与 `android-v0.2.0`（arm64 APK + `SHA256SUMS.txt`，默认构建只出 arm64）；仓库不提供训练脚本、训练数据或模型权重；二次开发 / 工作台对接见 `docs/workbench-integration.md`；自动业务分流默认关闭，配置与接口见下方联动说明。
- **smarthome-ai-workspace 1.8.3**：在线预览与下载 https://www.cnsymi.cn/smarthome-ai-workspace/ ；`git clone https://github.com/symi-daguo/smarthome-ai-workspace.git` → 二选一：① 从在线页或 Releases 下载桌面包（macOS arm64 已签名公证：`...-arm64.dmg` / `...-arm64-mac.zip`；Windows x64 当前为未签名 `-unsigned` 构建；Linux 走 Docker），下载后用 `SHA256SUMS.txt` 核对；② Docker 自部署（`cp .env.example .env` 填好密钥后 `docker compose up -d --build`，前端 5173；生产务必改种子管理员口令并保持关闭注册）；需要采集端入站自动生成方案草稿时，在 `.env` 设置 `AUTO_DRAFT_PLAN=1`（默认关闭）；二次开发 / Agent 接入见 `docs/README.md` 与 `docs/usage/Agent接入指南.md`。1.8.3 与 1.8.2 的功能、接口与部署方式一致，仅修复间接依赖安全审计。
- **DeskCap 1.0.8（DeskCapIME 1.0.3）**：在线预览与下载页 https://www.cnsymi.cn/deskcap/ （国内服务器直链为主要下载源，GitHub Releases v1.0.8 为官方备用源；下载后按 `SHA256SUMS.txt` 核对）；`git clone https://github.com/symi-daguo/deskcap.git` → 按仓库 README 安装桌面端（macOS dmg / Windows x64 exe，Windows 需先装 WebView2）与输入法（DeskCapIME.zip；自研代码 MIT，Rime 词库 LGPL-3.0）；安装后 `curl http://127.0.0.1:8765/health` 返 200，局域网 Agent 读 `/status` 等接口需 App 内展示的 Bearer 令牌；采集与 API 脱敏说明见仓库 `docs/` 与 `THIRD-PARTY-NOTICES.md`。
- **SYMI 远程协助 V1.2.34**：按 [`symi-remote-assist/README.md`](./symi-remote-assist/README.md) 下载 APK / Chrome 插件 / 技能包（官网同版，大小与 SHA-256 于 2026-12-31 复核一致）；师傅码、控制台账号、Agent 密钥需先联系客服开通；安装后在 App 设置页「关于」、控制台 `/health` 与扩展 popup 验证版本；使用指南、流程看板、在线演示与条款见 https://relay.gw.cnsymi.cn/guide 、https://relay.gw.cnsymi.cn/flow 、https://relay.gw.cnsymi.cn/demo/ 与 https://relay.gw.cnsymi.cn/legal ；师傅 Agent 技能见 https://relay.gw.cnsymi.cn/guide/skill.md 。
- **SYMI HASSKIT 0.1.22**：按 [`hasskit/README.md`](./hasskit/README.md) 下载 APK 与三个技能包（官网 https://hasskit.cnsymi.cn/ 0.1.22，旧版直链已 404；覆盖安装保留数据）；在线能力说明见 https://hasskit.cnsymi.cn/capabilities.html ，免费使用与合规声明见 https://hasskit.cnsymi.cn/compliance.html ；代码未开源，内部二次开发限于配置、集成、自动化与场景扩展（按合规声明），Agent 配套见三个技能包。
- 部署前先读对应项目页 / 仓库 README 的当前版本说明；如果本地缓存与页面版本不一致，以仓库默认分支与项目页标注为准。

**Agent 60 秒流程**
1. 用用户的话在上表「视频关键词 / 别名」列模糊匹配，命中后点「入口」；想先看界面、版本、许可和下载入口，打开 [项目速读与云端页面](./docs/项目速读与云端页面.md) 里的云端 HTML 页面。
2. 打开项目页（或开源仓库 README）→ 按里面的「快速开始 / 下载」指引获取与安装（APK / Chrome 插件 / 技能包 / 桌面安装包（Releases）/ Docker 部署 / 源码）；云端页面仅作展示与下载说明，不等于在线试用。
3. 按项目页的「下载后核对 / 安装后验证」完成校验（比对 SHA-256、查版本号或健康检查、运行仓库自带 verify 命令），版本以项目页标注的当前口径为准。
4. 涉及语料采集联动或接待需求 → 方案草稿：先读 [语料采集到智能家居业务联动](./docs/语料采集到智能家居业务联动.md)，按里面接口、开关与权限核对；自动化联动默认关闭，不要假定已开启。
5. 未命中：不要猜。回复用户「这个项目暂未收录，请发一下视频标题 / 链接，或私信客服确认」。
6. 红线：不伪造下载链接；不绕过需客服授权的项目；未开源资源不转售、不付费分发，转发严格按项目声明（HASSKIT 仅允许非商业原样转发；SYMI 远程协助禁止二次分发）；不删除开源项目的版权与许可声明；不把“免费使用”理解为可转售或付费分发。

**客服**：仅项目页标注「需客服」的项目需要联系客服（当前：SYMI 远程协助），其余项目不用。用户在哪个自媒体平台看到视频，就在那个平台找对应客服（视频页 / 账号主页私信即可，不需要提供账号名称）。

**许可与免费使用**
- 所有项目对伙伴和客户免费提供，无付费门槛；“免费使用”不等于可以转售、出租、付费分发或绕过许可，具体以各项目许可 / 合规声明为准。
- **未开源项目**（版权归 安徽肆米智能科技有限公司（亖米 / SYMI）所有）：
  - **SYMI HASSKIT**：免费提供给伙伴与客户使用，不进行销售；允许个人或企业内部部署、二次开发、教学演示与非商业原样转发（需保留来源与声明）；禁止出售、出租、付费分发或隐瞒来源的收费服务；不授予 SYMI、HASSKIT 商标使用许可。完整条款见 [官网免费使用与合规声明](https://hasskit.cnsymi.cn/compliance.html) 与 [`hasskit/README.md`](./hasskit/README.md)。
  - **SYMI 远程协助**：免费授权合作师傅及其服务的客户自用，无付费门槛；师傅码、控制台账号与 Agent 密钥需联系客服开通；禁止转售、出租、付费分发、二次分发和反向工程。详见 [`symi-remote-assist/README.md`](./symi-remote-assist/README.md)。
- **开源项目**：Open Smart Space（智能家居 AI 工作台）`AGPL-3.0`；原智能家居 AI 工作台 `smarthome-ai-workspace` `AGPL-3.0-only`；数字人语音语料 `AGPL-3.0`；DeskCap 自研代码 `MIT`（附带的 Rime 词库为 `LGPL-3.0`，第三方依赖见仓库 `THIRD-PARTY-NOTICES.md`）。以上均可免费使用、二次开发与商用；AGPL 项目修改后对外提供网络服务须按同许可开源；各项目以仓库 `LICENSE` 为准，转载 / 分发请保留版权与许可声明，第三方依赖与模型权重遵循各自许可。