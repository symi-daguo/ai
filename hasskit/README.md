# SYMI HASSKIT（hasskit）

[← 返回总目录](../README.md)

- **一句话**：在 Android 手机 / 平板 / 电视盒子上用单个 APK 部署并守护 Home Assistant Core——首次打开自动解包运行环境，局域网访问 `http://<IP>:8123` 面板，内置 Matter 桥，遥控器也能完成全部操作。
- **状态**：未开源（闭源）｜免费提供给伙伴与客户使用
- **视频关键词**：Home Assistant · HA · hasskit · HASSKIT · 手机装 HA · 电视盒子装 HA · 单 APK 部署 HA · Matter 桥 · 智能家居中枢
- **支持平台**：Android 8.0+（arm64-v8a）；手机 / 平板 / Android TV / 电视盒子
- **当前版本**：0.1.7

---

## 1. 下载（官网为准）

> APK 约 576 MB，超过 GitHub 单文件 100 MB 限制，**不在本仓库存放**——请从官网或百度网盘下载。

- **官网（下载总页）**：https://hasskit.cnsymi.cn/
- **直接下载 APK（官网服务器直链）**：https://hasskit.cnsymi.cn/download/symi-hasskit-0.1.7.apk
- **百度网盘**：https://pan.baidu.com/s/1XucWCvvkqcOb0yvwV9oHvQ?pwd=eupc （提取码 `eupc`）
- **Agent 技能包（本文件夹已镜像）**：[symi-hasskit-skill.zip](./symi-hasskit-skill.zip) ｜ 官网原链接：https://hasskit.cnsymi.cn/download/symi-hasskit-skill.zip

### 下载后核对（0.1.7）

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `symi-hasskit-0.1.7.apk` | 576,210,466 字节（549.5 MiB） | `17f20326a7ba63a3a6e94951edf259357964d4567062dd74b23ea20a44b40d2c` |
| `symi-hasskit-skill.zip` | 3.5 KB | `f73820e3f71425e762e58a0bfdd36f3475d82e4d9ed098cd26746f18a0610c49` |

---

## 2. 需要联系客服吗

**否。** 直接到官网下载安装即可。只有项目页标注「需客服」的项目（SYMI 远程协助）才需要私信客服。

---

## 3. 按用户角色执行

### 手机 / 电视盒子：一台 Android 设备就是 Home Assistant 主机
1. 从官网或网盘下载 `symi-hasskit-0.1.7.apk` 并安装（允许「未知来源安装」；微信内不能直接下，请点右上角「…」→ 在浏览器打开）。
2. 首次打开点「部署并启动」——等待解包运行环境与 Home Assistant 启动（约 40–60 秒，首次可能到 2–3 分钟），期间保持屏幕常亮。
3. 状态卡出现 `http://<IP>:8123` 后，三选一进入 HA 面板：点「打开 HA 面板」（应用内整屏，不依赖外部浏览器）、电脑浏览器输入同一地址、或装官方 Home Assistant App 后连接该地址。**进入后立即创建账户**。
4. 「系统保活设置」→ 省电策略改为「无限制」、允许自启动，最近任务里加锁（部分机型会强杀前台服务）。
5. 添加集成（含品牌官方集成）：面板内「设置 → 设备与服务 → 添加集成」。
6. （可选）Matter 桥：首页「Matter 桥」勾选「启用」→ 重启服务 →「打开 Matter 配置」→ 粘贴 HA 长期访问令牌（头像 → 安全 → 长期访问令牌 → 创建）→ 勾选要发布的设备 → 用 11 位配对码在家庭 App「添加配件 → 更多选项 → 手动输入代码」完成配对。

### 电视 / 盒子开机自启（固件支持时）

```bash
adb shell settings put system boot_auto_play 0
adb shell settings put system start_3rd_app com.symi.hasskit
```

### Agent（技能包 + 局域网接口）
- 把 [symi-hasskit-skill.zip](./symi-hasskit-skill.zip) 解压到 Agent 的 skills 目录（内含 `symi-hasskit/SKILL.md`）。
- 局域网 Agent 用首页「Agent 接入」卡片复制的 Bearer 令牌访问：`/symi/agent/info`、`/symi/agent/log`、`/symi/ha/states`、`/symi/ha/integrations`、`/symi/ha/service`、`/symi/matter`、`/symi/tts` 等。

### 想跑在服务器 / N100 / NAS 上？
用配套的开源容器栈 **symi-ha-stack**（Home Assistant + Mosquitto + Node-RED + Matter Hub，Docker / Kiri 双引擎，带自动故障回落）：
https://github.com/symi-daguo/symi-ha-stack

---

## 4. 设备要求与安全

- ABI：`arm64-v8a`（32 位设备不支持）
- Android 8.0（API 26）及以上；可用存储约 2 GB（解包后约 1.6 GB）
- 内存：HA 稳态占用 350–550 MB，建议设备总内存 ≥ 3 GB
- WebView：需要 Chromium 90+（老固件 66 会白屏）
- 面板默认监听 `0.0.0.0:8123`，**首次启动后请立即创建账户**；只在可信局域网使用，不要把 8123 端口映射到公网

---

## 5. 常见问题

- **为什么仓库里没有 APK？** → APK 约 576 MB，超过 GitHub 单文件 100 MB 限制；请从官网直链或百度网盘下载。
- **有源码吗？** → 未开源（私有仓库 `https://github.com/symi-daguo/hasskit`，仅授权可见）。
- **官网还有哪些内容？** → 快速开始、Matter 桥步骤、Agent 接入（含 dsh-go）、下载与校验、技能包、版本记录。
- **免费吗？** → 免费提供给伙伴与客户使用，不存在销售行为；禁止作为商品出售、出租、付费分发。
- **HA 面板打不开 / 白屏？** → 检查 WebView 版本（需 Chromium 90+）以及设备是否在同一局域网；更多排障见官网与技能包。

---

## 6. 版本记录

| 版本 | 日期 | 说明 |
|---|---|---|
| 0.1.7 | 2026-12-17 | 本文件夹首次收录：官网 / 网盘下载入口与校验值、技能包镜像；对应官网 0.1.7（HA 2026.12.2 等） |