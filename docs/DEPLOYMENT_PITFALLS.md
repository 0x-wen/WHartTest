# WHartTest 本地部署踩坑记录与环境配置指南（macOS / Apple Silicon ARM64）

本文档记录在 macOS（Apple Silicon ARM64 + Bash 3.2 + Docker Desktop）环境下本地构建部署 `WHartTest` 时遇到的真实问题、根因分析与已固化的修复方案，同时记录后续同步上游仓库的标准 Git 工作流。

---

## 一、 已踩坑点与固化修复清单

### 1. `run_compose.sh` 在 macOS 默认 Bash 3.2 下的 4 处兼容性问题
* **问题现象**：
  1. `load_env_file()` 使用 `source <(sed 's/\r$//' "$ENV_FILE")`，在 macOS 默认 Bash 3.2 下进程替换 `source <(...)` 静默失效，导致 `.env` 配置变量未导出到脚本环境。
  2. `compose_has_service()` 使用 `"${COMPOSE_CMD[@]}" ... config --services | grep -Fxq "$service_name"`，由于脚本开启了 `set -euo pipefail`，`grep -q` 匹配命中后立即关闭管道触发 `SIGPIPE (141)`，误判为“当前 compose 文件未启用 postgres 服务”。
  3. 中文标点紧跟未加花括号的变量（如 `"（$status）"`、`"写入 $ENV_FILE（..."`）在非 UTF-8 locale 下触发 `unbound variable` 报错。
  4. 空数组展开 `"${build_args[@]}"` / `"${pids[@]}"` 在 Bash 3.2 + `set -u` 下触发 `unbound variable`。
* **修复方案（已固化至 [run_compose.sh](../run_compose.sh)）**：
  * `load_env_file()` 改用 `mktemp` 临时文件中转 `source`。
  * `compose_has_service()` 先将 `config --services` 输出存入变量再管道 `grep -Fxq`。
  * 全部紧邻非 ASCII 标点的变量统一改为 `${VAR}` 花括号形式。
  * 数组展开统一使用 `${arr[@]+"${arr[@]}"}` 兼容写法。
  * 新增 `DOCKER_BUILD_PROXY` 支持，向 `docker compose build` 透传 `HTTP_PROXY` / `HTTPS_PROXY` 代理构建参数。

### 2. 基础镜像源测速命中 `daocloud` 后拉取返回 `401 Unauthorized`
* **问题现象**：`run_compose.sh` 自动探测测速选中 `docker.m.daocloud.io`，但构建时 `HEAD https://docker.m.daocloud.io/v2/library/python/manifests/3.11-slim` 返回 `401 Unauthorized`。
* **解决方案（在 `.env` 中显式固定可用镜像源）**：
  ```env
  DOCKER_PYTHON_BASE_IMAGE=docker.1ms.run/library/python:3.11-slim
  DOCKER_NODE_BASE_IMAGE=docker.1ms.run/library/node:20-alpine
  DOCKER_NODE_22_BASE_IMAGE=docker.1ms.run/library/node:22-alpine
  DOCKER_NGINX_BASE_IMAGE=docker.1ms.run/library/nginx:alpine
  DOCKER_POSTGRES_IMAGE=docker.1ms.run/library/postgres:16-alpine
  DOCKER_REDIS_IMAGE=docker.1ms.run/library/redis:7-alpine
  DOCKER_QDRANT_IMAGE=docker.1ms.run/qdrant/qdrant:latest
  ```
* **代理构建建议**：若本机已开启代理（如 `127.0.0.1:7897`），可在 `.env` 配置：
  ```env
  DOCKER_SOURCE_PROFILE=native
  DOCKER_APT_BASE_URL=https://mirrors.aliyun.com
  DOCKER_BUILD_PROXY=http://host.docker.internal:7897
  ```
  启动时带上代理环境变量：`http_proxy=http://127.0.0.1:7897 https_proxy=http://127.0.0.1:7897 no_proxy=localhost,127.0.0.1 ./run_compose.sh local up docker-compose.local.yml --ensure-db`。

### 3. `playwright.azureedge.net` 下载特定 ARM64 Chromium 返回 HTTP 400
* **问题现象**：构建 `WHartTest_Django` 安装 `@playwright/cli` 匹配的 Chromium（`154.0.8037.0 / linux-arm64`）时，`https://playwright.azureedge.net/...` 重定向后返回 `HTTP 400 GatewayServiceFileDetails Response is not in success state`。
* **修复方案（已固化至 [WHartTest_Django/Dockerfile](../WHartTest_Django/Dockerfile)）**：
  * 该步骤显式指定 `PLAYWRIGHT_DOWNLOAD_HOST=https://cdn.playwright.dev`，可正常重定向至 `storage.googleapis.com` 返回 HTTP 200。

### 4. `WHartTest_WeixinPluginHost` 在 ARM64 Alpine 下 `npm install` 编译失败
* **问题现象**：`node:22-alpine` 在 `linux/arm64` 下安装 `openclaw` 依赖 `tree-sitter-bash` 时没有预编译二进制，触发 `node-gyp` 源码编译，因容器缺少 Python 与 C++ 编译链报错退出。
* **修复方案（已固化至 [WHartTest_WeixinPluginHost/Dockerfile](../WHartTest_WeixinPluginHost/Dockerfile)）**：
  * 在 `npm install` 前增加 `RUN apk add --no-cache python3 make g++`。

