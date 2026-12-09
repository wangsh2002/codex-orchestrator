# Codex Orchestrator

> **主 Agent 低 Token 规划验收 + 本地 Codex CLI 极简省 Token 后台干活** —— 让主模型专注架构设计、红线把控与真实质量审查，把写代码、跑批脚本、单测和长时间 GPU 实验交给标准档本地 `codex exec`，在保证干活质量的前提下把双端 token 消耗压到最低。

[English README](./README.md)

![Codex Orchestrator Workflow](./assets/workflow.svg)

---

## 为什么做这个 Skill？

把主力编码 Agent（如 **Antigravity / Gemini**、**Claude Code**、**Cursor**）和本地 **Codex CLI** 搭配使用时，常见两大隐形额度杀手：

1. **主模型额度烧太快**：在几十万上下文里越界自写几十上百行脚本/重构，或反复轮询日志盯长时间训练任务。
2. **Codex 额度掉太快**：开了 `service_tier="fast"`（2× 额度消耗）、简单任务默认开 `high` 思考、后台跑批时每分钟多轮轮询 `progress`/`tail` 狂烧上下文、或把冗长日志与全仓扫描结果全打进 stdout。

**Codex Orchestrator** 把整套协作固化成极简、可复用的极省 Token 工作流：

### 核心特性

1. **五模式成本分级（默认一律标准档，彻底禁用 `fast`）**

| 模式 / 档位 | 执行方式 / 参数 | 适用场景 |
| --- | --- | --- |
| **Direct（不调 Codex）** | 主 Agent 直接执行 | 1–3 条命令、`≤20` 行现场小热修/配置微调、直接跑已有脚本、`git` 操作。**严禁**主 Agent 自建新脚本或做 `>20` 行代码改写。 |
| **Write-Then-Run（长跑最省）** | 标准档 Codex（`low`/`medium`）写代码 + 跑 1–2 条冒烟 → **立即退出** → 主 Agent 直接跑全量脚本 | 所有多分钟/多小时 GPU 训练推理与大批量 API 跑批（**全量长跑期间 0 Codex token**）。 |
| **`low`（标准档，脚本/跑批默认）** | `-c model_reasoning_effort="low" -c model_verbosity="low"` | 规则明确的脚本、适配层、数据预处理、测试套件运行与客观统计汇总。 |
| **`medium`（标准档，编码默认）** | `-c model_reasoning_effort="medium" -c model_verbosity="low"` | 常规功能开发、单测编写、局部排错、基线接入、非平凡重构。 |
| **`high`（标准档，严格慎用）** | `-c model_reasoning_effort="high" -c model_verbosity="low"` | **仅限高风险复杂任务**：跨模块核心架构重构、多卡训练/约束解码核心、深耦合疑难排错。 |

2. **彻底封死 Codex 内部轮询死循环**：严禁 Codex 后台拉起子任务后反复多轮查进度；长跑优先 **Write-Then-Run**（长跑 0 Codex 消耗），若须由 Codex 执行则必须在单条命令内前台 `wait` 阻塞到底。
3. **主 Agent 硬性代码上限（`≤20` 行）**：防止主模型为了“省一次派单”反而越界自写几百行代码，所有新脚本与 `>20` 行改造一律交给标准档 Codex。
4. **压低上下文与总轮次**：默认 `-c model_verbosity="low"` + `--ephemeral`；任务书 ≤40 行并点名精确路径，禁全仓扫描与未要求的哈希快照脚本；冗长日志全部重定向到 `.log`，合并 `&&` 命令；长会话不再盲目 `resume` 复传巨量上下文。
5. **客观交付 vs 真实质量审查分离**：Codex 只交精简客观事实（`summary.md` ≤30 行、最终回复 ≤10 行）；主 Agent 亲自抽检原文、图表与 `git diff` 拍板。

---

## 一键安装

### 方式一：开源 Agent Skills CLI（`skills.sh`，通用支持 Antigravity / Claude Code / Cursor 等）

```bash
npx skills add wangsh2002/codex-orchestrator
```

### 方式二：Google Antigravity 原生插件（`agy`）

```bash
agy plugin install https://github.com/wangsh2002/codex-orchestrator.git
```

## 开源协议

[MIT](./LICENSE)
