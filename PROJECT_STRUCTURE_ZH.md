# 项目结构说明（中文）

> Full Stack FastAPI Template - 项目结构与技术栈完整指南

## 目录

- [项目概述](#项目概述)
- [技术栈](#技术栈)
- [项目结构](#项目结构)
- [关键配置文件](#关键配置文件)
- [快速开始](#快速开始)
- [OpenSpec 集成](#openspec-集成)
- [相关文档](#相关文档)

---

## 项目概述

这是一个基于 **FastAPI** 和 **React** 的全栈项目模板，提供了完整的用户认证、CRUD 操作、测试框架和部署配置。项目采用前后端分离架构，使用 Docker Compose 进行容器化部署。

**主要特性：**
- 🔐 JWT 身份认证
- 👥 用户管理（注册、登录、密码重置）
- 📝 CRUD 示例（Items 管理）
- 🧪 完整的测试覆盖（后端 Pytest + 前端 Playwright）
- 🐋 Docker Compose 一键部署
- 📚 自动生成的 API 文档
- 🌓 暗色模式支持

---

## 技术栈

### 后端技术

| 技术 | 版本/说明 | 用途 |
|------|----------|------|
| **FastAPI** | Latest | Python Web 框架，提供高性能 API |
| **SQLModel** | Latest | ORM，结合 SQLAlchemy 和 Pydantic |
| **Pydantic** | Latest | 数据验证和设置管理 |
| **PostgreSQL** | 12+ | 关系型数据库 |
| **Alembic** | Latest | 数据库迁移工具 |
| **Pytest** | Latest | 测试框架 |
| **JWT** | - | JSON Web Token 认证 |

### 前端技术

| 技术 | 版本/说明 | 用途 |
|------|----------|------|
| **React** | 18+ | 前端框架 |
| **TypeScript** | 5+ | 类型安全的 JavaScript |
| **Vite** | Latest | 快速构建工具 |
| **TanStack Router** | Latest | 类型安全的路由管理 |
| **Tailwind CSS** | 3+ | 实用优先的 CSS 框架 |
| **shadcn/ui** | Latest | 基于 Radix UI 的组件库 |
| **Playwright** | Latest | 端到端测试框架 |
| **TanStack Query** | Latest | 数据获取和状态管理 |

### DevOps 和工具

| 技术 | 说明 |
|------|------|
| **Docker** | 容器化应用 |
| **Docker Compose** | 多容器编排 |
| **Traefik** | 反向代理和负载均衡 |
| **GitHub Actions** | CI/CD 自动化 |
| **Mailcatcher** | 本地邮件测试 |

---

## 项目结构

### 根目录结构

```
.
├── backend/              # 后端 FastAPI 应用
├── frontend/             # 前端 React 应用
├── scripts/              # 项目脚本
├── openspec/             # OpenSpec 规范驱动开发
│   ├── changes/          # 变更提案
│   └── specs/            # 功能规范
├── img/                  # 项目截图和图片
├── hooks/                # Copier 后置脚本
├── compose.yml           # Docker Compose 主配置
├── compose.override.yml  # 开发环境覆盖配置
├── compose.traefik.yml   # Traefik 配置
├── README.md             # 项目说明（英文）
├── development.md        # 开发指南
├── deployment.md         # 部署指南
└── release-notes.md      # 版本更新日志
```

### Backend 目录结构

```
backend/
├── app/                          # 应用主目录
│   ├── api/                      # API 路由
│   │   ├── main.py               # API 路由聚合
│   │   ├── deps.py               # 依赖注入
│   │   └── routes/               # 路由模块
│   │       ├── login.py          # 登录/认证
│   │       ├── users.py          # 用户管理
│   │       ├── items.py          # 项目管理
│   │       ├── utils.py          # 工具端点
│   │       └── private.py        # 开发环境专用
│   ├── core/                     # 核心配置
│   │   ├── config.py             # 应用配置
│   │   ├── db.py                 # 数据库连接
│   │   └── security.py           # 安全相关（密码哈希、JWT）
│   ├── alembic/                  # 数据库迁移
│   │   ├── versions/             # 迁移版本
│   │   └── env.py                # Alembic 环境配置
│   ├── email-templates/          # 邮件模板
│   ├── models.py                 # 数据模型
│   ├── crud.py                   # CRUD 操作
│   ├── utils.py                  # 工具函数
│   ├── main.py                   # 应用入口
│   ├── backend_pre_start.py      # 启动前检查
│   └── initial_data.py           # 初始数据
├── tests/                        # 测试代码
│   ├── api/                      # API 测试
│   ├── crud/                     # CRUD 测试
│   └── conftest.py               # Pytest 配置
├── scripts/                      # 后端脚本
│   ├── test.sh                   # 运行测试
│   ├── format.sh                 # 代码格式化
│   ├── lint.sh                   # 代码检查
│   └── prestart.sh               # 容器启动前脚本
├── Dockerfile                    # Docker 镜像配置
├── pyproject.toml                # Python 项目配置
└── alembic.ini                   # Alembic 配置
```

**核心模块说明：**

- **models.py**: 定义数据模型（User、Item）和 Pydantic schemas
- **crud.py**: 封装数据库 CRUD 操作
- **api/routes/**: 各个功能模块的 API 端点
- **core/**: 配置、数据库连接、安全相关核心功能

### Frontend 目录结构

```
frontend/
├── src/                          # 源代码
│   ├── components/               # React 组件
│   │   ├── Admin/                # 管理员组件
│   │   ├── Items/                # Items 管理组件
│   │   ├── UserSettings/         # 用户设置组件
│   │   ├── Common/               # 通用组件
│   │   ├── Sidebar/              # 侧边栏组件
│   │   └── ui/                   # shadcn/ui 组件
│   ├── routes/                   # 页面路由
│   │   ├── _layout/              # 布局路由
│   │   ├── _layout.tsx           # 主布局
│   │   ├── login.tsx             # 登录页
│   │   ├── signup.tsx            # 注册页
│   │   ├── recover-password.tsx  # 密码恢复
│   │   └── reset-password.tsx    # 密码重置
│   ├── client/                   # API 客户端（自动生成）
│   ├── hooks/                    # React Hooks
│   ├── lib/                      # 工具库
│   ├── main.tsx                  # 应用入口
│   └── index.css                 # 全局样式
├── tests/                        # Playwright 测试
│   ├── admin.spec.ts             # 管理员功能测试
│   ├── items.spec.ts             # Items 功能测试
│   ├── login.spec.ts             # 登录测试
│   └── ...
├── public/                       # 静态资源
├── Dockerfile                    # 生产环境 Docker 配置
├── Dockerfile.playwright         # Playwright 测试环境
├── vite.config.ts                # Vite 配置
├── tsconfig.json                 # TypeScript 配置
├── package.json                  # npm 依赖配置
├── playwright.config.ts          # Playwright 配置
└── openapi-ts.config.ts          # OpenAPI 客户端生成配置
```

**核心模块说明：**

- **client/**: 根据后端 OpenAPI 自动生成的 TypeScript 客户端
- **components/**: 按功能模块组织的 React 组件
- **routes/**: TanStack Router 路由配置
- **hooks/**: 自定义 React Hooks（如数据获取、认证）

### Scripts 目录

```
scripts/
├── generate-client.sh    # 生成前端 API 客户端
├── test.sh               # 运行所有测试
└── test-local.sh         # 本地测试脚本
```

### OpenSpec 目录

```
openspec/
├── changes/              # 变更提案目录
│   ├── <change-name>/    # 具体变更
│   │   ├── proposal.md   # 变更提案
│   │   ├── design.md     # 技术设计
│   │   ├── specs/        # 规范说明
│   │   └── tasks.md      # 实施任务
│   └── archive/          # 已归档的变更
└── specs/                # 主规范文档
```

---

## 关键配置文件

### Docker Compose 配置

| 文件 | 用途 | 使用场景 |
|------|------|---------|
| **compose.yml** | 主配置文件 | 定义所有服务（backend、frontend、db、mailcatcher） |
| **compose.override.yml** | 开发环境覆盖 | 本地开发时的额外配置（端口映射、卷挂载等） |
| **compose.traefik.yml** | Traefik 配置 | 生产环境的反向代理和 HTTPS 配置 |

**使用方法：**
```bash
# 开发环境（自动加载 compose.override.yml）
docker compose up

# 生产环境（使用 Traefik）
docker compose -f compose.yml -f compose.traefik.yml up
```

### 环境变量配置

项目使用 `.env` 文件管理环境变量。主要配置项：

**必须修改的配置（部署前）：**
- `SECRET_KEY`: 应用密钥（生成方法见下文）
- `FIRST_SUPERUSER_PASSWORD`: 超级管理员密码
- `POSTGRES_PASSWORD`: 数据库密码

**可选配置：**
- `PROJECT_NAME`: 项目名称
- `SMTP_HOST` / `SMTP_USER` / `SMTP_PASSWORD`: 邮件服务器配置
- `BACKEND_CORS_ORIGINS`: CORS 允许的源

**生成密钥：**
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

### 其他配置文件

- **pyproject.toml** (backend): Python 依赖、工具配置（ruff、mypy、pytest）
- **package.json** (frontend): npm 依赖和脚本
- **alembic.ini**: 数据库迁移配置
- **copier.yml**: Copier 模板配置

---

## 快速开始

### 前置要求

- Docker 和 Docker Compose
- Git

### 启动步骤

1. **克隆项目**

```bash
git clone <repository-url>
cd fastapi-product-start
```

2. **配置环境变量**

复制示例配置文件并修改必要的值：
```bash
cp .env.example .env
```

编辑 `.env` 文件，至少修改：
- `SECRET_KEY`
- `FIRST_SUPERUSER_PASSWORD`
- `POSTGRES_PASSWORD`

3. **启动服务**

```bash
docker compose up
```

首次启动会：
- 构建 Docker 镜像
- 初始化数据库
- 创建超级管理员账户
- 启动所有服务

4. **访问应用**

| 服务 | 地址 | 说明 |
|------|------|------|
| 前端应用 | http://localhost | React 应用 |
| 后端 API | http://localhost/api | FastAPI 后端 |
| API 文档 | http://localhost/docs | Swagger UI |
| 可选 API 文档 | http://localhost/redoc | ReDoc |
| 邮件测试 | http://localhost:1080 | Mailcatcher |

5. **登录系统**

使用配置的超级管理员账户登录：
- Email: `.env` 中的 `FIRST_SUPERUSER`
- Password: `.env` 中的 `FIRST_SUPERUSER_PASSWORD`

### 开发模式

开发时，前后端支持热重载：

**后端开发：**
```bash
cd backend
# 安装依赖
uv sync
# 运行测试
bash scripts/test.sh
```

**前端开发：**
```bash
cd frontend
# 安装依赖
npm install
# 启动开发服务器
npm run dev
```

**生成 API 客户端：**

当后端 API 有变更时：
```bash
bash scripts/generate-client.sh
```

---

## OpenSpec 集成

本项目集成了 **OpenSpec**，一个 AI-native 的规范驱动开发系统。

### OpenSpec 目录结构

```
openspec/
├── changes/              # 变更提案（正在开发的功能）
│   ├── <change-name>/    # 具体变更目录
│   │   ├── proposal.md   # 提案：为什么做这个变更
│   │   ├── design.md     # 设计：如何实现
│   │   ├── specs/        # 规范：详细需求
│   │   └── tasks.md      # 任务：实施清单
│   └── archive/          # 已完成并归档的变更
└── specs/                # 主规范（已实现的功能）
    └── <capability>/     # 各个功能模块的规范
        └── spec.md       # 功能规范文档
```

### 常用命令

OpenSpec 提供了多个斜杠命令（需要支持 OpenSpec 的 AI 工具，如 Claude Code）：

| 命令 | 说明 |
|------|------|
| `/opsx:new` | 开始一个新的变更 |
| `/opsx:continue` | 继续创建下一个 artifact |
| `/opsx:apply` | 实施任务 |
| `/opsx:verify` | 验证实现与规范的一致性 |
| `/opsx:archive` | 归档已完成的变更 |
| `/opsx:explore` | 探索代码库 |
| `/opsx:sync` | 同步规范 |

### 使用示例

**创建新功能：**

1. 启动新变更：
```
/opsx:new
```
AI 会询问你要做什么，然后创建变更目录和 artifacts。

2. 继续工作流：
```
/opsx:continue
```
按照工作流创建 proposal → design → specs → tasks。

3. 实施任务：
```
/opsx:apply
```
AI 会按照 tasks.md 中的任务逐一实现。

4. 归档变更：
```
/opsx:archive
```
完成后将变更归档，更新主规范。

**查看状态：**
```bash
# 列出所有变更
openspec list

# 查看某个变更的状态
openspec status --change <change-name>

# 查看变更详情
openspec show <change-name>
```

---

## 相关文档

### 官方文档

- [README.md](./README.md) - 项目主文档（英文）
- [development.md](./development.md) - 详细开发指南
- [deployment.md](./deployment.md) - 生产环境部署指南
- [release-notes.md](./release-notes.md) - 版本更新日志
- [Backend README](./backend/README.md) - 后端详细文档
- [Frontend README](./frontend/README.md) - 前端详细文档

### 技术栈文档

**后端：**
- [FastAPI 官方文档](https://fastapi.tiangolo.com)
- [SQLModel 文档](https://sqlmodel.tiangolo.com)
- [Pydantic 文档](https://docs.pydantic.dev)
- [Alembic 文档](https://alembic.sqlalchemy.org)

**前端：**
- [React 文档](https://react.dev)
- [Vite 文档](https://vitejs.dev)
- [TanStack Router 文档](https://tanstack.com/router)
- [Tailwind CSS 文档](https://tailwindcss.com)
- [shadcn/ui 文档](https://ui.shadcn.com)

**OpenSpec：**
- [OpenSpec GitHub](https://github.com/Fission-AI/OpenSpec)
- [OpenSpec 文档](https://github.com/Fission-AI/OpenSpec#readme)

---

## 常见问题

### 如何添加新的 API 端点？

1. 在 `backend/app/api/routes/` 中创建或修改路由文件
2. 在 `backend/app/api/main.py` 中注册路由
3. 运行 `bash scripts/generate-client.sh` 更新前端客户端

### 如何添加新的数据模型？

1. 在 `backend/app/models.py` 中定义模型
2. 创建 Alembic 迁移：`alembic revision --autogenerate -m "描述"`
3. 应用迁移：`alembic upgrade head`

### 如何运行测试？

**后端测试：**
```bash
cd backend
bash scripts/test.sh
```

**前端测试：**
```bash
cd frontend
npm run test:e2e
```

### 如何重置数据库？

```bash
docker compose down -v  # 删除数据库卷
docker compose up       # 重新启动
```

---

## 贡献指南

1. Fork 项目
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 开启 Pull Request

**建议使用 OpenSpec 工作流：**
- 使用 `/opsx:new` 创建变更提案
- 按照 proposal → specs → design → tasks 的顺序工作
- 实现后使用 `/opsx:verify` 验证
- 归档变更并提交 PR

---

## 许可证

本项目基于 MIT 许可证开源。详见 [LICENSE](./LICENSE) 文件。

---

**需要帮助？** 查看 [GitHub Issues](https://github.com/fastapi/full-stack-fastapi-template/issues) 或参考[官方文档](https://github.com/fastapi/full-stack-fastapi-template)。
