# Django/Conda 开发者快速上手指南

> 面向习惯使用 Django + conda 工作流的 Python 开发者

本指南帮助你快速理解和上手 FastAPI + uv + Docker 技术栈。

## 📖 阅读顺序

### 第一步：理解技术选型（为什么）

从这里开始了解项目为什么使用这些工具：

**[1. 技术栈选型说明](./technology-stack-rationale.md)** ⭐ 推荐先读

- 为什么选择 uv 而不是 pip/conda？
- 为什么使用 .venv 而不是 conda 环境？
- 为什么使用 Docker Compose？
- 为什么选择 PostgreSQL 而不是 MySQL？
- 技术栈对比表格（Django vs FastAPI）

**阅读时间**：10-15 分钟

---

### 第二步：解决 Python 环境问题（怎么办）

如果你的系统 Python 版本与项目不匹配，或者对 .venv 感到困惑：

**[2. Python 环境管理对比：conda vs uv/.venv](./python-environment-comparison.md)** ⭐ 核心文档

- 🔴 **系统 Python 是 2.7，项目需要 3.10 怎么办？**
  - 方案 1：使用 Docker（推荐）
  - 方案 2：使用 pyenv 管理多版本
  - 方案 3：继续使用 conda
- conda vs uv 核心差异对比
- conda 环境 vs .venv 虚拟环境
- 常用命令对照表
- 迁移指南

**阅读时间**：15-20 分钟

---

### 第三步：理解 Docker 数据库（怎么用）

如果你习惯本地安装 MySQL，想了解如何使用 Docker 数据库：

**[3. Docker 数据库配置指南](./docker-database-setup.md)** ⭐ Docker 入门

- 为什么使用 Docker 数据库？
- compose.yml 配置详解（逐行注释）
- 如何连接数据库？（容器内 vs 本地）
- Docker volumes 数据持久化
- PostgreSQL vs MySQL 使用差异
- Docker 初学者指南
- 常用命令速查表

**阅读时间**：15-20 分钟

---

### 第四步：实际操作（开始做）

准备好动手了？按照这个指南一步步配置：

**[4. 项目初始化完整指南](./project-setup-guide.md)** ⭐ 实操手册

- 环境检查清单
- 两种开发模式选择：
  - **模式 A：Docker 模式**（推荐，简单快速）
  - **模式 B：本地开发模式**（IDE 支持更好）
- 详细的配置步骤和预期输出
- 常见问题排查（端口冲突、连接失败、权限错误）
- 快速参考卡片和命令清单

**阅读时间**：30-40 分钟（包括实操）

---

## 🎯 快速导航

### 按需求查找

| 你的需求 | 推荐文档 | 关键章节 |
|---------|---------|---------|
| 快速运行项目 | [项目初始化指南](./project-setup-guide.md) | 模式 A：Docker 模式 |
| Python 版本不匹配 | [Python 环境对比](./python-environment-comparison.md) | 核心问题：Python 版本不匹配 |
| 不理解为什么用 uv | [技术栈选型](./technology-stack-rationale.md) | 为什么选择 uv |
| 不理解 .venv 和 conda 区别 | [Python 环境对比](./python-environment-comparison.md) | conda 环境 vs .venv |
| 想了解 Docker 数据库 | [Docker 数据库配置](./docker-database-setup.md) | 为什么使用 Docker 数据库 |
| 习惯用 MySQL | [Docker 数据库配置](./docker-database-setup.md) | PostgreSQL vs MySQL 差异 |
| 遇到端口冲突 | [项目初始化指南](./project-setup-guide.md) | 常见问题排查 |
| 需要本地调试 | [项目初始化指南](./project-setup-guide.md) | 模式 B：本地开发模式 |

### 按问题查找

