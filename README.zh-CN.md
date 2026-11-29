<div align="center">

<img src="assets/logo.svg" alt="agy-tokensaver logo" width="76" />

# agy-tokensaver

**降低 Google Antigravity Token 消耗并加速长对话 — 零外部依赖**

<p>
  <a href="https://github.com/menscho/agy-tokensaver/actions/workflows/test.yml"><img src="https://github.com/menscho/agy-tokensaver/actions/workflows/test.yml/badge.svg" alt="CI"/></a>
  <a href="https://github.com/menscho/agy-tokensaver/releases"><img src="https://img.shields.io/badge/release-v1.6.1-4ade80?style=flat-square&labelColor=0d0d11" alt="Release v1.6.1"/></a>
  <a href="https://github.com/menscho/agy-tokensaver/stargazers"><img src="https://img.shields.io/github/stars/menscho/agy-tokensaver?style=flat-square&color=facc15&labelColor=0d0d11" alt="GitHub Stars"/></a>
  <img src="https://img.shields.io/badge/python-%3E%3D3.9-38bdf8?style=flat-square&labelColor=0d0d11" alt="Python 3.9+"/>
  <img src="https://img.shields.io/badge/runtime%20deps-0-4ade80?style=flat-square&labelColor=0d0d11" alt="Zero Runtime Dependencies"/>
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-64748b?style=flat-square&labelColor=0d0d11" alt="Platforms"/>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-8e8e98?style=flat-square&labelColor=0d0d11" alt="MIT License"/></a>
</p>

