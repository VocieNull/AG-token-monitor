# AGY-Token Monitor

[English](./README.md) | **简体中文**

**100% 本地只读的 Antigravity Token 用量、上下文负载与提示词缓存遥测驾驶舱。**

AGY-Token Monitor 采用增量字节偏移扫描技术，完全离线、只读地解析本地 Antigravity 会话日志（`~/.gemini/antigravity/brain/<session-id>/.system_generated/logs/transcript.jsonl`），并在 **侧边辅助面板（`aux_pane`）** 与 **全屏页面（`global`）** 中为你提供交互式 MCP App 可视化仪表盘。

![AGY-Token Monitor 仪表盘（简体中文）](./assets/preview-zh.jpg)

---

## 隐私与安全承诺

- **100% 本地只读**：绝不修改或删除任何原始会话日志。
- **零外部网络请求**：无任何遥测上报、无行为分析统计，且零外部 CDN 引用（交互式前端界面已打包为单一自包含 HTML 文件）。
- **本地索引缓存**：仅在 `${PLUGIN_DATA}/index-cache.json` 中保存聚合后的增量统计计数器。
- **安全导出防护**：CSV 导出内置 UTF-8 BOM 头与 CWE-1236 公式注入中和处理。

---

## 运行环境要求

- 系统 `PATH` 中已安装 **Node.js >= 20**（`node`）
- 支持 MCP Apps 的 Antigravity App / Antigravity CLI / Antigravity IDE

---

## 安装方式

可通过 Antigravity CLI 直接从 GitHub 安装：

```bash
agy plugin install https://github.com/VocieNull/AG-token-monitor
```

或在官方上线后，直接从 **Antigravity Marketplace** 搜索安装 **AGY-Token Monitor**。

---

## 核心功能

- **实时上下文驾驶舱**：240° 仪表盘直观展示当前上下文占用，内置告警阈值（`150k`）与危险阈值（`250k`）刻度标记、缓存命中率指标以及一键提醒 `/compact`。
- **5 小时滚动预算与续航预测**：实时追踪可计费 Token 消耗、燃烧速率（`tokens/min`）、预计可用续航时间以及最早额度恢复时间点。
- **交互式原生 SVG 图表**：
  - 30 天用量趋势图（支持 `Stacked` 堆叠 / `Billable` 计费 / `Cost` 费用视图切换），支持鼠标悬停与键盘聚焦提示
  - 24 小时本地活跃度热力图，自动标出高峰时段
  - 模型占比条形图与可排序明细统计表
- **会话逐轮下钻抽屉**：点击任意会话即可查看逐轮上下文增长曲线、缓存命中率变化、压缩事件（Compaction）、模型切换记录及工具调用频次。
- **提示词缓存突降取证**：当同一会话的缓存命中率从 `>=60%` 突然跌至 `<10%` 时自动发出告警提示。
- **双语界面无缝切换**：首次打开默认显示纯英文界面，点击右上角低调的 **`EN / 中文`** 按钮即可即时切换为简体中文（偏好仅保存在本地浏览器）。

---

## 内置 MCP 工具

| 工具名称 | 功能说明 |
| --- | --- |
| `open_token_monitor` | 打开 AGY-Token Monitor 交互式 MCP App 面板（支持 `aux_pane` 与 `global`）并返回实时用量摘要 |
| `get_token_usage_summary` | 返回今日用量、5 小时滚动预算、当前活跃上下文负载及各模型用量汇总 |
| `get_session_detail` | 解析指定会话的逐轮 Token 消耗、压缩记录、模型切换与工具调用统计 |
| `diagnose_monitor` | 自检日志目录可读性、索引缓存健康度、跳过的异常行数量与近期告警 |

另有面板内部专用工具（`app_refresh_stats`、`app_export_csv`、`app_export_json`、`app_export_markdown`、`app_get_session_detail`、`app_reset_cache`）用于驱动仪表盘内的交互刷新、导出与缓存重置操作。

---

## 可选环境变量配置

如有需要，可通过环境变量自定义日志目录、货币单位、阈值或默认语言：

- `AG_TOKEN_MONITOR_BRAIN_PATH`：自定义 brain 日志根目录（默认为 `~/.gemini/antigravity/brain`）
- `AG_TOKEN_MONITOR_CURRENCY`：`USD`（默认）或 `CNY`
- `AG_TOKEN_MONITOR_USD_TO_CNY_RATE`：选择 `CNY` 时的本地汇率换算系数（默认 `7.25`）
- `AG_TOKEN_MONITOR_CONTEXT_WARNING`：上下文警告阈值，单位 Token（默认 `150000`）
- `AG_TOKEN_MONITOR_CONTEXT_CRITICAL`：上下文严重告警阈值，单位 Token（默认 `250000`）
- `AG_TOKEN_MONITOR_FIVE_HOUR_BUDGET`：5 小时滚动预算警戒线，单位可计费 Token（默认 `2000000`）
- `AG_TOKEN_MONITOR_LOCALE`：服务端返回文本摘要的默认语言，支持 `en`（默认）或 `zh`（设为 `zh` 后 MCP 工具文本摘要默认输出中文）

---

## 示例提示词

- *"打开 Token Monitor 仪表盘，查看当前上下文负载和近 30 天趋势"*
- *"总结今天的 Token 消耗、5 小时燃烧速率，以及哪个会话占用额度最多"*
- *"运行本地监控诊断，检查是否存在提示词缓存命中率突降告警"*
- *"Open the Token Monitor dashboard to inspect active context load and 30-day trends"*

---

## 开源协议

本项目基于 MIT 协议开源 — 详见 [LICENSE](./LICENSE)。
