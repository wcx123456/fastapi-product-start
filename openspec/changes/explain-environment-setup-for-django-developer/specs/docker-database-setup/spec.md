## ADDED Requirements

### Requirement: 对比本地数据库安装和 Docker 数据库

文档必须对比传统的本地安装 MySQL/PostgreSQL 和使用 Docker 容器运行数据库的差异。

#### Scenario: 理解 Docker 数据库的本质
- **WHEN** 读者第一次接触容器化数据库
- **THEN** 文档必须用通俗语言解释 Docker 容器就像一个轻量级虚拟机，数据库运行在容器内，但可以通过端口映射像本地数据库一样访问

#### Scenario: 对比安装复杂度
- **WHEN** 读者习惯于本地安装 MySQL
- **THEN** 文档必须对比说明：
  - 本地方式：下载安装包 → 配置环境变量 → 设置密码 → 创建数据库
  - Docker 方式：编写 compose.yml → 运行 `docker compose up -d`，所有配置在代码中管理

#### Scenario: 理解多项目隔离
- **WHEN** 读者需要为不同项目使用不同数据库版本或配置
- **THEN** 文档必须说明本地安装只能有一个 MySQL 实例（或需要复杂配置），而 Docker 可以为每个项目运行独立的数据库容器

#### Scenario: 理解卸载和清理
- **WHEN** 读者想清理项目环境
- **THEN** 文档必须说明 Docker 容器可以一键删除（`docker compose down -v`），不会在系统中留下残留文件，而本地安装需要手动卸载

### Requirement: 解释 Docker Compose 配置文件

文档必须详细讲解项目中的 compose.yml 文件，特别是数据库服务的配置。

#### Scenario: 理解数据库服务定义
- **WHEN** 读者查看 compose.yml 中的 PostgreSQL 配置
- **THEN** 文档必须逐行解释关键配置项：
  - `image: postgres:16`：使用的数据库镜像和版本
  - `ports: "5432:5432"`：端口映射，本地 5432 映射到容器 5432
  - `environment`：数据库用户名、密码、数据库名等环境变量
  - `volumes`：数据持久化，确保容器重启后数据不丢失

#### Scenario: 理解环境变量的作用
- **WHEN** 读者看到 `POSTGRES_PASSWORD=${POSTGRES_PASSWORD}`
- **THEN** 文档必须说明这些变量从 .env 文件读取，便于在不同环境（开发、测试、生产）使用不同配置

#### Scenario: 理解服务依赖关系
- **WHEN** 读者看到 backend 服务依赖 postgres 服务
- **THEN** 文档必须说明 Docker Compose 会确保数据库先启动，backend 服务才能连接数据库

### Requirement: 说明数据库连接方式

文档必须清晰说明代码如何连接到 Docker 容器中的数据库。

#### Scenario: 理解数据库连接字符串
- **WHEN** 读者查看 .env 文件中的数据库配置
- **THEN** 文档必须解释连接字符串格式：
  - `POSTGRES_SERVER=localhost`：从宿主机访问使用 localhost
  - `POSTGRES_SERVER=postgres`：从其他容器访问使用服务名
  - 端口、用户名、密码、数据库名的配置

#### Scenario: 区分容器内外访问
- **WHEN** 读者疑惑为什么有时用 localhost 有时用服务名
- **THEN** 文档必须说明：
  - 本地运行的代码连接数据库：使用 `localhost:5432`
  - 容器内运行的 backend 服务连接数据库：使用 `postgres:5432`（Docker 网络内部解析）

#### Scenario: 使用数据库客户端连接
- **WHEN** 读者想用 DBeaver 或 pgAdmin 等工具查看数据库
- **THEN** 文档必须提供连接参数：主机 localhost，端口 5432，用户名和密码从 .env 读取

### Requirement: 讲解数据持久化机制

文档必须说明 Docker 容器重启后数据如何保留。

#### Scenario: 理解 Docker volumes 的作用
- **WHEN** 读者担心容器删除后数据丢失
- **THEN** 文档必须解释 compose.yml 中的 volumes 配置将数据存储在宿主机，即使容器删除，数据仍然保留

