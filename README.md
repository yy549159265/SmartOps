# SmartOps

<div align="center">

# SmartOps

**AI 驱动的智能运维助手**：连接服务器、数据库、中间件和监控系统，通过自然语言实现智能查询、故障诊断与运维操作。

<br />

<img src="https://img.shields.io/badge/Vue-3-42b883?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue 3" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/LangChain-1.x-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Tauri-2-FFC131?style=for-the-badge&logo=tauri&logoColor=black" alt="Tauri 2" />
<img src="https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />

</div>

## 🚀 功能介绍

SmartOps 是一款面向开发、测试和运维人员的 AI 桌面工具。通过 Agent 将自然语言与实际基础设施工具结合，帮助用户完成日常运维、问题排查和性能分析。

### 基础设施组件

| 分类 | 组件 | 功能 |
|---|---|---|
| 服务器 | SSH / SFTP | 远程连接、命令执行、文件管理 |
| 数据库 | MySQL | SQL 查询、事务、锁及性能分析 |
| 缓存 | Redis | 数据查询、内存分析、缓存排查 |
| 消息队列 | Kafka | Topic、消息、消费组及积压分析 |
| 容器 | Docker | 容器、镜像及运行状态管理 |
| 容器编排 | Kubernetes | 集群资源、Pod、日志及资源分析 |
| 监控 | Prometheus | 指标查询、性能分析 |
| 监控 | Grafana | 监控面板与指标查看 |
| 接口 | HTTP API | 接口调试、请求与响应分析 |
| 测试 | 压力测试 | 接口负载与性能测试 |
| Java 诊断 | Arthas | JVM 信息查询、运行时诊断 |

### AI Agent

- **自然语言交互**：通过对话描述需求，无需记忆复杂命令。
- **智能工具调用**：根据任务选择合适的组件和工具。
- **多步骤执行**：支持复杂任务的分步分析与执行。
- **故障诊断**：结合日志、监控指标和组件状态进行关联分析。
- **上下文记忆**：支持多轮对话和连续任务。
- **技能系统**：通过领域技能指导 Agent 进行查询、分析和操作。

### 安全控制

- 组件级权限配置。
- 分级风险控制。
- 根据操作风险限制执行权限。
- 高风险操作限制。
- 工具调用与领域技能双重约束。

## 🛠️ 技术栈

| 模块 | 技术 |
|---|---|
| 桌面应用 | Tauri 2 |
| 前端 | Vue 3、TypeScript |
| 后端 | Python、FastAPI |
| Agent | LangChain 1.x |
| 数据存储 | SQLite、MySQL |
| 工具集成 | MCP |
| 容器部署 | Docker |

## 📦 项目结构

```text
SmartOps/
├── backend/          # Python 后端
├── frontend/         # Vue 前端
├── src-tauri/        # Tauri 桌面应用
├── docs/             # 项目文档
└── README.md
```

## 🚀 快速开始

### 环境要求

- Python
- Node.js
- Rust
- Tauri 2 开发环境

### 启动后端

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8765
```

前端与桌面端请根据项目配置启动。

## 🖥️ 应用平台

SmartOps 采用 Tauri 2 构建桌面应用，面向 Windows 和 macOS 平台。

## 📄 License

本项目采用 MIT License。