[English](README.md) · 简体中文 · [快速安装](#快速安装) · [为什么选它](#为什么选择-agy-tokensaver) · [实测数据](#实测结果) · [运行模式](#模式说明) · [批量工具](#五个批量-mcp-工具)

</div>

---

**`agy-tokensaver`** 是一款本地运行、零依赖的 **Google Antigravity**（桌面端 / IDE / CLI）插件，从五个维度同时降低配额消耗：长对话 **Auto-Handoff 自动接力**、**Gemini 4 Prompt 缓存保护**、削减冗长输出的 **Max 模式**（输出 Token 占真实账单的 30–45%）、**读取与重复读守卫**、**5 个批量 MCP 加速工具** 以及 **原生侧边栏 HUD 面板**。

仅需 Python 3.9+ 标准库：无需安装任何依赖包，无需 Node.js，无需 Perl。安装 [`ripgrep`](https://github.com/BurntSushi/ripgrep) (`rg`) 可进一步加快搜索。

| 高难多文件实测 (Max) | 超长对话 >400k (回放估算) | 运行环境要求 | 安全性与原生体验 |
| :---: | :---: | :---: | :---: |
| **18/18 全部通过**<br><sub>Token `−24%` · 加权成本 `−9.0%`</sub> | **成本 −24% 至 −30%**<br><sub>86 个真实会话整体 `−16% 至 −21%`</sub> | **仅需 Python 3.9+**<br><sub>0 依赖 · 无需 Node · 可选 `rg`</sub> | **故障开放 & 纯本地**<br><sub>不修改原生 Diff 与 `run_command`</sub> |

<p align="center">
  <img src="docs/assets/hud-preview.svg" alt="agy-tokensaver 原生 Antigravity 侧边栏 HUD 预览" width="100%" />
</p>

## 快速安装

### 一键安装（推荐）

**macOS / Linux / WSL：**
```bash
curl -fsSL https://raw.githubusercontent.com/menscho/agy-tokensaver/main/install.sh | bash
```

**Windows (PowerShell)：**
```powershell
irm https://raw.githubusercontent.com/menscho/agy-tokensaver/main/install.ps1 | iex
```

重启 Antigravity 并在侧边栏打开 **agy-tokensaver**。首次安装默认启用实测表现最佳的 **Max** 模式；后续更新会保留你现有的模式和统计数据。

<details>
<summary><strong>手动压缩包安装、诊断检查、CLI 模式与卸载</strong></summary>

从 [GitHub Releases](https://github.com/menscho/agy-tokensaver/releases/latest) 下载最新版压缩包并解压：

- **Windows：** 双击 `Install-TokenSaver.bat`
- **macOS：** 双击 `Install-TokenSaver.command`
- **Linux 或任意终端：** `python3 install.py`（Windows 上用 `python`）

| 命令 | 说明 |
| :--- | :--- |
| `python3 install.py --remote` | 下载并安装最新版本（含 SHA-256 与 GitHub 构建证明校验）。 |
| `python3 install.py --doctor` | 检查 Python、插件路径、数据目录、Hook 注册、`rg` 与启动耗时。 |
| `python3 install.py --uninstall` | 卸载插件。附加 `--purge-stats` 可同时清除历史统计数据。 |
| `python3 mcp_app/server.py --cli --help` | 无需 MCP，直接从终端或子代理调用 5 个批量工具。 |

</details>

## 为什么选择 agy-tokensaver？

如果你了解过 [`INK-Q/agy-fast`](https://github.com/INK-Q/agy-fast) 或其他用量监控插件，以下是 `agy-tokensaver` 的差异化优势：

- **全链路配额优化，而非单一工具。** 内置纯 Python 移植的 5 个批量 MCP 工具、启动仓库快照和输出折叠（致谢 `agy-fast` MIT 设计），**并额外提供**缓存感知的 **Auto-Handoff 自动切换新对话**、**Gemini 4 分模型缓存保护**、**Max 模式精简输出规则** 和 **大文件/锁文件/重复读守卫**。
- **基于真实会话数据，拒绝拍脑袋。** 在回放 86 个真实 Antigravity 会话（4,688 轮对话）后发现：**输出 Token 占总账单的 30–45%**，而且**在缓存命中时盲目重置对话反而会让成本上升 (+2.8%)**。因此 Auto-Handoff 会综合上下文长度、缓存冷热状态和模型 TTL 做决策。
- **原生侧边栏 HUD + 零 Node 依赖。** 直接在 Antigravity 侧边栏查看节省统计、缓存命中率、历史接力归档并随时切换模式，无需安装 Node.js 或任何第三方包。

## 五大省流机制

| 机制 | 工作方式 | 核心收益 |
| :--- | :--- | :--- |
| **减少对话轮次** | 5 个批量工具将多次调用合并为一次：单次搜索 20 个模式、提取 40 个文件大纲、原子编辑 50 个文件、并行运行 12 个检查。会话启动时注入 <1.5 KB 仓库快照，省去开场 `ls` / `git status` 轮次。 | 所有对话提速降本 |
| **压缩工具输出** | 拦截锁文件、二进制与生成产物读取，阻止重复读取已在上下文中的片段，限制超大文件与日志输出，将冗长的通过测试日志折叠为单行摘要。 | 降低上下文膨胀 |
| **精简模型输出** | Max 模式通过四条简短规则引导 Agent 批量调用、局部编辑而非整文件重写、减少客套废话。真实会话中输出 Token 占账单 30–45%。 | 直接降低高倍率输出成本 |
| **自动新对话接力** | Auto-Handoff 持续跟踪上下文长度与缓存状态。当对话过长或缓存已过期时，自动生成紧凑交接摘要（目标、进度、改动文件、报错、测试命令）并开启新对话，旧对话归档保存。在 Gemini 4 上强制不超过 180k，避免缓存失效率陡升。 | 长对话大幅省流 |
| **Gemini 4 缓存保护** | 针对不同 Gemini 4 模型的缓存特性配置保守参数（Neon 30 分钟冷窗口；Carbon / Argon / Orchestrator 更短且易失），当长对话运行在易掉缓存的模型上时仅向用户提示一次（0 Prompt Token）。`run_checks` 默认 90 秒内返回，防止长时间跑测试导致缓存失效。 | Gemini 4 稳缓存省配额 |

原生的 `run_command` 命令及其输出永远不会被修改。

## 实测结果

除非标注为估算（estimate），所有数据均来自真实运行测量。完整数据与方法见 [docs/perf.md](docs/perf.md)。“成本”指加权配额：未命中输入 ×1、缓存命中输入 ×0.05、输出 ×6。

| 测试项 | 测试内容 | 结果 |
| :--- | :--- | :--- |
| **高难多文件任务** | `gemini-4-hydrogen-xhigh` 上 6 个任务 × 3 次 × 3 模式 | **Max: 18/18 通过，Token −24%，成本 −9.0%。** Default: 17/18，Token −16%，成本 −1.6%。Off: 18/18。 |
| **六轮长会话 A/B** | `gemini-4-hydrogen-high` 上 18 个会话，第 3 轮后接力 | 均为 9/9。Token −32%，峰值上下文 136k → 75k。成本 **+2.8%**（因连续对话一直命中热缓存）。 |
| **真实会话回放（估算）** | 86 个真实会话、4,688 轮对话，经真实 Hook 回放 | 整体成本 −16% 至 −21%；超过 400k 的长对话 −24% 至 −30%；低于 75k 的短对话约 −0.2%。 |
| **第二台机器回放（估算）** | 30 个偏短会话（仅 1 个超过 400k） | 约 −1% 成本。仅开守卫约 −0.7%。 |
| **工具输出基准测试** | `python3 scripts/benchmark.py --demo`：10 个合成场景 | 工具输出 Token −81%（66k → 12k）。属于极端场景，不代表普通会话。 |

<p align="center">
  <img src="docs/assets/benchmark-chart.svg" alt="86 个真实 Antigravity 会话（4,688 轮）回放成本估算图表" width="100%" />
</p>

**对你的实际意义：**

- **长对话收益最大。** Auto-Handoff 在 110k Token 以下影响很小，在 200k 以上省流明显。
- **Max 模式是实测最佳配置**，因此全新安装默认开启。它是唯一能削减输出 Token（占账单 30–45%）的模式。
- **读取守卫是兜底安全网。** 在正常会话中节省 <1%，主要用于防止误读 lockfile 和重复读爆上下文。
- **热缓存时盲目切换新对话可能更贵。** 这正是 Auto-Handoff 必须结合缓存状态而非只看 Token 数的原因。
- **五个批量工具尚未进行线上实时 A/B 评测。** 上表仅测了其输出压缩率；关于轮次节省的理论推演见 [docs/perf.md](docs/perf.md#7-modelled-estimate-for-the-batched-tools-not-measured)。

## 模式说明

可在侧边栏随时切换模式。新安装默认 **Max**，更新不覆盖已有选择。

| 模式 | 自动开新对话 | 说明 |
| :--- | :--- | :--- |
| **Max**（推荐） | 是 | 包含以下全部能力 + 紧凑读取 + `rules/AGENTS.md` 四条精简规则（批量调用、局部编辑、简洁回复、长对话避免图片）。仅在不会破坏热缓存时写入规则，且跨更新保留你的 `rules/AGENTS.local.md`。 |
| **Auto-Handoff + Read Guards** | 是 | Auto-Handoff、全部守卫、启动快照与 5 个批量工具。不向系统提示词注入任何规则。 |
| **Auto-Handoff + Compact Reads** | 是 | 同上，并对未指定行号的大文件读取启用更紧上限（代码 120 行、数据 80 行）；若系统装有 ffmpeg / ImageMagick / `sips` 则压缩 >1568 px 截图。 |
| **Guards Only** | 否 | 保持单对话不切换，仅在后台保存交接归档。 |
| **Guards + Compact Reads** | 否 | Guards Only + 紧凑读取上限。 |
| **Off** | 否 | 所有 Hook 直接放行，不做任何处理。 |

## 五个批量 MCP 工具

随插件自动预加载（`eager: true`），无需消耗额外轮次发现工具；每次响应严格控制在 8.8 KB 以内，避免触发 Antigravity 将大输出落盘为文件导致二次读取。

| 工具 | 用途 | 替代 |
| :--- | :--- | :--- |
| `batch_search` | 单次执行最多 20 个文本、正则、Glob、模糊或只读 `git` 搜索 | 多轮 `grep_search` / `find_by_name` |
| `quick_outline` | 一次提取最多 40 个文件的函数/类/章节大纲（支持 15+ 语言） | 为了找一个函数而通读整个大文件 |
| `read_slices` | 一次读取多个文件的大纲与精确行区间 | 多次零散 `read_file` |
| `apply_edits` | 单次原子编辑最多 50 个文件（失败全量回滚）并可选立即运行验证 | 逐文件编辑后再单独跑测试 |
| `run_checks` | 并行运行最多 12 个构建、Lint 或测试命令，通过日志自动折叠 | 串行执行检查并阅读完整日志 |

## 安全与隐私

- **故障开放（Fail-open）：** Hook 遇到无法解析或过大的输入时自动原样放行（`bash tests/test_failopen.sh`）。
- **绝不改写 Shell 命令。**
- **批量工具内置防护：** `batch_search` 拒绝会修改仓库的 `git` 命令；`apply_edits` 禁止写入 `.git/` 并在任一编辑失败时自动回滚全部文件。
- **无隐蔽联网：** Hook 与工具均不访问外网；Auto-Handoff 仅与本机 localhost 的 Antigravity 通信。所有网络调用清单见 [SECURITY.md](SECURITY.md)。
- **数据完全留在本地：** `~/.gemini/antigravity/plugin_data/token-saver/`。
- **一键关闭：** 在侧边栏选 **Off** 或设置环境变量 `AGY_TS_HOOKS=off`。

## 致谢与文档

五个批量工具、启动快照和输出折叠移植自 [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)（MIT 协议），完整许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

- [性能评测与方法论 (English)](docs/perf.md) · [系统架构](docs/architecture.md) · [研究参考](docs/research.md)
- [实时评测框架](eval/README.md) · [安全说明](SECURITY.md) · [更新日志](CHANGELOG.md)
- [参与贡献](CONTRIBUTING.md) · [社区讨论 (Discussions)](https://github.com/menscho/agy-tokensaver/discussions) · [提交 Gemini 4 缓存实测报告](https://github.com/menscho/agy-tokensaver/issues/new?template=cache_report.md)
