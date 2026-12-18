# WHartTest 二开规划、问题排查与改造方案 TodoList

> **文档定位**：记录自项目初始化以来的**原始平台目标、已核实的源码现状、架构评估结论与后续 AI 核心模块拆解计划**。  
> **战略调整结论（2026-12-19 更新）**：经过对需求评审、提示词管理、接口自动化与 UI 自动化底层的源码穿透，**已确认该平台对 Web3 AI-Native 测试平台二次开发的整体改造性价比低，不再作为主体平台重度二开**。后续工作重心转为：**只拆解学习其与 AI 强相关的工程实现思路**（Agent Loop、工具守护、Skill 沙箱、混合 RAG 检索），用于反哺自研/轻量组装的 Web3 AI-Native 测试平台方案。
>
> 关联文档：
> - [架构总览（阶段 1~2）](docs/ARCHITECTURE_PHASE1_2.md)
> - [调用链路与数据库调试指南（阶段 3~5）](docs/ARCHITECTURE_PHASE3_5.md)
> - [本地部署踩坑记录](docs/DEPLOYMENT_PITFALLS.md)

---

## 零、原始总需求与平台演进主线（为什么要改）

> 以下为前几轮讨论确立的原始核心诉求：不从零重复造轮子，基于 **WHartTest 现有工程底座**做二开，补齐 Web3 测试能力与 AI 质检闭环。

1. **阶段 1（需求/契约 → 标准化用例）**：支持从需求文档、OpenAPI、合约 ABI 分析产出统一规范、可读可维护的测试用例（明确区分 UI / API / Web3_Sign / 链上断言步骤），并能可靠服务下游自动化执行。
2. **阶段 2（代码变更感知 → 一致性预判）**：开发提交代码更新后，基于变更 Diff + AI Skill 提前分析与现有用例的冲突点/覆盖缺口（`CONFLICT` 建议修改用例、`GAP` 补齐用例、`SAFE` 精准回归）。
3. **阶段 3（AI Native 测试执行底座，去传统 PO 模式）**：
   - **UI 层混合执行 + 缓存降本**：摒弃脆性 PageObject，采用「动作缓存命中（0 Token） → 无障碍树 AI（Playwright MCP / Stagehand） → 视觉 AI（Midscene 私有化兜底）」逐级降级，跑通后回写缓存；
   - **Web3 全流程自动化**：通过 EIP-1193 Provider 注入 + ABI / EIP-712 解码 + AI 审签 Guard + Anvil Fork 快照回滚，解决钱包签名全流程自动化与链上状态/余额/API 三端对账；
   - **控制面与可观测性**：支持按分类（冒烟/回归/探索）筛选执行、执行中实时暂停与人工浏览器接管（Checkpoint 状态机）、输出全链路可视化日志与工具调用轨迹（NDJSON 事件流）。
4. **阶段 4（错因分诊 + 可插拔报告与推送）**：
   - 用例失败后先做归因分诊再人工介入：**真实 Bug** 推单不改用例、**UI 漂移** AI 自愈更新缓存不改用例、**业务变更** 生成修改建议 Diff 待人确认；
   - **Bug 推送（`BugSink`）** 与 **报告输出（`Reporter`）** 独立模块化（可自由切换飞书表格 / GitHub Issue、HTML / Markdown / PR 报告）。

---

## 一、P0 · 本轮摸底暴露的核心问题与完整改造方案

### 问题 1：需求模块拆分机制（影响下游测试用例生成上下文与效果）

#### 1.1 已核实的源码现状
- **拆分并非异步 AI 分析，而是同步纯规则切分**：
  - `POST /api/requirements/documents/{id}/split-modules/`（`WHartTest_Django/requirements/views.py:424-425`）同步调用 `RequirementModuleService.process_document_and_split()`（`services.py:1260-1297`），未调用 LLM。
- **PDF 按字数硬切导致上下文断裂**：
  - `normalize_split_level()`（`services.py:54-65`）仅对 `HEADING_SPLIT_DOCUMENT_TYPES = {"doc", "docx", "md"}` 默认按 `"h2"` 拆分；
  - PDF 走 `pypdf.PdfReader` 提取纯文本并按页加标（`services.py:387-425`），没有任何 Markdown 标题层级，最终必定落入 `"auto"` 分支走 `_split_by_character_length()`（`services.py:1779-1844`），按固定约 2000 字符向后找换行/句号切块。完整接口定义、状态流转或跨段规则极易被拦腰截断。
