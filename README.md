# ⚡ Antigravity Tokens & Performance HUD

<p align="center">
  <strong>专为 Google Antigravity 打造的原生风实时速度、上下文缓存命中率与 Token 活动热力监控面板</strong><br>
  <em>Real-time generation speed, context caching hit rate, and activity heatmap HUD for Google Antigravity 2.0.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="MIT License">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-brightgreen.svg?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/Antigravity-2.0-blueviolet.svg?style=flat-square" alt="Antigravity 2.0">
  <img src="https://img.shields.io/badge/Privacy-100%25%20Local%20IPC-success.svg?style=flat-square" alt="100% Local">
</p>

---

## ✨ 核心特性 / Features

* ⚡ **智能流式 / 整轮双口径生成速度与 IQR 峰值去噪（Smart TPS）**  
  结合 `steps.metadata` 纳秒级单步时间戳与 `gen_metadata` 重试隔离解析，自动区分正常流式吐字与缓冲突发刷新（`Buffered Tail Flush` 自动回退整轮耗时，彻底消除千级假速度），并用 IQR 四分位距过滤极端离群峰值，同时展示首字延迟（TTFT）、流式耗时与整轮速度。
* 🧠 **精确自动压缩阈值圆环、上下文构成条与掉缓存预警**  
  直接从底层 `ContextWindowMetadata` 读取真实自动压缩阈值（`cfn10.f4`，如 `256k` / `512k` / `840k`）与上下文构成明细（`cfn10.f3`：对话消息、工具定义、系统提示、Skills、子代理与插件），以 `已用/阈值 百分之 ◯` + 彩色构成进度条精准追踪压缩临界点；同时支持手动 `/compact` 与历史 `status=5` 压缩次数完整统计、短间隔「掉缓存」异常预警，以及 `step_type=23` 后台摘要调用全量计入。
* 📅 **25 周紧凑型「Token 活动」热力矩阵（Activity Heatmap）**  
  无缝还原 Antigravity 原生「Token 活动」体验：
  * **每天视图**：25 周（175 天）高密度 Google 蓝贡献方块，鼠标悬停展示精确日期与 Token 数量 Tooltip；
  * **每周视图**：近 12 周使用量直方分布柱；
  * **累计总量**：提示词输入、生成输出、深度思考与上下文缓存细分统计。
* 🎨 **原生明暗双主题自适应（Native Onyx Light & Dark）**  
  自动监听并实时同步 Antigravity 日间/夜间主题（`theme-light` / `dark`），完全移除突兀的浮动药丸/气泡框，不重复展示原生已有的配额面板，与 Antigravity 底栏模型选择器（`button[data-testid="model-selector-trigger"]`）保持 100% 相同字号、间距与幽灵悬浮交互质感。
* 🔒 **100% 纯本地只读，零云端 RPC 请求（Zero RPC / Safe IPC）**  
  不触碰 React Fiber 内部客户端，不对 Google 云端发起任何 RPC 或网络请求，不收集账号密码或凭据，仅在本地对话 SQLite 数据库实际变更时增量解析，挂机闲置零开销、零风控风险。

---

## 📸 界面预览 / Preview

### 底栏集成（紧贴模型选择器）
```text
[ Gemini 3.8 Flash 高 ^ ]  [ ⚡ 69.5 tok/s  146.5k/256k 57.2% ◯ ⌄ ]
```

### 展开详情面板（极简原生暗黑风）
```text
┌────────────────────────────────────────────────────────┐
│ 用量与性能                                      ✕ 关闭 │
├────────────────────────────────────────────────────────┤
│ 实时性能                                               │
│ 生成速度         最近: 2828 tok · 流式 20.4s (整轮 69.5)  138.6 tok/s│
│ 会话平均速度            (21轮 · 峰值 162.4)               115.2 tok/s│
│ 当前上下文 (压缩阈值) [已压缩 1次]      146.5k/256k 57.2% ◯│
│ ████████████▓░░                                        │
│ ● 消息 131.8k  ● 工具 9.6k  ● 系统 4.8k  ● 技能 2.6k     │
│ 上下文缓存命中率 [Cache]      (会话总计 88.5%)    97.3%│
├────────────────────────────────────────────────────────┤
│ Token 活动                             每天  每周  累计总量 │
│ ■■■■■■■■■■■■■■■■■■■■■■■■■                              │
│ ■■■■■■■■■■■■■■■■■■■■■■■■■                              │
│ ■■■■■■■■■■■■■■■■■■■■■■■■■                              │
│ 6月      7月      8月      9月      10月     11月      │
├────────────────────────────────────────────────────────┤
│ 近期消耗               近5小时  近7天  历史              │
│                                      新增 / 总吞吐 (命中)│
│ ● Gemini 4 Hydrogen               93.8万 / 861.3万 (87次)│
│ ● Gemini 4 Neon                   66.3万 / 473.7万 (34次)│
│ 合计                             160.1万 / 1335.0万 (121次)│
└────────────────────────────────────────────────────────┘
```

