# 归档说明（ARCHIVE）

- **状态**：已归档，不再维护（GitHub 仓库已设为只读 Archived）
- **归档日期**：2026-12-31
- **归档标签**：`archive-2026-12-31`（指向 `main` 上的最终提交）
- **归档时主干**：`main` = `develop` 合并后的提交，工作区干净
- **课程**：2025 秋 · 应用统计与数据分析 · 大作业（ASDA project）

## 项目是什么

“Python 编排 + R 计算”的数据分析智能体：GPT-4o 通过 stdio JSON-RPC 调用 R 侧 MCP 工具（`mcptools` + `ellmer`），
按 `test/prompt.md` 的模块化 SOP 对 NASA 陨石数据（`test/Meteorite_Landings.csv`）做清洗、检验、建模、可视化。

```
main.py (Gradio / CLI)
  └─ agent/data_analysis_agent.py     对话循环、tool_calls 分发、talk_to_user 挂起/恢复
       └─ mcp_client/client.py        JSON-RPC over stdio，拉起 Rscript 子进程
            └─ mcp_server/r_mcp_server.R    注册 18 个 R 工具
                 └─ mcp_server/r_tools/     工具实现（data_prep / hypothesis_testing / modeling / visualization）
```

## 为什么归档

单独“Agent 自由调用工具”的方案收益有限：LLM 在多轮里不稳定地选择工具、传参、解读结果，而缺少确定性的校验与反馈。
下一步方向是把它拆成 **skill / tool**：把分析动作做成可执行、可验收、带工程化 feedback 的部件，而不是让模型自由编排。

## 可复用资产（做 skill / tool 时优先取用）

| 资产 | 位置 | 说明 |
|---|---|---|
| R 工具函数层 | `mcp_server/r_tools/**/*.R`（18 个 `tool_*` 函数） | 无状态，入参 JSON 风格、返回 list/JSON；可脱离 MCP 直接用 `Rscript` 调用，是转型的核心 |
| 分类映射配置 | `mcp_server/class_mapping.json` + `cleaning_tools.R` 的 `apply_scientific_classification()` | `recclass → scientific_type` 规则外置为 JSON 的示例 |
| 分析 SOP 样例 | `test/prompt.md` | 6 个模块（0–5）的分析路线与统计选型约束，可作为 skill 的流程蓝本 |
| 回归测试入口 | `test/run_test_cli.py` | 按模块顺序喂 prompt 的无头跑法 |
| 样例产物 | `report/report.tex`、`report/report.pdf` | 端到端分析报告（被 `.gitignore` 忽略，仅存本地） |
| 数据 | `test/Meteorite_Landings.csv` | 公开数据集，约 4 MB |

**不建议沿用**：`agent/` 的对话循环与挂起/恢复、`mcp_client/` 的 stdio 封装、`ui/gradio_ui.py` 的会话管理。

## 已知问题（复用前需注意）

1. 本地 Python 环境 `import gradio` 失败：缺 `filelock`，默认 Web 模式起不来；CLI 模式不受影响。
2. `readme.md` 的 R 依赖清单不全；实际需要：`mcptools, ellmer, readr, dplyr, tidyr, ggplot2, broom, jsonlite, moments, janitor, rlang, glmnet, maps, sf`。
3. `mcp_client/client.py`：`timeout` 参数未生效（`readline` 阻塞无超时）；`stderr=PIPE` 无人读取，有死锁风险。
4. `align_formula_vars` 在 `modeling/regression_tools.R` 与 `utils.R` 各定义一次；`source()` 时 `utils.R` 后加载覆盖严格版，公式变量写错不再报错。
5. `agent/data_analysis_agent.py`：`json.loads(arguments)` 等异常会把带 `tool_calls` 的 assistant 消息留在历史里而无 tool 回复，下一轮 API 报 400；同一条消息多个 tool_calls 且首个为 `talk_to_user` 时其余调用无应答。
6. `out_dir` 被强制回工作目录根，`r_glm` 固定输出 `model_summary.txt` 等文件名，多次建模相互覆盖。
7. `ui/gradio_ui.py`：`preview_file` 未过滤 `..`；`reset_session` 清空整个工作目录。
8. `test/prompt.md` 写“四个模块”，实际为模块 0–5 共六个。
9. `mcp_client/__init.py` 拼写错误；模型名 `gpt-4o` 硬编码在 `main.py`；`filter_expr` 经 `rlang::parse_expr` 直接执行。

## 归档时验证记录

- R MCP 服务可启动：`initialize` 握手成功，`tools/list` 返回 20 个工具（18 个自研 + 2 个被客户端过滤的 `*_r_sessions`）。
- R 包全部已安装（含 `sf`、`glmnet`、`moments`、`janitor`）。
- Python：`openai`、`pandas`、`dotenv` 可用；`gradio` 因缺 `filelock` 不可导入。
- 未做带 API Key 的端到端 LLM 调用验证。
- `.env` 从未进入 git 历史，归档 zip 也不包含 `.env`。