- **对上下游模块的真实影响**：
  - **对“需求评审”本身无影响**：6 维全面评审 `analyze_document_comprehensive()`（`services.py:3129-3200`）直接传入整篇 `document.content`，不按拆分模块送审；但 `start_review` 接口强制要求文档先进入 `ready_for_review`（`views.py:753-754`），人为制造了“必须先拆分并确认模块”的多余前置点击。
  - **对“生成用例”有直接依赖**：在「用例管理 -> 生成用例」（`WHartTest_Vue/src/components/testcase/GenerateCasesModal.vue:550-616` & `TestCaseManagementView.vue:566-593`）中，前端会拉取 `RequirementModule` 供勾选，并把选中模块的 `id`、`title`、`content` 拼接进 `requirementModuleSummary` 发给 AI 对话助手生成用例。切片上下文不全会直接拉低下游用例质量。

#### 1.2 落地改造方案（待实测用例生成后执行）
- **方案 A：把“拆模块”从需求评审流程中解绑（取消无意义门控）**
  - 放开 `WHartTest_Django/requirements/views.py` `start_review` 对 `ready_for_review` 的硬限制：文档上传解析完（`uploaded`）即可一键开启 6 维全面评审；将“拆分模块”降级为仅服务于超长文档分批生成用例的可选前置。
- **方案 B：升级文档解析器，保留标题层级与表格结构**
  - 替换 `requirements/services.py` 中的 `_extract_from_pdf()`：用能还原 Markdown 标题与表格结构的解析器（如 `pymupdf4llm` 或 `docling`）替代纯文本 `pypdf`，让 PDF 上传后也能提取出规范的 `# / ## / ###` 层级，走 `_split_by_heading_level()` 按业务模块自然切分。
- **方案 C：无标题文档语义分段 + 前置背景摘要继承**
  - 若文档确实缺乏标题层级，在 `ModuleSplitter` 中增加可选的 **LLM 目录结构识别模式**：先让轻量模型输出目录边界（模块名 + 章节起止锚点原文），按语义边界切分；
  - 对每个切出的 `RequirementModule` 增加**前置上下文摘要**（例如全局术语、所属主流程、相关状态前置条件），保证下游 `GenerateCasesModal` 单独勾选某 1~2 个模块生成用例时不会因“缺少上文”而漏测。
- **方案 D：前端用例生成支持“整篇 / 按模块”双模式**
  - 改造 `GenerateCasesModal.vue`：中短文档允许直接勾选“整篇需求文档直出用例”，不再强迫必须先拆分模块；长文档则按改造后的章节树勾选模块分批生成。

#### 1.3 待办 Checklist
- [ ] **优先实测**：在现有版本中分别用 Markdown 文档和 PDF 文档走完“拆分模块 → 勾选模块生成用例”，验证上下文残缺对实际生成用例效果的影响程度。
- [ ] 验证通过后，按上述方案 A~D 排期改造 `requirements/services.py`、`requirements/views.py` 及 `GenerateCasesModal.vue`。

---

### 问题 2：LLM 需求评审结果可信度不足（缺依据、评分主观、噪音高）

#### 2.1 已核实的源码现状
- **6 维并发盲人摸象**：`analyze_document_comprehensive()`（`services.py:3176-3225`）通过 `ThreadPoolExecutor(max_workers=3)` 并发发起 6 个独立无状态请求，把同一篇完整 `document.content` 分别配以 6 套通用专家 Prompt 跑一遍，6 维之间互不知道彼此上下文与已提问题。
- **评分无确定性公式**：6 个维度的 `overall_score` 完全由大模型自由推断生成，`_generate_comprehensive_report_v2()`（`services.py:3332-3385`）仅对成功维度求算术平均 `int(sum(valid_scores) / len(valid_scores))` 并按硬阈值映射 `overall_rating`（`>=90 excellent` / `>=80 good` / `>=70 average` / `>=60 needs_improvement` / `<60 poor`）。
- **未接入知识库（RAG）与领域规则**：WHartTest 的 Qdrant 知识库目前仅接入测试用例生成环节，`requirements/services.py` 需求评审全程零检索，导致模型不知道团队规范、接口标准和 Web3 业务约束，极易产生泛泛而谈或高达上百条的碎片噪音（如测试文档一次性输出 102 条 issue）。

