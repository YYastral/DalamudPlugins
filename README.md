# YYastral Dalamud Plugins

> FFXIV 国服 Soil (Dalamud API 15 / .NET 10) 自定义插件分发仓库

---

## 📥 统一库链 / Custom Plugin Repository

游戏内输入 `/xlsettings` → **实验性** → **自定义插件仓库** → 添加以下链接并保存：

```text
https://raw.githubusercontent.com/YYastral/DalamudPlugins/main/pluginmaster.json
```

之后在 `/xlplugins` 中即可搜索安装本仓库收录的全部插件，并支持后续自动更新。

---

## 📦 收录插件 / Plugins

| 插件名称 | InternalName | 当前版本 | API | 简介 |
|---|---|---|---|---|
| **Calyx · 赛博研究员桌宠** | `Calyx.Dalamud` | [`v0.12.30`](https://github.com/YYastral/DalamudPlugins/releases/tag/Calyx.Dalamud-v0.12.30) | 15 | 双形态 ImGui 桌宠 + Soil WebView v3 终端 + 深度游戏感知 + 37 项全职业语音 + 原生 `IAudioProvider` (XAudio2) |

### Calyx · 赛博研究员桌宠 速览
- **双形态本体**：Q 版悬浮滑行 / 立绘 4 层骨骼侧身行走、二阶弹簧物理、搓头蓄能、环形轮盘（`Esc` 关闭）、原生 HUD 与任意位置锚定（拖拽即固定、巡逻自动归位）、随游戏自启开关、待机晃动幅度滑动条（`0%–200%`）、后台 30Hz 低功耗模式。
- **WebView v3 控制终端**：按需启动、自动回收，缺失 CEF 运行时自动回退原生 ImGui 配置窗口。
- **游戏感知与语音**：四级仲裁（P0–P3）、团灭黑屏/通关过场延迟播报、国服 7.5 Lumina 精确 ID 全职业语音（4/8/24 人本开关矩阵）、162 条三语语音库 + Dalamud 原生 `IAudioProvider` (XAudio2，联动游戏音量与后台静音，80ms 平滑淡出切换) + Edge Neural TTS、统一语音/气泡优先级、播完立即淡出与单击关闭气泡（不停音）。
- **常用命令**：`/calyx` 打开终端，`/calyx show|hide|ghost|mute|mode chibi|full|patrol|anchor chat|party|target|inv|pin|none|pomo [分钟]|test <event>|reset`。

---

## ⚠️ 免责声明 / Disclaimer

- 本仓库为个人第三方工具分发仓库，与 `SQUARE ENIX`、`盛趣游戏` 均无附属关系。
- 使用任何第三方工具均可能存在潜在风险，请自行评估并承担后果。
