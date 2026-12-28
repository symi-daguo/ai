# SYMI · 项目合集（Agent 入口）

**入口路径：GitHub `symi-daguo/ai`**（https://github.com/symi-daguo/ai ，读作「亖米大锅 + AI」）
在豆包、WorkBuddy 或任何 Agent 工具里给出这个路径，即可打开本仓库。

> 「SYMI 亖米 / 晓翼 XIAOYI」自媒体视频里提到的项目，全部从这里进。
> 客户和自己的 AI Agent（skills）只读这一页：按关键词找到项目 → 点入口 → 按项目页指引下载或部署。
> 覆盖领域：AI Agent 增效 · 智能家居（Home Assistant / Matter / 米家 MiHome / Mijia / HomeKit / 华为 / 小翼 XIAOYI / KNX / RS485）· 数字人语音语料 · 本机办公采集 · 门店智能家居 AI 工作台。
> 联动专题：[语料采集 → 智能家居业务联动（2026-12-28）](./docs/语料采集到智能家居业务联动.md)。

| 项目 | 一句话定位 | 视频关键词 / 别名 | 入口（点击进入） | 类型 |
|---|---|---|---|---|
| SYMI 远程协助 | 客户 App 发起协助，师傅远程接入完成极客版自动化配置（当前 V1.2.32：在 V1.2.31 基础上完成远程协助隐私收口——客户在 App 点「结束本次协助」即断开隧道、作废协助码，师傅端自动退出客户家庭云登录并清空设备缓存，Chrome 扩展关闭极客页并清理该域 Cookie / 本地存储 / 存档登录码；单次协助 6 小时硬上限、师傅端离线 10 分钟自动结束；沿用工作台手工交付、客户 Skills、扫码快进登录、App 自动化与手动场景虚拟事件及语音别名、备份 2.0、KNX 房间同步、八步交付导航、命名体检、本机场景草稿、批量回检、脱敏交付档案与 3D 展厅数据只读导出） | 远程协助 · 远程调试 · 米家远程调试 · 极客版 · 中枢网关 · 自动化配置 · 快进登录 · 虚拟事件 · 备份 2.0 · 声明式重建 · 离线设备提醒 · 八步交付 · 命名体检 · 场景草稿 · 批量回检 · 交付档案 · KNX 网关同步 · 房间同步 · 改名移房 · 同步回滚 · 3D 展厅导出 | [symi-remote-assist 项目页](./symi-remote-assist/README.md) · [使用指南](https://relay.gw.cnsymi.cn/guide) | 未开源 · 需私信客服 |
| SYMI HASSKIT | Android 手机 / 电视盒子单 APK 部署并守护 Home Assistant Core，内置 Matter 桥、3D Home 桥（3D 展厅 / 场景绑定）、米家场景同步与小爱语音助手 · 语音桥（原生静音 / 本地 TTS；当前 0.1.22：扫码授权后自动离开二维码页、账号音箱多选，0.1.21 重启自动加载 3D Home） | Home Assistant · HA · hasskit · HASSKIT · 手机装 HA · 电视盒子 · 单 APK 部署 · Android 17 · Matter 桥 · 3D Home · 3D 展厅 · 3D 空间包 · 米家场景同步 · symi_showroom · 小爱语音助手 · 语音桥 · 语音控 HA · 扫码授权 · 账号音箱多选 · 原生静音 · 本地 TTS · dsh-go | [hasskit 项目页](./hasskit/README.md) · [官网](https://hasskit.cnsymi.cn/) | 未开源 · 官网下载 |
| 数字人语音语料 | Android 全天录音 → Mac 本地转写、声纹分离、清洗、出日报，本机 / 局域网离线处理、数据不上云，支持实时语音对话、敏感信息脱敏与 OpenAI 兼容本地 ASR 接口；0.1.11 起支持智能家居语料自动业务分流（日终终稿 → 本地 LLM 分类产品资料 / 客户需求 / 其他 → outbox 幂等投递工作台）；0.1.12 补齐 whisper.cpp 可选回退护栏、后台采集恢复与地址校验修复（当前最新 0.1.12，不提供训练脚本、训练数据或模型权重；0.1.0–0.1.4 的 3D 数字人头模 POC 已撤出主线；Releases：`android-v0.1.12` 与 `desktop-v0.1.12`） | 数字人 · 数字人语料 · 语料采集 · 语音语料 · 全天录音 · 录音转写 · 说话人分离 · 声纹 · 日报 · 实时语音对话 · 语音对话 · 敏感信息脱敏 · 手机 ASR 内存回收 · 声纹匹配 · 本机离线 ASR · OpenAI 兼容 ASR · 本地 ASR 接口 · 自动业务分流 · 业务联动 · 智能家居语料 | [digital-human-corpus](https://github.com/symi-daguo/digital-human-corpus) | 开源 · AGPL-3.0 |
| 智能家居 AI 工作台（Open Smart Space） | 面向智能家居与门店连锁的开源一体化运营平台（当前版本 1.1.8）：客户 / 产品（系列、规格、套餐、调价） / 方案设计与 3D 演示（HTML 交互 PPT、数字孪生、照度模拟、WiFi 热力图、自动回路规划、尺寸标注、3D 剖切、中文 PDF 分析报告）→ 电子合同 → 项目施工（水电交底、调试、验收交付清单） / 库存 / 采购 / 财务 / 售后 → 设备 IoT / 知识库（引用溯源、混合检索）/ Agent 授权（MCP 61 工具、全业务可写）与经营看板；含智能接待 / 需求确认 / 客户旅程 / 接待复盘 / 销售提成 / 票据 OCR / AI 用量、获客活动 / 经营地图 / PWA、全局搜索 / 项目总览 / 任务看板 / 交付时间轴；v1.1.8 起已确认接待需求单可生成或复用方案草稿并跳转方案设计器（`POST /admin-api/saas/customer/requirement/{id}/plan-draft`、MCP `customer.requirement.planDraft`）；全链路（手机语音采集 → 本地或云端 ASR → 客户 / 项目上下文 → MCP 专业问答 → 问答归档长期溯源）、数据权限、内容合规与隐私治理、生产模板安全纵深、Docker 自部署 | 智能家居 AI 工作台 · AI 工作台 · Open Smart Space · open-smart-space · 门店工作台 · AI 方案 · 方案生成 · 方案草稿 · 生成方案草稿 · 需求确认 · 接待需求 · 3D 演示 · 数字孪生 · 户型设计器 · 照度模拟 · WiFi 热力图 · 自动回路规划 · 尺寸标注 · 3D 剖切 · 分析报告 · 交互 PPT · 电子合同 · 客户管理 · 产品库 · 产品套餐 · 调价 · 方案报价 · 项目管理 · 水电交底 · 验收交付 · 智能接待 · 客户旅程 · 接待复盘 · 销售提成 · 票据 OCR · 获客活动 · 经营地图 · PWA · 全局搜索 · 任务看板 · 交付时间轴 · 知识库 · 混合检索 · 引用溯源 · 问答归档 · 语音采集 · MCP · 数据看板 · 白标品牌 · 分享回执 · 方案确认率 · 活动时间线 · AI 用量账本 · 数据权限 · 隐私治理 · Docker 自部署 · 在线预览 · 真实界面 · 本地实拍 · 中性演示数据 | [open-smart-space](https://github.com/symi-daguo/open-smart-space) · [在线预览](https://www.cnsymi.cn/open-smart-space/) | 开源 · AGPL-3.0 |
| 智能家居 AI 工作台（原桌面版 / 3D 地图版） | 原 1.7.x 版本（当前最新 1.7.24）：客户需求 → 方案、效果图、视频、报价单；门店经营看板与 3D / 2D 客户地图（无 WebGL2 自动降级）、8 段交付旅程 + 11 个完成节点、PPTX / PDF / 分享页 / 离线 HTML；1.7.24 新增采集端入站闭环：内容提取幂等、`source=digital-human` 接单自动建档、需求单 → DRAFT 方案草稿（可选 `AUTO_DRAFT_PLAN=1`）与讲解音频；支持桌面版 / Docker 自部署 | 智能家居 AI 工作台旧版 · 桌面版 AI 工作台 · 3D 客户地图 · 2D 客户地图 · 无 WebGL2 降级 · 客户分享页 · 离线 HTML · 互动演示 · 效果图 · 场景视频 · 智能报价 · 8 段交付旅程 · 11 个交付节点 · PPTX 导出 · smarthome-ai-workspace · 采集端入站 · 语料联动 · 入站幂等 · 需求单方案草稿 | [smarthome-ai-workspace](https://github.com/symi-daguo/smarthome-ai-workspace) | 开源 · AGPL-3.0-only |
| DeskCap | 本机办公采集 + 智能体知识沉淀（macOS / Windows x64，当前 1.0.8 / DeskCapIME 1.0.3）：键盘输入、语音转写文本（输入框文本增量采集，不开麦克风、不跑本地 ASR 模型）、剪贴板与输入法上屏汉字 → 本地 JSONL 日账（全文显示不截断），Agent 经局域网只读 API（Bearer 鉴权 + API/Skill 双层脱敏）读取；鼠标单击默认只聚合统计；macOS 端附 Rime（librime）内核拼音输入法 DeskCapIME；数据只存本地、不上传、无遥测 | DeskCap · deskcap · 办公采集 · 本机采集 · 键盘采集 · 语音输入采集 · 听写文本 · 输入框文本增量 · 输入记录 · 本地日账 · 知识沉淀 · 智能体记忆 · 企业增效 · 拼音输入法 · DeskCapIME · 输入法 · 局域网 API · 只存本地 | [deskcap](https://github.com/symi-daguo/deskcap) · [宣传页](https://www.cnsymi.cn/deskcap/) | 开源 · 自研代码 MIT（Rime 词库 LGPL-3.0） |

**入口规则**
- **开源项目**：入口直达真实的 GitHub 仓库，点击即可进入源码 / Issues / Releases；部署与使用方法以仓库内 README 为准。
- **未开源项目**：入口是本仓库内的同名项目文件夹；文件夹里的 `README.md` 写清下载与使用方式。能放进仓库的文件（APK、Chrome 插件、技能包等）直接放在文件夹里点击即可下载；超过仓库限制的大文件给出官网下载地址（官网为最新版本的发布入口）。
- 下载前先核对项目页标注的版本号与 SHA-256（项目页提供时）；开源项目请同时阅读仓库 `LICENSE`。

**语料采集 → 智能家居业务联动（2026-12-28 已打通）**

- **自动链路（digital-human-corpus 0.1.12 → smarthome-ai-workspace 1.7.24）**：数字人日终终稿 → 本地 LLM 分类为 `product` / `customer_need` / `other` → `product` 投递工作台内容提取并同步产品库，`customer_need` 调用 `/api/orders/intake` 自动建档（开启 `AUTO_DRAFT_PLAN=1` 后异步生成未发布的 DRAFT 方案草稿），`other` 跳过。默认关闭：数字人需开启 `DH_AUTO_DISPATCH=1`，工作台按需开启 `AUTO_DRAFT_PLAN=1`。
- **Open Smart Space 1.1.8 独立链路**：已确认的接待需求单可点「生成方案草稿」（`POST /admin-api/saas/customer/requirement/{id}/plan-draft` 或 MCP `customer.requirement.planDraft`）并跳转方案设计器；当前由人工触发，不由数字人自动调用。
- **完整接口、配置、权限与排障**：见 [语料采集到智能家居业务联动](./docs/语料采集到智能家居业务联动.md)。

**官网与在线预览（2026-12-28 实测）**

> 下表链接与图片资源均于 2026-12-28 复核可访问（HTTP 200）；数字人语音语料与 smarthome-ai-workspace 暂无独立官网、在线演示或公开截图，入口为 GitHub 仓库 README 与 Releases。品牌主站 https://www.cnsymi.cn/ 目前只挂 Open Smart Space 与 DeskCap 两个开源项目预览页，其余子路径会回落主站首页，不作为官网。

| 项目 | 官网 / 在线预览 | 演示、图片与下载入口 | 说明 |
|---|---|---|---|
| SYMI 远程协助 | [使用指南](https://relay.gw.cnsymi.cn/guide) · [控制台](https://relay.gw.cnsymi.cn/console) | [演示页](https://relay.gw.cnsymi.cn/demo/)（封面图 [cover.jpg](https://relay.gw.cnsymi.cn/demo/cover.jpg)，演示视频 [MP4](https://relay.gw.cnsymi.cn/demo/SYMI-demo-20261214.mp4) / [WebM](https://relay.gw.cnsymi.cn/demo/SYMI-demo-20261214.webm)；视频录制于 2026-12-14，演示界面为旧版本，最新界面以使用指南为准）· [流程看板](https://relay.gw.cnsymi.cn/flow) · [条款与隐私](https://relay.gw.cnsymi.cn/legal) | 控制台需客服开通账号；官网下载直链（APK / 插件 / 技能包）见项目页；`/health` 与 `/api/ota/latest` 均为 V1.2.32 |
| SYMI HASSKIT | [官网首页](https://hasskit.cnsymi.cn/)（下载总页） | 品牌图标 [icon-512.png](https://hasskit.cnsymi.cn/icon-512.png)；APK 与三个技能包官网直链见项目页 | 官网与本地页面逐字节一致；旧版直链均已 404 |
| 数字人语音语料 | 暂无 | 入口：[GitHub 仓库](https://github.com/symi-daguo/digital-human-corpus) 与 Releases（`desktop-v0.1.12`、`android-v0.1.12`） | 无演示站与截图；Android Release 含 arm64 APK 与 `SHA256SUMS.txt` |
| Open Smart Space | [在线预览](https://www.cnsymi.cn/open-smart-space/) | 11 张界面实拍 WebP，代表图：[工作台](https://www.cnsymi.cn/open-smart-space/assets/workbench.webp) · [方案设计器](https://www.cnsymi.cn/open-smart-space/assets/plan-designer.webp) · [3D 数字孪生](https://www.cnsymi.cn/open-smart-space/assets/hero-3d.webp) | 静态实拍页，支持 Tab 切换与点击放大；线上页面已同步 v1.1.8（61 个 MCP 工具）；本地 Docker 栈可运行演示环境 |
| smarthome-ai-workspace | 暂无 | 入口：[GitHub 仓库](https://github.com/symi-daguo/smarthome-ai-workspace) 与 [Releases](https://github.com/symi-daguo/smarthome-ai-workspace/releases)（v1.7.24 桌面包 + `SHA256SUMS.txt`） | 无演示站与截图 |
| DeskCap | [宣传页](https://www.cnsymi.cn/deskcap/) | 5 张界面 SVG，代表图：[工作台深色](https://www.cnsymi.cn/deskcap/assets/workbench-dark.svg) · [输入法](https://www.cnsymi.cn/deskcap/assets/ime.svg)；下载走 GitHub Releases v1.0.8（附 `SHA256SUMS.txt`） | 纯静态页面，无外部脚本与统计；5 张界面 SVG 均已脱敏并用于展示 |

**Agent 部署速查（2026-12-28 已对齐当前版本）**
- **Open Smart Space 1.1.8**：在线预览见 https://www.cnsymi.cn/open-smart-space/ ；部署 `git clone https://github.com/symi-daguo/open-smart-space.git` → 前置 Docker、JDK 25、Node ≥ 26、pnpm ≥ 12.18；按 README「快速开始（本地 Docker）」构建后端 / 前端后执行 `cd deploy/local && bash up.sh && bash verify.sh`（本地访问 `http://127.0.0.1:28081/`，演示账号 `admin / admin123`，生产必须改密）；生产部署按 `deploy/prod/README.md` 与 `docs/deployment.md`；1.1.8 数据库迁移为 `backend/sql/migrations/1.1.8.sql`（全库仍 241 张表）。
- **数字人语音语料 0.1.12**：`git clone https://github.com/symi-daguo/digital-human-corpus.git` → 按 README「三、构建与安装」先装 Mac 端（模型清单见 `docs/deployment.md`），再装 Android 手机端；Releases 提供 `desktop-v0.1.12`（AppImage / deb / Windows exe）与 `android-v0.1.12`（arm64 APK + `SHA256SUMS.txt`，默认构建只出 arm64）；仓库不提供训练脚本、训练数据或模型权重；自动业务分流默认关闭，配置与接口见下方联动说明。
- **smarthome-ai-workspace 1.7.24**：`git clone https://github.com/symi-daguo/smarthome-ai-workspace.git` → 二选一：① Releases 下载桌面包（macOS arm64 / Windows x64，当前为未签名 `-unsigned` 构建，Linux 走 Docker），下载后用 `SHA256SUMS.txt` 核对；② Docker 自部署（`cp .env.example .env` 填好密钥后 `docker compose up -d --build`，前端 5173；生产务必改种子管理员口令并保持关闭注册）；需要采集端入站自动生成方案草稿时，在 `.env` 设置 `AUTO_DRAFT_PLAN=1`（默认关闭）。
- **DeskCap 1.0.8（DeskCapIME 1.0.3）**：`git clone https://github.com/symi-daguo/deskcap.git` → 按仓库 README 从 Releases 安装桌面端（macOS dmg / Windows x64 exe，Windows 需先装 WebView2）与输入法（DeskCapIME.zip；自研代码 MIT，Rime 词库 LGPL-3.0）；安装后 `curl http://127.0.0.1:8765/health` 返 200，局域网 Agent 读 `/status` 等接口需 App 内展示的 Bearer 令牌。在线宣传页：https://www.cnsymi.cn/deskcap/
- **SYMI 远程协助 V1.2.32**：按 [`symi-remote-assist/README.md`](./symi-remote-assist/README.md) 下载 APK / Chrome 插件 / 技能包（官网同版，大小与 SHA-256 于 2026-12-28 复核一致）；师傅码、控制台账号、Agent 密钥需先联系客服开通；安装后在 App 设置页「关于」、控制台 `/health` 与扩展 popup 验证版本；使用指南与在线演示见 https://relay.gw.cnsymi.cn/guide 与 https://relay.gw.cnsymi.cn/demo/ 。
- **SYMI HASSKIT 0.1.22**：按 [`hasskit/README.md`](./hasskit/README.md) 下载 APK 与三个技能包（官网 https://hasskit.cnsymi.cn/ 0.1.22，旧版直链已 404；覆盖安装保留数据）。
- 部署前先读对应项目页 / 仓库 README 的当前版本说明；如果本地缓存与页面版本不一致，以仓库默认分支与项目页标注为准。

**Agent 60 秒流程**
1. 用用户的话在上表「视频关键词 / 别名」列模糊匹配，命中后点「入口」。
2. 打开项目页（或开源仓库 README）→ 按里面的「快速开始 / 下载」指引获取与安装（APK / Chrome 插件 / 技能包 / 桌面安装包（Releases）/ Docker 部署 / 源码）。
3. 按项目页的「下载后核对 / 安装后验证」完成校验（比对 SHA-256、查版本号或健康检查、运行仓库自带 verify 命令），版本以项目页标注的当前口径为准。
4. 涉及语料采集联动或接待需求 → 方案草稿：先读 [语料采集到智能家居业务联动](./docs/语料采集到智能家居业务联动.md)，按里面接口、开关与权限核对；自动化联动默认关闭，不要假定已开启。
5. 未命中：不要猜。回复用户「这个项目暂未收录，请发一下视频标题 / 链接，或私信客服确认」。
6. 红线：不伪造下载链接；不绕过需客服授权的项目；不二次分发未开源资源；不删除开源项目的版权与许可声明。

**客服**：仅项目页标注「需客服」的项目需要联系客服（当前：SYMI 远程协助），其余项目不用。用户在哪个自媒体平台看到视频，就在那个平台找对应客服（视频页 / 账号主页私信即可，不需要提供账号名称）。

**许可与免费使用**
- **未开源项目**（SYMI 远程协助、SYMI HASSKIT）：版权归 安徽肆米智能科技有限公司（亖米 / SYMI）所有；免费授权伙伴与客户自用，无付费门槛，禁止转售、出租、付费分发、二次分发和反向工程。
- **开源项目**：Open Smart Space（智能家居 AI 工作台）`AGPL-3.0`；原智能家居 AI 工作台 `smarthome-ai-workspace` `AGPL-3.0-only`；数字人语音语料 `AGPL-3.0`；DeskCap 自研代码 `MIT`（附带的 Rime 词库为 `LGPL-3.0`，第三方依赖见仓库 `THIRD-PARTY-NOTICES.md`）。以上均可免费使用与商用；AGPL 项目修改后对外提供网络服务须按同许可开源；各项目以仓库 `LICENSE` 为准，转载 / 分发请保留版权与许可声明，第三方依赖与模型权重遵循各自许可。