#### Scenario: 查看和管理数据卷
- **WHEN** 读者想查看数据存储位置
- **THEN** 文档必须提供命令：
  - 列出数据卷：`docker volume ls`
  - 查看数据卷详情：`docker volume inspect <volume_name>`
  - 删除数据卷（危险操作）：`docker compose down -v`

#### Scenario: 备份和恢复数据库
- **WHEN** 读者需要备份开发数据
- **THEN** 文档必须提供基本的备份恢复命令（使用 pg_dump）

### Requirement: 对比 PostgreSQL 和 MySQL 的使用差异

文档必须为习惯 MySQL 的开发者说明 PostgreSQL 的主要差异。

#### Scenario: 理解连接客户端差异
- **WHEN** 读者习惯使用 `mysql` 命令行客户端
- **THEN** 文档必须说明 PostgreSQL 使用 `psql` 客户端，并提供如何进入容器执行命令：
  - `docker compose exec postgres psql -U postgres -d app`

#### Scenario: 理解常用 SQL 差异
- **WHEN** 读者编写查询时遇到语法差异
- **THEN** 文档必须列举关键差异：
  - 字符串拼接：MySQL `CONCAT()` vs PostgreSQL `||`
  - 自增字段：MySQL `AUTO_INCREMENT` vs PostgreSQL `SERIAL`
  - 限制结果：MySQL `LIMIT` vs PostgreSQL `LIMIT`（相同但语义更规范）
  - 大小写敏感：PostgreSQL 默认将标识符转为小写

#### Scenario: 理解数据类型差异
- **WHEN** 读者迁移 MySQL 表结构到 PostgreSQL
- **THEN** 文档必须说明常见类型映射：
  - MySQL `TEXT` → PostgreSQL `TEXT`
  - MySQL `DATETIME` → PostgreSQL `TIMESTAMP`
  - MySQL `TINYINT(1)` → PostgreSQL `BOOLEAN`
  - PostgreSQL 原生支持 `JSON`、`ARRAY` 等高级类型

### Requirement: 提供常用操作命令速查表

文档必须提供 Docker Compose 数据库相关的常用命令清单。

#### Scenario: 启动和停止数据库
- **WHEN** 读者需要管理数据库容器生命周期
- **THEN** 文档必须提供命令清单：
  - 启动所有服务：`docker compose up -d`
  - 只启动数据库：`docker compose up -d postgres`
  - 查看服务状态：`docker compose ps`
  - 停止服务：`docker compose stop`
  - 删除容器：`docker compose down`
  - 删除容器和数据：`docker compose down -v`（谨慎使用）

#### Scenario: 查看日志和调试
- **WHEN** 读者遇到数据库连接问题
- **THEN** 文档必须提供调试命令：
  - 查看数据库日志：`docker compose logs postgres`
  - 实时查看日志：`docker compose logs -f postgres`
  - 进入数据库容器：`docker compose exec postgres bash`

#### Scenario: 重置数据库
- **WHEN** 读者想清空数据库重新开始
- **THEN** 文档必须提供步骤：
  1. 停止服务：`docker compose down`
  2. 删除数据卷：`docker volume rm <project>_postgres_data`
  3. 重新启动：`docker compose up -d`
  4. 运行迁移：`docker compose exec backend alembic upgrade head`

### Requirement: 解释为什么适合 Docker 初学者

文档必须为 Docker 初学者降低心理门槛，说明这个项目是学习 Docker 的良好起点。

#### Scenario: 建立 Docker 学习信心
- **WHEN** 读者完全没有 Docker 经验
- **THEN** 文档必须说明：
  - Docker Compose 配置已经写好，不需要从零学习
  - 只需要学习几个基本命令就能使用
  - 本项目的 Docker 配置是工业级模板，可以作为未来项目的参考

#### Scenario: 提供 Docker 学习路径
- **WHEN** 读者想深入学习 Docker
- **THEN** 文档必须提供学习建议：
  - 先通过本项目实践基本使用
  - 理解容器、镜像、数据卷的概念
  - 推荐的学习资源（官方文档、教程等）

#### Scenario: 说明 Docker 对后续开发的价值
- **WHEN** 读者犹豫是否投入时间学习 Docker
- **THEN** 文档必须说明 Docker 已成为现代软件开发的标准工具，掌握它对职业发展有长远价值