#### "我的 Python 版本是 2.7/3.8，项目需要 3.10"
→ 阅读 [Python 环境对比](./python-environment-comparison.md#核心问题python-版本不匹配怎么办) 的前三个方案

#### "为什么不用 conda 了？"
→ 阅读 [Python 环境对比](./python-environment-comparison.md#conda-vs-uv-核心差异)

#### "既然有 Docker，为什么还要 .venv？"
→ 阅读 [技术栈选型](./technology-stack-rationale.md#为什么使用-venv) 的 ".venv 与 Docker 的配合"

#### "docker compose up 失败了"
→ 阅读 [项目初始化指南](./project-setup-guide.md#常见问题排查)

#### "怎么连接 Docker 里的数据库？"
→ 阅读 [Docker 数据库配置](./docker-database-setup.md#数据库连接方式)

---

## 🚀 5 分钟快速开始

如果你想立即运行项目，不想读太多文档：

```bash
# 1. 确保已安装 Docker
docker --version

# 2. 克隆项目
git clone <repository_url>
cd fastapi-product-start

# 3. 启动所有服务
docker compose up -d

# 4. 访问 API 文档
open http://localhost:8000/docs

# 5. 访问前端
open http://localhost:5173
# 登录：admin@example.com / changethis
```

遇到问题？查看 [常见问题排查](./project-setup-guide.md#常见问题排查)

---

## 📚 文档版本信息

- **创建日期**：2026-01-29
- **适用项目版本**：
  - Docker Compose: v2.0+
  - PostgreSQL: 18
  - Python: 3.10+
  - uv: 0.5+

---

## 💡 学习路径建议

### 路径 A：快速上手型（推荐新手）

1. 阅读 [技术栈选型](./technology-stack-rationale.md) - 了解整体架构（10 分钟）
2. 直接跳到 [项目初始化指南](./project-setup-guide.md) - 用 Docker 模式启动（20 分钟）
3. 运行成功后，回头阅读 [Python 环境对比](./python-environment-comparison.md) - 理解原理（15 分钟）

**总时间**：约 45 分钟

### 路径 B：系统学习型（推荐有时间）

1. [技术栈选型](./technology-stack-rationale.md) - 建立整体认知
2. [Python 环境对比](./python-environment-comparison.md) - 理解环境管理
3. [Docker 数据库配置](./docker-database-setup.md) - 学习容器化
4. [项目初始化指南](./project-setup-guide.md) - 实操演练

**总时间**：约 1-1.5 小时

### 路径 C：问题驱动型（遇到问题再查）

1. 先尝试运行项目（按 5 分钟快速开始）
2. 遇到问题时，在"按问题查找"中找到对应文档
3. 逐步补充理论知识

---

## 🔗 相关资源

### 项目文档
- [主 README](../README.md) - 项目概述
- [项目结构说明（中文）](../PROJECT_STRUCTURE_ZH.md) - 代码组织
- [Backend 开发指南](../backend/README.md) - 后端开发
- [Frontend 开发指南](../frontend/README.md) - 前端开发
- [部署指南](../deployment.md) - 生产环境部署

### 官方文档
- [FastAPI 官方文档](https://fastapi.tiangolo.com/)
- [uv 官方文档](https://docs.astral.sh/uv/)
- [Docker Compose 文档](https://docs.docker.com/compose/)
- [PostgreSQL 文档](https://www.postgresql.org/docs/)

### 社区资源
- [FastAPI Discord](https://discord.gg/VQjSZaeJmf)
- [Python 中文社区](https://www.python.org/community/)

---

## 🤝 反馈和贡献

如果你发现文档中有错误、不清楚的地方，或者有改进建议：

1. 提交 Issue：描述你的问题或建议
2. 提交 Pull Request：直接修改文档
3. 联系维护者

你的反馈将帮助改进这些文档，让更多 Django/conda 开发者受益！

---

## 📝 文档维护

这些文档会随项目技术栈更新而更新。如果你发现：
- 工具版本已升级（如 uv 0.5 → 0.6）
- 命令输出与文档不一致
- 新的常见问题

请及时提醒维护者更新文档。

---

**开始你的 FastAPI 之旅吧！** 🚀

有问题随时查阅这些文档，或在项目 Issues 中提问。