---

## 🚀 极速安装 / Quick Start

### 🪟 Windows (PowerShell)
以普通用户身份打开 PowerShell，执行一键安装脚本（自动配置开机静默后台常驻）：
```powershell
irm https://raw.githubusercontent.com/malie2f/antigravity-tokens-hud/main/install.ps1 | iex
```

### 🍎 macOS / 🐧 Linux (Bash)
打开终端执行：
```bash
curl -fsSL https://raw.githubusercontent.com/malie2f/antigravity-tokens-hud/main/install.sh | bash
```

### 📦 手动安装 / 本地开发
```bash
# 1. 克隆代码仓库
git clone https://github.com/malie2f/antigravity-tokens-hud.git
cd antigravity-tokens-hud

# 2. 运行后台守护进程
node index.js
```

---

## 🛠️ 工作原理 / How It Works

```mermaid
flowchart LR
    A[Antigravity IDE] -->|监听 DevToolsActivePort| B(Node.js 守护进程 index.js)
    C[(本地 SQLite 会话库)] -->|Protobuf 反序列化| D(Python 分析引擎 token_stats.py)
    D -->|纳秒级缓存与增量聚合| B
    B -->|CDP 轻量原地数据推送| E[嵌入式前端 client_widget.js]
    E -->|DOM 文本/SVG环增量刷新| A
```

1. **自动 DevTools 端口探测**：通过监听用户数据目录下的 `DevToolsActivePort`，自动定位 Antigravity 渲染进程 WebSocket。
2. **底层 SQLite 增量聚合**：通过 Python 反序列化 `steps` 表与 `gen_metadata` 表中的原生 Protobuf 数据（`exa.cortex_pb.CortexStepGeneratorMetadata`），严格根据 `stepIndices` 映射时间戳，精准提取提示词、生成输出、深度思考以及缓存读写量。
3. **按需增量触发与原地无损推送（In-Place DOM Push）**：守护进程仅在本地会话数据库（`.db` / `.db-wal`）发生文件变更时才调用分析脚本，并通过 `window.__AGY_HUD_PUSH__(data)` 钩子**仅定向更新数字节点与上下文 SVG 进度圆环，绝不重置弹窗状态**，确保闲置零开销、弹窗稳定常驻打开。

---

## ⚙️ 环境依赖 / Prerequisites

* **Node.js**：`v18.0.0` 或更高版本（Node 22+ 原生支持 WebSocket，低版本支持自动降级 `ws`）
* **Python**：`3.9` 或更高版本（内置标准库 `sqlite3`、`json`、`datetime`，无需安装额外第三方 pip 包）
* **Google Antigravity**：支持 Antigravity 2.0 及更高版本（Windows 安装脚本会自动为原生快捷方式追加 `--remote-debugging-port=0`；macOS/Linux 或手动启动时请确保启动参数带有 `--remote-debugging-port=0`）

---

## 🗑️ 卸载指南 / Uninstallation

如果您需要完全移除本插件：

* **Windows**：运行 `~/.antigravity-tokens-hud/uninstall.ps1`，或执行：
  ```powershell
  & "$env:USERPROFILE\.antigravity-tokens-hud\uninstall.ps1"
  ```
* **macOS / Linux**：运行：
  ```bash
  bash ~/.antigravity-tokens-hud/uninstall.sh
  ```

---

## 📄 开源许可证 / License

本项目基于 [MIT License](LICENSE) 许可协议开源。
欢迎提交 Issue 与 Pull Request 共同完善！