#### 2.2 落地改造方案（4 步递增实现高可信评审）
- **方案 1：强制原文证据 + Python 代码级校验（Evidence-Gated Output）**
  - **Prompt 输出契约扩展**：要求每条 `issue` 必须包含以下字段，否则视为无效项：
    - `evidence_quote`：需求文档中的原文逐字摘录（如果是功能遗漏类问题，必须标明 `"MISSING"` 并附上最相关上下文段落的原文原句）；
    - `rule_id`：命中的具体检查项编号（或知识库规范条目标识）；
    - `impact`：不修复该问题在研发/联调/线上会引发的具体故障场景。
  - **后端防幻觉校验**：在 `services.py` 解析 LLM JSON 后增加原文校验函数——对非 `"MISSING"` 类的 `evidence_quote` 在 `document.content` 中执行去空白/子串模糊匹配；匹配不到的“模型脑补问题”直接丢弃或打标 `unverified` 且不计入扣分。
- **方案 2：Checklist 逐项判定 + 后端公式算分（消除玄学分数）**
  - 不再要求 LLM 输出拍脑袋的 `overall_score`，改为让 LLM 对预设的领域 **Checklist** 逐条输出结构化判定：`PASS` / `PARTIAL` / `FAIL` / `N/A` + 判定依据 + 原文引用。
  - 总分与通过结论由后端 Python 按确定性权重公式硬算（示例规则）：
    - 基础分 100 分；每个 `P0` 级 `FAIL` 扣 20 分（且直接触发“高风险/不通过”门禁标志）、`P1` `FAIL` 扣 8 分、`P2` `FAIL` 扣 3 分；`PARTIAL` 按半权重扣分；
    - 同一份文档重跑得分高度收敛，前端报告可直接溯源“因为命中了哪几条 P0/P1 Checklist 导致被扣成 61 分”。
- **方案 3：接入项目知识库（RAG）+ Web3 专项审查基线**
  - 在 `start_review` / `RequirementReviewEngine` 增加关联项目 `KnowledgeBase` 参数：
    - 在并发分析前，提取文档摘要/核心实体去 Qdrant 检索 Top-K 团队规范（如：API 鉴权与幂等规范、智能合约 ABI 与精度 `decimals` 规则、钱包签名防重放/滑点保护/Gas 异常兜底规范、历史线上故障复盘库）；
    - 将检索到的条款以 `【团队/领域参考规范（强制对照）】` 注入 6 维 Prompt，要求 AI 优先检查需求是否违背团队已有基准，并在 issue 中标明出处文档。
- **方案 4：将单轮 6 并发升级为 3 阶段评审流水线（抽取 → 并行核查 → Critic 裁决）**
  - **阶段 1（前置 1 次轻量调用）— 全局规格契约抽取**：先通读全文抽出结构化摘要（参与角色、核心状态机、关键接口/交易流、资金与边界假设），作为共享锚点同步注入给后续 6 个维度；
  - **阶段 2（并发执行）— 6 维专项 Checklist + RAG 检出**：各维度基于同一份规格锚点与各自视角找问题，输出带 `evidence_quote` 的候选列表；
  - **阶段 3（后置 1 次收口调用）— Critic / Judge 去重裁决**：汇总 6 维候选问题交给裁判 Prompt，执行两件事：① **语义去重与合并**（同一漏洞跨维度只保留最精准一条）；② **反驳与误报过滤**（对照原文剔除吹毛求疵、上下文已隐含说明的误报），将百余条碎片噪音收敛成 10~25 条高信噪比整改项。

#### 2.3 待办 Checklist
- [ ] 设计第一版 **Web3 + 通用软件需求评审 Checklist 模板**（区分 P0 一票否决项 / P1 重要项 / P2 建议项）。
- [ ] 改造 `prompts/default_templates/zh.py` 与 `requirements/services.py`：引入 `evidence_quote` 校验与 Checklist 公式算分逻辑。
- [ ] 打通 `requirements/services.py` 调用 `knowledge` 模块 Qdrant 检索接口（允许评审配置选择关联知识库）。
- [ ] 实现阶段 1（规格契约抽取）与阶段 3（Critic 去重裁决）节点，并对比改造前后“误报率与问题收敛数”。

---

### 问题 3：提示词管理作用域错位、入口隐蔽及规则与契约混写缺陷

