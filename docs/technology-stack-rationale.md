# 技术栈选型说明

> **适用版本**: uv 0.5+, Docker Compose v2, PostgreSQL 18, Python 3.10+
> **创建日期**: 2026-01-29
> **最后更新**: 2026-01-29

本文档面向习惯使用 Django + conda 工作流的 Python 开发者，详细说明本项目为什么选择 FastAPI + uv + Docker 技术栈。

## 目录

- [技术栈对比总览](#技术栈对比总览)
- [为什么选择 uv](#为什么选择-uv)
- [为什么使用 .venv](#为什么使用-venv)
- [为什么使用 Docker Compose](#为什么使用-docker-compose)
- [为什么选择 PostgreSQL](#为什么选择-postgresql)
- [技术选型的连贯性](#技术选型的连贯性)

## 技术栈对比总览

如果你之前使用 Django 进行开发，下表展示了从传统 Django 工作流到本项目 FastAPI 工作流的主要变化：

| 技术维度 | Django 传统方式 | 本项目 FastAPI 方式 | 核心差异 |
|---------|---------------|------------------|---------|
| **Python 包管理器** | pip / conda | uv | uv 速度快 10-100 倍，统一工具链 |
| **虚拟环境** | conda env | .venv (标准虚拟环境) | .venv 更轻量，与项目同目录 |
| **Web 框架** | Django | FastAPI | FastAPI 性能更高，自动生成 API 文档 |
| **ORM** | Django ORM | SQLModel | SQLModel 基于 Pydantic，类型安全 |
| **数据库** | MySQL / SQLite | PostgreSQL | PostgreSQL 支持更多高级类型（JSON、数组） |
| **开发环境** | 本地安装数据库和依赖 | Docker Compose | 一键启动所有服务，环境一致性 |
| **API 文档** | 需手动编写或使用 drf-spectacular | 自动生成（Swagger UI） | FastAPI 自动生成交互式文档 |

**关键理念转变**：从"在本地逐个安装配置"到"一键启动容器化环境"。

---

## 为什么选择 uv

### 什么是 uv？

[uv](https://github.com/astral-sh/uv) 是用 Rust 编写的极速 Python 包管理器和项目管理工具，由 Ruff 的作者 Astral 团队开发。它的设计目标是成为 pip、pip-tools、pipx、virtualenv 等工具的统一替代品。

### 对比传统工具

#### uv vs pip

| 特性 | pip | uv |
|------|-----|-----|
| **依赖解析速度** | 较慢（纯 Python） | 快 10-100 倍（Rust 实现） |
| **工具链** | 需搭配 pip-tools, virtualenv | 统一工具，无需额外依赖 |
| **依赖锁定** | 需手动使用 pip-compile | 自动生成 uv.lock |
| **跨平台锁定** | 不支持 | 支持（一个 lock 文件适用多平台） |

#### uv vs conda

| 特性 | conda | uv |
|------|-------|-----|
| **定位** | 跨语言包管理器（Python、R、C++等） | 专注于 Python 生态 |
| **安装体积** | 约 3GB（Anaconda）或 400MB（Miniconda） | 约 50MB（单文件） |
| **包来源** | conda-forge + PyPI | PyPI（Python 官方仓库） |
| **适用场景** | 科学计算、数据分析 | Web 应用、纯 Python 项目 |
| **性能** | 依赖解析较慢 | 依赖解析极快 |

### 为什么本项目适合 uv？

本项目是一个**纯 Python 的 Web 应用**，不需要 conda 提供的跨语言包支持（如 NumPy 的编译版本、R 语言等）。选择 uv 的主要原因：

1. **速度优势**：在大型项目中，uv 安装依赖比 conda 快数十倍
2. **标准兼容**：使用 PEP 标准的 `pyproject.toml`，与 Python 生态无缝集成
3. **工具统一**：一个命令完成创建虚拟环境、安装依赖、锁定版本
4. **现代化**：遵循最新的 Python 打包标准（PEP 621, PEP 631）

### 示例：uv 的使用

```bash
# 创建虚拟环境（类似 conda create）
uv venv

# 安装所有依赖（类似 pip install -r requirements.txt）
uv sync

# 添加新包（类似 pip install + 更新 requirements.txt）
uv add fastapi

# 删除包
uv remove old-package
```

---

## 为什么使用 .venv

### .venv 是什么？

`.venv` 是 Python 标准库 `venv` 模块创建的虚拟环境目录。与 conda 环境不同，它通常位于**项目目录内**，而不是集中存储在系统某个位置。

### .venv vs conda 环境

| 特性 | conda 环境 | .venv |
|------|-----------|-------|
| **存储位置** | 集中在 `~/anaconda3/envs/` | 项目目录下（如 `backend/.venv`） |
| **Python 来源** | conda 下载管理 | 使用系统已安装的 Python |
| **IDE 识别** | 需配置路径 | 自动识别（VS Code 等） |
| **项目绑定** | 跨项目共享环境 | 每个项目独立环境 |

### .venv 与 Docker 的配合

你可能会问：**既然有 Docker，为什么还需要本地 .venv？**

这两者有不同的用途：

| 用途 | .venv（本地虚拟环境） | Docker |
|------|-------------------|--------|
| **代码提示和补全** | ✅ IDE 使用 .venv 中的包 | ❌ IDE 无法直接访问容器内的包 |
| **断点调试** | ✅ 本地运行，断点即时生效 | 🔶 需配置远程调试 |
| **运行测试** | ✅ 快速本地测试 | 🔶 需启动容器 |
| **环境一致性** | ⚠️ 依赖本地 Python 版本 | ✅ 完全一致的环境 |
| **数据库和服务** | ❌ 需本地安装 | ✅ 容器自带 PostgreSQL 等 |

**推荐工作模式**：

1. **快速开发阶段**：本地 .venv + Docker 数据库
   - 代码在本地 .venv 中运行，享受 IDE 的智能提示
   - 数据库在 Docker 容器中运行，无需本地安装 PostgreSQL

2. **测试和部署阶段**：完全使用 Docker
   - 确保与生产环境一致

---

## 为什么使用 Docker Compose

### Docker Compose 解决了什么问题？

在传统开发模式下，搭建开发环境通常需要：

1. 下载安装 MySQL/PostgreSQL
2. 配置数据库用户和权限
3. 安装 Redis（如果需要缓存）
4. 配置邮件服务器（用于测试邮件发送）
5. 确保所有开发者的版本一致

每个新成员加入团队，都要重复这个过程，且容易出现"**在我机器上能跑**"的问题。

### Docker Compose 的优势

#### 1. 一键启动所有服务

```bash
# 传统方式：手动启动多个服务
# MySQL
brew install mysql
mysql.server start
mysql -u root -p

# Redis
brew install redis
redis-server

# 邮件服务
# ... 复杂的配置 ...

# Docker Compose 方式：一个命令启动所有服务
docker compose up -d
```

#### 2. 环境一致性

所有开发者（无论 macOS、Windows、Linux）使用**相同的数据库版本、相同的配置**：

```yaml
# compose.yml
db:
  image: postgres:18  # 所有人都用 PostgreSQL 18
  environment:
    POSTGRES_USER: postgres
    POSTGRES_PASSWORD: changethis
```

#### 3. 隔离不同项目

不同项目可以使用不同版本的数据库，互不干扰：

- 项目 A：PostgreSQL 18
- 项目 B：PostgreSQL 15
- 同时运行，各自独立的数据

#### 4. 简化部署

开发环境和生产环境使用**相同的 Docker 镜像**，部署时只需：

```bash
# 构建镜像
docker compose build

# 推送到服务器
docker compose push

# 在服务器上运行
docker compose up -d
```

### 对比：传统 vs Docker

| 任务 | 传统方式 | Docker Compose 方式 |
|------|---------|-------------------|
| **安装数据库** | 下载 installer → 配置 → 启动 | 已包含在镜像中 |
| **团队协作** | 每人配置不同，难以排查问题 | 配置写在代码里，完全一致 |
| **切换项目** | 手动切换数据库端口或实例 | 每个项目独立容器 |
| **清理环境** | 手动卸载，可能留下残留 | `docker compose down -v` 一键删除 |

---

## 为什么选择 PostgreSQL

### PostgreSQL vs MySQL

如果你习惯使用 MySQL，PostgreSQL 在以下方面有明显优势：

#### 1. 更丰富的数据类型

| 数据类型 | MySQL | PostgreSQL |
|---------|-------|-----------|
| **JSON** | 支持，但功能有限 | 原生 JSON/JSONB，支持索引和查询 |
| **数组** | 不支持 | 原生数组类型 `INTEGER[]` |
| **UUID** | 需用 CHAR(36) | 原生 UUID 类型 |
| **范围类型** | 不支持 | 支持 `INT4RANGE`、`TSRANGE` 等 |

**示例**：

```python
# PostgreSQL 中可以这样定义模型
class User(SQLModel, table=True):
    id: uuid.UUID = Field(default_factory=uuid.uuid4, primary_key=True)
    tags: list[str] = Field(default=[], sa_column=Column(ARRAY(String)))  # 数组类型
    preferences: dict = Field(default={}, sa_column=Column(JSONB))  # JSON 类型
```

#### 2. 更强的事务和并发控制

- **MVCC（多版本并发控制）**：PostgreSQL 的 MVCC 实现更先进，读写不阻塞
- **完整的 ACID 支持**：事务隔离级别更严格

#### 3. 更好的全文搜索

PostgreSQL 内置全文搜索功能（`tsvector`, `tsquery`），而 MySQL 的全文搜索功能较弱，通常需要 Elasticsearch 等外部工具。

### 为什么 FastAPI 生态推荐 PostgreSQL？

1. **SQLModel/SQLAlchemy 最佳支持**：PostgreSQL 是这些 ORM 测试最充分的数据库
2. **类型系统匹配**：PostgreSQL 的类型系统与 Pydantic 更匹配
3. **社区最佳实践**：FastAPI 官方模板和大多数教程使用 PostgreSQL

---

## 技术选型的连贯性

以上技术选择不是孤立的，而是形成了一个**现代 Python Web 开发**的完整工具链：

```
┌─────────────────────────────────────────────────────────┐
│               现代 Python Web 开发工具链                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  📦 依赖管理      uv           快速、标准、统一           │
│  🏠 虚拟环境      .venv         轻量、项目绑定             │
│  ⚡ Web 框架     FastAPI       高性能、自动文档           │
│  🗄️ ORM         SQLModel      类型安全、现代              │
│  💾 数据库       PostgreSQL    功能丰富、可靠             │
│  🐋 开发环境     Docker        一致性、可复现             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 为什么这些工具配合良好？

1. **都遵循现代标准**
   - uv 使用 PEP 621（pyproject.toml）
   - FastAPI 使用 OpenAPI 标准
   - PostgreSQL 严格遵循 SQL 标准

2. **都强调类型安全**
   - Pydantic（FastAPI 核心）：运行时类型验证
   - SQLModel：数据库模型的类型安全
   - PostgreSQL：严格的类型系统

3. **都注重开发体验**
   - uv：极速的依赖安装
   - FastAPI：自动生成交互式 API 文档
   - Docker：一键启动开发环境

4. **都是当前最佳实践**
   - 这些工具都是各自领域近年来的突破性创新
   - 被大量现代项目采用和验证

---

## 总结

从 Django + conda 切换到 FastAPI + uv + Docker，核心是拥抱：

- **更快的工具**：uv 比 conda 快数十倍
- **更现代的标准**：pyproject.toml, OpenAPI, Docker
- **更好的开发体验**：自动文档、类型提示、环境一致性

这些变化可能需要一定的学习时间，但长期来看会大幅提升开发效率。

---

## 延伸阅读

- [uv 官方文档](https://docs.astral.sh/uv/)
- [FastAPI 官方教程](https://fastapi.tiangolo.com/tutorial/)
- [PostgreSQL vs MySQL 详细对比](https://www.postgresql.org/about/)
- [Docker Compose 快速入门](https://docs.docker.com/compose/gettingstarted/)
