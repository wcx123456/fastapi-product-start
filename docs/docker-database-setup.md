# Docker 数据库配置指南

> **适用版本**: Docker Compose v2, PostgreSQL 18
> **创建日期**: 2026-01-29
> **最后更新**: 2026-01-29

本文档面向习惯本地安装 MySQL 的开发者，详细讲解如何使用 Docker Compose 运行 PostgreSQL 数据库。

## 目录

- [为什么使用 Docker 数据库](#为什么使用-docker-数据库)
- [理解 Docker Compose 配置](#理解-docker-compose-配置)
- [数据库连接方式](#数据库连接方式)
- [数据持久化机制](#数据持久化机制)
- [PostgreSQL vs MySQL 使用差异](#postgresql-vs-mysql-使用差异)
- [常用命令速查表](#常用命令速查表)
- [Docker 初学者指南](#docker-初学者指南)

---

## 为什么使用 Docker 数据库

### 传统方式的痛点

如果你习惯本地安装 MySQL，通常需要这样配置：

```bash
# macOS
brew install mysql
mysql.server start
mysql -u root -p
CREATE DATABASE myapp;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON myapp.* TO 'appuser'@'localhost';

# 然后在项目配置文件中写入连接信息
# DATABASE_URL=mysql://appuser:password@localhost:3306/myapp
```

**存在的问题**：

1. **版本不一致**：团队成员可能安装了不同版本的 MySQL（5.7 vs 8.0）
2. **端口冲突**：多个项目共用 3306 端口，需要手动改端口
3. **环境污染**：系统中残留多个数据库实例
4. **新成员入职慢**：每次都要重复安装配置流程
5. **难以清理**：卸载 MySQL 后可能留下配置文件和数据

### Docker 方式的优势

#### 1. 一键启动

```bash
# 仅需一个命令
docker compose up -d

# 包含：
# - PostgreSQL 18 数据库
# - 自动创建数据库和用户
# - 自动配置权限
# - 自动设置数据持久化
```

#### 2. 完全隔离

每个项目有独立的数据库容器，互不干扰：

```
项目 A: postgres:18 (端口 5432)
项目 B: postgres:15 (端口 5433)  # 不同版本，不同端口
项目 C: mysql:8 (端口 3307)      # 甚至不同数据库
```

#### 3. 零残留清理

```bash
# 停止并删除所有容器和数据
docker compose down -v

# 完全清理，不留任何文件
```

#### 4. 团队协作

配置写在代码中（`compose.yml`），所有人使用相同的数据库版本和配置：

```yaml
db:
  image: postgres:18  # 锁定版本
  environment:
    POSTGRES_DB: app  # 统一数据库名
```

### 对比表格

| 任务 | 本地安装 MySQL | Docker Compose |
|------|--------------|---------------|
| **安装数据库** | 下载 installer → 配置 → 启动 | 已包含在镜像中 |
| **版本升级** | 手动下载新版本，可能需要迁移数据 | 修改镜像标签，重启容器 |
| **多项目隔离** | 需要不同端口或多实例 | 每个项目独立容器 |
| **团队协作** | 口头或文档传递配置步骤 | 配置在 Git 中，自动同步 |
| **清理环境** | 手动卸载，可能留残留 | `docker compose down -v` |
| **初学者友好度** | 需要理解数据库概念 | 不需要，一键启动 |

---

## 理解 Docker Compose 配置

### 项目的 compose.yml 数据库配置

让我们逐行解读项目中的 PostgreSQL 配置：

```yaml
services:
  db:
    image: postgres:18  # ← 使用 PostgreSQL 18 版本镜像
    restart: always     # ← 容器崩溃时自动重启

    # 健康检查：确保数据库就绪后再启动 backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s     # 每 10 秒检查一次
      retries: 5        # 失败 5 次后标记为不健康
      start_period: 30s # 启动后 30 秒内失败不计入
      timeout: 10s      # 每次检查超时时间

    # 数据持久化
    volumes:
      - app-db-data:/var/lib/postgresql/data/pgdata
      # ↑ 将容器内的数据目录映射到命名卷，容器删除后数据保留

    env_file:
      - .env  # ← 从 .env 文件读取环境变量

    environment:
      # 数据存储位置
      - PGDATA=/var/lib/postgresql/data/pgdata

      # 数据库配置（从 .env 读取）
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD?Variable not set}
      - POSTGRES_USER=${POSTGRES_USER?Variable not set}
      - POSTGRES_DB=${POSTGRES_DB?Variable not set}
      # ?Variable not set 表示如果 .env 中没有设置会报错

volumes:
  app-db-data:  # ← 命名卷，用于持久化数据
```

### .env 文件中的数据库配置

```bash
# .env 文件
POSTGRES_SERVER=db           # ← 从容器内访问使用服务名
POSTGRES_PORT=5432
POSTGRES_DB=app              # 数据库名
POSTGRES_USER=postgres       # 用户名
POSTGRES_PASSWORD=changethis # ⚠️ 生产环境务必修改！
```

### 为什么使用环境变量？

这样设计的好处：

1. **敏感信息不提交到 Git**：`.env` 在 `.gitignore` 中
2. **不同环境使用不同配置**：
   - 开发环境：`POSTGRES_PASSWORD=dev123`
   - 生产环境：`POSTGRES_PASSWORD=super_secure_password`
3. **团队协作**：每个人可以有自己的 `.env.local`

---

## 数据库连接方式

### 从哪里连接数据库？

#### 场景 1：从本地机器连接（使用数据库客户端）

**连接参数**：

```
主机 (Host):     localhost
端口 (Port):     5432
数据库 (Database): app
用户名 (User):    postgres
密码 (Password):  changethis（来自 .env）
```

**示例（psql 命令行）**：

```bash
# 方法 1：通过本地端口连接
psql -h localhost -p 5432 -U postgres -d app

# 方法 2：使用连接字符串
psql postgresql://postgres:changethis@localhost:5432/app
```

**示例（DBeaver/pgAdmin 等图形工具）**：

创建新连接 → PostgreSQL → 填入上述参数 → 测试连接

#### 场景 2：从 Docker 容器内连接（backend 连接数据库）

**连接参数**：

```
主机 (Host):     db  # ← 注意！不是 localhost，是服务名
端口 (Port):     5432
```

**为什么用 `db` 而不是 `localhost`？**

Docker Compose 创建了一个内部网络，服务之间通过**服务名**互相访问：

```
┌─────────────────────────────────────┐
│  Docker 内部网络                    │
│                                     │
│  ┌──────────┐      ┌──────────┐   │
│  │ backend  │─────→│   db     │   │
│  │          │  使用 │ (postgres)│  │
│  │          │ db:5432 │          │  │
│  └──────────┘      └──────────┘   │
│                                     │
└─────────────────────────────────────┘
        ↑
        │ 本地通过 localhost:5432 访问
```

**backend 的数据库配置（.env）**：

```bash
# backend 容器内使用
POSTGRES_SERVER=db  # ← 服务名

# 本地开发时使用
POSTGRES_SERVER=localhost  # ← 或 127.0.0.1
```

### 连接字符串格式

**PostgreSQL 连接字符串**：

```
postgresql://[用户名]:[密码]@[主机]:[端口]/[数据库名]

# 容器内：
postgresql://postgres:changethis@db:5432/app

# 本地：
postgresql://postgres:changethis@localhost:5432/app
```

---

## 数据持久化机制

### 容器是临时的，数据如何保存？

默认情况下，容器删除后数据会丢失。为了保留数据，我们使用 **Docker volumes（数据卷）**。

### 数据卷工作原理

```
┌─────────────────┐         ┌──────────────────┐
│  容器内部        │         │  宿主机磁盘        │
│                 │         │                  │
│  /var/lib/      │  映射   │  Docker 管理的    │
│  postgresql/    │ ←────→ │  数据卷存储区     │
│  data/pgdata    │         │  app-db-data     │
│                 │         │                  │
└─────────────────┘         └──────────────────┘
```

即使容器被删除，数据卷仍然存在。

### 查看和管理数据卷

```bash
# 列出所有数据卷
docker volume ls
# OUTPUT:
# DRIVER    VOLUME NAME
# local     fastapi-product-start_app-db-data

# 查看数据卷详情
docker volume inspect fastapi-product-start_app-db-data
# OUTPUT:
# [
#     {
#         "Name": "fastapi-product-start_app-db-data",
#         "Mountpoint": "/var/lib/docker/volumes/fastapi-product-start_app-db-data/_data",
#         ...
#     }
# ]

# ⚠️ 删除数据卷（会丢失所有数据！）
docker volume rm fastapi-product-start_app-db-data
```

### 备份和恢复数据库

#### 备份数据库

```bash
# 方法 1：使用 pg_dump（推荐）
docker compose exec db pg_dump -U postgres app > backup.sql

# 方法 2：备份整个数据卷
docker run --rm -v fastapi-product-start_app-db-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/db-backup.tar.gz /data
```

#### 恢复数据库

```bash
# 从 SQL 文件恢复
docker compose exec -T db psql -U postgres app < backup.sql
```

---

## PostgreSQL vs MySQL 使用差异

如果你习惯 MySQL，以下是主要差异：

### 1. 命令行客户端

| 操作 | MySQL | PostgreSQL |
|------|-------|-----------|
| **连接数据库** | `mysql -u root -p` | `psql -U postgres` |
| **列出数据库** | `SHOW DATABASES;` | `\l` |
| **切换数据库** | `USE mydb;` | `\c mydb` |
| **列出表** | `SHOW TABLES;` | `\dt` |
| **查看表结构** | `DESC users;` | `\d users` |
| **退出** | `exit` 或 `\q` | `\q` |

**使用容器内的 psql**：

```bash
# 进入数据库容器并打开 psql
docker compose exec db psql -U postgres -d app

# 现在你在 psql 中，可以运行 SQL：
app=# SELECT * FROM users;
app=# \dt  # 列出所有表
app=# \q   # 退出
```

### 2. SQL 语法差异

#### 字符串拼接

```sql
-- MySQL
SELECT CONCAT(first_name, ' ', last_name) FROM users;

-- PostgreSQL
SELECT first_name || ' ' || last_name FROM users;
```

#### 自增字段

```sql
-- MySQL
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);

-- PostgreSQL
CREATE TABLE users (
    id SERIAL PRIMARY KEY,  -- 或 BIGSERIAL
    name VARCHAR(100)
);
```

#### 限制结果数量

```sql
-- MySQL 和 PostgreSQL 都支持 LIMIT
SELECT * FROM users LIMIT 10;

-- PostgreSQL 还支持标准 SQL 的 FETCH
SELECT * FROM users FETCH FIRST 10 ROWS ONLY;
```

#### 布尔类型

```sql
-- MySQL (使用 TINYINT)
CREATE TABLE settings (
    is_enabled TINYINT(1)  -- 0 或 1
);

-- PostgreSQL (原生布尔类型)
CREATE TABLE settings (
    is_enabled BOOLEAN  -- true 或 false
);
```

### 3. 数据类型映射

| MySQL | PostgreSQL | 说明 |
|-------|-----------|------|
| `INT` | `INTEGER` | 整数 |
| `BIGINT` | `BIGINT` | 大整数 |
| `VARCHAR(n)` | `VARCHAR(n)` | 变长字符串 |
| `TEXT` | `TEXT` | 长文本 |
| `DATETIME` | `TIMESTAMP` | 日期时间 |
| `TINYINT(1)` | `BOOLEAN` | 布尔值 |
| `JSON` | `JSONB` | JSON（PostgreSQL 更高效） |
| ❌ 不支持 | `ARRAY` | 数组类型 |
| ❌ 不支持 | `UUID` | UUID 类型 |

### 4. 大小写敏感性

**PostgreSQL 默认将标识符转为小写**：

```sql
-- MySQL
CREATE TABLE Users (...);  -- 表名为 Users

-- PostgreSQL
CREATE TABLE Users (...);  -- 自动转为 users（小写）

-- 如果需要保留大小写，使用引号
CREATE TABLE "Users" (...);  -- 表名为 Users
```

---

## 常用命令速查表

### Docker Compose 命令

```bash
# 启动所有服务（后台运行）
docker compose up -d

# 只启动数据库
docker compose up -d db

# 查看服务状态
docker compose ps
# OUTPUT:
# NAME                       STATUS              PORTS
# fastapi...db-1             running             0.0.0.0:5432->5432/tcp
# fastapi...backend-1        running             0.0.0.0:8000->8000/tcp

# 查看数据库日志
docker compose logs db

# 实时跟踪日志
docker compose logs -f db

# 停止所有服务（容器保留）
docker compose stop

# 停止并删除容器（数据保留）
docker compose down

# 停止并删除容器和数据（⚠️ 数据会丢失！）
docker compose down -v

# 重启数据库服务
docker compose restart db

# 重新构建镜像
docker compose build
```

### 数据库操作命令

```bash
# 进入数据库交互式 shell
docker compose exec db psql -U postgres -d app

# 执行单条 SQL（从命令行）
docker compose exec db psql -U postgres -d app -c "SELECT COUNT(*) FROM users;"

# 运行数据库迁移（Alembic）
docker compose exec backend alembic upgrade head

# 创建新的迁移文件
docker compose exec backend alembic revision -m "add user table"

# 查看迁移历史
docker compose exec backend alembic history

# 回滚到上一个版本
docker compose exec backend alembic downgrade -1
```

### 重置数据库

```bash
# 完全重置（清空所有数据）
docker compose down -v           # 删除容器和数据卷
docker compose up -d db          # 重新创建数据库
docker compose exec backend alembic upgrade head  # 运行迁移
docker compose exec backend python -m app.initial_data  # 导入初始数据（如果有）
```

### 故障排查命令

```bash
# 检查容器是否运行
docker compose ps

# 查看详细日志
docker compose logs db --tail=100

# 检查网络连接
docker compose exec backend ping db

# 检查数据库是否就绪
docker compose exec db pg_isready -U postgres

# 进入容器 shell
docker compose exec db bash
```

---

## Docker 初学者指南

### Docker 是什么？

**简单理解**：Docker 就像一个轻量级虚拟机，可以在里面运行应用程序，但比虚拟机更快、更省资源。

```
传统方式：          Docker 方式：
┌────────┐         ┌──────────────┐
│  应用   │         │   容器 1      │ ← 每个应用独立隔离
│        │         ├──────────────┤
│  系统   │         │   容器 2      │ ← 共享系统内核，更轻量
└────────┘         ├──────────────┤
                   │  Docker 引擎  │
                   ├──────────────┤
                   │  操作系统     │
                   └──────────────┘
```

### Docker Compose 是什么？

**简单理解**：Docker Compose 是一个工具，用一个配置文件（`compose.yml`）管理多个容器。

```
compose.yml 定义：
- 数据库容器
- Backend 容器
- Frontend 容器

一个命令启动所有：
$ docker compose up -d
```

### 本项目使用 Docker 的好处

1. **新成员入职快**：
   ```bash
   git clone repo
   docker compose up -d
   # 完成！
   ```

2. **环境一致**：
   - 所有人用同样的 PostgreSQL 18
   - 不会出现"在我机器上能跑"的问题

3. **清理方便**：
   ```bash
   docker compose down -v
   # 一键删除所有容器和数据
   ```

4. **为部署做准备**：
   - 开发环境和生产环境使用相同的镜像
   - 减少部署时的意外

### 学习 Docker 的路径

**第 1 阶段**：会用就行（本项目）
- `docker compose up -d` 启动
- `docker compose down` 停止
- `docker compose logs` 查看日志

**第 2 阶段**：理解原理
- 容器 vs 镜像
- 数据卷（volumes）
- 网络（networks）

**第 3 阶段**：自己编写
- 编写 Dockerfile
- 优化镜像大小
- 多阶段构建

**推荐学习资源**：
- [Docker 官方教程](https://docs.docker.com/get-started/)
- [Docker Compose 文档](https://docs.docker.com/compose/)

---

## 总结

### 快速决策指南

| 你的需求 | 推荐方案 |
|---------|---------|
| 快速运行项目 | Docker Compose |
| 不想学习 Docker | 本地安装 PostgreSQL（但推荐还是学 Docker） |
| 团队协作开发 | Docker Compose |
| 需要多个数据库版本 | Docker Compose |

### 核心命令记住这几个

```bash
# 启动
docker compose up -d

# 查看日志
docker compose logs -f

# 进入数据库
docker compose exec db psql -U postgres -d app

# 停止并清理
docker compose down -v
```

---

## 延伸阅读

- [PostgreSQL 官方文档](https://www.postgresql.org/docs/)
- [Docker Compose 快速入门](https://docs.docker.com/compose/gettingstarted/)
- [MySQL to PostgreSQL 迁移指南](https://wiki.postgresql.org/wiki/Converting_from_other_Databases_to_PostgreSQL)
