# QClaw / SAGENT 4.0 九层系统 · 代码导航

> 用途：把"九层系统"每层对应到**真实文件/类/函数**，避免再被逻辑路径（README KernelGOD v8）误导。
> 整理日期：2026-07-11 ｜ 基于 `sagent/` 与 `evolution/` 真实代码 + `sagent_4.0_all_code_single_file.py`(2026-07-10 只读快照)。

---

## 0. 代码根与关键事实

| 项 | 说明 |
|----|------|
| 真实代码根 | `D:\openclaw\.openclaw\workspace\skills\self-improving-agent\` |
| ├ `sagent/` | 各层实现（100+ py），入口核心是 `execution_bridge.py`、`perception_layer.py`、`verification_loop.py`、`checkpoint.py` 等 |
| ├ `evolution/` | 进化 / 结晶 / PageRank / pipeline 编排（`crystallize.py`、`pipeline_tick.py`、`skill-registry.json`） |
| ├ `scripts/` | 薄封装入口：`sagent_hook.py`(Hook v2)、`router_v2.py`(5-Pass+GNN)、`daily_learning.py`、`gateway_bridge.js` |
| 单文件快照 | `deliverables-2026-07-10/sagent_4.0_all_code_single_file.py`（143 文件拼成，**只读/不可运行**，Runtime 仍是磁盘 `sagent/` 包） |
| 旧说明文档 | `qclaw九层/README.md` = KernelGOD v8（2026-05-24，7/7 测试），路径为**逻辑路径**，已旧于 SAGENT 4.0 |

**上下文瘦身 -64% 的来源（运行时每轮喂 LLM 的上下文）：**
1. `l1_headroom.py` 输入压缩层（短/中/长三档策略，`compress()` 返回 `{compressed, ratio, tokens_saved}`）。
2. 三级缓存 `TTLCache / PersistentCache / CacheLayer`（命中即跳过 LLM/embedding 重算）。
3. `RuleCache + AdaptiveLLMRouter`（规则快路径，记忆：24s→<100ms）。
4. **Zero-LLM 设计**：`SAGENT4` 注释 "GNN handles routing, LLM only reviews" —— 路由全用 GNN(纯 numpy)，LLM 只做双验证（dual-verify）。
5. 逐层注入：`Pipeline(L1-L4)` 把 `TaskPacket` 切成 A-F 段，每层只填自己那段。

---

## 1. 九层 → 真实文件 速查表

| 层 | 职责 | 真实文件 | 核心类/函数 | 单文件行号 |
|----|------|----------|-------------|-----------|
| **S1 Route** | 5-Pass 路由 + GNN + VectorStore 兜底 | `scripts/router_v2.py`、`scripts/sagent_hook.py` | `RouterV2.route` / Hook v2(`_system_mandate.md` 短路) | `RouterV2`@37, `route`@92 |
| **S2 System Ctrl** | 复杂度判定(按长度)、写 mandate、审计 | `sagent/kgod_shell.py`、`sagent/system_controller.py` | `SystemController` / `AtomDecomposer`/`AtomicStep` | `SystemController`@40858, `AtomDecomposer`@41378 |
| **S3 Perception** | 统一感知枚举、规则缓存、自适应 LLM 路由、CDP 注入 | `sagent/perception_layer.py` | `PerceptionLayer`(L1 v4) / `TaskPacket` / `RuleCache` / `AdaptiveLLMRouter` | `PerceptionLayer`@28640, `TaskPacket`@28502, `RuleCache`@27951, `AdaptiveLLMRouter`@27894 |
| **S4 Verify** | 动态验证循环(≤2 retry + 降级)、因果引擎 | `sagent/verification_loop.py` | `VerificationLoop` / `ReflectionChain` / `CausalEngine` | `VerificationLoop`@46256, `ReflectionChain`@46448, `CausalEngine`@46560 |
| **S5 Exec Bridge** | 安全边界、插件执行器注册表、MCP 调用、高危审批 | `sagent/execution_bridge.py` + `sagent/executors/` | `ExecutionBridge` / `match_executor` / `ExecutionSandbox` | `ExecutionBridge`@92, `_dispatch_execute`@542 |
| **S6 三向沉淀** | 共现/因果边/记忆 md / SAgentDB | `scripts/daily_learning.py`、`evolution/pipeline_tick.py` | `CoOccurrenceTracker` / `CausalEdgeTracker` / `CrossTaskKnowledge` | `CoOccurrenceTracker`@4715, `CausalEdgeTracker`@3714, `CrossTaskKnowledge`@7242 |
| **S7 Review** | PageRank(阻尼0.85 增量) + 社区发现 | `evolution/pipeline_tick.py::update_pagerank`、`sagent/pagerank.py`、`sagent/community_detection.py` | `PageRank` / `CommunityDetector` | `PageRank`@27241, `CommunityDetector`@5307 |
| **S8 Snapshot** | 检查点存/取/轮换(≤10)/恢复 | `sagent/checkpoint.py`、`evolution/pipeline_tick.py::save_checkpoint` | `CheckpointManager` | `CheckpointManager`@4437 |
| **S9 Crystallize** | 技能结晶(质量 3 门)→注册→索引 | `evolution/crystallize.py` | `SkillCrystallizer` | `SkillCrystallizer`@7680 |

---

## 2. S5 执行注册表（工程核心，已逐行确认）

**`sagent/executors/registry.py`** —— 插件式分发，取代旧 `TOOL_DISPATCH` 硬编码字典 + `getattr`：
- `@executor(key)` 装饰器：`EXECUTORS[key] = cls()`（导入时登记）。
- `match_key(skill_id, skill_name)`：① 去 `skill-` 前缀精确 → ② 技能名精确 → ③ `_FUZZY_MAP` 模糊。
- `match_executor(...)`：一步解析+取实例；无匹配返回 `None`。

**`_FUZZY_MAP`（13 key）**：`codegraph` `file-search` `file-list` `file-read` `file-manager` `file-write` `web-search` `web-fetch` `system-info` `command-exec` `mcp-call` `weather-advisor` `stock-analysis`。

**`execution_bridge._dispatch_execute`（542）流程**：
1. 从 task 文本正则识意图（write/cmd/mcp），路由漏配也强制注入对应 skill。
2. `match_key` 无匹配 → skip(`no_dispatch_match`)。
3. 命中 `HIGH_RISK_TOOLS` → pending(`requires_user_approval`)。
4. 命中 `PLAN_ONLY_TOOLS` → skipped(`llm_agent_only`)。
5. `match_executor(key).execute(self, task, plan, context)`，结果缓存到 `self._last_exec_results`。

**安全双闸**：
- `_is_path_allowed`（白名单 `ALLOWED_PATHS`，`Path.resolve().relative_to` 校验）。
- `_is_command_safe`（黑名单 `BLACKLIST_CMDS` 子串匹配）。
- `RunCommandExecutor` 不变量：解析前后各查一次黑名单、`subprocess.run(cmd_args, shell=False)`、`shlex.split(cmd, posix=False)`（防 Windows 反斜杠转义）、cwd 锁 `ALLOWED_ROOT`、超时 `EXEC_TIMEOUT`、stdout>5000 截断、审计 `bridge._log_execution`。

**MCP 端点**：
- operator `http://127.0.0.1:9000/api/screenshot`（`_mcp_screenshot`）。
- oculix `http://127.0.0.1:7337/mcp`（`_mcp_ocr` / `_mcp_wechat` / `_mcp_click` / `_mcp_type`）。

