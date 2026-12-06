# Codex Orchestrator

> **主 Agent 低 Token 规划验收 + 本地 Codex CLI 分级提速后台执行** —— 让主模型专注架构设计、红线把控与真实质量审查，把写代码、跑批、写单测和长时间 GPU 实验交给本地 `codex exec` 后台执行，零轮询且实时可见日志。

[English README](./README.md)

![Codex Orchestrator Workflow](./assets/workflow.svg)

---

## 为什么做这个 Skill？

把主力编码 Agent（如 **Antigravity / Gemini**、**Claude Code**、**Cursor**）和本地 **Codex CLI** 搭配使用时，常见两大痛点：

1. **主模型额度烧太快**：自己写大量业务代码、反复修编译/单测，或者轮询日志盯长时间训练任务。
2. **直接派 `codex exec` 太慢**：默认开 `high` 思考、启动后全仓乱扫、动不动自己写上百行哈希快照脚手架。

**Codex Orchestrator** 把整套协作固化成一套极简、可复用的工作流：

### 核心特性

1. **四档动态分级（含不调 Codex 档）**

| 档位 | 执行方式 / 参数 | 适用场景 |
| --- | --- | --- |
| **Direct（不调 Codex）** | 主 Agent 直接执行 | 一行命令能干完的事：`git commit/tag`、跑单个测试/重放、拷几个文件、1–5 行小改 |
| **`low` + 快速模式** | `-c model_reasoning_effort="low" -c service_tier="fast"` | 规则明确的批量跑批、文件归位与清单生成、全套回归 + 客观统计 JSON |
| **`medium` + 快速模式（默认主力）** | `-c model_reasoning_effort="medium" -c service_tier="fast"` | 常规功能开发、报告/模板改造、数据清洗去重脚本、单测编写、局部修复 |
| **`high`（常规速度，严格慎用）** | `-c model_reasoning_effort="high"` | **仅限特别复杂/高风险任务**：跨模块核心架构重构、多卡训练/约束解码核心、深耦合疑难排错 |

2. **默认低啰嗦 + 快速模式 + 断点续跑**：`low/medium` 自动开启 `-c service_tier="fast"` 与 `-c model_verbosity="low"`（一次性跑批可加 `--ephemeral`）；小修小补优先 `codex exec resume --last` 复用上下文。
3. **严格反过度工程**：任务书点名精确目标文件，禁全仓扫描、禁自写全目录哈希快照（改用 `git status --short` + 单文件 `sha256sum`）、限定极简 JSON 字段白名单、付费 API 批处理先冒烟 1–2 条、禁止 `nohup &` 脱离父进程。
4. **客观交付 vs 人工级质量审查分离**：Codex 只交客观计数、异常明细与产物路径（不做自我好评）；真实质量由主 Agent 亲自抽查原文、图表与 `git diff` 拍板。
5. **零 Token 静默等待 + 实时日志**：后台执行并把标准输出重定向到可点击的实时日志文件，任务完成或超时自动唤醒。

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
