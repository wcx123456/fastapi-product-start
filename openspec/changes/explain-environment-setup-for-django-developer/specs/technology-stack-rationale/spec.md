## ADDED Requirements

### Requirement: 解释 uv 工具的选择原因

文档必须清晰说明为什么本项目使用 uv 而不是传统的 pip 或 conda 进行依赖管理。必须包含 uv 相比传统工具的优势，以及它在现代 Python 开发中的定位。

#### Scenario: Django 开发者理解 uv 的价值
- **WHEN** Django/conda 开发者阅读技术选型说明
- **THEN** 文档必须说明 uv 提供更快的依赖解析速度、统一的工具链（替代 pip + pip-tools + virtualenv）、以及更好的依赖锁定机制

#### Scenario: 解释 uv 与 conda 的定位差异
- **WHEN** 读者疑惑为什么不继续使用 conda
- **THEN** 文档必须说明 conda 侧重于科学计算和跨语言依赖，而 uv 专注于纯 Python 项目的快速依赖管理，本项目作为 Web 应用更适合 uv

### Requirement: 说明 .venv 虚拟环境的使用原因

文档必须解释为什么项目使用 .venv 标准虚拟环境而不是 conda 环境，包括与 Docker 容器化部署的关系。

#### Scenario: 理解 .venv 与项目结构的关系
- **WHEN** 读者查看项目根目录发现 .venv 文件夹
- **THEN** 文档必须说明 .venv 是项目本地的虚拟环境，与项目代码在同一目录下，便于 IDE 识别和版本隔离

#### Scenario: 理解 .venv 与 Docker 的配合
- **WHEN** 读者疑惑既然有 Docker 为什么还需要本地虚拟环境
- **THEN** 文档必须说明本地 .venv 用于开发时的代码提示和调试，Docker 用于运行时环境一致性，两者配合使用

### Requirement: 解释 Docker Compose 的作用和优势

文档必须说明为什么使用 Docker Compose 运行整个开发环境，而不是传统的本地安装数据库和服务的方式。

#### Scenario: 理解容器化开发的优势
- **WHEN** 读者是第一次接触 Docker 的开发者
- **THEN** 文档必须用通俗语言解释容器化可以保证所有开发者使用相同的环境（数据库版本、系统依赖等），避免"在我机器上能跑"的问题

#### Scenario: 对比传统开发方式
- **WHEN** 读者习惯于本地安装 MySQL 和手动配置环境
- **THEN** 文档必须对比说明 Docker Compose 可以通过一个命令启动所有服务，无需手动安装配置数据库、Redis 等依赖

#### Scenario: 理解 Docker 对部署的好处
- **WHEN** 读者疑惑为什么要学习 Docker
- **THEN** 文档必须说明 Docker 不仅简化开发环境，更重要的是开发环境和生产环境使用相同的镜像，减少部署问题

### Requirement: 说明 PostgreSQL 数据库的选择

文档必须解释为什么项目使用 PostgreSQL 而不是 MySQL 或其他数据库。

#### Scenario: 理解 PostgreSQL 的技术优势
- **WHEN** 读者习惯使用 MySQL
- **THEN** 文档必须说明 PostgreSQL 在数据类型支持（如 JSON、数组）、事务处理、并发控制等方面的优势，更适合现代 Web 应用

#### Scenario: 理解 FastAPI 生态的最佳实践
- **WHEN** 读者查看 FastAPI 官方模板
- **THEN** 文档必须说明 PostgreSQL 是 FastAPI 生态中的推荐数据库，与 SQLModel/SQLAlchemy 配合良好

### Requirement: 整体技术栈概览

文档必须提供一个完整的技术栈对比表格，展示从 Django 工作流到 FastAPI 工作流的技术选择变化。

#### Scenario: 快速理解技术栈差异
- **WHEN** 读者想快速了解整体变化
- **THEN** 文档必须提供对比表格，包含以下维度：
  - Python 包管理器：pip/conda → uv
  - 虚拟环境：conda env → .venv
  - Web 框架：Django → FastAPI
  - ORM：Django ORM → SQLModel
  - 数据库：MySQL → PostgreSQL
  - 开发环境：本地安装 → Docker Compose

#### Scenario: 理解技术选型的连贯性
- **WHEN** 读者看到多个工具变化
- **THEN** 文档必须说明这些选择不是孤立的，而是形成了一个现代 Python Web 开发的完整工具链，每个工具都在其领域是当前的最佳实践