#### 3.1 已核实的源码现状与使用痛点
- **入口过深、业务场景完全割裂（找不到、不知道在哪用）**：
  - 左侧导航栏没有独立的“提示词管理”菜单，实际入口隐藏在「系统管理 → LLM配置」右上角按钮（`WHartTest_Vue/src/features/langgraph/views/LlmConfigManagementView.vue:5-14`）及「LLM对话」顶部工具栏按钮（`ChatHeader.vue:39-44`）弹出的 `SystemPromptModal.vue` 中；
  - 需求管理与评审报告页（`SpecializedReportView.vue`）完全没有展示或跳转入口，用户发起评审或看报告时根本不知道提示词在哪里配置、也不知道每条提示词具体在哪个业务节点被调用。
- **作用域错位（项目共享文档 vs 用户私有提示词）**：
  - 需求文档与评审报告是项目级共享（`requirements/views.py:104-113`），`LLMConfig` 是全局共享（`requirements/llm_runtime.py:59`），唯独 6 维评审提示词存在用户私有的 `prompts_userprompt` 表中（`prompts/models.py:21-44`），且 `UserPromptViewSet` 严格按 `user=request.user` 过滤（`prompts/views.py:35-37`）；
  - 同项目成员查看他人跑的报告时无法看到对方实际使用的提示词，且历史报告未保存提示词快照，后续修改提示词会导致“历史报告与提示词对不上”。
- **业务规则与程序契约混写（易改坏导致入库失败）**：
  - `SystemPromptModal.vue` 允许用户整段编辑 `content`，但 6 维提示词将“检查标准/专家人设”与程序强依赖占位符 `{document}` 及 JSON 输出格式写在同一段文本里；用户随手改坏 JSON 字段或误删 `{document}` 会直接导致后端 `extract_json_from_response()` / `_to_score()` 解析失败（`requirements/services.py:2770-2781, 3033-3044`）。

#### 3.2 落地改造方案（待统一二开时实施）
- **方案 A：评审报告页实时透出提示词快照（方案 B 实现）**
  - **后端（零 DB 迁移）**：在 `requirements/services.py` 6 维分析结果写入 `ReviewReport.specialized_analyses` JSON 时同步记录 `prompt_used`（`{ name, content }`），使每版历史报告自带真实用到的提示词快照，项目全成员可见；
  - **前端**：在 `SpecializedReportView.vue` 左侧 6 维卡片上增加 `<a-popover position="right" trigger="hover">` 浮窗展示 `prompt_used`（限高滚动容器 + 复制按钮）；对历史老报告无快照字段的，兜底调用 `getPromptByType()`（`GET /api/prompts/user-prompts/by_type/?type=<dim>_analysis`，注意列表接口不返回 `content`）。
- **方案 B：提示词管理重构（作用域显性化 + 规则与契约分离）**
  - **统一归属与清晰调用链路地图**：将 6 维需求评审、用例执行等程序调用型提示词从个人 `UserPrompt` 升级为**项目级 / 全局级可配置模板**，在后台管理与前端列表明确标注每条提示词的“调用入口与生效场景”（如：`需求评审 · 完整性分析`），并在需求评审页面提供直接预览/配置跳转入口；
  - **契约保护隔离**：`{document}` 注入与输出 JSON Schema / Structured Output 由后端代码固化封装、禁止用户编辑；前端只开放“业务审查规则 / Web3 Checklist / 补充约束”编辑区域，彻底杜绝改错格式导致无法入库。

#### 3.3 待办 Checklist
- [ ] 在 `SpecializedReportView.vue` + `requirements/services.py` 落地报告 `prompt_used` 快照保存与卡片悬停 `<a-popover>` 展示（兼容老报告 fallback）。
- [ ] 规划独立的“提示词/规则中心”入口，并明确标注每条 Prompt 对应的调用阶段与模块归属。
- [ ] 将程序调用型评审提示词由用户级重构为项目级/全局级，同时拆分“可编辑业务规则”与“后端强固化 JSON Schema”。

---

## 二、P1 · 历史遗留清理与架构减负（待后续统一顺手处理）

