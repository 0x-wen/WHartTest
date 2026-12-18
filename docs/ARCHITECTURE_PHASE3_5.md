# WHartTest 项目交接级代码分析（阶段 3 ~ 阶段 5）

> **衔接说明**：本文档承接 [wharttest_handover_phase1_2.md](./ARCHITECTURE_PHASE1_2.md)，聚焦系统核心能力（需求评审、AI Agent Loop、接口自动化与同步、UI 自动化与定时自愈），已忽略 `ms_mcp_api`、`docx-editor`、`weixin_integration` 等外围兼容组件。所有结论均附真实代码路径与行号。

---

## 阶段 3｜调用关系与链路（核心 4 条主线全追踪）

### 3.1 模块间调用机制分类总览

| 通信机制 | 典型链路 | 关键载体 / 中间件 |
| :--- | :--- | :--- |
| **同步 Python 调用** | `ViewSet → Service → Runner/LLM`、`projects` 聚合统计、跨 App 模型外键查询 | Django ORM、DRF、ThreadPoolExecutor |
| **HTTP / SSE 内部回环调用** | `task_center.tasks` 调 `ui_automation/trigger-batch/`；`heal_tasks` / `testcases.tasks` 调 `orchestrator/agent-loop/` | `requests` / `httpx` + `BASE_URL` + 带 `session_version` 的 JWT |
| **跨容器 HTTP RPC** | `orchestrator_integration/builtin_tools/skill_tools.py` → `skill-runner:8923/execute`；`mcp_tools` → `playwright-mcp` / `wharttest-mcp` | `urllib` / `FastMCP` + `Bearer Token` |
| **WebSocket + Channels 事件总线** | `WHartTest_Actuator` ↔ `UiAutomationConsumer` ↔ 前端；`stream_bridge` → `RedisChannelLayer` → `HealChatConsumer` ↔ 前端 | Django Channels + `channels_redis` |
| **Celery 异步任务队列** | 需求评审、接口批量执行、接口同步、测试套件、定时任务、失败自愈 | Redis Broker（`celery` 与 `task_center` 双队列） |
| **Celery Beat 定时调度** | 周期/定时测试任务、每小时执行记录超时巡检看门狗 | `django_celery_beat.DatabaseScheduler` |
| **Django Signals 隐式触发** | `User` 保存同步管理员权限；`ApiInterface` 修改自动触发 `api_sync` | `pre_save` / `post_save` |

---

### 3.2 四条核心业务端到端调用链（代码级追踪）

#### 链路 A：需求文档上传 → 模块拆分 → 6 维 AI 评审

##### 业务视角导读与组件分工
```mermaid
flowchart TD
    U["浏览器上传 Word/PDF/MD"] --> V1["RequirementDocumentViewSet<br/>存文件 + 同步抽纯文本/图片"]
    V1 --> S1["status = uploaded"]
    U -->|"点击「模块拆分」"| MS["DocumentProcessor + ModuleSplitter<br/>按标题/字数/LLM 切成章节模块"]
    MS --> DBM[("requirements_requirementmodule")]
    DBM --> S2["status = user_reviewing → 确认后 ready_for_review"]
    U -->|"点击「启动评审」(<100ms 返回)"| V2["校验状态/配额, 置 status = reviewing"]
    V2 -->|"派发异步任务"| RQ[("Redis (Celery Broker)")]
    RQ --> CW["Celery Worker 后台消费"]
    CW --> ENG["RequirementReviewEngine<br/>3 线程并发执行 6 项专项分析"]
    ENG -->|"读取当前用户的 6 份提示词"| PDB[("prompts_userprompt")]
    ENG -->|"提示词 + 文档正文(+图片)"| LLM["外部大模型 API"]
    LLM -->|"返回 JSON 评分与问题清单"| ENG
    ENG -->|"每完成 1 维回调更新进度"| DBR[("requirements_reviewreport<br/>requirements_reviewissue")]
    U -.->|"前端轮询进度与报告"| DBR
```

| 组件 | 核心职责 | 设计意图 |
| :--- | :--- | :--- |
| **`DocumentProcessor`** | 抽离 PDF/Word/MD 为纯文本与图片记录 | 一次解析存库，后续拆分与 6 维评审无需反复读磁盘 |
| **`ModuleSplitter`** | 按标题级别/字数/LLM 拆分出 `RequirementModule` | 停在 `user_reviewing` 人工缓冲确认，避免拆歪后白烧 Token |
| **Redis + Celery Worker** | 异步执行耗时的 6 维并发 LLM 评审 | 防止 30s~2min 的大模型调用把 HTTP 请求拖超时（504） |
| **`RequirementReviewEngine`** | `ThreadPoolExecutor(3)` 并发 6 维检查与算分 | 某维度失败不伪造兜底分，只对有效分取均值并如实暴露异常 |

