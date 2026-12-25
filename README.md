# SYMI · 项目合集（Agent 入口）

**入口路径：GitHub `symi-daguo/ai`**（https://github.com/symi-daguo/ai ，读作「亖米大锅 + AI」）
在豆包、WorkBuddy 或任何 Agent 工具里给出这个路径，即可打开本仓库。

> 「SYMI 亖米 / 晓翼 XIAOYI」自媒体视频里提到的项目，全部从这里进。
> 客户和自己的 AI Agent（skills）只读这一页：按关键词找到项目 → 点入口 → 按项目页指引下载或部署。
> 覆盖领域：AI Agent 增效 · 智能家居（Home Assistant / Matter / 米家 MiHome / Mijia / HomeKit / 华为 / 小翼 XIAOYI / KNX / RS485）· 数字人语音语料 · 本机办公采集 · 门店智能家居 AI 工作台。

| 项目 | 一句话定位 | 视频关键词 / 别名 | 入口（点击进入） | 类型 |
|---|---|---|---|---|
| SYMI 远程协助 | 客户 App 发起协助，师傅远程接入完成极客版自动化配置（当前 V1.2.27：八步交付导航、命名体检、本机场景草稿、批量回检与脱敏交付档案；扩展连接竞态修复、APK 设置页底部导航与浅色层次重做、OTA 升级包双校验；保留 3D 展厅数据只读导出） | 远程协助 · 远程调试 · 米家远程调试 · 极客版 · 中枢网关 · 自动化配置 · 离线设备提醒 · 八步交付 · 命名体检 · 场景草稿 · 批量回检 · 交付档案 · 3D 展厅导出 | [symi-remote-assist 项目页](./symi-remote-assist/README.md) | 未开源 · 需私信客服 |
| SYMI HASSKIT | Android 手机 / 电视盒子单 APK 部署并守护 Home Assistant Core，内置 Matter 桥、3D Home 桥（3D 展厅 / 场景绑定）、米家场景同步与小爱语音助手 · 语音桥（原生静音 / 本地 TTS；当前 0.1.22：扫码授权后自动离开二维码页、账号音箱多选，0.1.21 重启自动加载 3D Home） | Home Assistant · HA · hasskit · HASSKIT · 手机装 HA · 电视盒子 · 单 APK 部署 · Android 17 · Matter 桥 · 3D Home · 3D 展厅 · 3D 空间包 · 米家场景同步 · symi_showroom · 小爱语音助手 · 语音桥 · 语音控 HA · 扫码授权 · 账号音箱多选 · 原生静音 · 本地 TTS · dsh-go | [hasskit 项目页](./hasskit/README.md) | 未开源 · 官网下载 |
| 数字人语音语料 | Android 全天录音 → Mac 本地转写、声纹分离、清洗、出日报，本机 / 局域网离线处理、数据不上云，支持实时语音对话、敏感信息脱敏与 OpenAI 兼容本地 ASR 接口（当前最新 0.1.5；0.1.0–0.1.4 的 3D 数字人头模 POC 已撤出主线；GitHub 最新桌面版 Release 为 desktop-v0.0.20） | 数字人 · 数字人语料 · 语料采集 · 语音语料 · 全天录音 · 录音转写 · 说话人分离 · 声纹 · 日报 · 实时语音对话 · 语音对话 · 敏感信息脱敏 · 手机 ASR 内存回收 · 声纹匹配 · 本机离线 ASR · OpenAI 兼容 ASR · 本地 ASR 接口 | [digital-human-corpus](https://github.com/symi-daguo/digital-human-corpus) | 开源 · AGPL-3.0 |
| 智能家居 AI 工作台（Open Smart Space） | 面向智能家居与门店连锁的开源一体化运营平台（当前最新 1.1.6）：客户 / 产品（系列、规格、套餐、调价） / 方案设计与 3D 演示（HTML 交互 PPT、数字孪生、照度模拟、WiFi 热力图、自动回路规划、尺寸标注、3D 剖切、中文 PDF 分析报告）→ 电子合同 → 项目施工（水电交底、调试、验收交付清单） / 库存 / 采购 / 财务 / 售后 → 设备 IoT / 知识库（引用溯源、混合检索）/ Agent 授权（MCP 60 工具、全业务可写）与经营看板；含智能接待 / 需求确认 / 客户旅程 / 接待复盘 / 销售提成 / 票据 OCR / AI 用量、获客活动 / 经营地图 / PWA、全局搜索 / 项目总览 / 任务看板 / 交付时间轴；一键全链路（手机语音采集 → 本地或云端 ASR → 客户 / 项目上下文 → MCP 专业问答 → 问答归档长期溯源）、数据权限、内容合规与隐私治理、生产模板安全纵深、Docker 自部署 | 智能家居 AI 工作台 · AI 工作台 · Open Smart Space · open-smart-space · 门店工作台 · AI 方案 · 方案生成 · 3D 演示 · 数字孪生 · 户型设计器 · 照度模拟 · WiFi 热力图 · 自动回路规划 · 尺寸标注 · 3D 剖切 · 分析报告 · 交互 PPT · 电子合同 · 客户管理 · 产品库 · 产品套餐 · 调价 · 方案报价 · 项目管理 · 水电交底 · 验收交付 · 智能接待 · 客户旅程 · 接待复盘 · 销售提成 · 票据 OCR · 获客活动 · 经营地图 · PWA · 全局搜索 · 任务看板 · 交付时间轴 · 知识库 · 混合检索 · 引用溯源 · 问答归档 · 语音采集 · MCP · 数据看板 · 白标品牌 · 分享回执 · 方案确认率 · 活动时间线 · AI 用量账本 · 数据权限 · 隐私治理 · Docker 自部署 | [open-smart-space](https://github.com/symi-daguo/open-smart-space) | 开源 · AGPL-3.0 |
| 智能家居 AI 工作台（原桌面版 / 3D 地图版） | 原 1.7.x 版本（当前最新 1.7.20）：客户需求 → 方案、效果图、视频、报价单；门店经营看板与 3D / 2D 客户地图（无 WebGL2 自动降级）、8 段交付旅程 + 11 个完成节点、PPTX / PDF / 分享页 / 离线 HTML；支持桌面版 / Docker 自部署 | 智能家居 AI 工作台旧版 · 桌面版 AI 工作台 · 3D 客户地图 · 2D 客户地图 · 无 WebGL2 降级 · 客户分享页 · 离线 HTML · 互动演示 · 效果图 · 场景视频 · 智能报价 · 8 段交付旅程 · 11 个交付节点 · PPTX 导出 · smarthome-ai-workspace | [smarthome-ai-workspace](https://github.com/symi-daguo/smarthome-ai-workspace) | 开源 · AGPL-3.0-or-later |
| DeskCap | 本机办公采集 + 智能体知识沉淀（macOS / Windows，当前 1.0.7 / DeskCapIME 1.0.3）：键盘输入、语音转写文本（输入框文本增量采集，无需麦克风模型）、剪贴板与输入法上屏汉字 → 本地 JSONL 日账（全文显示不截断），Agent 经局域网只读 API（Bearer 鉴权 + API/Skill 双层脱敏）读取；鼠标单击默认只聚合统计；macOS 自带 Rime 拼音输入法 DeskCapIME；数据只存本地、不上传、无遥测 | DeskCap · deskcap · 办公采集 · 本机采集 · 键盘采集 · 语音输入采集 · 听写文本 · 输入框文本增量 · 输入记录 · 本地日账 · 知识沉淀 · 智能体记忆 · 企业增效 · 拼音输入法 · DeskCapIME · 输入法 · 局域网 API · 只存本地 | [deskcap](https://github.com/symi-daguo/deskcap) · [宣传页](https://www.cnsymi.cn/deskcap/) | 开源 · MIT |

**入口规则**
- **开源项目**：入口直达真实的 GitHub 仓库，点击即可进入源码 / Issues / Releases；部署与使用方法以仓库内 README 为准。
- **未开源项目**：入口是本仓库内的同名项目文件夹；文件夹里的 `README.md` 写清下载与使用方式。能放进仓库的文件（APK、Chrome 插件、技能包等）直接放在文件夹里点击即可下载；超过仓库限制的大文件给出官网下载地址（官网永远是最新版本）。
- 下载前先核对项目页标注的版本号与 SHA-256（项目页提供时）；开源项目请同时阅读仓库 `LICENSE`。

**Agent 部署速查（2026-12-25 已对齐最新版）**
- **Open Smart Space 1.1.6**：`git clone https://github.com/symi-daguo/open-smart-space.git` → 前置 Docker、JDK 25、Node ≥ 26、pnpm ≥ 12.18；按 README「快速开始（本地 Docker）」构建后端 / 前端后执行 `cd deploy/local && bash up.sh && bash verify.sh`（本地访问 `http://127.0.0.1:28081/`，演示账号 `admin / admin123`，生产必须改密）；生产部署按 `deploy/prod/README.md` 与 `docs/deployment.md`。
- **数字人语音语料 0.1.5**：`git clone https://github.com/symi-daguo/digital-human-corpus.git` → 按 README「三、构建与安装」先装 Mac 端（模型清单见 `docs/deployment.md`），再装 Android 手机端；桌面安装包见仓库 Releases（最新 `desktop-v0.0.20`）。
- **smarthome-ai-workspace 1.7.20**：`git clone https://github.com/symi-daguo/smarthome-ai-workspace.git` → 二选一：① Releases 下载桌面包（macOS arm64 / Windows x64；Linux 走 Docker），下载后用 `SHA256SUMS.txt` 核对；② Docker 自部署（`cp .env.example .env` 填好密钥后 `docker compose up -d --build`，前端 5173；生产务必改种子管理员口令并保持关闭注册）。
- **DeskCap 1.0.7（DeskCapIME 1.0.3）**：`git clone https://github.com/symi-daguo/deskcap.git` → 按仓库 README 从 Releases 安装桌面端（macOS dmg / Windows exe）与输入法（DeskCapIME.zip，MIT）；安装后 `curl http://127.0.0.1:8765/health` 返 200，局域网 Agent 读 `/status` 等接口需 App 内展示的 Bearer 令牌。在线宣传页：https://www.cnsymi.cn/deskcap/
- **SYMI 远程协助 V1.2.27**：按 [`symi-remote-assist/README.md`](./symi-remote-assist/README.md) 下载 APK / Chrome 插件 / 技能包（官网同版，大小与 SHA-256 已核对）；师傅码、控制台账号、Agent 密钥需先联系客服开通；安装后在 App 设置页「关于」、控制台 `/health` 与扩展 popup 验证版本。
- **SYMI HASSKIT 0.1.22**：按 [`hasskit/README.md`](./hasskit/README.md) 下载 APK 与三个技能包（官网 0.1.22，旧版直链已 404；覆盖安装保留数据）。
- 部署前先读对应项目页 / 仓库 README 的当前版本说明；如果本地缓存与页面版本不一致，以仓库 `main` 与项目页标注为准。

**Agent 60 秒流程**
1. 用用户的话在上表「视频关键词 / 别名」列模糊匹配，命中后点「入口」。
2. 打开项目页（或开源仓库 README）→ 按里面的「快速开始 / 下载」指引获取与安装（APK / Chrome 插件 / 技能包 / 桌面安装包（Releases）/ Docker 部署 / 源码）。
3. 按项目页的「下载后核对 / 安装后验证」完成校验（比对 SHA-256、查版本号或健康检查、运行仓库自带 verify 命令），版本以项目页标注的当前口径为准。
4. 未命中：不要猜。回复用户「这个项目暂未收录，请发一下视频标题 / 链接，或私信客服确认」。
5. 红线：不伪造下载链接；不绕过需客服授权的项目；不二次分发未开源资源；不删除开源项目的版权与许可声明。

**客服**：仅项目页标注「需客服」的项目需要联系客服（当前：SYMI 远程协助），其余项目不用。用户在哪个自媒体平台看到视频，就在那个平台找对应客服（视频页 / 账号主页私信即可，不需要提供账号名称）。

**许可与免费使用**
- **未开源项目**（SYMI 远程协助、SYMI HASSKIT）：版权归 安徽肆米智能科技有限公司（亖米 / SYMI）所有；免费授权伙伴与客户自用，无付费门槛，禁止转售、出租、付费分发、二次分发和反向工程。
- **开源项目**：Open Smart Space（智能家居 AI 工作台）`AGPL-3.0`；原智能家居 AI 工作台 `smarthome-ai-workspace` `AGPL-3.0-or-later`；数字人语音语料 `AGPL-3.0`；DeskCap `MIT`。以上均可免费使用与商用；AGPL 项目修改后对外提供网络服务须按同许可开源；各项目以仓库 `LICENSE` 为准，转载 / 分发请保留版权与许可声明，第三方依赖与模型权重遵循各自许可。