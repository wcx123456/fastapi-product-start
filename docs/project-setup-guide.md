# 项目初始化完整指南

> **适用版本**: Docker Compose v2, Python 3.10+, uv 0.5+
> **创建日期**: 2026-01-29
> **最后更新**: 2026-01-29
> **前置阅读**: 建议先阅读 [technology-stack-rationale.md](./technology-stack-rationale.md) 了解技术选型背景

本文档提供从零开始运行本项目的完整步骤，包括环境检查、工具安装、项目配置和常见问题排查。

## 目录

- [环境检查清单](#环境检查清单)
- [选择开发模式](#选择开发模式)
- [模式 A：Docker 模式（推荐）](#模式-adocker-模式推荐)
- [模式 B：本地开发模式](#模式-b本地开发模式)
- [常见问题排查](#常见问题排查)
- [下一步学习指引](#下一步学习指引)
- [快速参考卡片](#快速参考卡片)

---

## 环境检查清单

在开始之前，请检查以下工具是否已安装。

### 必需工具

#### 1. Git

```bash
# 检查是否已安装
git --version

# 预期输出
git version 2.x.x
```

**如果未安装**：
- macOS: `brew install git` 或 [下载 installer](https://git-scm.com/download/mac)
- Windows: [下载 Git for Windows](https://git-scm.com/download/win)
- Linux: `sudo apt install git` 或 `sudo yum install git`

#### 2. Docker 和 Docker Compose

```bash
# 检查 Docker
docker --version
# 预期输出：Docker version 20.10+ 或更高

# 检查 Docker Compose
docker compose version
# 预期输出：Docker Compose version v2.0+ 或更高
```

**如果未安装**：

**macOS**:
```bash
# 使用 Homebrew
brew install --cask docker

# 或下载 Docker Desktop
# https://www.docker.com/products/docker-desktop/
```

**Windows**:
- 下载并安装 [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
- 需要启用 WSL 2（Windows Subsystem for Linux 2）

**Linux**:
```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER  # 添加当前用户到 docker 组
# 重新登录以使组权限生效

# 验证
docker run hello-world
```

### 可选工具（仅本地开发模式需要）

#### 3. Python 3.10 或更高版本（可选）

```bash
# 检查 Python 版本
python --version
# 或
python3 --version

# 预期输出：Python 3.10.x 或更高
```

**如果版本过低或未安装**：

参考 [python-environment-comparison.md](./python-environment-comparison.md) 中的解决方案：
- 方案 1（推荐）：使用 Docker 模式，无需本地 Python
- 方案 2：安装 pyenv 管理 Python 版本
- 方案 3：使用 conda 创建 Python 3.10 环境

---

## 选择开发模式

本项目支持两种开发模式，根据你的需求选择：

### 对比表格

| 特性 | 模式 A：Docker 模式 | 模式 B：本地开发模式 |
|------|------------------|------------------|
| **难度** | ⭐ 简单 | ⭐⭐ 中等 |
| **环境要求** | 仅需 Docker | 需要 Python 3.10+, uv |
| **启动时间** | 首次较慢（下载镜像）| 快速 |
| **代码提示** | 受限（需配置） | ✅ 完整支持 |
| **断点调试** | 需额外配置 | ✅ 原生支持 |
| **环境一致性** | ✅ 与生产完全一致 | ⚠️ 依赖本地环境 |

### 推荐决策

```
你的目的是什么？
│
├─ 快速运行看效果
│  └─ 选择 模式 A（Docker）
│
├─ 学习项目代码结构
│  └─ 选择 模式 A（Docker），然后用编辑器浏览代码
│
├─ 开发新功能，需要断点调试
│  └─ 选择 模式 B（本地开发）
│
└─ 测试部署或 CI/CD
   └─ 选择 模式 A（Docker）
```

---

## 模式 A：Docker 模式（推荐）

### 步骤 1：克隆项目

```bash
# 克隆仓库（替换为实际的 Git 地址）
git clone <repository_url>

# 进入项目目录
cd fastapi-product-start

# 查看目录结构
ls -la
```

**预期输出**：

```
drwxr-xr-x   backend/
drwxr-xr-x   frontend/
-rw-r--r--   compose.yml
-rw-r--r--   .env
-rw-r--r--   README.md
...
```

### 步骤 2：配置环境变量

```bash
# 查看 .env 文件
cat .env
```

**关键配置说明**：

```bash
# 项目名称
PROJECT_NAME=FastAPI Project
STACK_NAME=fastapi-project

# 域名（本地开发可以保持默认）
DOMAIN=localhost
FRONTEND_HOST=http://localhost:5173

# 数据库配置
POSTGRES_USER=postgres
POSTGRES_PASSWORD=changethis  # ⚠️ 生产环境务必修改！
POSTGRES_DB=app

# 超级用户（首次启动会创建）
FIRST_SUPERUSER=admin@example.com
FIRST_SUPERUSER_PASSWORD=changethis  # ⚠️ 生产环境务必修改！

# 安全密钥
SECRET_KEY=changethis  # ⚠️ 生产环境务必修改！
```

**快速开始可以保持默认值**，但如果你想自定义：

```bash
# 修改数据库密码
# macOS/Linux
sed -i '' 's/POSTGRES_PASSWORD=changethis/POSTGRES_PASSWORD=your_secure_password/' .env

# 或手动编辑
vi .env
# 或
code .env  # 使用 VS Code
```

### 步骤 3：首次启动

```bash
# 启动所有服务（后台运行）
docker compose up -d
```

**首次启动会较慢**（约 3-5 分钟），因为需要：
1. 下载镜像（postgres:18, python:3.10 等）
2. 构建 backend 和 frontend 镜像
3. 初始化数据库
4. 运行数据库迁移

**查看启动进度**：

```bash
# 实时查看日志
docker compose logs -f

# 只看 backend 日志
docker compose logs -f backend

# 按 Ctrl+C 退出日志查看
```

**成功启动的标志**：

```
backend-1   | INFO:     Application startup complete.
frontend-1  | Server listening on http://0.0.0.0:80
db-1        | database system is ready to accept connections
```

### 步骤 4：验证服务运行

```bash
# 检查所有容器状态
docker compose ps
```

**预期输出**：

```
NAME                       STATUS              PORTS
fastapi...backend-1        running             0.0.0.0:8000->8000/tcp
fastapi...frontend-1       running             0.0.0.0:5173->80/tcp
fastapi...db-1             running             0.0.0.0:5432->5432/tcp
```

所有服务的 `STATUS` 都应该是 `running`。

### 步骤 5：访问应用

打开浏览器，访问以下地址：

#### 1. API 交互式文档（Swagger UI）

```
http://localhost:8000/docs
```

**你会看到**：
- 所有 API 端点列表
- 可以直接在浏览器中测试 API

#### 2. 前端应用

```
http://localhost:5173
```

**登录信息**（来自 .env）：
- 邮箱：`admin@example.com`
- 密码：`changethis`

#### 3. 数据库管理工具（Adminer）

```
http://localhost:8080
```

**登录信息**：
- 系统：PostgreSQL
- 服务器：db
- 用户名：postgres
- 密码：changethis
- 数据库：app

### 步骤 6：测试 API

在 API 文档页面（http://localhost:8000/docs）：

1. 点击 `POST /api/v1/login/access-token`
2. 点击 "Try it out"
3. 填入登录信息：
   ```json
   {
     "username": "admin@example.com",
     "password": "changethis"
   }
   ```
4. 点击 "Execute"
5. 查看响应，应该包含 `access_token`

### 停止服务

```bash
# 停止所有服务（保留容器和数据）
docker compose stop

# 停止并删除容器（数据保留）
docker compose down

# 停止并删除容器和数据（⚠️ 数据会丢失！）
docker compose down -v
```

---

## 模式 B：本地开发模式

**适用场景**：
- 需要使用 IDE 的断点调试功能
- 需要频繁修改代码并快速测试
- 想要完整的 IDE 代码提示和补全

**架构**：
- 数据库：Docker 容器运行
- Backend：本地 Python 环境运行
- Frontend：Docker 容器运行（或本地 npm运行）

### 步骤 1-2：同 Docker 模式

克隆项目并配置 .env（参考上文）。

### 步骤 3：确保 Python 版本正确

```bash
# 检查 Python 版本
python --version  # 或 python3 --version

# 如果版本低于 3.10，参考以下方案：
```

**Python 版本过低的解决方案**：

详见 [python-environment-comparison.md](./python-environment-comparison.md)，这里快速概括：

```bash
# 方案 1：使用 pyenv（推荐）
brew install pyenv
pyenv install 3.10
pyenv local 3.10
python --version  # 应显示 3.10.x

# 方案 2：使用 conda
conda create -n fastapi-project python=3.10
conda activate fastapi-project
```

### 步骤 4：安装 uv

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# 或使用 pip
pip install uv

# 验证安装
uv --version
```

### 步骤 5：配置 Backend 环境

```bash
# 进入 backend 目录
cd backend

# 创建虚拟环境和安装依赖（一条命令）
uv sync

# 激活虚拟环境
source .venv/bin/activate  # macOS/Linux
# 或
.venv\Scripts\activate.bat  # Windows CMD
```

**预期输出**：

```
Creating virtualenv at: .venv
Resolved 50 packages in 1.5s
Installed 50 packages in 2.3s
```

### 步骤 6：启动数据库（使用 Docker）

```bash
# 返回项目根目录
cd ..

# 只启动数据库容器
docker compose up -d db

# 查看数据库日志
docker compose logs -f db
# 看到 "database system is ready" 即可按 Ctrl+C 退出
```

### 步骤 7：配置数据库连接

本地开发时，需要修改 .env 中的数据库主机：

```bash
# 修改 POSTGRES_SERVER
# Docker 模式：POSTGRES_SERVER=db
# 本地模式：POSTGRES_SERVER=localhost

# macOS/Linux
sed -i '' 's/POSTGRES_SERVER=db/POSTGRES_SERVER=localhost/' .env

# 或手动编辑 .env 文件
```

### 步骤 8：运行数据库迁移

```bash
cd backend

# 确保虚拟环境已激活（命令提示符前有 (.venv)）
# 如果没有，运行：source .venv/bin/activate

# 运行迁移
alembic upgrade head

# 预期输出
# INFO  [alembic.runtime.migration] Running upgrade  -> xxxx, initial
```

### 步骤 9：创建初始数据

```bash
# 创建超级用户和初始数据
python -m app.initial_data

# 预期输出
# Creating initial data
# Initial data created
```

### 步骤 10：启动 Backend 开发服务器

```bash
# 使用 FastAPI 开发模式（支持热重载）
fastapi dev app/main.py

# 预期输出
# INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
# INFO:     Started reloader process
# INFO:     Started server process
# INFO:     Application startup complete.
```

### 步骤 11：配置 IDE

#### VS Code

VS Code 会自动检测 `.venv` 目录：

1. 打开项目：`code .`
2. VS Code 提示："检测到虚拟环境，是否选择为 Python 解释器？"
3. 点击 "是"

**验证**：
- 打开任意 `.py` 文件
- 尝试 import FastAPI，应该有代码提示
- 按住 Cmd/Ctrl 点击 `FastAPI` 可以跳转到定义

**配置断点调试**：

项目已包含 `.vscode/launch.json`，直接使用：

1. 在代码中设置断点（点击行号左侧）
2. 按 F5 启动调试
3. 访问 API，断点会被触发

#### PyCharm

1. 打开项目
2. File → Settings → Project → Python Interpreter
3. 添加解释器 → 现有环境 → 选择 `backend/.venv/bin/python`
4. 配置运行配置：
   - Script path: `backend/app/main.py`
   - Parameters: 留空
   - Working directory: `backend/`

### 步骤 12：访问和测试

同 Docker 模式，访问：
- API 文档：http://localhost:8000/docs
- 使用超级用户登录测试

**优势**：
- 修改代码后自动重载（热重载）
- 可以设置断点调试
- 完整的 IDE 支持

### 混合模式：本地 Backend + Docker Frontend

```bash
# 启动数据库和前端
docker compose up -d db frontend

# 本地运行 backend（上述步骤）
cd backend
source .venv/bin/activate
fastapi dev app/main.py
```

**注意 CORS 配置**：

确保 .env 中允许本地访问：

```bash
BACKEND_CORS_ORIGINS=http://localhost,http://localhost:5173,http://localhost:8000
```

---

## 常见问题排查

### 问题 1：端口被占用

**症状**：

```
Error response from daemon: Ports are not available:
listen tcp 0.0.0.0:5432: bind: address already in use
```

**原因**：本地已有 PostgreSQL/MySQL 在运行，占用了 5432 或 3306 端口。

**解决方案**：

**方案 A：停止本地数据库**

```bash
# macOS
brew services stop postgresql
brew services stop mysql

# Linux
sudo systemctl stop postgresql
sudo systemctl stop mysql
```

**方案 B：修改端口映射**

编辑 `compose.yml`：

```yaml
services:
  db:
    ports:
      - "5433:5432"  # 本地 5433 → 容器 5432
```

然后修改 .env：

```bash
POSTGRES_PORT=5433
```

### 问题 2：Docker 镜像下载慢或失败

**症状**：

```
ERROR: error pulling image configuration: Get "https://registry-1.docker.io/...":
dial tcp: lookup registry-1.docker.io: i/o timeout
```

**原因**：国内网络访问 Docker Hub 可能较慢。

**解决方案**：配置镜像加速器

编辑 `~/.docker/daemon.json`（如果不存在则创建）：

```json
{
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://hub-mirror.c.163.com"
  ]
}
```

重启 Docker：

```bash
# macOS/Windows：重启 Docker Desktop

# Linux
sudo systemctl restart docker
```

### 问题 3：Backend 无法连接数据库

**症状**：

```
sqlalchemy.exc.OperationalError: could not connect to server:
Connection refused
```

**排查步骤**：

```bash
# 1. 确认数据库容器运行
docker compose ps db
# STATUS 应该是 running

# 2. 查看数据库日志
docker compose logs db
# 应该看到 "database system is ready"

# 3. 测试网络连接
docker compose exec backend ping db
# 应该能 ping 通

# 4. 验证连接参数
cat .env | grep POSTGRES
# 确认 POSTGRES_SERVER、POSTGRES_PORT 等配置正确

# 5. 手动测试连接
docker compose exec db psql -U postgres -d app -c "SELECT 1;"
# 应该返回 1
```

### 问题 4：权限错误（Linux）

**症状**：

```
Got permission denied while trying to connect to the Docker daemon socket
```

**原因**：当前用户不在 `docker` 组。

**解决方案**：

```bash
# 添加当前用户到 docker 组
sudo usermod -aG docker $USER

# 重新登录以使组权限生效
# 或运行
newgrp docker

# 验证
docker ps  # 不应该需要 sudo
```

### 问题 5：虚拟环境无法激活

**症状**：

```bash
source .venv/bin/activate
# bash: .venv/bin/activate: No such file or directory
```

**原因**：虚拟环境未创建成功。

**解决方案**：

```bash
# 重新创建虚拟环境
cd backend
rm -rf .venv  # 删除旧的（如果有）
uv sync       # 重新创建

# 如果 uv sync 失败，检查 Python 版本
python --version  # 应该是 3.10 或更高
```

---

## 下一步学习指引

### 1. 理解项目结构

阅读 [PROJECT_STRUCTURE_ZH.md](../PROJECT_STRUCTURE_ZH.md) 了解：
- `backend/app/` 目录结构
- API 路由组织方式
- 数据模型定义位置

### 2. 学习 FastAPI 开发

**官方教程**：
- [FastAPI 官方文档](https://fastapi.tiangolo.com/tutorial/)
- [SQLModel 教程](https://sqlmodel.tiangolo.com/tutorial/)

**尝试修改代码**：

```bash
# 1. 打开 backend/app/api/routes/items.py
# 2. 修改一个端点的返回消息
# 3. 访问 http://localhost:8000/docs 查看变化
# 4. 修改会自动重载（热重载）
```

### 3. 运行测试

```bash
# Docker 模式
docker compose exec backend pytest

# 本地模式
cd backend
source .venv/bin/activate
pytest

# 查看测试覆盖率
pytest --cov=app
```

### 4. 数据库操作

```bash
# 查看当前迁移状态
docker compose exec backend alembic current

# 创建新的迁移
docker compose exec backend alembic revision -m "add new column"

# 查看迁移历史
docker compose exec backend alembic history

# 回滚到上一个版本
docker compose exec backend alembic downgrade -1
```

### 5. 探索前端

```bash
# 进入前端目录
cd frontend

# 安装依赖（如果本地开发）
npm install

# 启动开发服务器
npm run dev
```

前端使用：
- React + TypeScript
- Vite（构建工具）
- TanStack Query（数据获取）
- Tailwind CSS + shadcn/ui（UI 组件）

### 6. 部署到生产环境

阅读 [deployment.md](../deployment.md) 了解：
- 使用 Docker Compose 部署
- Traefik 反向代理配置
- HTTPS 证书自动续期
- CI/CD 配置

---

## 快速参考卡片

### 常用命令

```bash
# === Docker 模式 ===

# 启动所有服务
docker compose up -d

# 查看日志
docker compose logs -f

# 停止服务
docker compose down

# 重启服务
docker compose restart

# 重建镜像
docker compose build

# 完全重置（删除数据）
docker compose down -v && docker compose up -d

# === Backend 操作 ===

# 进入 backend 容器
docker compose exec backend bash

# 运行测试
docker compose exec backend pytest

# 数据库迁移
docker compose exec backend alembic upgrade head

# 创建超级用户
docker compose exec backend python -m app.initial_data

# === 数据库操作 ===

# 进入数据库
docker compose exec db psql -U postgres -d app

# 备份数据库
docker compose exec db pg_dump -U postgres app > backup.sql

# 恢复数据库
docker compose exec -T db psql -U postgres app < backup.sql

# === 本地开发模式 ===

# 激活虚拟环境
source backend/.venv/bin/activate

# 启动开发服务器
cd backend && fastapi dev app/main.py

# 安装新依赖
uv add package-name

# 删除依赖
uv remove package-name
```

### 故障速查表

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| **容器无法启动** | 端口冲突 | 检查 `docker compose ps`，修改端口或停止冲突服务 |
| **数据库连接失败** | 容器未就绪 | 等待数秒或查看 `docker compose logs db` |
| **API 返回 500** | 数据库未迁移 | 运行 `docker compose exec backend alembic upgrade head` |
| **前端无法访问 API** | CORS 配置 | 检查 `.env` 中的 `BACKEND_CORS_ORIGINS` |
| **虚拟环境激活失败** | 路径错误或未创建 | 运行 `cd backend && uv sync` |
| **镜像下载慢** | 网络问题 | 配置 Docker 镜像加速器 |
| **权限错误（Linux）** | 不在 docker 组 | `sudo usermod -aG docker $USER` 并重新登录 |

### 关键文件位置

| 文件 | 作用 |
|------|------|
| `.env` | 环境变量配置（数据库密码、超级用户等） |
| `compose.yml` | Docker Compose 服务定义 |
| `backend/pyproject.toml` | Python 依赖和项目配置 |
| `backend/app/main.py` | FastAPI 应用入口 |
| `backend/app/api/routes/` | API 路由定义 |
| `backend/app/models/` | 数据模型 |
| `backend/alembic/versions/` | 数据库迁移文件 |
| `frontend/src/` | 前端源代码 |

---

## 总结

### 推荐的学习路径

1. **第一天**：Docker 模式快速启动，访问 API 文档，了解整体架构
2. **第二天**：阅读项目结构文档，理解代码组织方式
3. **第三天**：尝试修改一个简单的 API 端点，观察热重载
4. **第四天**：配置本地开发环境，使用 IDE 调试功能
5. **第五天**：学习数据库迁移，创建新的数据模型

### 获取帮助

- **项目问题**：查看 `README.md` 和相关文档
- **FastAPI 问题**：[FastAPI 官方文档](https://fastapi.tiangolo.com/)
- **Docker 问题**：[Docker 官方文档](https://docs.docker.com/)
- **PostgreSQL 问题**：[PostgreSQL 官方文档](https://www.postgresql.org/docs/)

---

## 延伸阅读

- [technology-stack-rationale.md](./technology-stack-rationale.md) - 技术选型说明
- [python-environment-comparison.md](./python-environment-comparison.md) - Python 环境管理对比
- [docker-database-setup.md](./docker-database-setup.md) - Docker 数据库配置详解
- [development.md](../development.md) - 开发指南
- [deployment.md](../deployment.md) - 部署指南
