## ADDED Requirements

### Requirement: 提供环境检查清单

文档必须提供一个完整的环境检查清单，让读者在开始之前确认所需工具已安装。

#### Scenario: 检查必需工具
- **WHEN** 读者准备开始配置项目
- **THEN** 文档必须提供检查命令和预期输出：
  - Docker：`docker --version`（需要 Docker 20.10+）
  - Docker Compose：`docker compose version`（需要 v2.0+）
  - Git：`git --version`
  - 可选：Python 3.10+（仅在需要本地开发时）

#### Scenario: 处理工具未安装的情况
- **WHEN** 读者发现某个工具未安装或版本过旧
- **THEN** 文档必须提供各平台的安装指南链接：
  - macOS：使用 Homebrew 安装
  - Windows：使用 Docker Desktop
  - Linux：使用包管理器或官方脚本

#### Scenario: 选择开发模式
- **WHEN** 读者需要决定使用 Docker 还是本地开发
- **THEN** 文档必须清晰说明两种模式：
  - **模式 A（推荐）**：完全使用 Docker，不需要本地 Python 环境
  - **模式 B**：Docker 运行数据库，本地运行 backend 代码（便于调试）
  并说明各自的优缺点

### Requirement: 提供 Docker 模式的完整启动流程

文档必须提供使用 Docker Compose 运行整个项目的详细步骤。

#### Scenario: 克隆项目并配置环境变量
- **WHEN** 读者开始配置项目
- **THEN** 文档必须提供完整步骤：
  1. 克隆仓库：`git clone <repo_url>`
  2. 进入目录：`cd fastapi-product-start`
  3. 查看 .env 文件：说明主要配置项（数据库密码、超级用户等）
  4. 修改必要的配置（或使用默认值快速开始）

#### Scenario: 首次启动项目
- **WHEN** 读者第一次运行项目
- **THEN** 文档必须提供命令和详细解释：
  - 运行：`docker compose up -d`
  - 解释每个容器的启动过程和日志输出
  - 说明首次启动可能需要较长时间（下载镜像、构建等）
  - 查看状态：`docker compose ps`，确保所有容器都是 "Up" 状态

#### Scenario: 等待服务就绪
- **WHEN** 容器启动后需要等待服务初始化
- **THEN** 文档必须说明：
  - Backend 需要等待数据库就绪并运行迁移
  - 可以通过日志确认：`docker compose logs backend`
  - 看到 "Application startup complete" 表示就绪

#### Scenario: 验证项目运行
- **WHEN** 读者想确认项目成功运行
- **THEN** 文档必须提供验证步骤：
  - 访问 API 文档：http://localhost:8000/docs
  - 访问前端：http://localhost:5173
  - 使用默认超级用户登录（从 .env 读取账号密码）
  - 测试 API 端点：创建一个测试 item

### Requirement: 提供本地开发模式的配置流程

文档必须提供本地运行 backend 代码的详细步骤，适合需要断点调试的场景。

#### Scenario: 安装本地 Python 环境
- **WHEN** 读者选择本地开发模式
- **THEN** 文档必须提供步骤：
  1. 确认 Python 版本：`python --version`（需要 3.10+）
  2. 进入 backend 目录：`cd backend`
  3. 安装 uv：提供安装命令
  4. 创建虚拟环境和安装依赖：`uv sync`
  5. 激活虚拟环境：`source .venv/bin/activate`

#### Scenario: 配置 IDE
- **WHEN** 读者使用 VS Code 或 PyCharm 开发
- **THEN** 文档必须说明：
  - 选择 Python 解释器：`backend/.venv/bin/python`
  - VS Code 会自动识别 .venv 目录
  - 配置调试启动项（项目已包含 .vscode/launch.json）

#### Scenario: 本地运行 backend
- **WHEN** 读者想在本地运行 backend 服务
- **THEN** 文档必须提供步骤：
  1. 先启动数据库：`docker compose up -d postgres`
  2. 修改 .env 中的 POSTGRES_SERVER 为 localhost
  3. 运行迁移：`alembic upgrade head`
  4. 启动服务：`fastapi dev app/main.py`
  5. 访问 http://localhost:8000/docs 验证

#### Scenario: 混合模式调试
- **WHEN** 读者想调试 backend 但前端用 Docker
- **THEN** 文档必须说明：
  - 启动数据库和前端：`docker compose up -d postgres frontend`
  - 本地运行 backend（上述步骤）
  - 确保前端能访问本地 backend（CORS 配置）

### Requirement: 提供常见问题排查指南

文档必须预见并解答读者可能遇到的常见问题。