**注册实况（2026-07-11 运行时验证，非缺口）**：`executors/` 包导入后实际注册 **14 个 key** → `code-search, codegraph, command-exec, file-list, file-manager, file-read, file-search, file-write, mcp-call, stock-analysis, system-info, weather-advisor, web-fetch, web-search`。其中 `system-info / weather-advisor / stock-analysis` 已在 `web.py` 内用 `@executor` 注册（与单文件快照一致），**不存在缺失**——早前“5 模块=5 执行器”的推断是误把模块文件数当成了执行器 key 数。仅一处反向小不对称：`code-search` 已注册但未列入 `FUZZY_MAP`，只能靠 `match_key` 的精确名匹配命中（不影响路由）。

---

## 3. 顶层编排器（不止一个）

| 编排器 | 行号 | 角色 |
|--------|------|------|
| `SAGENT4` | @24347 | 终端智能体：GNN 路由 + 自动结晶 + LLM 双验证提示。**不做九层全流程**。 |
| `run_nine_layer_pipeline` | @37145 | **真正的 S1→S9 闭环 runner**（在快照中，磁盘应位于 `sagent/` 对应模块）。 |
| `Pipeline` | @41716 | L1→L2→L3→L4 流水线（`TaskPacket` 分段注入）；**L5-L9 仅写在 docstring，未在此类实装**。 |
| `KernelGOD` | @16098 | 大"脑"类（最重）。 |

