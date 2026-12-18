# WHartTest 项目交接级代码分析（阶段 1 ~ 阶段 2）

> **分析范围**：`/Users/jw/AI/AI-web3/WHartTest`（Monorepo 全仓，版本 `v2.9.2` / 本地 commit `a7f631f`）  
> **当前阶段**：按交接工作方式，本文档先完成 **总览摘要 + 阶段 1（全局扫描）+ 阶段 2（模块清单、依赖矩阵与依赖图）**；待你确认核心关注业务后，再展开阶段 3~5（调用链追踪、详细时序/流程/数据流图、二次开发指引）。

---

## 总览摘要

* **架构形态**：**“模块化单体核心（Django + DRF + Channels + Celery）+ 4 个独立伴生服务/客户端 + 外部基础设施”** 的多容器协同系统（见 [docker-compose.local.yml](../docker-compose.local.yml)）。
  * 核心业务几乎全部集中在 `WHartTest_Django`（包含 26 个 Django App + 内置 `httprunner` + 独立进程入口 `skill_runner`）；
  * `WHartTest_Vue` 为 SPA 前端，生产由 Nginx 托管并反向代理 `/api/`、`/media/`、`/ws/`；
  * `WHartTest_Actuator` 为可独立部署（含打包 exe）的 Playwright UI 执行客户端，通过 WebSocket 接收后端指令；
  * `WHartTest_MCP` 为可选独立容器，基于 FastMCP 提供平台 CRUD 工具与 MeterSphere 桥接工具；
  * `WHartTest_WeixinPluginHost` 为 Node.js 进程，承载微信机器人扫码与消息转发。
* **核心数据流锚点**：`projects.Project` 是绝大多数业务模块（用例、需求、知识库、接口、UI 自动化、定时任务、Skills、文件）的租户隔离外键。
* **关键发现（架构耦合度）**：`orchestrator_integration`、`testcases`、`task_center`、`langgraph_integration`、`ui_automation` 之间存在**多处双向交叉依赖（循环依赖）**，其中 `projects/views.py:242-249` 直接聚合引用了 8 个业务子模块。

---

## 阶段 1｜全局扫描

### 1.1 技术栈与核心依赖版本

