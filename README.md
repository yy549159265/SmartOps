<div align="center">

# SmartOps

[官方网站](https://smart-cv.tech/)

**AI 驱动的智能运维助手**：一款面向开发、测试和运维人员的 AI 桌面工具。通过 Agent 将自然语言与实际基础设施工具结合，帮助用户完成日常运维、问题排查和性能分析。


<img src="https://img.shields.io/badge/Vue-3-42b883?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue 3" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/LangChain-1.x-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Tauri-2-FFC131?style=for-the-badge&logo=tauri&logoColor=black" alt="Tauri 2" />
<img src="https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3" />

</div>

## 目录

- [Windows 使用说明](#windows-使用说明)
  - [安装说明](#安装说明)
  - [数据存储](#数据存储)
  - [运行 data 目录](#运行-data-目录)
- [支持组件](#支持组件)
  - [后端](#后端)
  - [运维](#运维)
  - [测试](#测试)

---

## Windows 使用说明

支持 **Windows 10 / 11（64 位）** 桌面系统。

### 安装说明

- 下载安装包后，右键选择「以管理员身份运行」完成安装。
- 安装目录可自定义，默认安装到系统盘根目录下的 `SmartOps` 文件夹。

### 数据存储

> [!WARNING]
> SQLite 数据库用于存储应用本地业务数据，包括已保存的配置及历史数据。请勿随意删除该文件，以免造成数据丢失。

SmartOps 使用当前 Windows 用户的 `%APPDATA%` 目录存储本地应用数据。

**SQLite 数据库位置：**

```text
%APPDATA%\SmartOps\data\smartops.db
```

### 运行 `data` 目录

> [!WARNING]
> Docker、Kubernetes 相关功能依赖对应的客户端程序，如果客户端版本过高导致兼容性问题，请直接更换目录的客户端文件。

安装目录下的 `data` 文件夹用于存储客户端、运行及诊断文件。

| 目录 | 用途 |
|---|---|
| `data/docker` | Docker 客户端及相关运行数据 |
| `data/heapdump` | Java Heap Dump 文件及堆分析数据 |
| `data/k8s` | Kubernetes 客户端及相关配置、运行数据 |
| `data/arthas` | Arthas 诊断工具及相关文件 |

## 支持组件
<div align="center">

### 后端

<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
<img src="https://img.shields.io/badge/Milvus-00A1EA?style=for-the-badge&logo=milvus&logoColor=white" alt="Milvus" />
<img src="https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" alt="S3" />
<img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka" />
<img src="https://img.shields.io/badge/Nacos-00B4E5?style=for-the-badge" alt="Nacos" />
<img src="https://img.shields.io/badge/XXL--JOB-FF6A00?style=for-the-badge" alt="XXL-JOB" />

### 运维

<img src="https://img.shields.io/badge/SSH-333333?style=for-the-badge&logo=gnubash&logoColor=white" alt="SSH" />
<img src="https://img.shields.io/badge/Local-666666?style=for-the-badge&logo=windows&logoColor=white" alt="Local" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" />
<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins" />

### 测试

<img src="https://img.shields.io/badge/API_Debug-6366F1?style=for-the-badge&logo=postman&logoColor=white" alt="API 调试" />
<img src="https://img.shields.io/badge/Load_Testing-8B5CF6?style=for-the-badge&logo=apachejmeter&logoColor=white" alt="压力测试" />
<img src="https://img.shields.io/badge/Heap_Analysis-EF4444?style=for-the-badge&logo=openjdk&logoColor=white" alt="堆分析" />
<img src="https://img.shields.io/badge/API_Center-0EA5E9?style=for-the-badge&logo=fastapi&logoColor=white" alt="API 中心" />

</div>