> 注意：`Pipeline` 类实装的只有 L1-L4，L5-L9 在 `Pipeline` 的 docstring 里是概念层；完整九层由 `run_nine_layer_pipeline` 串联。

**更正（2026-07-11）**：`run_nine_layer_pipeline` 本身只是薄壳——`from kernel_god import KernelGOD` 后调 `kg.process(run_background_pipeline=True)`。真正的 L1→L9 在 `KernelGOD.process()` 内：`step_l1`(感知)→`step_l2`(桥接)→`step_l3`(认知路由)→（可选 `step_l4_parse` 结构化）→`step_l4`(预估评分)→`step_l5`(**真实执行，走 executors 注册表**)→`step_l4` 回填真实评分→`step_l6`(带执行结果反馈)→`step_l7`(复盘/PageRank)→`step_l8`(快照,吃 L5 结果做审计)→`step_l9`(结晶,优先真实评分)→ 后台线程 `_trigger_pipeline_tick`（evolution/PageRank 增量）。外层标准入口是 `full_pipeline()`：持久记忆恢复 → `route_interaction`(S1 路由) → `real_perception_layer`(L2 联网感知) → L1 Headroom 压缩 → 上述九层 → 注入 persistent_memory / real_perception。结晶出的技能写回 `skill-registry.json`，下一轮 S1 路由复用，闭环成立。

---

## 4. 闭环调用链

```
S1 RouterV2.route ──► S2 SystemController(复杂度/原子拆解)
        │                      │
        ▼                      ▼
S3 PerceptionLayer(TaskPacket + RuleCache + AdaptiveLLMRouter)
        │
        ▼
S4 VerificationLoop(动态≤2 retry + CausalEngine + ReflectionChain)
        │
        ▼
S5 ExecutionBridge._dispatch_execute ── match_executor ──► executors/* (含 operator:9000 / oculix:7337)
        │                                                        │
        ▼                                                        ▼
S6 三向沉淀(CoOccurrence/CausalEdge/SAgentDB) ◄──────────── 执行结果
        │
        ▼
S7 PageRank + CommunityDetector (update_pagerank)
        │
        ▼
S8 CheckpointManager.save/rotate/recover
        │
        ▼
S9 SkillCrystallizer(质量3门) ──► skill-registry.json ──► VectorStore 索引 ──► learned-patterns.md
        │
        └────────────────► loop back to S1
```

---

## 5. 下一步建议
- 想看"真·九层全流程"，直接读 `run_nine_layer_pipeline`（单文件 @37145）确认磁盘模块路径。
- 想补 S5 缺口：把快照里的 `WeatherExecutor/StockAnalysisExecutor/SystemInfoExecutor` 迁回 `executors/`。
- 想验证 -64%：在 `process_message`/`AutoTuner` 里看 `l1_headroom.compress` 调用点与缓存命中统计。
