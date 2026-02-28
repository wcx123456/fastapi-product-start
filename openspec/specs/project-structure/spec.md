# project-structure Specification

## Purpose
TBD - created by archiving change add-project-structure-documentation. Update Purpose after archive.
## Requirements
### Requirement: 提供项目概述和技术栈
文档必须使用中文说明项目的基本信息和核心技术栈。

#### Scenario: 开发者查看项目概述
- **WHEN** 开发者打开项目结构文档
- **THEN** 文档显示项目类型（Full Stack FastAPI Template）和主要用途

#### Scenario: 开发者了解技术栈
- **WHEN** 开发者查看技术栈部分
- **THEN** 文档列出后端技术（FastAPI、SQLModel、PostgreSQL）和前端技术（React、TypeScript、Vite、TailwindCSS）

### Requirement: 展示项目目录结构
文档必须以树状图形式展示项目的主要目录结构，说明每个目录的用途。

#### Scenario: 开发者查看根目录结构
- **WHEN** 开发者查看目录结构章节
- **THEN** 文档显示包含 backend、frontend、scripts、openspec 等主要目录的树状图

#### Scenario: 开发者了解目录用途
- **WHEN** 开发者查看某个目录
- **THEN** 该目录旁边有中文说明其作用（如 "backend - 后端 FastAPI 应用"）

### Requirement: 说明后端结构
文档必须详细说明 backend 目录下的文件和子目录结构。

#### Scenario: 开发者查看后端目录
- **WHEN** 开发者查看后端结构说明
- **THEN** 文档列出 app、scripts、tests 等子目录及关键文件（Dockerfile、pyproject.toml）

#### Scenario: 开发者了解 app 目录
- **WHEN** 开发者查看 backend/app 目录说明
- **THEN** 文档说明 core、api、models.py、crud.py 等模块的作用

### Requirement: 说明前端结构
文档必须详细说明 frontend 目录下的文件和子目录结构。

#### Scenario: 开发者查看前端目录
- **WHEN** 开发者查看前端结构说明
- **THEN** 文档列出 src、public、tests 等子目录及配置文件（vite.config.ts、tsconfig.json）

#### Scenario: 开发者了解 src 目录
- **WHEN** 开发者查看 frontend/src 目录说明
- **THEN** 文档说明组件、路由、API 客户端等子目录的作用

### Requirement: 提供关键文件说明
文档必须说明项目根目录下的关键配置文件的作用。

#### Scenario: 开发者了解 Docker Compose 配置
- **WHEN** 开发者查看配置文件说明
- **THEN** 文档解释 compose.yml、compose.override.yml、compose.traefik.yml 的区别和用途

#### Scenario: 开发者了解环境配置
- **WHEN** 开发者查看环境配置说明
- **THEN** 文档说明如何使用 .env 文件进行配置

### Requirement: 包含快速开始指南
文档必须提供简要的快速开始步骤，引导开发者如何运行项目。

#### Scenario: 新开发者首次运行项目
- **WHEN** 开发者按照快速开始指南操作
- **THEN** 引导包含克隆代码、配置环境变量、启动 Docker Compose 等基本步骤

#### Scenario: 开发者查找详细文档
- **WHEN** 开发者需要更详细的说明
- **THEN** 文档提供指向 README.md、development.md、deployment.md 等详细文档的链接

### Requirement: 说明 OpenSpec 集成
文档必须说明项目已集成 OpenSpec 规范驱动开发系统。

#### Scenario: 开发者了解 OpenSpec
- **WHEN** 开发者查看 OpenSpec 相关说明
- **THEN** 文档解释 openspec/ 目录的作用和使用方法

#### Scenario: 开发者使用 OpenSpec 工作流
- **WHEN** 开发者查看 OpenSpec 工作流说明
- **THEN** 文档列出常用的斜杠命令（/opsx:new、/opsx:continue 等）

