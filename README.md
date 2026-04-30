<div align="center">

**VibeCode AI Interview Platform** - 智能AI面试助手，一站式面试准备平台

[![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0-green?logo=springboot)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18.3-blue?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-blue?logo=typescript)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-336791?logo=postgresql)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-6+-red?logo=redis)](https://redis.io/)
[![Spring AI](https://img.shields.io/badge/Spring%20AI-2.0-purple)](https://spring.io/projects/spring-ai)

</div>

---

## 项目介绍

VibeCode AI Interview Platform 是一个基于大语言模型的智能面试准备平台，为求职者提供全方位的面试训练体验。系统集成了简历分析、模拟面试（文字+语音）、知识库问答和面试日程管理等核心功能，助力用户高效备战面试。

### 核心亮点

- **智能简历分析**：支持多格式简历上传，AI自动分析评分，生成专业改进建议
- **沉浸式模拟面试**：Skill驱动出题，覆盖10+技术方向，智能追问，实时评估
- **实时语音面试**：WebSocket双向通信，实时ASR/TTS，模拟真实面试场景
- **RAG知识库**：文档向量化存储，智能检索增强问答，支持多轮对话
- **面试日程管理**：智能解析面试邀请，日历视图管理，面试提醒功能

---

## 技术架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      前端层 (React + TypeScript)                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐    │
│  │ 简历管理 │  │ 模拟面试 │  │ 语音面试 │  │ 知识库管理   │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘    │
└───────┼─────────────┼─────────────┼────────────────┼────────────┘
        │             │             │                │
┌───────▼─────────────▼─────────────▼────────────────▼────────────┐
│                      后端层 (Spring Boot 4.0)                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Controller 层: RESTful API + WebSocket                   │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Service 层: 业务逻辑 + AI调用 + 异步任务                  │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Repository 层: JPA + Vector Store                        │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
        │             │             │                │
        ▼             ▼             ▼                ▼
┌──────────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐
│ PostgreSQL   │ │  Redis   │ │  MinIO   │ │  LLM API     │
│ (pgvector)   │ │ (Stream) │ │ (S3)     │ │  (DashScope) │
└──────────────┘ └──────────┘ └──────────┘ └──────────────┘
```

---

## 技术栈

### 后端技术

| 技术 | 版本 | 说明 |
|------|------|------|
| Spring Boot | 4.0.1 | 应用框架，虚拟线程支持 |
| Java | 21 | 开发语言 |
| Spring AI | 2.0.0-M4 | AI集成框架 |
| Spring AI Agent Utils | 0.7.0 | Skill资源加载 |
| PostgreSQL + pgvector | 14+ | 关系数据库+向量存储 |
| Redis + Redisson | 6+ / 4.0.0 | 缓存+消息队列 |
| Apache Tika | 2.9.2 | 文档解析 |
| iText 8 | 8.0.5 | PDF导出 |
| MapStruct | 1.6.3 | 对象映射 |
| SpringDoc OpenAPI | 3.0.2 | API文档 |
| DashScope SDK | 2.22.7 | ASR/TTS服务 |
| WebSocket | - | 实时语音通信 |

### 前端技术

| 技术 | 版本 | 说明 |
|------|------|------|
| React | 18.3 | UI框架 |
| TypeScript | 5.6 | 开发语言 |
| Vite | 5.4 | 构建工具 |
| Tailwind CSS | 4.1 | 样式框架 |
| React Router | 7.11 | 路由管理 |
| Framer Motion | 12.23 | 动画库 |
| Lucide React | 0.468 | 图标库 |

---

## 功能特性

### 1. 简历管理
- **多格式支持**：PDF、DOCX、DOC、TXT
- **异步分析**：基于Redis Stream的异步处理，支持进度追踪
- **重复检测**：基于内容哈希的重复简历检测
- **报告导出**：PDF格式的结构化分析报告

### 2. 模拟面试
- **Skill驱动出题**：10+技术方向，覆盖Java、前端、算法、系统设计等
- **智能追问**：支持多轮追问，模拟真实面试场景
- **统一评估引擎**：文字/语音面试共用评估引擎
- **历史去重**：自动排除已问过的题目

### 3. 语音面试
- **实时流式对话**：句子级并发TTS，边生成边播放
- **服务端VAD**：自动断句，实时字幕
- **暂停/恢复**：支持面试暂停和恢复
- **回声防护**：避免AI语音被误录入

### 4. 知识库管理
- **文档智能处理**：自动分块、向量化
- **RAG检索增强**：查询改写、相似度匹配
- **流式响应**：SSE打字机式输出
- **会话管理**：多轮对话记忆

### 5. 面试日程
- **邀请解析**：AI解析飞书/腾讯会议/Zoom邀请
- **日历视图**：日/周/月视图切换
- **状态流转**：自动过期、手动标记
- **面试提醒**：可配置提醒时间

---

## 快速开始

### 环境要求

| 依赖 | 版本 | 必需 |
|------|------|------|
| JDK | 21+ | 是 |
| Node.js | 18+ | 是 |
| pnpm | 10+ | 推荐 |
| Docker | - | 推荐 |

### 1. 克隆项目

```bash
git clone https://github.com/your-username/vibecode-interview.git
cd vibecode-interview
```

### 2. 配置环境变量

```bash
cp .env.example .env
```

编辑 `.env` 文件，填写必要的配置：

```env
# 阿里云百炼 API Key（必需）
AI_BAILIAN_API_KEY=your_dashscope_api_key

# 可选：其他模型Provider
PROVIDER_KIMI_API_KEY=
PROVIDER_DEEPSEEK_API_KEY=
PROVIDER_GLM_API_KEY=
```

### 3. 启动依赖服务

```bash
# 启动 PostgreSQL、Redis、MinIO
docker compose -f docker-compose.dev.yml up -d
```

### 4. 启动应用

**后端：**
```bash
./gradlew :app:bootRun
```

服务启动于 `http://localhost:8080`

**前端：**
```bash
cd frontend
pnpm install
pnpm dev
```

服务启动于 `http://localhost:5173`

---

## Docker 部署

```bash
# 复制配置文件
cp .env.example .env
# 编辑 .env，填入 AI_BAILIAN_API_KEY

# 启动所有服务
docker-compose up -d --build
```

访问地址：
- 前端：`http://localhost`
- 后端：`http://localhost:8080`
- API文档：`http://localhost:8080/swagger-ui.html`

---

## 项目结构

```
vibecode-interview/
├── app/                              # 后端应用
│   ├── src/main/java/com/vibecode/interview/
│   │   ├── VibeCodeInterviewApplication.java
│   │   ├── common/                   # 通用基础能力
│   │   │   ├── ai/                   # LLM Provider、结构化输出
│   │   │   ├── annotation/           # 限流注解
│   │   │   ├── aspect/               # AOP切面
│   │   │   ├── async/                # Redis Stream模板
│   │   │   ├── config/               # 配置类
│   │   │   ├── evaluation/           # 评估引擎
│   │   │   ├── exception/            # 异常处理
│   │   │   └── result/               # 统一响应
│   │   ├── infrastructure/           # 基础设施
│   │   │   ├── export/               # PDF导出
│   │   │   ├── file/                 # 文件处理
│   │   │   ├── mapper/               # 映射器
│   │   │   └── redis/                # Redis服务
│   │   └── modules/                  # 业务模块
│   │       ├── interview/            # 模拟面试
│   │       ├── voiceinterview/       # 语音面试
│   │       ├── knowledgebase/        # 知识库
│   │       ├── resume/               # 简历管理
│   │       └── interviewschedule/    # 面试日程
│   └── src/main/resources/
│       ├── application.yml           # 应用配置
│       ├── prompts/                  # AI提示词模板
│       ├── scripts/                  # Redis Lua脚本
│       └── skills/                   # 面试Skill定义
├── frontend/                         # 前端应用
├── docker-compose.yml                # 完整部署配置
├── docker-compose.dev.yml            # 开发依赖配置
└── .env.example                      # 环境变量示例
```

---

## 核心设计

### 异步任务处理

基于 Redis Stream 实现异步任务队列：

```java
// 生产者 - 投递任务
public class VectorizeStreamProducer extends AbstractStreamProducer<KnowledgeBaseTask> { ... }

// 消费者 - 处理任务
public class VectorizeStreamConsumer extends AbstractStreamConsumer<KnowledgeBaseTask> {
    @Override
    protected void processMessage(KnowledgeBaseTask task) {
        // 执行向量化处理
    }
}
```

### 限流组件

支持多维度限流的可重复注解：

```java
@RateLimit(dimension = RateLimit.Dimension.GLOBAL, count = 100)
@RateLimit(dimension = RateLimit.Dimension.IP, count = 10)
public Result<QueryResponse> queryKnowledgeBase(...) { ... }
```

### 结构化输出重试

```java
String result = structuredOutputInvoker.invokeStructuredOutput(
    prompt, chatClient, outputConverter
);
```

---

## 开发规范

- **代码风格**：2空格缩进，100字符换行
- **命名约定**：类名UpperCamelCase，方法名lowerCamelCase
- **异常处理**：统一使用 `BusinessException`
- **事务管理**：`@Transactional` 仅在Service层使用
- **配置管理**：使用 `@ConfigurationProperties` 集中管理

---

## 许可证

MIT License

---

## 贡献

欢迎提交 Issue 和 Pull Request！