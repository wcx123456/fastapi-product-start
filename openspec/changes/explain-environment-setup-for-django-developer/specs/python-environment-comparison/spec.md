## ADDED Requirements

### Requirement: 对比 conda 和 uv 的核心差异

文档必须详细对比 conda 和 uv 在功能、使用场景、性能等方面的差异，帮助 conda 用户理解两者的本质区别。

#### Scenario: 理解工具的定位差异
- **WHEN** 读者想知道 conda 和 uv 的根本区别
- **THEN** 文档必须说明 conda 是跨语言包管理器（Python、R、C++等），而 uv 是专门为 Python 设计的高性能包管理工具

#### Scenario: 对比安装和使用复杂度
- **WHEN** 读者对比两个工具的易用性
- **THEN** 文档必须说明 conda 需要下载大型安装包（Anaconda/Miniconda），而 uv 是轻量级单文件工具，安装更快捷

#### Scenario: 理解依赖解析性能差异
- **WHEN** 读者关心包安装速度
- **THEN** 文档必须说明 uv 使用 Rust 编写，依赖解析速度比 conda 快数倍到数十倍

### Requirement: 对比 conda 环境和 .venv 虚拟环境

文档必须清晰说明 conda 创建的环境和 Python 标准的 .venv 虚拟环境的工作原理差异。

#### Scenario: 理解环境的存储位置
- **WHEN** 读者习惯于 conda 环境存储在中央目录（如 ~/anaconda3/envs/）
- **THEN** 文档必须说明 .venv 虚拟环境通常创建在项目目录下，每个项目有独立的环境文件夹

#### Scenario: 理解 Python 解释器的来源
- **WHEN** 读者疑惑 .venv 从哪里获取 Python 版本
- **THEN** 文档必须说明 .venv 使用系统已安装的 Python 版本创建虚拟环境，而 conda 可以下载安装任意 Python 版本

#### Scenario: 理解多 Python 版本管理
- **WHEN** 读者需要在不同项目使用不同 Python 版本（如 2.7 vs 3.10）
- **THEN** 文档必须说明三种方案：
  - 使用 pyenv 管理多个 Python 版本，然后用 uv 创建 .venv
  - 继续在 conda 中创建特定版本的环境
  - 完全使用 Docker，不依赖本地 Python 版本

### Requirement: 说明依赖管理的差异

文档必须对比 conda 的 environment.yml 和 uv 的 pyproject.toml + uv.lock 依赖管理方式。

#### Scenario: 理解依赖文件格式
- **WHEN** 读者习惯使用 environment.yml 定义依赖
- **THEN** 文档必须说明 uv 使用现代 Python 标准 pyproject.toml 定义项目元数据和依赖，更符合 PEP 规范

#### Scenario: 理解依赖锁定机制
- **WHEN** 读者关心依赖版本的精确控制
- **THEN** 文档必须说明 uv 自动生成 uv.lock 文件，锁定所有直接和间接依赖的精确版本，而 conda 需要手动导出 environment.yml

#### Scenario: 安装依赖的命令对比
- **WHEN** 读者想快速对比常用命令
- **THEN** 文档必须提供命令对照表：
  - 创建环境：`conda create -n myenv python=3.10` vs `uv venv --python 3.10`
  - 安装依赖：`conda env update -f environment.yml` vs `uv sync`
  - 添加新包：`conda install package` vs `uv add package`
  - 激活环境：`conda activate myenv` vs `source .venv/bin/activate`

### Requirement: 解决 Python 版本不匹配的问题

文档必须明确回答用户的核心疑问：如果系统 Python 是 2.7 但项目需要 3.10 怎么办。

#### Scenario: 系统 Python 版本过旧
- **WHEN** 读者的系统默认 Python 是 2.7 或 3.6 等旧版本
- **THEN** 文档必须提供三种解决方案并说明优先级：
  1. **推荐方案**：使用 Docker，完全不依赖本地 Python 版本
  2. **次选方案**：安装 pyenv 管理多个 Python 版本，然后用 uv 指定版本创建虚拟环境
  3. **保留方案**：继续使用 conda 管理 Python 版本，但用 uv 管理依赖（可选）

#### Scenario: 检查当前 Python 版本
- **WHEN** 读者不确定系统 Python 版本
- **THEN** 文档必须提供检查命令：`python --version` 和 `python3 --version`，并说明如何安装合适的 Python 版本

#### Scenario: 使用 pyenv 管理 Python 版本
- **WHEN** 读者选择使用 pyenv 方案
- **THEN** 文档必须提供完整步骤：
  - 安装 pyenv（macOS/Linux）
  - 安装所需 Python 版本：`pyenv install 3.10`
  - 设置项目 Python 版本：`pyenv local 3.10`
  - 验证版本：`python --version`

### Requirement: 提供迁移指南

文档必须为习惯 conda 的开发者提供从 conda 迁移到 uv 的渐进式路径。

#### Scenario: 混合使用 conda 和 uv
- **WHEN** 读者想保留 conda 但尝试 uv
- **THEN** 文档必须说明可以在 conda 环境中安装并使用 uv 管理 Python 包，两者可以共存

#### Scenario: 完全迁移到 uv
- **WHEN** 读者决定完全切换到 uv 工作流
- **THEN** 文档必须说明需要：
  - 安装 pyenv 或确保系统有合适的 Python 版本
  - 学习 pyproject.toml 配置格式
  - 将现有 environment.yml 转换为 pyproject.toml 依赖列表

#### Scenario: 针对本项目的推荐方式
- **WHEN** 读者只想快速运行本项目
- **THEN** 文档必须推荐优先使用 Docker Compose，可以完全跳过本地 Python 环境配置