##### 代码级调用追踪
1. **入口与拆分**：前端提交 `POST /api/requirements/documents/{id}/split-modules/` → `RequirementDocumentViewSet.split_modules()`（[requirements/views.py:390-450](../WHartTest_Django/requirements/views.py#L390-L450)）。
   * 校验文档状态必须为 `uploaded` 或 `processing`（`L404`），保存 `last_split_level`（`L419-420`）。
   * 同步调用 `RequirementModuleService(user=request.user).process_document_and_split(document, split_options)`（`L424-425`），产出 `RequirementModule` 章节树并变更文档状态。
2. **启动评审与派发**：用户确认模块后（`confirm_modules` `L637` 将状态置为 `ready_for_review`），前端调用 `POST /api/requirements/documents/{id}/start-review/` → `RequirementDocumentViewSet.start_review()`（[requirements/views.py:717-834](../WHartTest_Django/requirements/views.py#L717-L834)）。
   * 权限与状态校验：`CanStartReview`（`L715,761`），检查 `ready_for_review` / `failed`（`L754`）。
   * 解析 LLM 配置：`resolve_llm_config(user=request.user, module_key="requirement_review")`（`L778-781`）。
   * 立即将文档置为 `reviewing` 并清除旧 `error_message`（`L790-792`）。
   * 投递 Celery 异步任务：`execute_requirement_review.delay(...)`（`L801-808`）；若 broker 异常则在 `L809-822` 立即回滚状态为 `failed`。
3. **Celery Worker 并发执行**：`execute_requirement_review()`（[requirements/tasks.py:12-108](../WHartTest_Django/requirements/tasks.py#L12-L108)）实例化 `RequirementReviewService`（`L54-58`），调用 `start_comprehensive_review()`（[requirements/services.py:3140-3284](../WHartTest_Django/requirements/services.py#L3140-L3284)）。
   * 通过 `ThreadPoolExecutor(max_workers=3)` 并发提交 6 项分析函数：`analyze_completeness`、`analyze_consistency`、`analyze_testability`、`analyze_feasibility`、`analyze_clarity`、`analyze_logic`（`L3176-3200`）。
   * 每项分析通过 `self._get_user_prompt("<dim>_analysis")` 读取当前用户的 `UserPrompt`（如 `services.py:2727`），格式化文档内容后调用 LLM 并解析 JSON 结果；若未配置提示词则返回 `_failed_analysis_result()`（`L2730`）。
4. **报告聚合与异常收口**：`RequirementReviewService._generate_comprehensive_report_v2()`（[services.py:3286+](../WHartTest_Django/requirements/services.py#L3286)）只对成功维度求平均分，不伪造兜底分数（`L3299-3320`），写入 `ReviewReport`、`ReviewIssue`、`ModuleReviewResult`，并将文档状态置为 `review_completed`（失败则由 `tasks.py:88-98` 兜底标记 `failed`）。

---

#### 链路 B：AI 对话 Agent Loop（Blackboard）→ MCP / 知识库 / Skill 沙箱执行
1. **流式入口**：前端发起 `POST /api/orchestrator/agent-loop/` → `AgentLoopStreamAPIView` 异步生成器 `_create_stream_generator()`（[agent_loop_view.py:897-1235](../WHartTest_Django/orchestrator_integration/agent_loop_view.py#L897-L1235)）。
2. **上下文与工具装配（每轮动态装配）**：
   * 附件校验：`validate_file_ids()` + `build_llm_attachment_context()` + `sync_file_references()`（`L924-927`）。
   * 初始化激活的 `LLMConfig`：`create_llm_instance(active_config)`（`L934,956`）及动态上下文窗口 `resolve_runtime_context_limit()`（`L959`）。
   * **挂载 3 类工具**：
     1. 远程 MCP 工具：`RemoteMCPConfig.objects.filter(is_active=True)` → `mcp_session_manager.get_tools_for_config()`（`L966-989`）。
     2. 知识库 RAG 工具：若开启 `use_knowledge_base` → `create_knowledge_tool()`（`L1011-1019`），内部调 `Qdrant` Dense + 本地 BM25 混合检索。
     3. 内置工具集：`get_builtin_tools(...)`（`L1034-1045`），包含持久化 Playwright 控制、画图工具、以及 Skill 执行工具。
   * **提示词与模式增强**：`get_effective_system_prompt_async()`（`L1075`），并按 `generation_mode` 追加 UI 生成/接口试跑/自愈指令（`L1080-1105`），若为账密登录场景则在发给 LLM 的消息末尾注入脱敏凭据标记（`L1114-1126,1138`）。
3. **Agent Loop 执行与中间件拦截**：
   * 打开 LangGraph 持久化检查点：`async with get_async_checkpointer() as checkpointer`（`L1163`，见 [checkpointer.py:45-64](../WHartTest_Django/wharttest_django/checkpointer.py#L45-L64)）。
   * 装配中间件链：`get_middleware_from_config()`（含摘要压缩中间件与 HITL 审批拦截）+ 业务 Guard 中间件（`GenerationUiCaseGuardMiddleware` / `GenerationInterfaceCaseGuardMiddleware` / `SelfHealGuardMiddleware`，`L1165-1179`）。
   * `create_agent(llm, tools, system_prompt, checkpointer, middleware)`（`L1181-1187`），发送前先执行 `_sanitize_history_before_model_call()`（`L1200`）修复孤立的 `tool_call` 配对错误。
   * 迭代消费 `async for stream_mode, chunk in agent.astream(...)`（`L1216`）：每步检查 `should_stop(session_id)`（`L1220`）；若触发 HITL 则解析 `__interrupt__` 并向前端推送 `interrupt` SSE 事件等待 `/api/orchestrator/agent-loop/resume/` 恢复（`L1237-1280`）。
4. **Skill 命令安全隔离执行**：当 Agent 调用 `execute_skill_script` 时（[skill_tools.py:1246-1265](../WHartTest_Django/orchestrator_integration/builtin_tools/skill_tools.py#L1246-L1265)）：
   * `runner_exec_mode()` 默认返回 `'runner'`（`skill_runner_client.py:42-50`），调用 `submit_job()` 向独立沙箱容器 `POST http://skill-runner:8923/execute`（带 `Authorization: Bearer <SKILL_RUNNER_TOKEN>`）。
   * `skill_runner/server.py` 通过 `_JobGate` 限制并发并在只读根 + `/tmp` tmpfs 下执行白名单命令，返回 `stdout/stderr/artifacts`；若 `skill-runner` 不可达直接失败（fail-closed，不静默回退）。

---

#### 链路 C：OpenAPI 导入拆分 → 接口用例生成/执行（HttpRunner）→ 变更自动同步
1. **文档导入与模块拆分**：前端调用 `POST /api/projects/{id}/api-interfaces/import-openapi/` → `ApiInterfaceViewSet.import_openapi()`（[api_interfaces/views.py:122-171](../WHartTest_Django/api_interfaces/views.py#L122-L171)）。
   * 支持文件上传、Swagger URL 抓取（`fetch_api_document` `L136`）或正文文本（Swagger/OpenAPI/Postman/cURL/Markdown/HAR/Apifox/YApi）。
   * 调用 `parse_api_document()`（[exchange.py:61](../WHartTest_Django/api_interfaces/exchange.py#L61)）统一归一化为 OpenAPI 3.x 结构，再由 `import_openapi_interfaces()`（`openapi.py:81`）按目录/Tag 自动创建 `ApiModule` 树和 `ApiInterface` 记录。
2. **场景用例组装与执行**：
   * `TestCaseService.create_testcase()`（[api_testcases/services.py:20-56](../WHartTest_Django/api_testcases/services.py#L20-L56)）将选定 `ApiInterface` 的快照复制写入 `ApiTestCaseStep.interface_data` 并保留外键 `origin_interface`。
   * 执行入口：`ApiTestCaseViewSet.run()`（[api_testcases/views.py:321](../WHartTest_Django/api_testcases/views.py#L321)）或异步 Celery 任务 `run_api_testcase.delay()`（[api_testcases/tasks.py:9-26](../WHartTest_Django/api_testcases/tasks.py#L9-L26)）。
   * 核心执行链：`TestExecutionService.run_testcase()`（[api_testcases/services.py:182-230](../WHartTest_Django/api_testcases/services.py#L182-L230)）合并环境与用例变量 → 实例化 `TestCaseRunner(testcase)`（[api_testcases/runner.py](../WHartTest_Django/api_testcases/runner.py)）→ 加载项目启用状态的 `ApiCustomFunction`（动态 `compile`+`exec`，`L27-79`）→ 构造 `httprunner` 的 `Config/Step/RunRequest/RunSqlRequest` 执行 → 生成 `ApiTestReport` 与 `ApiTestReportDetail` 落库。
3. **接口变更自动同步（Signal 驱动）**：
   * 当任意 `ApiInterface` 被修改并保存时，触发 `post_save` 信号 `handle_interface_update()`（[api_sync/signals.py:10-63](../WHartTest_Django/api_sync/signals.py#L10-L63)）。
   * 查询所有 `sync_enabled=True, sync_mode='auto'` 的 `ApiSyncConfig`，对比 `fields_to_watch` 字段与对应 `ApiTestCaseStep.interface_data` 是否有差异（`L45-48`）。
   * 有差异时投递 `sync_interface_data.delay(config.id)`（`L51`），在 `transaction.atomic()` 中更新 `step.interface_data` 并写入 `ApiSyncHistory` 审计表（[api_sync/tasks.py:45-117](../WHartTest_Django/api_sync/tasks.py#L45-L117)）。

---

#### 链路 D：定时任务下发 UI 执行 → `Actuator` 跑 Playwright → 失败 AI 自愈闭环
1. **定时调度与任务派发**：Celery Beat 触发 `task_center` 队列中的 `execute_scheduled_task(task_id)`（[task_center/tasks.py:16-105](../WHartTest_Django/task_center/tasks.py#L16-L105)）。
   * 创建 `TaskExecution(status=RUNNING)`（`L32-37`）。
   * 若为 `UI_AUTOMATION`，使用创建者账号签发带 `session_version` 的 JWT（`L65-70`），调用内部接口 `POST {BASE_URL}/api/ui-automation/trigger-batch/`（`L71-84`），拿到 `batch_id` 后立即回填 `execution.batch_record_id`（`L103-104`）。
2. **执行器调度与 WebSocket 下发**：`trigger_batch_execution()`（[ui_automation/views.py:1367-1490](../WHartTest_Django/ui_automation/views.py#L1367-L1490)）：
   * 调用 `actuator_registry.resolve_and_select()` 挑选在线执行器并 `reserve_slots()` 占用并发槽位（`L1404-1430`）。
   * 创建 `UiBatchExecutionRecord(status=1, trigger_type='scheduled')` 并回填 `TaskExecution.batch_record`（`L1444-1465`）。
   * 通过 `UiAutomationConsumer`（[ui_automation/consumers.py](../WHartTest_Django/ui_automation/consumers.py)）经 `/ws/ui/actuator/` 下发批量执行任务给 `WHartTest_Actuator`。
3. **客户端 Playwright 执行与回传**：`WHartTest_Actuator` 中的 `TaskConsumer`（[WHartTest_Actuator/consumer.py:32-95](../WHartTest_Actuator/consumer.py#L32-L95)）驱动 `PlaywrightExecutor` 执行页面步骤；结束后通过 HTTP（`X-API-Key` 或 JWT）上传截图与 `trace.zip` 到 `/api/ui-automation/{screenshots,traces}/upload/`（[ui_automation/views.py:1266,1297](../WHartTest_Django/ui_automation/views.py#L1266)），并通过 WS 回传步骤与用例结果。
4. **结果聚合、回写与触发自愈**：`UiAutomationConsumer.save_execution_result()`（[ui_automation/consumers.py:1983-2128](../WHartTest_Django/ui_automation/consumers.py#L1983-L2128)）：
   * 释放槽位 `_release_actuator_slots()`（`L2025`），创建 `UiExecutionRecord` 并更新 `UiTestCase.status`（`L2030-2055`）。
   * 刷新 `batch.update_statistics()`（`L2061`）→ 调用 `_sync_task_execution_result(batch)` 将最终成败回写至 `TaskExecution`（`L2070-2107`）。
   * 调用 `_maybe_dispatch_heal_task(batch)`（`L2109-2128`）：若为 `scheduled` 且批次存在失败且开启 `auto_heal_enabled`，投递 `heal_failed_cases.delay(batch.id)`。
5. **AI 自愈闭环与实时直播**：`heal_failed_cases()`（[task_center/heal_tasks.py:286-430](../WHartTest_Django/task_center/heal_tasks.py#L286-L430)）：
   * 按上限收集失败用例，复用**同一个 `session_id`** 串行调用 `POST /api/orchestrator/agent-loop/`（`_call_agent_loop_stream()` `L188,341`），AI 调用内置 UI/Skill/MCP 工具定位原因、修复定位器或数据并复测。
   * 执行过程中经 `stream_bridge.publish_stream_event()`（[stream_bridge.py:67-81](../WHartTest_Django/orchestrator_integration/stream_bridge.py#L67-L81)）将事件推入 Redis 通道层 `heal_chat.{session_id}`，前端通过 `ws/heal/chat/`（`HealChatConsumer`）实现打字机实时观看。
   * 若复测回执表明全部失败用例均已通过（`_all_failed_cases_passed(batch)`），调用 `_flip_execution_record_to_success()` 将任务中心执行记录状态翻转为 `success`（`L403-419`）。
   * **兜底机制**：若执行器中途失联导致记录永久停留在 `running`，Celery Beat 每小时触发 `watchdog_stale_executions()`（[task_center/watchdog.py:24-64](../WHartTest_Django/task_center/watchdog.py#L24-L64)）按 4 小时超时阈值强制收尾。

---

### 3.3 跨模块核心调用点汇总表

| 调用方 | 被调方 | 接口 / 方法 / 信号 | 位置（文件:行号） | 调用类型 & 是否异步 |
| :--- | :--- | :--- | :--- | :--- |
| `requirements.views` | `requirements.tasks` | `execute_requirement_review.delay()` | `requirements/views.py:801` | Celery MQ（异步） |
| `requirements.services` | `prompts.models` | `_get_user_prompt()` 读取 `UserPrompt` | `requirements/services.py:2727` | 同步 ORM 查询 |
| `requirements.llm_runtime` | `langgraph_integration` | `create_llm_instance()` | `requirements/llm_runtime.py:57` | 同步函数调用 |
| `accounts.serializers` | `prompts.services` | `initialize_user_prompts()` | `accounts/serializers.py:17` | 同步函数调用 |
| `orchestrator_integration` | `mcp_tools` | `mcp_session_manager.get_tools_for_config()` | `orchestrator_integration/agent_loop_view.py:983` | 异步 MCP 客户端 |
| `orchestrator_integration` | `knowledge` | `create_knowledge_tool()` | `orchestrator_integration/agent_loop_view.py:1016` | 同步构建 / 异步调用 |
| `orchestrator_integration` | `skill_runner` | `submit_job()` → `POST /execute` | `orchestrator_integration/builtin_tools/skill_tools.py:1250` | HTTP 跨容器调用（同步等待） |
| `api_interfaces.views` | `api_interfaces.exchange` | `parse_api_document()` / `import_openapi_interfaces()` | `api_interfaces/views.py:149-155` | 同步函数调用 |
| `api_testcases.services` | `api_testcases.runner` | `TestCaseRunner(testcase).run_testcase()` | `api_testcases/services.py:197-198` | 同步函数（可由 Celery 异步壳调用） |
| `api_testcases.runner` | `httprunner` | `HttpRunner` / `RunRequest` / `RunSqlRequest` | `api_testcases/runner.py:6` | 同步函数调用 |
| `api_sync.signals` | `api_sync.tasks` | `post_save(ApiInterface)` → `sync_interface_data.delay()` | `api_sync/signals.py:9,51` | Signal + Celery MQ（异步） |
| `task_center.tasks` | `ui_automation.views` | `POST /api/ui-automation/trigger-batch/` | `task_center/tasks.py:71-84` | 内部 HTTP API（同步触发） |
| `task_center.tasks` | `testcases.tasks` | `execute_test_suite.delay()` | `task_center/tasks.py:113` | Celery MQ（异步） |
| `ui_automation.consumers` | `WHartTest_Actuator` | WS 下发执行任务 & 接收结果 | `ui_automation/consumers.py:1983` | WebSocket（异步长连接） |
| `ui_automation.consumers` | `task_center.heal_tasks` | `heal_failed_cases.delay(batch.id)` | `ui_automation/consumers.py:2122-2124` | Celery MQ（事件驱动异步） |
| `task_center.heal_tasks` | `orchestrator_integration` | `POST /api/orchestrator/agent-loop/`（SSE） | `task_center/heal_tasks.py:188,341` | 内部 HTTP SSE 流（异步） |
| `task_center.heal_tasks` | `orchestrator_integration` | `stream_bridge.publish_stream_event()` | `task_center/heal_tasks.py:183` | Redis Channel Layer（异步广播） |
| `testcases.tasks` | `orchestrator_integration` | `POST /api/orchestrator/agent-loop/` + `publish_stream_event_async` | `testcases/tasks.py:575,600` | 内部 HTTP SSE + WS 广播 |

---

### 3.4 关键数据流转、核心模型与缓存 Key 清单

1. **关系型数据库核心表（PostgreSQL `wharttest_dev`）**：
   * 权限租户：`auth_user`、`accounts_userloginstate`（`session_version` 单设备控制）、`projects_project`、`projects_projectmember`
   * 需求与知识库：`RequirementDocument`（UUID 主键，状态机流转）→ `RequirementModule` → `ReviewReport` / `ReviewIssue`；`KnowledgeBase` → `Document` → `DocumentChunk`
   * AI 与编排：`LLMConfig`、`UserPrompt`、`ChatSession`（Token 累计统计）、`AgentTask` / `AgentStep`、`RemoteMCPConfig`、`Skill`
   * 接口自动化：`ApiModule` → `ApiInterface` → `ApiTestCase` / `ApiTestCaseStep`（冗余快照 `interface_data` + `origin_interface` FK）↔ `ApiSyncConfig` / `ApiSyncHistory` → `ApiTestReport`
   * UI 与调度：`UiModule` → `UiPage` → `UiElement` → `UiPageSteps` → `UiTestCase` → `UiBatchExecutionRecord` / `UiExecutionRecord` ← `ScheduledTask` → `TaskExecution`
2. **LangGraph 对话检查点存储**（[checkpointer.py:24-64](../WHartTest_Django/wharttest_django/checkpointer.py#L24-L64)）：
   * `DATABASE_TYPE=postgres` 时复用 PostgreSQL（`AsyncPostgresSaver` 表）存每个 `thread_id`（`{user_id}_{project_id}_{session_id}`）的多轮状态与 HITL 中断现场；`sqlite` 模式存 `chat_history.sqlite`。
3. **Qdrant 向量库**（[knowledge/services.py](../WHartTest_Django/knowledge/services.py)）：
   * 每个知识库对应 Qdrant Collection，同时写入 Named Dense Vector + Named Sparse Vector（`bm25`）。
4. **Redis 缓存、锁与消息 Key 清单**：
   * Celery 队列：`celery`（默认任务）、`task_center`（定时任务、自愈、看门狗，`settings.py:709-713`）。
   * Channels 通道组：`heal_chat.{session_id}`（`stream_bridge.py:21,76`）。
   * 活跃任务会话标记：`task_session_active:{session_id}`（`String` JSON，TTL `7200s`，`stream_bridge.py:43`）。
   * 执行器并发槽位租约：`ui_auto:slot_leases`（`Hash`: `lease_id -> {actuator_id, count, expires_at, meta}`，默认 TTL `45min`，`actuator_registry.py:17-65`）。
5. **进程内内存态存储（重要风险点）**：
   * `StopSignalManager._signals`：`session_id -> timestamp`（`stop_signal.py:29`，TTL `300s`）。
   * `SocketUserManager._web_users` / `_actuator_users` / `_case_actuators`（`ui_automation/consumers.py:45-53`）。

---

## 阶段 4｜架构图与流程图（基于真实代码绘制）

### 4.1 系统整体架构图（C4 容器视角）

```mermaid
flowchart TB
    User["测试/研发用户浏览器"] -->|HTTP / SSE / WS| Nginx["WHartTest_Vue (Nginx :8913)"]
    ActClient["WHartTest_Actuator (独立客户端 / Playwright)"] <-->|WS /ws/ui/actuator/ + HTTP Upload| Backend

    subgraph BackendContainer["wharttest-backend 容器 (supervisord)"]
        direction TB
        Uvicorn["Uvicorn ASGI (:8912 -> 8000)<br/>Django REST + Channels WS"]
        CeleryW["Celery Worker (-Q celery,task_center)"]
        CeleryB["Celery Beat (DatabaseScheduler)"]
    end

    Nginx -->|/api/ /media/ /ws/| Uvicorn

    subgraph IsolatedContainers["独立执行与扩展容器"]
        SkillRunner["wharttest-skill-runner (:8923)<br/>只读根 + tmpfs + 无平台机密"]
        MCPBox["wharttest-mcp (8914) & playwright-mcp (8916)<br/>(--profile mcp 可选)"]
    end

    subgraph DataStores["数据与模型基础设施"]
        PG[("PostgreSQL 16 (:8919)<br/>业务表 + LangGraph Checkpointer")]
        Redis[("Redis 7 (:8911)<br/>Celery Broker + Channels + Slot Leases")]
        Qdrant[("Qdrant (:8918)<br/>Dense + BM25 向量")]
        MediaFS[("宿主挂载 ./data<br/>media / traces / screenshots")]
        LLMExt["外部 LLM / Embedding API"]
    end

    Uvicorn --> PG
    Uvicorn --> Redis
    Uvicorn --> Qdrant
    Uvicorn --> MediaFS
    Uvicorn --> LLMExt
    Uvicorn -->|HTTP POST /execute| SkillRunner
    Uvicorn -->|MCP HTTP/SSE| MCPBox

    CeleryW --> PG
    CeleryW --> Redis
    CeleryW --> Qdrant
    CeleryW --> LLMExt
    CeleryW -->|内部 HTTP API / SSE| Uvicorn
    CeleryB --> PG
    CeleryB --> Redis
```

---

### 4.2 核心模块依赖有向图（标出循环依赖）

```mermaid
flowchart LR
    Projects["projects"] <-->|成员/权限| Accounts["accounts"]
    Accounts -->|init_prompts| Prompts["prompts"]

    Req["requirements"] --> Projects
    Req --> Prompts
    Req --> LG["langgraph_integration"]

    KB["knowledge"] <-->|RAG/LLM 实例| LG
    KB --> Projects

    LG <-->|create_agent / stream| Orch["orchestrator_integration"]
    Orch <-->|指令模板常量| Prompts
    Orch --> KB
    Orch --> MCP["mcp_tools"]
    Orch --> Skills["skills"]
    Orch -->|HTTP /execute| SR["skill_runner"]

    TC["testcases"] <-->|统计/成员| Projects
    TC --> LG
    TC --> Orch
    TC <-->|套件执行/关联| TaskC["task_center"]
    TC <-->|AI 诊断| UI["ui_automation"]

    UI <-->|HealChatConsumer| Orch
    UI <-->|状态回写/触发自愈| TaskC
    UI --> Skills
    TaskC --> LG
    TaskC --> Orch

    ApiIf["api_interfaces"] <-->|模块树| ApiMod["api_modules"]
    ApiTC["api_testcases"] --> ApiIf
    ApiTC <-->|自动同步| ApiSync["api_sync"]
    ApiTask["api_testtasks"] --> ApiTC
    ApiIf --> HR["httprunner"]
    ApiTC --> HR
    HR --> ApiInfra["api_environments / api_functions / api_db"]

    linkStyle 0,5,7,8,13,16,17,18,19,22,24 stroke:#e11d48,stroke-width:2px,stroke-dasharray: 4 3;
```

---

### 4.3 核心业务时序图：UI 定时任务 → Actuator 执行 → 失败自动 AI 自愈

```mermaid
sequenceDiagram
    autonumber
    participant Beat as Celery Beat
    participant TaskW as task_center.tasks
    participant UIView as ui_automation/trigger-batch
    participant WS as UiAutomationConsumer
    participant Act as WHartTest_Actuator
    participant HealW as task_center.heal_tasks
    participant Orch as AgentLoopStreamAPIView
    participant Bridge as stream_bridge / HealChatWS

    Beat->>TaskW: 投递 execute_scheduled_task(task_id)
    TaskW->>TaskW: 创建 TaskExecution(status=RUNNING)
    TaskW->>UIView: POST /api/ui-automation/trigger-batch/ (JWT + session_version)
    UIView->>UIView: actuator_registry.reserve_slots() + 创建 UiBatchExecutionRecord
    UIView-->>TaskW: 返回 batch_id（立即持久化到 TaskExecution.batch_record）
    UIView->>WS: 发送批量任务给在线执行器
    WS->>Act: WS 下发 case_ids + effective_runtime(headless=True)

    Act->>Act: PlaywrightExecutor 执行步骤（失败捕获截图/Trace）
    Act->>UIView: HTTP POST 上传截图 & trace.zip
    Act->>WS: WS 回传 CaseResultModel(status=failed)

    WS->>WS: save_execution_result(): 释放槽位 + 更新批次统计
    WS->>WS: _sync_task_execution_result(): 将 TaskExecution 置为 FAILED
    alt trigger_type==scheduled 且 auto_heal_enabled==True 且批次存在失败
        WS->>HealW: heal_failed_cases.delay(batch.id)
        loop 遍历失败用例（上限 heal_case_limit，共用 session_id）
            HealW->>Orch: POST /api/orchestrator/agent-loop/ (SSE)
            Orch-->>HealW: 流式返回步骤事件 & 工具执行结果
            HealW->>Bridge: publish_stream_event(session_id, payload)
            Bridge-->>HealW: 前端 /ws/heal/chat/ 实时渲染打字机进度
            Note over HealW: 若 retriable 中断 -> self.retry() 用同一 session_id 续跑
        end
        HealW->>HealW: 校验 _all_failed_cases_passed(batch)
        opt 全部失败用例复测已通过
            HealW->>HealW: _flip_execution_record_to_success() 将 TaskExecution 翻转为 SUCCESS
        end
    else 执行器失联/Worker崩溃无回写
        Beat->>TaskW: 每小时巡检 watchdog_stale_executions (超时 > 4h 强制收尾)
    end
```

---

### 4.4 关键业务流程图（2 张）

#### 流程图 1：需求模块拆分与 6 维并发 AI 评审

```mermaid
flowchart TD
    Upload["上传需求文档 (uploaded)"] --> CheckSplit{"状态是否为 uploaded/processing?"}
    CheckSplit -->|否| ErrSplit["400: 状态不允许拆分"]
    CheckSplit -->|是| SplitSvc["RequirementModuleService.process_document_and_split()"]
    SplitSvc --> ReviewConfirm["用户调整/确认模块 -> ready_for_review"]
    ReviewConfirm --> StartReq["POST /start-review/"]
    StartReq --> CheckStatus{"direct_review 或 ready_for_review/failed?"}
    CheckStatus -->|否| ErrStatus["400: 请先完成模块拆分"]
    CheckStatus -->|是| ResolveLLM["resolve_llm_config() 校验配额/配置"]
    ResolveLLM -->|配额超限| Err429["429 Too Many Requests"]
    ResolveLLM -->|通过| MarkReviewing["更新 document.status = reviewing"]
    MarkReviewing --> Dispatch["execute_requirement_review.delay()"]
    Dispatch -->|Broker 异常| RollbackFail["立即回滚 status=failed + 写 error_message"]
    Dispatch -->|入队成功| Pool["ThreadPoolExecutor(max_workers=3) 并发 6 维分析"]

    Pool --> DimCheck{"该维度 UserPrompt 已配置且 LLM 返回有效 JSON?"}
    DimCheck -->|是| ScoreOK["写入维度评分与 issues"]
    DimCheck -->|否/异常| ScoreFail["记录 _failed_analysis_result() (不伪造默认分)"]

    ScoreOK --> Merge["_generate_comprehensive_report_v2()"]
    ScoreFail --> Merge
    Merge --> AllFailed{"6 个维度全部失败?"}
    AllFailed -->|是| MarkDocFail["抛出异常 -> status=failed"]
    AllFailed -->|否| SaveReport["写入 ReviewReport / ReviewIssue -> status=review_completed"]
```

#### 流程图 2：Agent Loop 执行与 Skill 沙箱安全边界

```mermaid
flowchart TD
    Req["POST /api/orchestrator/agent-loop/"] --> Auth["校验 JWT + 文件附件 + Active LLMConfig"]
    Auth --> LoadTools["装配工具: RemoteMCP + KnowledgeRAG + BuiltinTools"]
    LoadTools --> InitAgent["create_agent(llm, tools, prompt, checkpointer, middleware)"]
    InitAgent --> Sanitize["_sanitize_history_before_model_call() 清理孤立工具调用"]
    Sanitize --> Loop["async for chunk in agent.astream(...)"]

    Loop --> StopCheck{"should_stop(session_id)?"}
    StopCheck -->|是| YieldStop["发送 stopped SSE 并退出"]
    StopCheck -->|否| EventType{"chunk 类型?"}

    EventType -->|__interrupt__| HITL["推送 HITL interrupt SSE 等待 /resume/"]
    EventType -->|调用 execute_skill_script| ModeCheck{"SKILL_EXEC_MODE == runner?"}
    ModeCheck -->|是| RunnerHTTP["skill_runner_client.submit_job() -> skill-runner:8923"]
    RunnerHTTP -->|不可达| FailClosed["直接返回错误（禁止静默回退进程内）"]
    RunnerHTTP -->|成功| SanitizeOut["脱敏 stdout/stderr 并继续 Loop"]
    ModeCheck -->|inprocess 仅本地| LocalGuard["skill_exec_guard argv/env 白名单进程内执行"]
    LocalGuard --> SanitizeOut
    EventType -->|文本增量| StreamSSE["推送 SSE 并累计 Token 统计"]
    StreamSSE --> Loop
```

---

### 4.5 全系统核心数据流向图

```mermaid
flowchart LR
    PRD["PRD 文档 / Swagger / 网页操作"] -->|解析拆分| DB[(PostgreSQL 业务表)]
    PRD -->|切片 + Embedding + BM25| Qdrant[(Qdrant 向量库)]

    DB -->|Context + Prompt| LLM["LLM 服务"]
    Qdrant -->|RRF 混合召回| LLM
    LLM -->|工具指令| Tools["MCP Tools / Skill Sandbox / Actuator"]
    Tools -->|stdout / 截图 / Trace| Media["./data/media & traces"]
    Tools -->|结构化结果| DB

    DB -->|Case 快照 + Env + CustomFunc| HttpRunner["HttpRunner 引擎"]
    HttpRunner -->|API 报告| DB

    DB -->|定时任务 / 批次事件| Redis[(Redis Broker / Channels / Slot Leases)]
    Redis -->|WS 实时推送| Vue["WHartTest_Vue 看板 & 对话页"]
    DB -->|REST 查询| Vue
```

---

## 阶段 5｜二次开发指引

### 5.1 新人上手阅读顺序（建议按 5 步读透）

1. **第 1 步（全局装配与数据边界）**：
   * [docker-compose.local.yml](../docker-compose.local.yml) → [settings.py](../WHartTest_Django/wharttest_django/settings.py) → [urls.py](../WHartTest_Django/wharttest_django/urls.py) → [asgi.py](../WHartTest_Django/wharttest_django/asgi.py) → [projects/models.py](../WHartTest_Django/projects/models.py)。
2. **第 2 步（AI 编排核心，最值得借鉴）**：
   * [orchestrator_integration/AGENT_LOOP_DESIGN.md](../WHartTest_Django/orchestrator_integration/AGENT_LOOP_DESIGN.md) → [agent_loop_view.py](../WHartTest_Django/orchestrator_integration/agent_loop_view.py) → [skill_runner_client.py](../WHartTest_Django/orchestrator_integration/builtin_tools/skill_runner_client.py) → [skill_runner/server.py](../WHartTest_Django/skill_runner/server.py)。
3. **第 3 步（需求评审与知识库管线）**：
   * [requirements/views.py](../WHartTest_Django/requirements/views.py) → [requirements/tasks.py](../WHartTest_Django/requirements/tasks.py) → [knowledge/services.py](../WHartTest_Django/knowledge/services.py) → [prompts/services.py](../WHartTest_Django/prompts/services.py)。
4. **第 4 步（接口自动化与变更同步）**：
   * [api_interfaces/exchange.py](../WHartTest_Django/api_interfaces/exchange.py) → [api_testcases/services.py](../WHartTest_Django/api_testcases/services.py) → [api_testcases/runner.py](../WHartTest_Django/api_testcases/runner.py) → [api_sync/signals.py](../WHartTest_Django/api_sync/signals.py)。
5. **第 5 步（UI 调度、执行器与自愈闭环）**：
   * [task_center/tasks.py](../WHartTest_Django/task_center/tasks.py) → [ui_automation/views.py](../WHartTest_Django/ui_automation/views.py) → [ui_automation/consumers.py](../WHartTest_Django/ui_automation/consumers.py) → [task_center/heal_tasks.py](../WHartTest_Django/task_center/heal_tasks.py) → [WHartTest_Actuator/consumer.py](../WHartTest_Actuator/consumer.py)。

---

### 5.2 常见扩展点规范

| 扩展场景 | 推荐切入模块 / 位置 | 需遵循的规范与注意事项 |
| :--- | :--- | :--- |
| **新增业务 Django App** | `WHartTest_Django/<new_app>/` | 1) 在 `settings.py:INSTALLED_APPS` 注册；2) 在 `urls.py` 注册到 `projects_router`（确保项目租户隔离）；3) ViewSet 继承 `BaseModelViewSet` 并配 `HasModelPermission` / `ProjectPermissions`。 |
| **新增 AI 工具（给 Agent 调用）** | 优先做独立 HTTP MCP Server（注册进 `RemoteMCPConfig`），或加到 `orchestrator_integration/builtin_tools/__init__.py` | 若涉及高风险操作，接入 HITL 审批列表；返回结果需控制体量防撑爆上下文。 |
| **新增自动化 Skill** | `WHartTest_Skills/<name>/SKILL.md` + 脚本 | 必须包含 `SKILL.md` Frontmatter（`name`、`description`）；命令需符合 `skill_exec_guard.py` 白名单，且记住 `skill-runner` 默认只读根 + 无状态。 |
| **新增 API 文档解析格式** | `api_interfaces/exchange.py` | 将新格式（如合约 ABI / GraphQL Schema）转换为标准 OpenAPI 3.x dict 后交由 `parse_openapi_document()` + `import_openapi_interfaces()` 统一入库。 |
| **新增默认系统提示词** | `prompts/models.py:PromptType` + `prompts/default_templates/{zh,en}.py` | 若属程序调用型，加入 `prompts/services.py:PROGRAM_CALL_PROMPT_TYPES` 并补齐唯一约束迁移。 |
| **新增 UI 执行步骤类型** | `ui_automation` + `WHartTest_Actuator/executor.py` | 前后端步骤枚举与 `Actuator` 的 `StepConfig` / 执行分支需同步新增。 |

---

### 5.3 核心模块改动影响面

* **修改 `projects` 或 `accounts`（JWT / `session_version`）**：直接波及全部业务路由权限、内部 HTTP 回调（`task_center/tasks.py:65`、`heal_tasks.py:34`）及 WS 鉴权（`websocket_auth.py`）。
* **修改 `orchestrator_integration/agent_loop_view.py` SSE 事件格式**：直接影响前端 `LangGraphChatView`、`testcases/tasks.py:592-640` 以及 `task_center/heal_tasks.py:188-250`（三方共用解析同一套 SSE 事件协议）。
* **修改 `ui_automation/consumers.py` 的 `SocketDataModel`**：必须同步更新 `WHartTest_Actuator/models.py` 与 `consumer.py`。
* **修改 `api_interfaces.models.ApiInterface` 字段**：需同步检查 `api_testcases/services.py:35-46`、`api_sync/signals.py:32-48` 与 `api_sync/tasks.py:54-71`（三处硬编码了 `interface_data` 字典字段）。

---

### 5.4 本地开发环境搭建、测试与调试步骤

1. **基础设施复用容器 + 本地热重载联调（推荐二开模式）**：
   * 保持容器内的 `postgres(:8919)`、`redis(:8911)`、`qdrant(:8918)`、`skill-runner` 运行；
   * 停止容器 `backend`/`frontend` 后，宿主机直接启动后端热重载：
     ```bash
     # 在 WHartTest_Django 下（连接宿主机映射端口 8919/8911/8918）
     uvicorn wharttest_django.asgi:application --host 0.0.0.0 --port 8000 --reload
     celery -A wharttest_django worker -l info -Q celery,task_center
     celery -A wharttest_django beat -l info
     ```
   * 前端在 `WHartTest_Vue/` 下 `npm run dev`（`vite.config.ts` 默认代理到 `http://localhost:8000`）。
2. **在当前全容器模式下测试与排错**：
   * 单测运行：`docker exec wharttest-backend python manage.py test <app_label>`；
   * 查看实时日志：`docker logs -f wharttest-backend` 或宿主机 `./WHartTest/data/docker-logs/*.log`；
   * 自愈/任务问题排查：`docker exec wharttest-backend celery -A wharttest_django inspect active`。

---

### 5.5 风险清单与隐式约定（二开避坑）

1. **多 Worker 扩展阻塞点（进程内存态未外置）**：
   * `StopSignalManager._signals`（[stop_signal.py:29](../WHartTest_Django/orchestrator_integration/stop_signal.py#L29)）和 `SocketUserManager` 连接字典（[consumers.py:45-48](../WHartTest_Django/ui_automation/consumers.py#L45-L48)）均为进程内内存字典。**只要 `uvicorn --workers > 1`，停止生成信号和 WS 执行器连接就会路由错乱**。
2. **Celery 任务通过 HTTP 回调自身容器（架构自回环）**：
   * `task_center.tasks` 触发 UI 批量、以及 `heal_tasks` / `testcases.tasks` 触发 Agent Loop 时，没有直接调内部函数，而是请求 `http://localhost:8000`（`BASE_URL`）。且 `SingleDeviceJWTAuthentication` 校验 `session_version`，任何后台构造的 JWT 都必须读取并写入 `UserLoginState.session_version`（[task_center/tasks.py:61-70](../WHartTest_Django/task_center/tasks.py#L61-L70)），否则直接 401。
3. **动态 `exec()` 自定义函数安全面**：
   * `api_testcases/runner.py:47` 直接使用 Python `compile()` + `exec()` 加载项目下的 `ApiCustomFunction.code`，与 `skill-runner` 的强沙箱不同，接口自定义函数运行在 `backend`/`celery_worker` 主进程权限内。
4. **队列路由隐式约定**：
   * `task_center` 相关异步任务被 `settings.py:709-713` 路由到独立队列 `task_center`；如果单独启 Celery Worker 忘了加 `-Q celery,task_center`，定时任务、自愈和看门狗会永远不被消费。
5. **高密度循环依赖与字典硬编码**：
   * `projects/views.py:242-249`、`orchestrator_integration` 与 `ui_automation`/`task_center`/`testcases` 之间存在多条双向 import（常靠函数内部延迟 `import` 规避启动期 `ImportError`），重构拆包时需格外小心。
6. **已知上游测试遗留问题**：
   * 运行 `python manage.py test prompts.tests` 时，`UserPromptAPITests` 的 5 个 API 用例当前会返回 `403`（上游测试创建 `testuser` 后未赋 `UserPrompt` RBAC 权限）。

---

### 5.6 基础设施可视化连接、评审轨迹排查与提示词/打分机制剖析

#### 1. 本地数据库、Redis 与 Qdrant 可视化连接方式

| 组件 | 推荐可视化工具 | 连接地址与端口 | 认证信息 | 关键数据内容 |
| :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL 16** | Navicat / DBeaver / DataGrip | Host: `127.0.0.1`<br/>Port: `8919` | Database: `wharttest_dev`<br/>User: `postgres`<br/>Password: `postgres` | 全平台业务表 + LangGraph Checkpointer 会话表 |
| **Redis 7** | Redis Insight / Another Redis Desktop Manager | Host: `127.0.0.1`<br/>Port: `8911`<br/>DB: `0` | 无密码（留空） | Celery 任务队列/结果（默认 3600s 过期）、WS 通道层、执行器槽位租约 |
| **Qdrant 向量库** | 浏览器直接访问 Dashboard | `http://127.0.0.1:8918/dashboard` | 无密码 | 知识库 Dense + BM25 稀疏向量集合 |

#### 2. 查看需求评审全流程执行轨迹（SQL 与容器日志）

在 PostgreSQL 客户端中运行以下 SQL，即可完整看到一次需求评审从文档、拆分模块、报告进度到明细问题的全部数据轨迹：

```sql
-- 1. 查看上传的需求文档及最终状态
SELECT id, title, status, word_count, error_message, updated_at
FROM requirements_requirementdocument
ORDER BY updated_at DESC LIMIT 10;

-- 2. 查看文档拆分出来的模块章节
SELECT id, title, order, confidence_score, LENGTH(content) AS content_len
FROM requirements_requirementmodule
WHERE document_id = '<你的document_id>'
ORDER BY "order";

-- 3. 查看评审报告（含实时进度 progress、6 维分数、总分与各维度原始 JSON specialized_analyses）
SELECT id, status, review_type, overall_rating, completion_score,
       completeness_score, consistency_score, testability_score,
       feasibility_score, clarity_score, logic_score,
       total_issues, progress, current_step, error_message
FROM requirements_reviewreport
WHERE document_id = '<你的document_id>'
ORDER BY created_at DESC;

-- 4. 查看评审拆出的具体问题列表（按优先级排序）
SELECT priority, issue_type, title, location, description, suggestion
FROM requirements_reviewissue
WHERE report_id = '<你的report_id>'
ORDER BY CASE priority WHEN 'high' THEN 1 WHEN 'medium' THEN 2 ELSE 3 END;

-- 5. 查看当前用户生效的 6 维评审提示词全文
SELECT id, name, prompt_type, is_active, content
FROM prompts_userprompt
WHERE prompt_type LIKE '%analysis';
```

* **查看 Celery Worker 后台执行日志（含 LLM 调用耗时与异常栈）**：
  ```bash
  docker exec wharttest-backend tail -n 200 /var/log/worker_err.log
  ```

#### 3. 提示词与打分机制剖析（怎么判断结果是否准确？）

1. **提示词实现方式**（源码：[prompts/default_templates/zh.py](../WHartTest_Django/prompts/default_templates/zh.py#L40-L415)）：
   * 6 项提示词分别为 6 个专家人设（10 年产品经理、8 年测试负责人、12 年技术总监、新入职开发、代码审查专家、15 年业务架构师），将需求全文 `{document}` 注入后，附带检查清单、问题筛选标准与固定 JSON Schema（`overall_score` + `issues[]`）。
2. **源码打分与评级标准**（[requirements/services.py:3332-3385](../WHartTest_Django/requirements/services.py#L3332-L3385)）：
   * **单维分数**：完全由 LLM 根据提示词内的示例分值主观输出 `0~100` 整数（**提示词中无定量扣分公式**）。
   * **总分公式**：对有效维度取等权算术平均 `overall_score = int(sum(valid_scores) / len(valid_scores))`。
   * **评级区间**：`>=90` 优秀(`excellent`)、`80~89` 良好(`good`)、`70~79` 一般(`average`)、`60~69` 需要改进(`needs_improvement`)、`<60` 较差(`poor`)。
3. **当前评审机制的客观局限与二开建议**：
   * **局限**：当前仅把单份文档纯文本丢给 LLM 预检，**缺少定量评分 Rubric、缺少项目知识库/历史规范对照（易将团队默认约定误报为缺失）、且缺少“有效/误报”人工标注闭环**。因此低分仅代表“高风险预警清单”，不能机械当作一票否决线。
   * **二开增强方向**：在提示词中引入明确扣分 Rubric；在 `RequirementReviewEngine` 调用 LLM 前从 `knowledge` 检索团队业务规范作为审查基线；在 `ReviewIssue` 增加人工确认状态（有效/忽略）并打通一键生成测试用例。

---

## 待确认清单

代码层主链路已全部查清，以下 2 项架构演进决策需要你在二开前拍板确认：

1. **`StopSignalManager` 与单机 `uvicorn` 约束**：当前生产默认单进程 `uvicorn`（[supervisord.conf:7](../WHartTest_Django/supervisord.conf#L7)），若后续你预计会有高并发需求需要开多 Worker，建议优先将 `StopSignalManager` 迁入 Redis（复用 `stream_bridge.py` 同款连接方式）。
2. **外围组件裁剪时机**：目前你确认不考虑 `ms_mcp_api` 和 `docx-editor`，是否需要保留当前代码暂不动（按需停用即可），还是在下一阶段规划把 `weixin_integration` / `WHartTest_WeixinPluginHost` 从 `docker-compose.local.yml` 中裁剪掉以进一步加快本地构建？
