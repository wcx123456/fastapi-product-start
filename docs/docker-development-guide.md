# Docker 开发环境完全指南

> 本文档总结了从传统开发到 Docker 开发的完整知识体系，包括环境配置、容器原理、网络机制等核心概念。

## 目录

- [1. 开发环境配置](#1-开发环境配置)
- [2. 项目环境对比](#2-项目环境对比)
- [3. Docker Compose 核心概念](#3-docker-compose-核心概念)
- [4. 环境变量工作原理](#4-环境变量工作原理)
- [5. 端口映射机制](#5-端口映射机制)
- [6. Traefik 反向代理详解](#6-traefik-反向代理详解)
- [7. 数据库迁移自动化](#7-数据库迁移自动化)
- [8. 常见问题](#8-常见问题)

---

## 1. 开发环境配置

### 1.1 VSCode 配置（PyCharm 风格）

本项目已配置 PyCharm 风格的开发环境：

**全局配置位置**：
```
~/Library/Application Support/Code/User/settings.json
```

**项目配置位置**：
```
.vscode/settings.json
```

**关键配置**：
- **字体**：JetBrains Mono
- **主题**：Darcula PyCharm with Dark GUI
- **Python 解释器**：`.venv/bin/python`（项目本地虚拟环境）
- **前端格式化**：Biome（TypeScript/React）

**配置优先级**：
```
项目配置 (.vscode/settings.json) > 全局配置 (User/settings.json)
```

### 1.2 必装扩展

**Python 开发**：
- Python (Microsoft)
- Pylance
- Black Formatter

**前端开发**：
- Biome
- Tailwind CSS IntelliSense
- TypeScript Vue Plugin

---

## 2. 项目环境对比

### 2.1 Python 虚拟环境 vs Node.js node_modules

| 特性 | Python (.venv) | 前端 (node_modules) |
|---|---|---|
| **创建方式** | `python -m venv .venv` | `npm install` |
| **激活** | `source .venv/bin/activate` | 无需激活，自动使用 |
| **使用** | 需要先激活环境 | 直接运行 `npm run dev` |
| **包含内容** | Python 解释器 + 依赖包 | 只包含 JavaScript 包 |
| **配置文件** | `requirements.txt` / `pyproject.toml` | `package.json` |
| **大小** | 相对较小（几十 MB） | 通常较大（几百 MB） |

### 2.2 运行方式对比

**传统方式（本地运行）**：
```bash
# 后端
cd backend
source .venv/bin/activate
uvicorn app.main:app --reload

# 前端
cd frontend
npm run dev

# 数据库
# 需要单独安装和运行 PostgreSQL
```

**Docker 方式（推荐）**：
```bash
# 一键启动所有服务
docker compose watch
```

---

## 3. Docker Compose 核心概念

### 3.1 配置文件层级

项目包含三个配置文件：

```
compose.yml          # 基础配置（所有环境共用）
compose.override.yml # 开发环境配置（自动合并）
compose.traefik.yml  # 生产环境配置（手动指定）
```

**读取顺序**：
```bash
# 开发环境（默认）
docker compose up
# 自动读取：compose.yml + compose.override.yml

# 生产环境
docker compose -f compose.yml -f compose.traefik.yml up
```

### 3.2 服务（Services）= 容器

每个 service 对应一个独立的 Docker 容器：

```yaml
services:
  db:        # PostgreSQL 容器
  backend:   # FastAPI 容器
  frontend:  # React/Nginx 容器
  adminer:   # 数据库管理工具容器
```

**容器特性**：
- 完全隔离的运行环境
- 有独立的文件系统和进程
- 通过 Docker 网络通信
- 可以独立启动、停止、重启

### 3.3 关键配置项说明

#### 服务依赖 (depends_on)

```yaml
backend:
  depends_on:
    db:
      condition: service_healthy        # 等待数据库健康检查通过
    prestart:
      condition: service_completed_successfully  # 等待预启动脚本完成
```

**启动顺序**：
```
db 启动 → db 健康检查 → prestart 执行 → prestart 完成 → backend 启动
```

#### 健康检查 (healthcheck)

```yaml
db:
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
    interval: 10s       # 每 10 秒检查一次
    retries: 5          # 失败 5 次才认为不健康
    start_period: 30s   # 启动后 30 秒才开始检查
    timeout: 10s        # 单次检查超时时间
```

#### 数据持久化 (volumes)

```yaml
db:
  volumes:
    - app-db-data:/var/lib/postgresql/data/pgdata
    #  ↑            ↑
    #  卷名         容器内路径
```

**作用**：
- ✅ 容器删除，数据保留
- ✅ 容器重建，数据恢复
- ❌ 不配置 volumes，容器删除数据丢失

---

## 4. 环境变量工作原理

### 4.1 环境变量流转过程

```
Step 1: .env 文件
POSTGRES_SERVER=localhost
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=admin@321654

↓ Docker Compose 读取

Step 2: compose.yml 覆盖
environment:
  - POSTGRES_SERVER=db          # 覆盖 localhost
  - POSTGRES_PORT=${POSTGRES_PORT}    # 保持 5432

↓ 容器启动

Step 3: 容器内环境变量
POSTGRES_SERVER=db              # 已被覆盖
POSTGRES_PORT=5432

↓ Python 代码读取

Step 4: config.py
class Settings:
    POSTGRES_SERVER: str        # 读取到 "db"
    POSTGRES_PORT: int         # 读取到 5432
```

### 4.2 配置优先级

```
最高优先级: compose.yml 中的 environment
           ↓ 覆盖
中等优先级: .env 文件
           ↓ 覆盖
最低优先级: 代码默认值
```

### 4.3 为什么 .env 写 localhost？

项目支持两种运行方式：

**方式 1：本地运行（不用 Docker）**
```bash
cd backend
source .venv/bin/activate
uvicorn app.main:app --reload
# 此时使用 .env: POSTGRES_SERVER=localhost
```

**方式 2：Docker 运行（推荐）**
```bash
docker compose watch
# compose.yml 覆盖: POSTGRES_SERVER=db
```

---

## 5. 端口映射机制

### 5.1 容器端口来源

容器内部端口**不是**在 compose.yml 定义的，而是来自：

#### 来源 1：Dockerfile CMD/ENTRYPOINT

```dockerfile
# backend/Dockerfile
CMD ["fastapi", "run", "app/main.py"]
# FastAPI 默认监听 0.0.0.0:8000
```

#### 来源 2：基础镜像默认配置

```yaml
# compose.yml
db:
  image: postgres:18    # PostgreSQL 默认监听 5432

frontend:
  image: nginx:1        # Nginx 默认监听 80
```

### 5.2 端口映射配置

**语法**：
```yaml
ports:
  - "主机端口:容器端口"
  - "host_port:container_port"
```

**实际配置**（compose.override.yml）：

| 服务 | 映射配置 | 说明 |
|---|---|---|
| db | `"5432:5432"` | 主机 5432 → 容器 5432 |
| backend | `"8000:8000"` | 主机 8000 → 容器 8000 |
| frontend | `"5173:80"` | 主机 5173 → 容器 80 |
| adminer | `"8080:8080"` | 主机 8080 → 容器 8080 |

### 5.3 访问方式

```
本地开发环境（有端口映射）：
┌─────────────────────────────────┐
│  浏览器访问 localhost:8000      │
│         ↓                        │
│  端口映射（8000:8000）          │
│         ↓                        │
│  Backend 容器:8000              │
└─────────────────────────────────┘

生产环境（无端口映射，通过 Traefik）：
┌─────────────────────────────────┐
│  浏览器访问 api.example.com     │
│         ↓                        │
│  Traefik:443                    │
│         ↓                        │
│  Docker 内部网络                │
│         ↓                        │
│  Backend 容器:8000              │
└─────────────────────────────────┘
```

### 5.4 为什么分离配置？

**安全性**：
```yaml
# compose.yml（生产环境）
db:
  # 没有 ports，外部无法直接访问  ✅ 安全

# compose.override.yml（开发环境）
db:
  ports:
    - "5432:5432"  # 暴露端口方便 DBeaver 连接  ✅ 方便
```

---

## 6. Traefik 反向代理详解

### 6.1 核心原理：服务发现

**关键配置**：
```yaml
# compose.traefik.yml
traefik:
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock:ro  # 挂载 Docker API
  command:
    - --providers.docker                             # 启用服务发现
```

**工作流程**：
```
Traefik 容器启动
    ↓
连接 /var/run/docker.sock（Docker API）
    ↓
查询所有运行的容器
    ↓
读取容器的 labels
    ↓
自动生成路由配置
    ↓
实时监听容器变化（无需重启）
```

### 6.2 路由配置：基于域名

**Backend 配置**（compose.yml）：
```yaml
backend:
  labels:
    # HTTP 路由
    - traefik.http.routers.${STACK_NAME}-backend-http.rule=Host(`api.${DOMAIN}`)
    - traefik.http.routers.${STACK_NAME}-backend-http.entrypoints=http

    # HTTPS 路由
    - traefik.http.routers.${STACK_NAME}-backend-https.rule=Host(`api.${DOMAIN}`)
    - traefik.http.routers.${STACK_NAME}-backend-https.entrypoints=https

    # 目标端口
    - traefik.http.services.${STACK_NAME}-backend.loadbalancer.server.port=8000
```

**变量替换**（STACK_NAME=full-stack-fastapi-project, DOMAIN=example.com）：
```yaml
# 实际生成的配置
labels:
  - traefik.http.routers.full-stack-fastapi-project-backend-https.rule=Host(`api.example.com`)
  - traefik.http.routers.full-stack-fastapi-project-backend-https.entrypoints=https
  - traefik.http.services.full-stack-fastapi-project-backend.loadbalancer.server.port=8000
```

### 6.3 HTTP 请求路由过程

**用户访问 `https://api.example.com`**：

```
Step 1: 浏览器发送 HTTPS 请求到 example.com:443
HTTP 头：
  Host: api.example.com    ← 关键信息

Step 2: Traefik 收到请求（端口 443）
检查路由规则：
  Host(`api.example.com`)  ✅ 匹配
  转发端口: 8000

Step 3: Traefik 通过 Docker 内部网络转发
backend:8000/api/v1/users

Step 4: Backend 容器处理并返回
```

### 6.4 一个端口服务多个后端

Traefik 通过 **HTTP Host 头**区分请求：

| 访问地址 | Host 头 | 路由到 | 端口 |
|---|---|---|---|
| `https://api.example.com` | `api.example.com` | backend | 8000 |
| `https://dashboard.example.com` | `dashboard.example.com` | frontend | 80 |
| `https://adminer.example.com` | `adminer.example.com` | adminer | 8080 |

**类比**：
- Traefik = 酒店前台（只有一个门：443）
- Host 头 = 客人名字
- 前台根据名字转接到不同房间

### 6.5 Entrypoints（入口点）

```yaml
traefik:
  command:
    - --entrypoints.http.address=:80     # 定义 "http" 入口点
    - --entrypoints.https.address=:443   # 定义 "https" 入口点
```

**使用**：
```yaml
backend:
  labels:
    - traefik.http.routers.backend-http.entrypoints=http    # 使用 80 端口
    - traefik.http.routers.backend-https.entrypoints=https  # 使用 443 端口
```

---

## 7. 数据库迁移自动化

### 7.1 传统方式 vs Alembic

**传统方式**：
```sql
-- 手写 SQL
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(255)
);

-- 手动执行
mysql -u root -p < create_tables.sql
```

**Alembic 方式**：
```python
# 1. 定义 Python 模型
class User(SQLModel, table=True):
    id: int = Field(primary_key=True)
    email: str = Field(unique=True)

# 2. 自动生成迁移
alembic revision --autogenerate -m "create users"

# 3. 执行迁移
alembic upgrade head
```

### 7.2 自动化流程

**Docker 启动时的自动化**：

```
Step 1: 启动 db 容器（PostgreSQL）
    ↓
Step 2: 等待数据库健康检查通过
    ↓
Step 3: 运行 prestart.sh
    ├─ backend_pre_start.py  → 等待数据库完全就绪
    ├─ alembic upgrade head  → 自动创建/更新表结构
    └─ initial_data.py       → 插入初始数据（管理员账号等）
    ↓
Step 4: 启动 backend 容器
```

**prestart.sh 脚本**：
```bash
#!/usr/bin/env bash
set -e

# 1. 等待数据库就绪
python app/backend_pre_start.py

# 2. 执行数据库迁移
alembic upgrade head

# 3. 创建初始数据
python app/initial_data.py
```

### 7.3 Alembic 优势

| 特性 | 传统 SQL | Alembic |
|---|---|---|
| 版本控制 | ❌ 难以追踪 | ✅ 每次变更有版本号 |
| 回滚 | ❌ 需要手写 | ✅ 自动生成 downgrade() |
| 团队协作 | ❌ 容易冲突 | ✅ Git 管理迁移文件 |
| 跨数据库 | ❌ 语法不同 | ✅ 自动适配 |
| 自动化 | ❌ 手动执行 | ✅ 部署时自动执行 |

---

## 8. 常见问题

### 8.1 DBeaver 连接 Docker 数据库

**配置**：
```
主机: localhost
端口: 5432
数据库: app
用户名: postgres
密码: admin@321654
```

**原理**：compose.override.yml 配置了端口映射
```yaml
db:
  ports:
    - "5432:5432"  # 主机可以通过 localhost:5432 访问
```

### 8.2 Docker 网络地址解析

**Docker 内部**：
```python
# 后端代码连接数据库
POSTGRES_SERVER=db  # 使用服务名
# Docker 自动解析 db → 容器内部 IP
```

**主机访问**：
```
localhost:5432 → 端口映射 → 容器内部 IP:5432
```

### 8.3 查看服务状态

```bash
# 查看运行中的容器
docker compose ps

# 查看服务日志
docker compose logs backend
docker compose logs -f  # 实时查看所有日志

# 进入容器内部
docker compose exec backend bash
docker compose exec db psql -U postgres -d app

# 重启单个服务
docker compose restart backend

# 停止所有服务
docker compose down
```

### 8.4 常用开发命令

```bash
# 启动项目（热重载）
docker compose watch

# 后台启动
docker compose up -d

# 查看容器端口映射
docker compose port backend 8000

# 查看容器 IP
docker inspect <container-id> | grep IPAddress

# 清理所有数据（危险！）
docker compose down -v  # 删除 volumes
```

---

## 9. 访问地址总结

### 9.1 开发环境

| 服务 | 地址 | 说明 |
|---|---|---|
| 前端 | http://localhost:5173 | React 应用 |
| 后端 | http://localhost:8000 | FastAPI API |
| API 文档 | http://localhost:8000/docs | Swagger UI |
| 数据库 | localhost:5432 | PostgreSQL（DBeaver 连接） |
| Adminer | http://localhost:8080 | 数据库管理工具 |
| MailCatcher | http://localhost:1080 | 邮件测试工具 |
| Traefik Dashboard | http://localhost:8090 | Traefik 管理面板 |

### 9.2 生产环境（示例）

| 服务 | 地址 |
|---|---|
| 前端 | https://dashboard.example.com |
| 后端 | https://api.example.com |
| 数据库管理 | https://adminer.example.com |
| Traefik Dashboard | https://traefik.example.com |

---

## 10. 技术架构图

```
┌─────────────────────────────────────────────────────────┐
│                    开发环境架构                          │
│                                                          │
│  浏览器                                                  │
│    ├─ localhost:5173  → Frontend 容器 (React)           │
│    ├─ localhost:8000  → Backend 容器 (FastAPI)          │
│    ├─ localhost:8080  → Adminer 容器                    │
│    └─ localhost:1080  → MailCatcher 容器                │
│                                                          │
│  DBeaver                                                 │
│    └─ localhost:5432  → DB 容器 (PostgreSQL)            │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │            Docker 内部网络                         │ │
│  │                                                    │ │
│  │  Frontend:80 ←→ Backend:8000 ←→ DB:5432          │ │
│  │                       ↓                            │ │
│  │                   Adminer:8080                     │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                    生产环境架构                          │
│                                                          │
│  用户浏览器                                              │
│    └─ https://example.com                               │
│              ↓                                           │
│  ┌────────────────────────────────────────────────────┐ │
│  │  Traefik:443 (反向代理)                           │ │
│  │       ├─ api.example.com → Backend:8000            │ │
│  │       ├─ dashboard.example.com → Frontend:80       │ │
│  │       └─ adminer.example.com → Adminer:8080        │ │
│  │                                                    │ │
│  │  Backend:8000 ←→ DB:5432                          │ │
│  │  (无端口映射，只能通过 Traefik 访问)              │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## 总结

本文档涵盖了从传统开发到 Docker 开发的完整转变过程，包括：

✅ **开发环境配置**：VSCode、虚拟环境、依赖管理
✅ **Docker 基础**：容器、镜像、网络、卷
✅ **Docker Compose**：服务编排、配置分离、环境变量
✅ **端口映射**：容器端口来源、映射机制、访问方式
✅ **Traefik**：服务发现、路由规则、反向代理
✅ **数据库自动化**：Alembic 迁移、自动初始化

通过 Docker，我们实现了：
- 🚀 一键启动完整开发环境
- 🔄 代码变更自动热重载
- 📦 环境一致性（开发=生产）
- 🔒 安全的生产部署
- 🎯 简化的团队协作

---

**文档版本**: v1.0
**最后更新**: 2026-02-04
**维护者**: 项目开发团队