- [ ] **清理废弃的逐模块评审路径**：在当前 `"specialized_200k_context"` 架构下，`start_comprehensive_review()`（`services.py:3990`）结尾仍调用 `_create_module_results()`（`services.py:4248-4288`），但报告字典已无 `"module_analyses"` 字段，导致 `requirements_modulereviewresult` 表永远为 0 行；老方法 `_analyze_modules_detailed()`（`services.py:3501`）也无人调用。后续确认无需“逐模块独立打分”后一并删除。
- [ ] **统一后端 `ReviewIssue` 入库与前端报告数据源**：后端 `_create_review_issues()`（`services.py:4224-4229`）会模糊匹配 `module_name` 并写入 `requirements_reviewissue.module_id`；但当前 `/requirements/:id/report` 路由实际挂载的 `WHartTest_Vue/src/features/requirements/views/SpecializedReportView.vue:184-202, 337-346` 直接读 `ReviewReport.specialized_analyses` JSON，完全没使用 `/requirements/issues/` 接口和 `module_id`；同时目录下老组件 `ReportDetailView.vue`、`ReviewReportView.vue` 已成未挂载死代码。后续二开若要做“问题确认/忽略/一键转用例”闭环，应统一切换为读写结构化 `ReviewIssue` 表并清理废弃组件。
- [ ] **评估 PDF / Markdown 嵌入式图片提取**：目前仅 Word 解析 `_extract_from_word()`（`services.py:464-522`）会提取图片写入 `requirements_documentimage` 用于多模态 Vision 评审，PDF（`_extract_from_pdf`）和 Markdown 均不提取图片。若后续 Web3 需求主要以 PDF/MD 含原型图/时序图形式提供，需补充图片提取链路。

---

## 三、接口与 UI 自动化底层核实结论（为什么放弃重度二开 WHartTest）

在深入检查接口与 UI 自动化模块源码后，确认两者**执行底座均非 AI Native**，只是在外围套了“AI 帮人填表”和“跑挂后离线修表”的壳子：

1. **接口自动化 = 网页版 Postman + HttpRunner 静态执行**
   - 底层由 `HttpRunner` 驱动（`WHartTest_Django/api_interfaces/runner.py:7-100`、`api_testcases/runner.py:6-94`），执行期 **0 AI**；
   - AI 仅用于生成阶段（`apiCaseGeneration.ts:79-98` + `interface_case_instructions.py:15-38`），拉起 Agent 调用 Skill 写库并试跑最多修复 5 次；
   - **Web3 不兼容点**：缺少原生 EIP-712 / Calldata 签名原语、交易上链等待与链上状态/RPC 对账断言，难以支撑复杂 Web3 DApp 联调与验证。
2. **UI 自动化 = 传统四层 PO 模型 + Playwright 静态回放 + 事后离线自愈**
   - 模型拆成 `UiModule → UiPage → UiElement(3组定位器) → UiPageSteps → UiTestCase`（`ui_automation/models.py`），运行时由 `WHartTest_Actuator/executor.py:1468-1481` 严格按静态 `locator_1 → locator_2 → locator_3` 尝试，**执行期同样 0 AI**（连验证码也是本地 `ddddocr`）；
   - AI 仅用于“生成录入”（`ui_generation_instructions.py:13-90`，用 134 行重规范驱动 Agent 当数据录入员把动作填进 PO 表）和“事后离线自愈”（`task_center/heal_tasks.py:1-27` + `self_heal_instructions.py`，失败后单起最长 30 分钟超时的 Agent 会话重新看 DOM 改表重跑）；
   - **维护与架构硬伤**：依旧背着极重的 PageObject 定位器资产包袱，无法做到轻量 Markdown 驱动和运行时混合降级（动作缓存 → Playwright MCP/Stagehand 无障碍树 → Midscene 视觉兜底），也无浏览器钱包 EIP-1193 注入与 AI 审签能力。

---

## 四、下一步拆解计划（仅聚焦 AI 强相关核心模块）

后续不再在传统测试表单模块耗费精力，**聚焦拆解 WHartTest 最有参考价值的 AI 工程设计思路**：

- [x] 本地 Docker Compose 环境部署、Skills/提示词初始化、注册自动初始化修复、DB/Redis/Qdrant 可视化连接配置
- [x] **需求与提示词模块源码摸底**（已看清：Sync 规则拆分 / 6 维并发无状态评审 / `UserPrompt` 作用域错位问题与改进方案）
- [x] **接口 / UI 自动化执行底座评估**（已确认底层为 HttpRunner + 4 层 PO Actuator，决策放弃主体二开）
- [ ] **重点拆解 1 · Agent 编排与工具防跑偏守护（`orchestrator_integration` + `langgraph_integration`）**
  - 研究 `agent_loop_view.py` 对话闭环、LangGraph Checkpoint 持久化、SSE 流式桥接，以及 `generation_guard.py`（通过会话标记动态挂载 Middleware 拦截工具漂移与参数篡改）的工程实现。
