# VibeCode AI Interview Platform 技术文档

Spring Boot 4.0 + Java 21 + Spring AI + React 智能面试平台。

---

## 一、项目结构

```
interview.guide/
├── VibeCodeInterviewApplication.java  # @SpringBootApplication + @EnableScheduling
│
├── common/                            # 通用基础能力
│   ├── annotation/                    #   @RateLimit（可重复注解，滑动窗口限流）
│   ├── aspect/                        #   RateLimitAspect（AOP + Redis Lua 限流）
│   ├── ai/                            #   StructuredOutputInvoker（结构化输出重试）
│   │                                  #   LlmProviderRegistry（多 LLM Provider 注册与缓存）
│   ├── async/                         #   AbstractStreamConsumer/Producer（Redis Stream 模板）
│   ├── config/                        #   配置类（CORS、S3、ObjectMapper、OpenAPI、LlmProvider）
│   ├── constant/                      #   CommonConstants、AsyncTaskStreamConstants
│   ├── exception/                     #   ErrorCode（10 个错误域 1xxx-10xxx）
│   │                                  #   BusinessException、RateLimitExceededException
│   ├── model/                         #   AsyncTaskStatus
│   └── result/                        #   Result<T>（统一响应包装）
│
├── infrastructure/                    # 技术基础设施
│   ├── export/                        #   PdfExportService（iText 8）
│   ├── file/                          #   文件解析（Tika）、存储（S3）、校验、清洗
│   ├── mapper/                        #   MapStruct 映射器（Interview、Resume、KB、RagChat）
│   └── redis/                         #   RedisService、InterviewSessionCache
│
└── modules/                           # 业务模块（每个模块自包含 MVC 分层）
    ├── resume/                        #   简历管理：上传、解析、AI 评分、去重
    ├── interview/                     #   模拟面试：会话、AI 出题、答题评估、报告导出
    ├── knowledgebase/                 #   知识库：文档上传、向量化（pgvector）、RAG 查询、聊天会话
    ├── interviewschedule/             #   面试日程：日历管理、AI 解析面试邀请
    └── voiceinterview/                #   语音面试：WebSocket 实时通话、ASR/TTS、多轮评估
```

**技术栈**：Spring Boot 4.0 / Java 21（虚拟线程）/ Spring AI 2.0 / JPA + PostgreSQL + pgvector / Redisson / Redis Stream / MapStruct / iText 8 / Apache Tika

**前端**：React 18 + TypeScript + Vite + TailwindCSS 4（`frontend/` 目录）

---

## 二、分层架构

```
Controller → Service → Repository
                ↕
          Infrastructure（RedisService、FileStorageService、PdfExportService）
```

### Controller 层

- 仅路由和委托，禁止业务逻辑
- RESTful 风格：`/api/{module}/{action}`
- 使用 `@RateLimit` 注解做限流（`@Repeatable`，每维度独立 count）
- 通过 `@Valid` + `@RequestBody` 校验请求

### Service 层

- 业务逻辑编排，合理拆分大 Service
- 使用 `LlmProviderRegistry.getChatClientOrDefault(provider)` 获取 ChatClient
- 异步任务通过 Redis Stream
- 所有业务异常使用 `BusinessException(ErrorCode.XXX, message)`

### Repository 层

- Spring Data JPA，继承 `JpaRepository`
- 自定义查询用 `@Query` 或方法命名约定

---

## 三、JavaBean 后缀规则

| 后缀 | 用途 | 示例 |
|------|------|------|
| `XxxEntity` | JPA 持久化 | `ResumeEntity` |
| `XxxDTO` | 跨层数据传输 | `ResumeListItemDTO` |
| `XxxRequest` | 前端请求体 | `CreateInterviewRequest` |
| `XxxResponse` | 前端响应体 | `QueryResponse` |

---

## 四、异常与错误码

### ErrorCode 分域规则

| 域 | 范围 | 示例 |
|----|------|------|
| 通用 | 1xxx | BAD_REQUEST(400) |
| 简历 | 2xxx | RESUME_NOT_FOUND(2001) |
| 面试 | 3xxx | INTERVIEW_SESSION_NOT_FOUND(3001) |
| 存储 | 4xxx | STORAGE_UPLOAD_FAILED(4001) |
| 导出 | 5xxx | EXPORT_PDF_FAILED(5001) |
| 知识库 | 6xxx | KNOWLEDGE_BASE_NOT_FOUND(6001) |
| AI 服务 | 7xxx | AI_SERVICE_TIMEOUT(7002) |
| 限流 | 8xxx | RATE_LIMIT_EXCEEDED(8001) |
| 面试日程 | 9xxx | INTERVIEW_SCHEDULE_NOT_FOUND(9001) |
| 语音面试 | 10xxx | VOICE_SESSION_NOT_FOUND(10001) |

---

## 五、限流组件

```java
@RateLimit(dimension = RateLimit.Dimension.GLOBAL, count = 10)
@RateLimit(dimension = RateLimit.Dimension.IP, count = 10)
public Result<QueryResponse> queryKnowledgeBase(...) { ... }
```

---

## 六、异步任务（Redis Stream）

```java
// 生产者
public class VectorizeStreamProducer extends AbstractStreamProducer<KnowledgeBaseTask> { ... }

// 消费者
public class VectorizeStreamConsumer extends AbstractStreamConsumer<KnowledgeBaseTask> { ... }
```

---

## 七、AI 服务调用

```java
ChatClient chatClient = llmProviderRegistry.getChatClientOrDefault(provider);
String result = structuredOutputInvoker.invokeStructuredOutput(prompt, chatClient, outputConverter);
```

---

## 八、格式与命名

- **2 空格缩进**，列限制 100 字符
- 类名 UpperCamelCase，方法名 lowerCamelCase，常量 UPPER_SNAKE_CASE
- **禁止通配符导入**
- 优先 `record` 作为不可变数据载体

---

## 九、事务规则

- `@Transactional` 放 Service 层
- **禁止**在事务方法内调用外部 API
- 保持事务范围最小

---

## 十、日志规范

- 使用 SLF4J（`@Slf4j`）
- 结构化日志：`log.info("Session created: sessionId={}", id)`
- 异常作为最后一个参数：`log.error("Failed: sessionId={}", id, e)`

---

## 十一、数据库

- PostgreSQL + pgvector（向量搜索，1024 维 COSINE）
- JPA 实体使用 `@Data`、`@Builder`、`@NoArgsConstructor`、`@AllArgsConstructor`

---

## 十二、配置管理

- 配置文件：`application.yml` + `.env`
- 敏感信息放 `.env`，不入版本控制
- 业务配置用 `@ConfigurationProperties`

---

## 十三、测试

- JUnit 5 + Mockito + AssertJ
- `@DisplayName` 中文描述测试意图
- `@Nested` 按功能分组测试