### 5. Celery 5.4.0 与最新 `kombu 5.7.0` + `redis 5.2.0` 冲突导致“启动评审失败”
* **问题现象**：在需求管理页面点击 **启动评审** 时报错：
  `评审任务派发失败: Redis transport requires redis-py versions 6.1.0 or later. You have 5.2.0`
* **根因分析**：`requirements.txt` 锁定了 `celery==5.4.0` 与 `redis==5.2.0`，但未锁定 `kombu`。构建时安装了 `kombu==5.7.0`，而 `kombu>=5.7.0` 强制要求 `redis>=6.1.0`（与 `celery 5.4.0` 期望的 `redis<6.0.0` 矛盾）。
* **修复方案（已固化至 [WHartTest_Django/requirements.txt](../WHartTest_Django/requirements.txt)）**：
  * 在 `celery==5.4.0` 下显式锁定 `kombu==5.4.2`。
  * 若对已运行容器热修复：
    ```bash
    docker exec wharttest-backend /opt/venv/bin/python -m ensurepip
    docker exec wharttest-backend /opt/venv/bin/python -m pip install --no-cache-dir kombu==5.4.2
    docker restart wharttest-backend
    ```

### 6. 需求评审提示“用户未配置完整性/一致性等 6 个分析提示词”
* **问题现象**：初始化后直接执行需求评审报错：6 项专项分析均提示未配置提示词。
* **根因分析**：`init_default_prompts` 管理命令仅创建 `TEST_CASE_EXECUTION` 1 条提示词，而 6 项需求评审提示词及全部 15 条按用户隔离的默认模板位于 `prompts/default_templates/`，原设计需用户在前端 **AI 对话 → 提示词管理 → 初始化提示词** 手动触发。
* **修复方案（已固化至 [accounts/serializers.py](../WHartTest_Django/accounts/serializers.py) 与 [init_admin.py](../WHartTest_Django/accounts/management/commands/init_admin.py)）**：
  * 在 `UserSerializer.create`、`UserRegistrationSerializer.create` 以及 `init_admin` 中自动调用 `initialize_user_prompts(user, force_update=False, language="zh")`，新注册/后台新建/初始管理员账号均开箱即用拥有全套 15 条提示词（同时保留前端手动重初始化切换中英文的能力）。

---

## 二、 首次部署后必须知道的操作与权限说明

1. **新注册账号菜单栏为空**：
   * 自助注册账号默认无任何 Django RBAC 权限，侧边栏仅显示首页。
   * 请使用初始化生成的超级管理员账号登录（默认用户名 `admin`，密码见 `.env` 中 `DJANGO_ADMIN_PASSWORD`），或在后台 **系统管理 → 权限管理** 授权并将成员加入项目。
2. **初始化内置 Skills 与默认提示词**：
   * 容器 `entrypoint.sh` 默认仅执行 `migrate` 与 `init_admin`；首次启动后需执行一次：
     ```bash
     docker exec wharttest-backend python manage.py init_skills
     docker exec wharttest-backend python manage.py init_default_prompts
     ```
   * 二者均为幂等同步：不会影响你在 Web 端配置的 `LLMConfig` 或自定义 Skill/提示词（仅同步更新同名预置 Skill 内容与 `TEST_CASE_EXECUTION` 类型系统提示词，且保留预置 Skill 的 `is_active` 状态）。
3. **体验 AI 用例生成 & 知识库**：
   * **最小必填**：**系统管理 → 模型配置** 中添加并激活一个 OpenAI 兼容格式 LLM（仅看用例生成效果时无需配知识库）。
   * **知识库（Embedding）避坑**：若配置 **知识库管理 → 全局配置**：
     * 选 `OpenAI` 时，`api_base_url` 填前缀（如 `https://api.siliconflow.cn/v1`）；
     * 选 `自定义API (custom)` 时，`CustomAPIEmbeddings` 直接 `POST api_base_url`，必须填完整路径（如 `https://api.siliconflow.cn/v1/embeddings`）。

---

## 三、 个人仓库与上游仓库（Upstream）同步工作流

本仓库已配置双远程：
* `origin`: `git@github.com:0x-wen/WHartTest.git`（个人开发与二开主仓库）
* `upstream`: `git@github.com:MGdaasLab/WHartTest.git`（官方上游仓库）

日常同步上游更新的标准流程（先检查、再决定是否合并）：

```bash
# 1. 拉取上游最新提交（不直接改动当前代码）
git fetch upstream

# 2. 查看上游有哪些新提交与改动文件
git log HEAD..upstream/master --oneline
git diff --stat HEAD..upstream/master

# 3. 确认无误后合并到自己的分支（如有冲突，保留本地 Dockerfile/requirements/run_compose 修复）
git merge upstream/master

# 4. 推送到自己的 GitHub 仓库
git push origin master
```