- [ ] **重点拆解 2 · Skill 隔离沙箱与安全护栏（`skill_runner` + `WHartTest_Skills`）**
  - 研究独立容器沙箱 `skill-runner`、命令白名单校验（`skill_exec_guard.py`）以及内置 `playwright-cli` / `browser-use` 等 Skill 的组织方式。
- [ ] **重点拆解 3 · 混合 RAG 知识库与上下文截断管理（`knowledge` + `requirements/context_limits.py`）**
  - 研究 Qdrant Dense + BM25 稀疏向量混合检索与切片召回效果，评估可直接借鉴到自研平台“需求/规范/历史缺陷知识库”的设计。
- [ ] **收敛最终行动路线**：吸收上述 AI 工程亮点，回归并推进独立轻量的 **Web3 AI-Native 测试平台**（Markdown 用例真源 + 混合 UI 缓存执行 + EIP-1193/AI 审签/Anvil + Checkpoint 暂停 + NDJSON 可观测 + 可插拔 `BugSink`/`Reporter`）。

---

## 五、可借鉴的完全开源 AI 测试与 Web3 基建项目清单（跳过闭源 SaaS）

> 用于替代重 PO / 网页版 Postman 底座，后续搭建自研 **Web3 AI-Native 测试平台**时直接按模块对标翻源码或复用：

### 1. AI-Native UI 执行与自愈层
- **`browserbase/stagehand`（MIT）**：基于 Playwright/CDP，重点借鉴 **`act` / `extract` / `observe` 三原语 + Action Cache（动作缓存）** 混合降级机制。
- **`web-infra-dev/midscene`（MIT）**：字节开源视觉 + YAML/自然语言驱动框架，重点借鉴其 **Playwright/Vitest 集成、视觉兜底缓存、私有化本地视觉模型接入**。
- **`microsoft/playwright-mcp`（Apache 2.0 生态）**：微软官方无障碍树 MCP，借鉴其 **Accessibility Snapshot 压缩喂给 LLM** 以大幅降低 Token 成本。
- **`magnitudedev/browser-agent`（Apache 2.0）**：视觉优先多 Agent 框架，借鉴其 **Planner / Executor 双 Agent 拆解结构**。
- **`antiwork/shortest`（MIT）**：极简自然语言 Playwright 测试框架，参考其极简 Runner 封装。

### 2. Web3 钱包与本地链沙盒层
- **`foundry-rs/foundry`（Anvil）**：Rust 本地以太坊节点，作为测试沙盒底座（主网 Fork、`evm_snapshot` / `evm_revert` 毫秒级回滚、`impersonate`）。
- **`Synthetixio/synpress` & `TenKeyLabs/dappwright`**：基于 Playwright 的开源 Web3 钱包扩展自动化插件（若需真实浏览器扩展弹窗交互可直接参考/复用）。

### 3. API 回归 & PR Diff 变更感知层（对应阶段 2）
- **`keploy/keploy`（Apache 2.0 核心）**：eBPF 无侵入录制真实流量自动生成 API 回归用例与 Mock 依赖。
- **`The-PR-Agent/pr-agent`（Apache 2.0）**：社区开源版 PR 自动审查 Agent，重点借鉴其 **`git diff` 抓取切分 + PR 评论区结构化回写机制**，用来构建代码变更 vs Markdown 用例一致性预判 Skill。
- **`qodo-ai/qodo-cover`（AGPL-3.0，已归档）**：仅参考其 **“跑测试 → 读覆盖率缺口 → 迭代提示 LLM 补用例”** 闭环思路。

### 4. 源码阅读优先级建议
- [ ] **UI 执行底座**：`stagehand` + `midscene`
- [ ] **Web3 沙盒与钱包**：`foundry` (Anvil) + `synpress`
- [ ] **API 回归**：`keploy`
- [ ] **PR Diff 分析 + Agent 守护**：`pr-agent` + `WHartTest/orchestrator_integration`