| 子项目 | 语言 / 运行时 | 核心框架与版本 | 构建 / 依赖管理工具 | 证据路径 |
| :--- | :--- | :--- | :--- | :--- |
| **WHartTest_Django** | Python 3.11 | Django `5.2`、DRF `3.16.0`、SimpleJWT `5.3.1`、drf-spectacular `0.28.0`、Channels `4.3.2` + `channels-redis 4.3.0` + Daphne `4.2.1`、Celery `5.4.0` + `kombu 5.4.2` + `django-celery-beat 2.8.1`、LangGraph `1.1.10` + LangChain `1.2.17` + `langchain-openai 1.1.7`、Qdrant Client `1.11.3`、Playwright `1.57.0`、Pytest/Django Test | `uv` / `pip` + `requirements.txt` + Docker 多阶段构建 | [requirements.txt](../WHartTest_Django/requirements.txt)、[Dockerfile](../WHartTest_Django/Dockerfile#L56-L77) |
| **WHartTest_Vue** | TypeScript `~5.8.3` / Node 20 | Vue `^3.5.13`、Vite `^6.3.5`、Pinia `^3.0.2`、Vue Router `^4.5.1`、Arco Design Vue `^2.57.0`、Axios `^1.9.0`、Monaco Editor `^0.55.1`、TailwindCSS `^4.1.6` | `npm` + `package-lock.json` + `vue-tsc` | [package.json](../WHartTest_Vue/package.json#L24-L62)、[Dockerfile](../WHartTest_Vue/Dockerfile#L1-L40) |
| **WHartTest_Actuator** | Python `>=3.11` | Playwright `1.61.0`、websockets `>=12.0`、Pydantic `>=2.0`、httpx `>=0.25.0`、PyMySQL `>=1.1.0`、CustomTkinter `>=5.2.2` | `uv` (`pyproject.toml` + `uv.lock`) + PyInstaller `>=6.18.0` | [pyproject.toml](../WHartTest_Actuator/pyproject.toml#L1-L25) |
| **WHartTest_MCP** | Python 3.11 | FastMCP `>=2.14.0`、PyCryptodome `>=3.15.0`、Pydantic `>=2.0.0`、Supervisord | `pip` + `requirements.txt` | [requirements.txt](../WHartTest_MCP/requirements.txt#L1-L6) |
| **WHartTest_WeixinPluginHost** | TypeScript / Node 22 | `tsx ^4.20.6`、`openclaw 2026.6.35`、`@tencent-weixin/openclaw-weixin 2.0.1` | `npm` | [package.json](../WHartTest_WeixinPluginHost/package.json#L1-L15) |

---

### 1.2 顶层目录结构与职责

```text
WHartTest/
├── WHartTest_Django/            # 核心后端单体服务（26 个业务/基础 App + httprunner + skill_runner）
├── WHartTest_Vue/               # Vue 3 + TypeScript + Arco Design 前端 SPA 工程
├── WHartTest_Actuator/          # 独立 UI 自动化执行客户端（连 WebSocket 跑 Playwright，支持 GUI/exe）
├── WHartTest_MCP/               # 独立 FastMCP 服务（WHartTest_tools:8006 + ms_mcp_api:8007）
├── WHartTest_Skills/            # 预置 Agent 技能仓库（含 9 个目录与 zip 包 + manifest.json）
├── WHartTest_WeixinPluginHost/  # 微信机器人宿主服务（Node.js 3001，对接 OpenClaw Weixin 插件）
├── deploy-scripts/              # 辅助部署脚本目录
├── docs/                        # 项目文档（ws-auth.md、DEPLOYMENT_PITFALLS.md）
├── data/                        # 运行时持久化目录（media、playwright-screenshots、logs、openclaw-state）
├── docker-compose.yml           # 预构建镜像（GHCR）编排配置
├── docker-compose.local.yml     # 本地源码构建编排配置（主力使用）
├── run_compose.sh               # 统一 Docker 构建/数据库检查/镜像测速启动脚本
├── ai_install.sh                # 辅助安装脚本
└── .env / .env.example          # 全局环境变量配置与模板
```

---

### 1.3 全系统程序入口清单

| 类别 | 入口名称 | 文件路径与行号 | 启动命令 / 触发方式 |
| :--- | :--- | :--- | :--- |
| **Web / WS 服务** | ASGI 入口（HTTP + WebSocket） | [asgi.py](../WHartTest_Django/wharttest_django/asgi.py#L50-L64) | `uvicorn wharttest_django.asgi:application`（见 [supervisord.conf](../WHartTest_Django/supervisord.conf#L7)） |
| **HTTP WSGI 备用** | WSGI 入口 | [wsgi.py](../WHartTest_Django/wharttest_django/wsgi.py) | 传统 WSGI 托管（非 WS 场景） |
| **HTTP 总路由** | Django 根路由 | [urls.py](../WHartTest_Django/wharttest_django/urls.py#L88-L197) | 所有 `/api/`、`/admin/`、`/api/schema/` |
| **WebSocket 路由** | Channels WS 路由 | [ui_automation/routing.py](../WHartTest_Django/ui_automation/routing.py#L9-L16) | `ws/ui/web/`、`ws/ui/actuator/`、`ws/heal/chat/` |
| **异步 Worker** | Celery 实例与 Worker | [celery.py](../WHartTest_Django/wharttest_django/celery.py#L19-L25)、[supervisord.conf](../WHartTest_Django/supervisord.conf#L14-L20) | `celery -A wharttest_django worker -l info --concurrency=4 -Q celery,task_center` |
| **定时调度器** | Celery Beat（DB 调度） | [supervisord.conf](../WHartTest_Django/supervisord.conf#L22-L28)、[settings.py](../WHartTest_Django/wharttest_django/settings.py#L716) | `celery -A wharttest_django beat -l info` |
| **Celery 任务定义** | 16 个 `@shared_task` / `@app.task` | `api_sync/tasks.py:9,123`、`api_testcases/tasks.py:8,29`、`api_testtasks/tasks.py:8`、`knowledge/tasks.py:8`、`operation_logs/tasks.py:12`、`requirements/tasks.py:11,111`、`task_center/tasks.py:15`、`task_center/heal_tasks.py:285`、`task_center/watchdog.py:23`、`testcases/tasks.py:74,808`、`weixin_integration/tasks.py:30` | Celery Worker 异步消费 |
| **CLI / 管理命令** | Django `manage.py` + 9 个自定义 Command | `accounts/init_admin`、`skills/init_skills`、`skills/cleanup_skill_files`、`prompts/init_default_prompts`、`knowledge/{check_knowledge_system,fix_knowledge_base}`、`projects/{check_project_permissions,fix_project_permissions}`、`mcp_tools/cleanup_user_mcp_session` | `python manage.py <cmd>` |
| **Skill 沙箱服务** | `skill-runner` HTTP 服务 | [skill_runner/server.py](../WHartTest_Django/skill_runner/server.py#L6-L12) | `python -m skill_runner.server`（端口 8923） |
| **前端 SPA** | Vue3 入口与路由 | [main.ts](../WHartTest_Vue/src/main.ts#L1-L31)、[router/index.ts](../WHartTest_Vue/src/router/index.ts#L31-L95) | `npm run dev` / Nginx 静态托管 |
| **UI 执行器** | Actuator 主入口 | [WHartTest_Actuator/main.py](../WHartTest_Actuator/main.py#L1-L45) | `python main.py` / `WHartTest_Actuator.exe` |
| **MCP 服务** | 两个 FastMCP Server | [WHartTest_tools.py](../WHartTest_MCP/WHartTest_tools.py#L40)、[ms_mcp_api.py](../WHartTest_MCP/ms_mcp_api.py#L32) | `supervisord` 启动（8006 / 8007） |
| **微信插件宿主** | HTTP 宿主服务 | [WHartTest_WeixinPluginHost/server.ts](../WHartTest_WeixinPluginHost/server.ts#L1-L45) | `tsx server.ts`（3001） |

---

### 1.4 配置文件清单与环境切换机制

| 配置文件 | 作用 | 环境切换方式 |
| :--- | :--- | :--- |
| [`.env` / `.env.example`](../.env.example) | 全局环境：DB 类型/账号、管理员初始口令、WS/Skill/MCP 密钥、镜像源、代理 | 复制 `.env.example` 为 `.env`；`settings.py:32` 自动 `load_dotenv` |
| [settings.py](../WHartTest_Django/wharttest_django/settings.py#L216-L245) | Django 核心配置（DB、Channels、Celery、CORS、日志、Skill/DOCX 集成） | `DATABASE_TYPE=postgres\|sqlite`；`DJANGO_DEBUG=True\|False` |
| [data_variant.py](../WHartTest_Django/wharttest_django/data_variant.py#L22-L49) | 按 Git 分支自动隔离数据库名与 SQLite 文件路径 | `POSTGRES_DB_VARIANT=auto\|ce\|pe\|dev\|github\|pro`（自动识别 `*-ce`/`*-pe` 分支） |
| [docker-compose.local.yml](../docker-compose.local.yml) / [docker-compose.yml](../docker-compose.yml) | 本地源码构建 vs GHCR 预构建；可选 `mcp` Profile（`--profile mcp`） | `./run_compose.sh local up` 或 `docker compose --profile mcp up -d` |
| [WHartTest_Actuator/config.example.toml](../WHartTest_Actuator/config.example.toml) | 执行器 WS/API 地址、`ws_token`、API Key、浏览器/Trace 参数 | 复制为 `config.toml`，支持环境变量 `WHARTTEST_ACTUATOR_*` 及 CLI 参数覆盖 |
| [WHartTest_Vue/vite.config.ts](../WHartTest_Vue/vite.config.ts#L7-L35) | 本地开发代理 `/api/`、`/media`、`/ws` | 通过 `VITE_API_TARGET` 切换后端目标（默认 `http://localhost:8000`） |
| [playwright-mcp-config.json](../WHartTest_MCP/playwright-mcp-config.json) | 官方 Playwright MCP 容器运行参数 | 挂载至 `playwright-mcp:/app/playwright-mcp-config.json` |

---

### 1.5 部署形态与外部依赖

* **部署形态**：多服务 Docker Compose 编排，后端业务为 **Django 模块化单体**（`uvicorn` + `celery_worker` + `celery_beat` 同容器运行于 `wharttest-backend`），安全敏感的执行面（`skill-runner`、真实浏览器 `Actuator`、`mcp`、`weixin-plugin-host`）拆分为独立容器或独立客户端进程。
* **外部/基础设施依赖**：
  1. **PostgreSQL 16**（默认业务库 `wharttest_dev`，端口 `8919`；开发可选 SQLite）
  2. **Redis 7**（Celery Broker/Result Backend + Django Channels WebSocket 跨进程通道层，端口 `8911`）
  3. **Qdrant**（知识库稠密+稀疏向量存储，端口 `8918`）
  4. **第三方 LLM / Embedding / Reranker API**（OpenAI 兼容接口、DeepSeek、Qwen、Ollama、Xinference）
  5. **可选外部服务**：`docx-editor`（需求在线文档协同编辑，[settings.py:741-745](../WHartTest_Django/wharttest_django/settings.py#L741-L745)）、MeterSphere（通过 `ms_mcp_api` 集成）、`skillhub.mgdaas.com`（在线 Skill 商店源）。

---

## 阶段 2｜模块清单与依赖关系

### 2.1 核心业务域与模块卡片（全仓 32 个模块）

> 说明：为保证交接清晰且覆盖无遗漏，以下按**7 个业务域**逐个列出所有模块卡片（含外部子项目与 28 个 Django 包）。

---

#### 域 A：核心基座与认证权限（4 个）

##### 1. `wharttest_django`（全局配置与路由基座）
* **路径**：`WHartTest_Django/wharttest_django/`
* **职责**：系统装配中心，统一管理配置、ASGI/WSGI/Celery 入口、根路由、全局权限与异常/响应渲染器。
  * 装配 Django/DRF/Channels/Celery 配置；
  * 注册顶层及 `projects` 嵌套 REST 路由；
  * 提供统一 `BaseModelViewSet`、分页器、统一响应渲染与 WS 认证中间件。
* **核心文件**：[settings.py](../WHartTest_Django/wharttest_django/settings.py)、[urls.py](../WHartTest_Django/wharttest_django/urls.py)、[asgi.py](../WHartTest_Django/wharttest_django/asgi.py)、[celery.py](../WHartTest_Django/wharttest_django/celery.py)、`permissions.py`、`websocket_auth.py`、`viewsets.py`
* **对外接口**：`/admin/`、`/api/schema/`、`/api/schema/swagger-ui/`、`/api/schema/redoc/`、`/media/`
* **依赖模块**：路由与入口层引入 `accounts`、`projects`、`testcases`、`skills`、`task_center`、`api_*`、`file_management`、`ui_automation`（`urls.py:37-85`、`asgi.py:36`、`api_permissions.py:9`）
* **被依赖方**：几乎全部业务 Django App（引用 `permissions.py`、`viewsets.py`、`websocket_auth.py`）

##### 2. `accounts`（账户、JWT 认证与 RBAC 权限）
* **路径**：`WHartTest_Django/accounts/`
* **职责**：负责用户注册/登录（JWT）、用户组与 Django RBAC 权限管理。
  * 公开注册（`UserRegistrationSerializer`）与管理员建号（自动初始化默认提示词）；
  * JWT 获取与刷新（`/api/token/`）；
  * 用户/用户组/权限 CRUD 与中文权限名映射；
  * `is_staff` 变更信号自动同步全量权限（[signals.py:37-61](../WHartTest_Django/accounts/signals.py#L37-L61)）。
* **核心文件**：[views.py](../WHartTest_Django/accounts/views.py)、[serializers.py](../WHartTest_Django/accounts/serializers.py)、[signals.py](../WHartTest_Django/accounts/signals.py)、[init_admin.py](../WHartTest_Django/accounts/management/commands/init_admin.py)
* **对外接口**：`/api/token/`、`/api/accounts/register/`、`/api/accounts/me/`、`/api/accounts/{users,groups,permissions,content-types}/`
* **依赖模块**：`wharttest_django`（`views.py:12`）、`prompts`（`serializers.py:17`）、`api_keys` & `projects`（`init_admin.py:79,115`）
* **被依赖方**：`projects`、`testcases`、`task_center`、几乎所有表的 `User` 外键

##### 3. `projects`（项目管理与成员隔离中心）
* **路径**：`WHartTest_Django/projects/`
* **职责**：作为全局业务租户容器，提供项目 CRUD、成员角色管控与项目统计面板。
  * 项目创建与配置管理；
  * 项目成员（`owner/member`）权限校验（`ProjectPermissions`）；
  * 聚合统计项目下用例/接口/UI/Skill/任务数量。
* **核心文件**：`models.py`、`views.py`、`serializers.py`、`permissions.py`
* **对外接口**：`/api/projects/` 及所有 `/api/projects/{project_pk}/...` 嵌套路由父级
* **依赖模块**：`accounts`（`views.py:23`）、`wharttest_django`（`permissions.py:8`）；统计接口耦合 `testcases`、`skills`、`mcp_tools`、`ui_automation`、`api_testcases`、`api_testtasks`、`api_interfaces`、`api_sync`（`projects/views.py:242-249`）
* **被依赖方**：全部业务域核心模型（`requirements`、`knowledge`、`testcases`、`skills`、`mcp_tools`、`task_center`、`ui_automation`、`api_*`、`file_management`）

##### 4. `api_keys` & `operation_logs` & `file_management`（基础平台支撑）
* **`api_keys`**（`WHartTest_Django/api_keys/`）：负责 API Key 签发及兑换短时效 WS Token（`/api/api-keys/`、`/api/api-keys/exchange-token/`），依赖 `wharttest_django`（`views.py:23`），被 `accounts`、`file_management`、`orchestrator_integration`、`weixin_integration` 依赖。
* **`operation_logs`**（`WHartTest_Django/operation_logs/`）：通过全局中间件（`settings.py:177`）审计用户操作并定时清理（`tasks.py:12`），暴露 `/api/operation-logs/`，仅依赖 `wharttest_django`（`views.py:24`）。
* **`file_management`**（`WHartTest_Django/file_management/`）：统一文件资产中心（`/api/projects/{id}/files/`），支持多模块附件引用追踪，依赖 `projects`、`api_keys`、`wharttest_django` 及引用检查处的 `api_interfaces`、`api_testcases`、`ui_automation`、`langgraph_integration`（`services.py:398-467`）。

---

#### 域 B：需求评审与知识库域（2 个）

##### 5. `requirements`（需求文档管理与 6 维评审）
* **路径**：`WHartTest_Django/requirements/`
* **职责**：管理需求文档上传、章节拆分、多维度 AI 评审与在线协同编辑集成。
  * 文档解析（Word/PDF/MD/TXT）与章节树（`RequirementModule`）自动拆分；
  * 6 维专项评审（完整性、一致性、可测性、可行性、清晰度、逻辑性）并行/异步编排；
  * 评审报告（`ReviewReport`）与问题清单（`ReviewIssue`）管理；
  * 可选对接 `docx-editor` 服务（`docx_editor_client.py`）。
* **核心文件**：[models.py](../WHartTest_Django/requirements/models.py)、`services.py`、`tasks.py`、`llm_runtime.py`、`docx_editor_client.py`
* **对外接口**：`/api/requirements/{documents,modules,reports,issues,module-results}/`；Celery 任务（`tasks.py:11,111`）
* **依赖模块**：`projects`（`models.py:4`）、`prompts`（`services.py:12`）、`langgraph_integration`（`llm_runtime.py:57`）、`wharttest_django`（`views.py:12`）；外部依赖 Celery/Redis、`docx-editor`（可选）
* **被依赖方**：`langgraph_integration`（`views.py:279`）、`orchestrator_integration`（`agent_loop_view.py:79`）

##### 6. `knowledge`（知识库与混合检索 RAG）
* **路径**：`WHartTest_Django/knowledge/`
* **职责**：构建项目知识库，提供文档切片、双路向量化（Dense + BM25）、Qdrant 存储与混合检索。
  * 多格式文档/网页加载与切片；
  * 稠密 Embedding（OpenAI/Azure/Ollama/Xinference/Custom）与本地离线 BM25（`bm25_model/`）编码；
  * Qdrant 向量存取与 RRF 融合 + 可选 Reranker 精排。
* **核心文件**：[models.py](../WHartTest_Django/knowledge/models.py)、[services.py](../WHartTest_Django/knowledge/services.py)、`langgraph_integration.py`、`tasks.py`
* **对外接口**：`/api/knowledge/{knowledge-bases,documents,chunks,query-logs,global-config,embedding-services,test-embedding-connection,test-reranker-connection}/`；Celery 任务（`tasks.py:8`）
* **依赖模块**：`projects`（`models.py:4`）、`langgraph_integration`（`services.py:1934`）、`wharttest_django`（`views.py:13`）；外部依赖 Qdrant、Embedding/Reranker API、FastEmbed
* **被依赖方**：`langgraph_integration`（`views.py:90,95`）、`orchestrator_integration`（`agent_loop_view.py:1013`）

---

#### 域 C：AI 对话、提示词、MCP 与 Skill 编排域（5 个）

##### 7. `prompts`（用户提示词与默认模板中心）
* **路径**：`WHartTest_Django/prompts/`
* **职责**：按用户隔离管理通用对话提示词与程序调用型系统提示词（评审、执行、自愈、生成）。
  * 提供中英文默认模板（`default_templates/{zh,en}.py`）；
  * 按用户初始化与状态检查 API。
* **核心文件**：[services.py](../WHartTest_Django/prompts/services.py)、[views.py](../WHartTest_Django/prompts/views.py)、[zh.py](../WHartTest_Django/prompts/default_templates/zh.py)
* **对外接口**：`/api/prompts/user-prompts/`（含 `/initialize/`、`/init_status/`、`/default/`、`/{id}/duplicate/`、`/{id}/set_default/`）
* **依赖模块**：`orchestrator_integration`（`default_templates/{zh,en}.py:5` 引用内置提示词常量）、`wharttest_django`（`views.py:7`）
* **被依赖方**：`accounts`、`requirements`、`langgraph_integration`、`orchestrator_integration`、`testcases`、`weixin_integration`

##### 8. `langgraph_integration`（LLM 配置与基础对话运行时）
* **路径**：`WHartTest_Django/langgraph_integration/`
* **职责**：管理多厂商 LLM 配置、对话会话记录、Token 统计、工具审批与标准 LangGraph 对话流。
  * `LLMConfig` 管理（OpenAI 兼容 / DeepSeek / Qwen）；
  * 流式对话、历史恢复、Token 用量统计与 RAG 接口；
  * 敏感工具调用 HITL 审批记录（`UserToolApproval`）。
* **核心文件**：[models.py](../WHartTest_Django/langgraph_integration/models.py)、`views.py`、`deepseek_chat_model.py`
* **对外接口**：`/api/lg/{llm-configs,tool-approvals,providers,chat,chat/resume,chat/history,chat/sessions,token-usage,knowledge/rag}/`
* **依赖模块**：`orchestrator_integration`（`views.py:33,38`）、`knowledge`（`views.py:90`）、`mcp_tools`（`views.py:272`）、`prompts`（`views.py:30`）、`requirements`（`views.py:279`）、`file_management`（`views.py:280`）、`skills`（`views.py:777`）
* **被依赖方**：`orchestrator_integration`、`requirements`、`knowledge`、`testcases`、`task_center`、`weixin_integration`、`file_management`

##### 9. `orchestrator_integration`（Agent Loop + Blackboard 智能编排核心）
* **路径**：`WHartTest_Django/orchestrator_integration/`
* **职责**：解决长对话 Token 爆炸的核心编排引擎，将长任务拆解为 Blackboard 驱动的分步循环，并承载内置浏览器/Skill/图表工具与自愈 WebSocket 推送。
  * Agent Loop 流式执行、停止（`stop_signal`）、HITL 恢复；
  * 维护 `Blackboard` 状态与外置任务会话（`TaskSession`）；
  * 通过 `skill_runner_client` 把 Skill 命令安全派发给隔离容器；
  * 通过 `HealChatConsumer` 向前端推送自愈对话进度。
* **核心文件**：[AGENT_LOOP_DESIGN.md](../WHartTest_Django/orchestrator_integration/AGENT_LOOP_DESIGN.md)、`agent_loop_view.py`、`views.py`、`heal_chat_consumer.py`、`builtin_tools/skill_tools.py`、`builtin_tools/skill_runner_client.py`、`builtin_tools/persistent_playwright.py`
* **对外接口**：`/api/orchestrator/{tasks,agent-loop,agent-loop/stop,agent-loop/resume,agent-loop/task-session}/`；WS `ws/heal/chat/`
* **依赖模块**：`langgraph_integration`、`knowledge`、`mcp_tools`、`prompts`、`requirements`、`skills`、`skill_runner`（HTTP）、`ui_automation`、`file_management`、`api_keys`、`projects`、`wharttest_django`（`agent_loop_view.py:43-79`、`skill_tools.py:671-962`）
* **被依赖方**：`langgraph_integration`、`prompts`、`task_center`、`testcases`、`ui_automation`、`weixin_integration`

##### 10. `mcp_tools`（远程 MCP 客户端与会话池）
* **路径**：`WHartTest_Django/mcp_tools/`
* **职责**：管理外部远程 MCP 服务器配置（HTTP/SSE）、工具发现同步与跨对话持久化 MCP 会话池。
  * 远程 MCP 配置 CRUD 与连通性探测（`/ping/`）；
  * 动态加载工具并在统一入口 `/call/` 执行。
* **核心文件**：`models.py`、`services.py`、`persistent_client.py`、`views.py`
* **对外接口**：`/api/mcp_tools/{remote-configs,remote-configs/ping,call}/`
* **依赖模块**：`projects`（`views.py:7`）、`wharttest_django`（`views.py:25`）；外部依赖远程 MCP Server（如 `playwright-mcp`、`wharttest-mcp`）
* **被依赖方**：`langgraph_integration`、`orchestrator_integration`、`testcases`、`projects`

##### 11. `skills` & `skill_runner`（技能管理与独立执行沙箱）
* **`skills`**（`WHartTest_Django/skills/`）：管理 `SKILL.md` 规范技能的上传（zip/Git）、SkillHub 商店拉取及启停状态（`/api/projects/{id}/skills/`），依赖 `projects`、`wharttest_django`，被 `orchestrator_integration`、`langgraph_integration`、`ui_automation`、`projects` 依赖。
* **`skill_runner`**（`WHartTest_Django/skill_runner/`）：独立运行在 `wharttest-skill-runner` 只读容器中的 HTTP 作业执行面（[server.py](../WHartTest_Django/skill_runner/server.py)），暴露 `GET /health` 与 `POST /execute`（Bearer Token 鉴权），由 `orchestrator_integration/builtin_tools/skill_runner_client.py` 通过容器内网调用。

---

#### 域 D：功能测试管理域（2 个）

##### 12. `testcases`（功能测试用例、模块树、套件与执行）
* **路径**：`WHartTest_Django/testcases/`
* **职责**：管理 5 级功能用例树、用例审核状态、测试套件批量/并发执行与 AI 失败诊断。
  * 用例与步骤 CRUD、Excel/模板导入导出；
  * 套件执行（`TestExecution`）及 Playwright 脚本生成/AI 执行模式；
  * AI 失败诊断（`ai_diagnosis_service.py`）。
* **核心文件**：`models.py`、`views.py`、`tasks.py`、`ai_diagnosis_service.py`
* **对外接口**：`/api/projects/{id}/{testcases,testcase-modules,test-suites,test-executions}/`；Celery 任务（`tasks.py:74,808`）
* **依赖模块**：`projects`、`accounts`、`testcase_templates`、`prompts`、`task_center`、`orchestrator_integration`、`langgraph_integration`、`mcp_tools`、`ui_automation`、`wharttest_django`（`tasks.py:20-787`、`ai_diagnosis_service.py:13-213`）
* **被依赖方**：`task_center`、`testcase_templates`、`projects`

##### 13. `testcase_templates`（用例导入导出字段映射模板）
* **路径**：`WHartTest_Django/testcase_templates/`
* **职责**：提供可配置字段映射的 Excel 导入导出模板管理与导入解析服务（`/api/testcase-templates/`）。
* **依赖模块**：`projects`、`testcases`（`import_service.py:14-15`）
* **被依赖方**：`testcases`（`views.py:173`）

---

#### 域 E：接口自动化域（8 个紧密协同包）

##### 14. `api_interfaces` & `api_modules`（接口资产库与文档导入拆分）
* **路径**：`WHartTest_Django/api_interfaces/`、`WHartTest_Django/api_modules/`
* **职责**：解析 Swagger/OpenAPI/Postman/cURL/Markdown/YApi/Apifox 等文档，拆分为模块树（`api_modules`）与 HTTP/SQL 接口（`api_interfaces`），提取参数约束并提供快速单接口调试。
* **核心文件**：[exchange.py](../WHartTest_Django/api_interfaces/exchange.py)、[openapi.py](../WHartTest_Django/api_interfaces/openapi.py)、`constraint_extractor.py`、`runner.py`
* **对外接口**：`/api/projects/{id}/{api-modules,api-interfaces,api-interface-results}/`
* **依赖模块**：`api_interfaces` 依赖 `api_modules`、`api_environments`、`api_functions`、`file_management`、`httprunner`、`projects`、`wharttest_django`；`api_modules` 依赖 `api_interfaces`、`projects`、`wharttest_django`

##### 15. `api_testcases` & `api_testtasks`（接口/场景用例与任务套件）
* **路径**：`WHartTest_Django/api_testcases/`、`WHartTest_Django/api_testtasks/`
* **职责**：管理单接口用例（`ApiInterfaceCase`）与多步骤场景用例（`ApiTestCase`），编排接口测试套件（`ApiTestTaskSuite`）异步批量执行并产出报告。
* **对外接口**：`/api/projects/{id}/{api-testcases,api-interface-cases,api-testcase-tags,api-testcase-groups,api-test-reports,api-interface-case-reports,api-task-suites,api-task-executions}/`；Celery 任务
* **依赖模块**：`api_testcases` 依赖 `api_interfaces`、`api_environments`、`api_functions`、`api_sync`、`file_management`、`httprunner`、`projects`；`api_testtasks` 依赖 `api_testcases`、`api_interfaces`、`api_environments`、`projects`

##### 16. `api_sync`（接口变更同步）
* **路径**：`WHartTest_Django/api_sync/`
* **职责**：通过 `ApiSyncConfig` 建立接口与用例步骤的字段级同步规则，记录同步历史（`ApiSyncHistory`），支持手动/自动触发。
* **对外接口**：`/api/projects/{id}/{api-sync-configs,api-sync-histories,api-global-sync-configs}/`；Celery 任务（`tasks.py:9,123`）
* **依赖模块**：`api_interfaces`、`api_testcases`、`projects`、`wharttest_django`
* **被依赖方**：`api_testcases`、`projects`

##### 17. `api_environments` & `api_functions` & `api_database_configs` & `httprunner`（接口执行基础与引擎）
* **`api_environments`**（`/api/projects/{id}/{api-environments,api-environment-variables,api-global-headers}/`）：管理环境变量、全局 Header。
* **`api_functions`**（`/api/projects/{id}/api-functions/`）：管理自定义 Python 前/后置 Hook 函数。
* **`api_database_configs`**（`/api/projects/{id}/api-database-configs/`）：管理测试校验用数据库链接配置。
* **`httprunner`**（`WHartTest_Django/httprunner/`）：内置改造版 HttpRunner 执行引擎，在 `step_request.py:64,185,577` 处依赖 `api_functions`、`api_database_configs`、`api_environments`。

---

#### 域 F：UI 自动化与任务调度域（2 个后端 App + 1 个独立客户端）

##### 18. `ui_automation`（低代码 UI 模型、录制与 WS 网关）
* **路径**：`WHartTest_Django/ui_automation/`
* **职责**：维护 5 级 UI 模块/页面/元素/步骤/用例数据模型、登录态捕获、步骤录制，并通过 Channels WebSocket 与前端和远程 `Actuator` 实时通信。
* **核心文件**：[models.py](../WHartTest_Django/ui_automation/models.py)、[routing.py](../WHartTest_Django/ui_automation/routing.py)、`consumers.py`、`actuator_registry.py`、`trace_parser.py`
* **对外接口**：`/api/ui-automation/...`；WS `ws/ui/web/`、`ws/ui/actuator/`
* **依赖模块**：`projects`、`file_management`、`skills`、`orchestrator_integration`（`routing.py:7`）、`task_center`（`consumers.py:2078`）、`wharttest_django`；依赖 Redis Channel Layer
* **被依赖方**：`task_center`、`testcases`、`orchestrator_integration`、`file_management`、`projects`、`wharttest_django`

##### 19. `task_center`（定时任务中心、AI 自愈与看门狗）
* **路径**：`WHartTest_Django/task_center/`
* **职责**：集成 `django_celery_beat` 调度定时/周期测试任务（关联 `test_suite` 或 `ui_testcases`），内置执行超时看门狗（`watchdog.py`）与失败自动触发 AI 自愈任务（`heal_tasks.py`）。
* **核心文件**：`models.py`、`scheduler.py`、`tasks.py`、`heal_tasks.py`、`watchdog.py`
* **对外接口**：`/api/projects/{id}/{scheduled-tasks,task-executions}/`；独立队列 `task_center` 的 Celery 任务
* **依赖模块**：`projects`、`testcases`、`ui_automation`、`orchestrator_integration`、`langgraph_integration`、`accounts`、`wharttest_django`
* **被依赖方**：`ui_automation`、`testcases`、`wharttest_django`

##### 20. `WHartTest_Actuator`（独立 UI 执行客户端）
* **路径**：`WHartTest_Actuator/`
* **职责**：独立运行的 Playwright 浏览器执行器，通过 WS 长连接 `/ws/ui/actuator/` 注册并消费后端下发的 UI 测试/录制指令，上传截图与 Trace。
* **核心文件**：[main.py](../WHartTest_Actuator/main.py)、`websocket_client.py`、`consumer.py`、`executor.py`、`frame_stream.py`、`gui/`
* **对外交互**：WS 连接后端 `ws/ui/actuator/`；HTTP 上传截图/Trace 至 `/api/ui-automation/{screenshots,traces}/upload/`；直连被测 Web 应用与可选 MySQL 数据库。

---

#### 域 G：前端、生态集成与外部服务（4 个）

##### 21. `weixin_integration` & `WHartTest_WeixinPluginHost`（微信渠道集成）
* **路径**：`WHartTest_Django/weixin_integration/` + `WHartTest_WeixinPluginHost/`
* **职责**：提供微信 Bot 扫码登录（`/api/weixin/login/...`）与消息入站处理（`/api/weixin/plugin/inbound/`），收到微信消息后调用 `langgraph_integration` / `orchestrator_integration` 生成回复。
* **依赖关系**：`WHartTest_WeixinPluginHost`（3001）←HTTP→ `weixin_integration` → `langgraph_integration` + `orchestrator_integration` + `prompts` + `api_keys`。

##### 22. `WHartTest_MCP`（独立 FastMCP 工具服务器）
* **路径**：`WHartTest_MCP/`
* **职责**：提供两套鉴权保护的 MCP 服务：`WHartTest_tools.py`（8006，供外部 AI IDE/Agent 通过 REST API 读写平台项目与用例）和 `ms_mcp_api.py`（8007，AES 签名调用 MeterSphere 接口）。
* **对外接口**：MCP Streamable-HTTP/SSE（8006 / 8007），强制要求 `Authorization: Bearer <MCP_SHARED_TOKEN>`。

##### 23. `WHartTest_Vue`（前端单页应用）
* **路径**：`WHartTest_Vue/`
* **职责**：全平台可视化交互层，涵盖 10 个核心 Feature 目录（`api-testing`、`ui-automation`、`task-center`、`requirements`、`knowledge`、`langgraph`、`prompts`、`skills`、`testcase-templates`、`file-management`）及全局 Store/Router。
* **对外交互**：HTTP 调用 `/api/...`（Axios）；WS 连接 `/ws/ui/web/`、`/ws/heal/chat/`；SSE 流式消费 `/api/lg/chat/`、`/api/orchestrator/agent-loop/`。

---

### 2.2 核心模块依赖矩阵（Backend 关键域代表）

> 行 = 调用/依赖方，列 = 被依赖方；`✓` = 直接代码 import / 外键依赖，`↻` = 与对方存在双向依赖（循环引用）。

| 调用方 \ 被依赖方 | `projects` | `accounts` | `prompts` | `langgraph` | `orchestrator` | `knowledge` | `mcp_tools` | `skills` | `testcases` | `ui_auto` | `task_center` | `api_if` | `api_tc` | `httprunner` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`projects`** | — | ✓ | | | | | ↻ | ↻ | ↻ | ↻ | | ↻ | ↻ | |
| **`accounts`** | ↻ | — | ✓ | | | | | | | | | | | |
| **`requirements`** | ✓ | | ✓ | ✓ | | | | | | | | | | |
| **`knowledge`** | ✓ | | | ↻ | | — | | | | | | | | |
| **`prompts`** | | | — | | ↻ | | | | | | | | | |
| **`langgraph`** | ✓ | | ✓ | — | ↻ | ↻ | ✓ | ✓ | | | | | | |
| **`orchestrator`** | ✓ | | ↻ | ↻ | — | ✓ | ✓ | ✓ | | ↻ | | | | |
| **`testcases`** | ↻ | ✓ | ✓ | ✓ | ✓ | | ✓ | | — | ↻ | ↻ | | | |
| **`ui_automation`** | ↻ | | | | ↻ | | | ✓ | | — | ↻ | | | |
| **`task_center`** | ✓ | ✓ | | ✓ | ✓ | | | | ↻ | ↻ | — | | | |
| **`api_interfaces`** | ↻ | | | | | | | | | | | — | | ✓ |
| **`api_testcases`** | ↻ | | | | | | | | | | | ✓ | — | ✓ |
| **`api_sync`** | ↻ | | | | | | | | | | | ✓ | ↻ | |
| **`httprunner`** | | | | | | | | | | | | | | — |

---

### 2.3 模块依赖有向图（Mermaid）

> 图中红色虚线双箭头（`<-->`）明确标出了源码中真实存在的**双向/循环依赖**点。

```mermaid
flowchart LR
    Vue["WHartTest_Vue (前端 SPA)"] -->|HTTP / SSE / WS| Core["wharttest_django (路由/ASGI/权限)"]
    Actuator["WHartTest_Actuator (Playwright 客户端)"] <-->|WS + HTTP Upload| UIAuto["ui_automation"]
    MCP["WHartTest_MCP (8006/8007)"] -->|REST + API Key| Core
    WXHost["WHartTest_WeixinPluginHost (3001)"] <-->|HTTP Webhook| WX["weixin_integration"]

    Core --> Accounts["accounts (用户/RBAC)"]
    Core --> Projects["projects (租户锚点)"]

    Accounts <-->|统计/成员| Projects
    Accounts --> Prompts["prompts"]

    Req["requirements"] --> Projects
    Req --> Prompts
    Req --> LG["langgraph_integration"]

    KB["knowledge"] <-->|RAG/模型配置| LG
    KB --> Projects

    LG <-->|AgentLoop 互调| Orch["orchestrator_integration"]
    Orch <-->|内置指令常量| Prompts
    Orch --> KB
    Orch --> MCPTools["mcp_tools"]
    Orch --> Skills["skills"]
    Orch -->|HTTP /execute| Runner["skill_runner (独立沙箱容器)"]

    TC["testcases"] <-->|汇总统计| Projects
    TC --> LG
    TC --> Orch
    TC <-->|定时任务/自愈| TaskC["task_center"]
    TC <-->|AI 诊断| UIAuto
    TaskC <-->|WS 进度/自愈| UIAuto
    UIAuto <-->|routing 引入 HealChat| Orch

    ApiIf["api_interfaces"] <-->|模块树| ApiMod["api_modules"]
    ApiTC["api_testcases"] --> ApiIf
    ApiTC <-->|字段同步| ApiSync["api_sync"]
    ApiTask["api_testtasks"] --> ApiTC
    ApiIf --> HttpR["httprunner"]
    ApiTC --> HttpR
    HttpR --> ApiEnv["api_environments / api_functions / api_db"]

    WX --> LG
    WX --> Orch

    %% 标出关键双向循环依赖风格
    linkStyle 6,11,13,18,20,21,22,23,25,27 stroke:#e11d48,stroke-width:2px,stroke-dasharray: 4 3;
```

---

## 待确认清单

在进入 **阶段 3（调用关系与端到端链路追踪）~ 阶段 5（二次开发指引）** 之前，需要你确认以下 3 件事：

1. **阶段 3 端到端深度追踪的目标核心业务**（建议选 1~2 条你最想吃透或用于 Web3 二开的链路）：
   * 选项 A：**需求文档 → 章节拆分 → 6 维 AI 评审 / 用例生成**（`requirements` + `prompts` + `celery` + `langgraph/testcases`）
   * 选项 B：**AI 对话（Agent Loop + Blackboard）→ MCP / Skill 沙箱执行 → 用例入库**（`orchestrator_integration` + `mcp_tools` + `skill_runner`）
   * 选项 C：**Swagger/OpenAPI 导入拆分 → 接口用例生成 & HttpRunner 执行 → 接口同步**（`api_interfaces` + `api_testcases` + `api_sync` + `httprunner`）
   * 选项 D：**UI 自动化下发 / 自愈闭环**（`task_center` + `ui_automation` + `WHartTest_Actuator` + `orchestrator_integration`）
2. **关于 `WHartTest_MCP` 与 `docx-editor`**：你后续二次开发是否计划保留并使用 `ms_mcp_api`（MeterSphere 对接）和 `docx-editor`（在线文档协同），还是只保留核心测试与 AI 编排能力？
3. **Web3 扩展方向定位**：你计划把 Web3 能力（如 `Anvil Fork`、EIP-1193 审签、链上对账、PR Diff 一致性审查）主要以 **Skill/MCP 外挂方式** 接入，还是直接改造 `api_interfaces` / `ui_automation` / `WHartTest_Actuator` 的源码？

请确认以上方向，我确认后立即展开 **阶段 3~5** 的完整深度分析。