#### Scenario: 端口被占用
- **WHEN** 读者启动 Docker 时报错端口已被占用
- **THEN** 文档必须提供解决方案：
  - 检查占用端口的进程：`lsof -i :5432` 或 `netstat -ano | findstr :5432`
  - 停止冲突的服务或修改 compose.yml 中的端口映射
  - 说明常见冲突：本地 PostgreSQL、MySQL 等

#### Scenario: Docker 镜像下载失败
- **WHEN** 读者在国内网络环境下载镜像缓慢或失败
- **THEN** 文档必须提供方案：
  - 配置 Docker 镜像加速器（阿里云、DaoCloud 等）
  - 提供配置步骤和验证方法

#### Scenario: 数据库连接失败
- **WHEN** Backend 无法连接数据库
- **THEN** 文档必须提供排查步骤：
  1. 确认数据库容器运行：`docker compose ps postgres`
  2. 检查日志：`docker compose logs postgres`
  3. 验证连接参数：检查 .env 文件配置
  4. 测试连接：使用 psql 或数据库客户端手动连接
  5. 检查网络：`docker compose exec backend ping postgres`

#### Scenario: 权限错误（Linux）
- **WHEN** Linux 用户遇到 Docker 权限错误
- **THEN** 文档必须说明：
  - 原因：当前用户不在 docker 组
  - 解决：`sudo usermod -aG docker $USER`，然后重新登录
  - 临时方案：使用 `sudo docker compose up -d`

#### Scenario: 虚拟环境无法激活
- **WHEN** 本地开发时无法激活 .venv
- **THEN** 文档必须提供不同 shell 的激活命令：
  - Bash/Zsh：`source .venv/bin/activate`
  - Fish：`source .venv/bin/activate.fish`
  - Windows CMD：`.venv\Scripts\activate.bat`
  - Windows PowerShell：`.venv\Scripts\Activate.ps1`

### Requirement: 提供下一步学习指引

文档必须在读者成功运行项目后，提供后续学习和探索的方向。

#### Scenario: 理解项目结构
- **WHEN** 读者想了解代码组织方式
- **THEN** 文档必须指引到项目结构文档（如 PROJECT_STRUCTURE_ZH.md），说明关键目录的作用

#### Scenario: 学习 FastAPI 开发
- **WHEN** 读者想开始修改代码
- **THEN** 文档必须提供学习路径：
  - 查看 backend/README.md 了解开发工作流
  - 阅读 FastAPI 官方教程
  - 尝试修改现有 API 端点
  - 添加新的数据模型和 API

#### Scenario: 运行测试
- **WHEN** 读者想验证代码更改
- **THEN** 文档必须说明如何运行测试：
  - Docker 模式：`docker compose exec backend pytest`
  - 本地模式：`pytest` 或 `bash scripts/test.sh`

#### Scenario: 探索高级功能
- **WHEN** 读者想了解更多项目功能
- **THEN** 文档必须列出可探索的方向：
  - 数据库迁移（Alembic）
  - 认证和权限系统
  - 邮件发送（Mailcatcher）
  - 前端开发（React + TypeScript）
  - 部署到生产环境

### Requirement: 提供快速参考卡片

文档必须在末尾提供一个快速参考卡片，汇总最常用的命令。

#### Scenario: 快速查找常用命令
- **WHEN** 读者忘记某个命令
- **THEN** 文档必须提供分类清晰的命令清单：
  - **Docker 操作**：
    - 启动：`docker compose up -d`
    - 停止：`docker compose down`
    - 重启：`docker compose restart`
    - 查看日志：`docker compose logs -f`
  - **数据库操作**：
    - 进入数据库：`docker compose exec postgres psql -U postgres -d app`
    - 运行迁移：`docker compose exec backend alembic upgrade head`
  - **开发操作**：
    - 运行测试：`docker compose exec backend pytest`
    - 重建镜像：`docker compose build`
    - 清理重启：`docker compose down -v && docker compose up -d`

#### Scenario: 快速解决问题
- **WHEN** 读者遇到常见问题
- **THEN** 文档必须提供故障速查表：
  | 问题 | 可能原因 | 解决方案 |
  |------|----------|----------|
  | 容器无法启动 | 端口冲突 | 检查端口占用或修改配置 |
  | 数据库连接失败 | 容器未就绪 | 等待几秒或查看数据库日志 |
  | API 返回 500 错误 | 数据库未迁移 | 运行 alembic upgrade head |
  | 前端无法访问 API | CORS 配置 | 检查 .env 中的 BACKEND_CORS_ORIGINS |
