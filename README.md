# Blog and OJ

> 基于 Spring Cloud Alibaba 的前后端分离博客与在线判题平台

## 目录

- [项目简介](#项目简介)
- [系统架构](#系统架构)
- [核心功能](#核心功能)
- [项目结构](#项目结构)
- [技术栈](#技术栈)
- [运行环境](#运行环境)
- [配置说明](#配置说明)
- [后端启动](#后端启动)
- [前端启动](#前端启动)
- [常用命令](#常用命令)
- [服务端口与启动顺序](#服务端口与启动顺序)
- [常见问题](#常见问题)

## 项目简介

Blog and OJ 将个人博客与在线判题（Online Judge，OJ）整合到同一套系统中。用户可以注册登录、发布和管理博客，也可以浏览题库、在线编写代码并提交判题，实时查看判题结果和个人提交记录。管理员可以管理用户、审计登录记录、维护题目与测试用例，并监控判题服务的运行状态。

项目已从单体 Spring Boot 应用演进为基于 Spring Cloud / Spring Cloud Alibaba 的前后端分离微服务架构。前端是 Vue 3 单页应用 `web`，后端由 `gateway`、`backend`、`evaluatesystem` 三个 Spring Boot 微服务组成。服务通过 Nacos 完成注册发现与配置管理，通过 RabbitMQ 解耦判题任务，通过 Docker 提供隔离的代码运行环境。

## 系统架构

### 服务组成

| 模块 | 默认端口 | 主要技术 | 职责 |
| --- | --- | --- | --- |
| `web` | 8080 | Vue 3、Vue CLI 5、Vue Router 4、Vuex 4、Bootstrap 5、Ace Editor | 提供博客、题库、在线判题、个人空间和管理后台页面 |
| `gateway` | 8000 | Spring Cloud Gateway、Nacos Discovery、Spring Cloud LoadBalancer | 统一入口，负责 HTTP 路由、WebSocket 代理和跨域处理 |
| `backend` | 3000 | Spring Boot、Spring Security + JWT、MyBatis-Plus、Redis、RabbitMQ、WebSocket、OpenFeign、Resilience4j | 承担用户、博客、题库、提交记录、管理接口和判题结果推送 |
| `evaluatesystem` | 3001 | Spring Boot、RabbitMQ、docker-java、Hutool | 消费判题任务，在 Docker 沙箱中编译运行代码并回传结果 |

核心链路为 `web → Gateway 8000 → backend 3000 → RabbitMQ / OpenFeign + Resilience4j → evaluatesystem 3001 → Docker 沙箱`，判题结果沿 `RabbitMQ → backend → WebSocket → web` 返回。

### 架构图

```mermaid
flowchart LR
    Browser["浏览器<br/>Vue 3 前端 :8080"] -->|"HTTP / WebSocket"| Gateway["Gateway :8000"]
    Gateway -->|"/user/** /oj/** /manage/**"| Backend["Backend :3000"]
    Gateway -->|"/websocket/**"| Backend
    Backend -->|"evaluate.task"| MQ[("RabbitMQ")]
    MQ -->|"evaluate.task.queue"| Evaluate["EvaluateSystem :3001"]
    Evaluate -->|"docker-java"| Docker["Docker 沙箱"]
    Evaluate -->|"evaluate.result"| MQ
    MQ -->|"evaluate.result.queue"| Backend
    Backend -->|"WebSocket 实时结果"| Browser
    Backend -->|"OpenFeign + Resilience4j /status/"| Evaluate
    Backend --> MySQL[("MySQL 8")]
    Backend --> Redis[("Redis")]
    Backend --> MinIO[("MinIO")]
    Gateway -.-> Nacos[("Nacos")]
    Backend -.-> Nacos
    Evaluate -.-> Nacos
```

### 请求与判题链路

1. 前端所有 HTTP 请求统一访问 `VUE_APP_API_BASE`，默认是 `http://127.0.0.1:8000`。Gateway 根据路径谓词把 `/user/**`、`/oj/**`、`/manage/**` 转发到 `backend`，把 `/websocket/**` 以 `lb:ws://backend` 转发到 `backend`。
2. `backend` 处理认证、博客、题库、提交记录和管理接口。提交判题时，`AddEvaluateServiceImpl` 读取题目对应的测试用例，把代码、语言、用户 ID、题目 ID、输入列表和输出列表投递到 `evaluate.task.exchange`，路由键为 `evaluate.task`。
3. `evaluatesystem` 的 `EvaluatePool` 监听 `evaluate.task.queue`。`Consumer` 将代码写入临时目录，调用 `javac` 编译，再创建 Docker 容器逐个测试用例执行并比对输出。
4. 判题结果以 `evaluate.result` 路由键发送到 `evaluate.result.exchange`。`backend` 的 `EndEvaluateServiceImpl` 监听 `evaluate.result.queue`。
5. `backend` 将结果写入 `record_of_question` 提交记录表，并通过 WebSocket 端点 `/websocket/{userId}` 推送 `user_id`、`evaluation_id`、`score`、`state`。
6. 管理后台通过 `EvaluateSystemClient` 以 OpenFeign 调用 `evaluatesystem` 的 `/status/`，读取在线状态、队列积压和并发运行数。Resilience4j 负责熔断降级，`CircuitBreakerController` 返回熔断器实时指标。

### 关键设计

- Nacos 同时承担服务注册发现与配置中心。`gateway`、`backend`、`evaluatesystem` 都注册到同一个 Nacos 注册中心。
- Gateway 只负责路由、WebSocket 代理和跨域，不直接访问数据库。
- RabbitMQ 使用两个持久化 Direct Exchange 解耦提交与结果回传，避免判题服务阻塞主业务请求。
- 判题容器禁用网络，根文件系统只读，内存上限 100 MB，CPU 限制为 1 核，运行镜像为 `eclipse-temurin:8-jdk`。
- 博客和题目详情读取使用 Guava BloomFilter 预判，再访问 Redis 缓存，降低缓存穿透风险。
- 判题服务离线时，OpenFeign 降级工厂返回离线信息，管理后台仍能展示状态。

## 核心功能

### 用户认证与个人设置

- 注册与登录。注册接口是 `POST /user/account/register/`，密码使用 BCrypt 加密存储。登录接口是 `POST /user/account/token/`，返回 JWT，令牌有效期 14 天。
- JWT 鉴权。前端在请求头携带 `Authorization: Bearer <token>`。`JwtAuthenticationTokenFilter` 解析令牌，从 Redis 的 `user:{id}` 缓存或 MySQL 读取用户并写入 Spring Security 上下文，用户缓存有效期 10 分钟。
- 个人信息。`GET /user/account/info/` 返回用户 ID、用户名、头像和管理员标识，被封禁账号会被拒绝。
- 头像上传。`POST /user/account/avatar/upload/` 将头像写入 MinIO，支持 PNG、JPEG、WebP，单文件上限 5 MB。
- 个人空间与设置页。展示账号信息、UID、角色和头像，并提供博客管理、刷题记录和头像修改入口。

### 博客系统

- 分页浏览。`GET /user/bot/all/getlist/` 每页 10 条，支持按标题和简介搜索，按修改时间与 ID 倒序返回。
- 博客 CRUD。接口包括 `/user/bot/add/`、`/user/bot/update/`、`/user/bot/remove/`、`/user/bot/get/`，以及当前用户的博客列表 `/user/bot/getlist/`。标题上限 50 字，简介上限 300 字，正文上限 10000 字。
- Markdown 与所见即所得编辑。前端使用 `MarkdownContent` 和 `markdown.mjs` 渲染 Markdown，使用 `MarkdownEditor` 与 `wysiwygMarkdown.mjs` 提供所见即所得编辑体验。
- 博客图片。`POST /user/blog/image/upload/` 将图片上传到 MinIO，支持 PNG、JPEG、WebP、GIF，单文件上限 5 MB，并校验文件扩展名、MIME 类型和文件头。
- 缓存与防穿透。博客详情读取先经过 Guava BloomFilter 判断 ID 是否存在，再查询 Redis 的 `blog:{id}` 缓存，缓存未命中时回源 MySQL。新增博客会同步写入布隆过滤器，更新博客会刷新 Redis 缓存。

### OJ 在线判题

- 题库分页。`GET /oj/topic/getlist/` 在传入 `page` 参数时每页 20 条，未传 `page` 时返回全部题目。分页结果支持按题号、标题和描述搜索，按题目 ID 升序返回。
- 题目详情。`GET /oj/topic/get/` 返回题目标题、描述、时间限制、内存限制、测试点数、输入输出格式、样例和提示。详情读取同样使用 BloomFilter 与 Redis 的 `topic:{id}` 缓存。
- 在线编码。题目详情页集成 Ace Editor（`vue3-ace-editor` 与 `ace-builds`），提供 C、C++、Java、Python、JavaScript 的语法模式和代码模板。当前判题服务实际执行的运行时为 Java，使用 `Main.java` 和 `eclipse-temurin:8-jdk` 镜像。提交前需要在语言选择器中切换到 Java。
- 代码提交。`POST /oj/evaluate/add/` 提交 `evaluateId`、`code`、`language`。`backend` 将判题消息投递到 RabbitMQ，由 `evaluatesystem` 异步消费。
- Docker 沙箱。判题容器禁用网络，根文件系统只读，内存上限 100 MB，CPU 限制为 1 核。`Consumer` 使用 `javac` 编译代码，逐测试用例执行并比对标准输出。
- 实时结果。判题完成后，`backend` 通过 WebSocket 推送结果，前端 `ResultModal` 展示得分与状态。当前状态包括 `Accepted`、`Wrong Answer`、`Compile Error`、`Runtime Error`。
- 提交记录与题解。`GET /oj/record/getlist/` 返回当前用户的提交记录。`GET /oj/answer/get/` 按 `topic_id` 返回题解，前端通过 `/answer/:id` 展示答案详情。

### 管理员后台

- 访问入口。前端路由包括 `/manage/users/`、`/manage/login-records/`、`/manage/topics/`、`/manage/runtime-status/`，由 `requiresAdmin` 路由守卫限制，只有 `root` 为 `true` 的账号可以进入。
- 用户管理。`GET /manage/user/gitlist/` 返回用户列表，`GET /user/account/banned/` 封禁或解封账号。列表展示用户名、角色和账号状态。
- 登录记录审计。`AopLog` 在调用用户信息接口后记录用户名、来源 IP 和登录时间，后台通过 `GET /manage/record/login/` 查询，前端按时间倒序展示最近 100 条。
- 题目与测试用例管理。后台通过 `/oj/topic/add/`、`/oj/topic/updata/`、`/oj/topic/remove/` 维护题目，通过 `POST /manage/evaluate/get/` 读取测试用例，通过 `POST /manage/evaluate/updata/` 保存测试用例。相关组件位于 `web/src/components/manage/`。
- 运行状态监控。`GET /manage/judge/status/` 返回判题服务在线状态、`evaluate.task.queue` 积压数量和并发运行数（`running`）。`GET /manage/judge/circuitbreaker/` 返回 Resilience4j 熔断器的状态、失败率、慢调用率、缓冲调用数、成功与失败调用数、阈值和半开状态配置。页面支持手动刷新与自动刷新。

## 项目结构

以下目录树省略了 IDE 配置、构建产物和 `node_modules`，只保留与开发、配置和运行直接相关的结构。

```text
Blog-and-OJ/
├── backendcloud/                         # Spring Cloud 微服务聚合工程
│   ├── pom.xml                           # 父 POM，管理 Java 8、Spring Boot、Spring Cloud 与 Spring Cloud Alibaba 版本
│   ├── gateway/                          # API 网关，端口 8000
│   │   ├── pom.xml
│   │   └── src/
│   │       ├── main/
│   │       │   ├── java/com/bao/backend/gateway/
│   │       │   │   ├── GatewayApplication.java
│   │       │   │   └── nacosdiscovery/NacosDiscoveryConfiguration.java
│   │       │   └── resources/application.yml
│   │       └── test/java/com/bao/backend/gateway/GatewayApplicationTests.java
│   ├── backend/                          # 主业务服务，端口 3000
│   │   ├── pom.xml
│   │   └── src/
│   │       ├── main/
│   │       │   ├── java/com/bao/backend/
│   │       │   │   ├── aspect/AopLog.java
│   │       │   │   ├── config/
│   │       │   │   │   ├── filter/JwtAuthenticationTokenFilter.java
│   │       │   │   │   ├── CorsConfig.java
│   │       │   │   │   ├── MybatisPlusConfig.java
│   │       │   │   │   ├── RabbitmqConfig.java
│   │       │   │   │   ├── RabbitMqConfiguration.java
│   │       │   │   │   ├── SecurityConfig.java
│   │       │   │   │   └── WebSocketConfig.java
│   │       │   │   ├── consumer/WebSocketServer.java
│   │       │   │   ├── controller/
│   │       │   │   │   ├── blog/          # 博客增删改查与图片上传
│   │       │   │   │   ├── manage/        # 用户、登录记录、题目用例与运行状态
│   │       │   │   │   ├── oj/
│   │       │   │   │   │   ├── answer/
│   │       │   │   │   │   ├── evaluate/
│   │       │   │   │   │   ├── record/
│   │       │   │   │   │   └── topic/
│   │       │   │   │   └── user/account/  # 注册、登录、信息与头像
│   │       │   │   ├── mapper/            # MyBatis-Plus Mapper
│   │       │   │   ├── model/PageResponse.java
│   │       │   │   ├── pojo/              # 用户、博客、题目、提交记录、题解等实体
│   │       │   │   ├── producer/OjRabbitmq.java
│   │       │   │   ├── service/
│   │       │   │   │   ├── blog/
│   │       │   │   │   ├── impl/
│   │       │   │   │   ├── manage/
│   │       │   │   │   ├── oj/
│   │       │   │   │   └── user/
│   │       │   │   ├── utils/
│   │       │   │   │   ├── BloomInitializer.java
│   │       │   │   │   ├── EvaluateSystemClient.java
│   │       │   │   │   ├── JwtUtil.java
│   │       │   │   │   └── PaginationUtils.java
│   │       │   │   └── BackendApplication.java
│   │       │   └── resources/
│   │       │       └── application.properties
│   │       └── test/java/com/bao/backend/ # 分页、博客图片、删除、用户信息等测试
│   ├── evaluatesystem/                   # 判题服务，端口 3001
│   │   ├── pom.xml
│   │   └── src/
│   │       ├── main/
│   │       │   ├── java/com/evaluatesystem/
│   │       │   │   ├── config/
│   │       │   │   │   ├── RabbitmqConfig.java
│   │       │   │   │   └── RabbitMqConfiguration.java
│   │       │   │   ├── controller/StatusController.java
│   │       │   │   ├── service/
│   │       │   │   │   ├── EvaluateService.java
│   │       │   │   │   └── utils/
│   │       │   │   │       ├── Consumer.java
│   │       │   │   │       ├── DockerOutputCollector.java
│   │       │   │   │       ├── EvaluateMessage.java
│   │       │   │   │       ├── EvaluatePool.java
│   │       │   │   │       └── ProcessUtils.java
│   │       │   │   └── EvaluateSystemApplication.java
│   │       │   └── resources/application.properties
│   │       └── test/java/com/evaluatesystem/service/utils/DockerOutputCollectorTests.java
│   └── globalCode/                       # 判题运行期生成的临时代码目录
├── web/                                  # Vue 3 前端，端口 8080
│   ├── .env.development                  # 前端统一 API 入口
│   ├── package.json
│   ├── package-lock.json
│   ├── vue.config.js
│   ├── babel.config.js
│   ├── jsconfig.json
│   ├── README.md
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   │   ├── admin.mjs                 # 管理后台接口封装
│   │   │   └── blogImages.mjs            # 博客图片上传接口
│   │   ├── assets/
│   │   │   ├── images/
│   │   │   └── styles/theme.css
│   │   ├── components/
│   │   │   ├── manage/
│   │   │   │   ├── DeleteTopicModal.vue
│   │   │   │   ├── EvaluateModal.vue
│   │   │   │   └── TopicFormModal.vue
│   │   │   ├── AppFooter.vue
│   │   │   ├── ContentField.vue
│   │   │   ├── MarkdownContent.vue
│   │   │   ├── MarkdownEditor.vue
│   │   │   ├── NavBar.vue
│   │   │   └── ResultModal.vue
│   │   ├── router/index.js
│   │   ├── store/
│   │   │   ├── index.js
│   │   │   ├── topic.js
│   │   │   └── user.js
│   │   ├── utils/
│   │   │   ├── admin.mjs
│   │   │   ├── bodyScrollLock.mjs
│   │   │   ├── format.mjs
│   │   │   ├── judgeSubmission.mjs
│   │   │   ├── markdown.mjs
│   │   │   ├── markdownEditing.mjs
│   │   │   ├── markdownImages.mjs
│   │   │   ├── pagination.mjs
│   │   │   └── wysiwygMarkdown.mjs
│   │   ├── views/
│   │   │   ├── answer/AnswerDetail.vue
│   │   │   ├── error/NotFound.vue
│   │   │   ├── manage/
│   │   │   │   ├── ManageLoginRecordsView.vue
│   │   │   │   ├── ManageRuntimeStatusView.vue
│   │   │   │   ├── ManageTopicsView.vue
│   │   │   │   └── ManageUsersView.vue
│   │   │   ├── pk/PkIndexView.vue
│   │   │   ├── ranklist/
│   │   │   │   ├── QuestionDetails.vue
│   │   │   │   └── RanKlistIndexView.vue
│   │   │   ├── record/RecordIndexView.vue # 排行页占位视图
│   │   │   └── user/bot/
│   │   │       ├── account/
│   │   │       │   ├── UserAccountLoginView.vue
│   │   │       │   └── UserAccountRegisterView.vue
│   │   │       ├── settings/UserSettingsView.vue
│   │   │       └── UserBotIndexView.vue
│   │   ├── App.vue
│   │   ├── config.mjs                    # API_BASE 与 WS_BASE
│   │   └── main.js
│   └── tests/unit/                       # Node.js Test Runner 单元测试
│       ├── AdminAccess.test.mjs
│       ├── AdminApi.test.mjs
│       ├── AdminListViews.test.mjs
│       └── ...（其余测试文件）
└── README.md
```

## 技术栈

### 前端

| 技术 | 版本或依赖 | 用途 |
| --- | --- | --- |
| Vue 3 | `^3.2.13` | 构建前端页面与组件 |
| Vue CLI 5 | `~5.0.0`，`vue-cli-service ^5.0.10` | 开发、构建与工程管理 |
| Vue Router 4 | `^4.0.3` | 前端路由与导航守卫 |
| Vuex 4 | `^4.0.0` | 用户、题目等全局状态管理 |
| Bootstrap 5 | `^5.3.8` | 页面布局与基础样式 |
| Bootstrap Icons | `^1.13.1` | 图标系统 |
| jQuery | `^3.7.1` | 部分 HTTP 请求与页面交互 |
| Ace Editor | `ace-builds ^1.43.6`、`vue3-ace-editor ^2.2.4` | 在线代码编辑器 |
| Node.js Test Runner | `node --test` | 前端单元测试 |
| ESLint | `^7.32.0`、`eslint-plugin-vue ^8.0.3` | 代码规范检查 |

### 后端与基础设施

| 技术 | 版本或说明 | 用途 |
| --- | --- | --- |
| Java 8 | 编译与运行目标 | 后端服务与用户代码判题版本 |
| Spring Boot | 2.6.13 | 微服务基础框架 |
| Spring Cloud | 2021.0.9 | 微服务治理基础 |
| Spring Cloud Alibaba | 2021.0.5.0 | Nacos 等 Alibaba 组件集成 |
| Spring Cloud Gateway | 随 Spring Cloud 版本 | 统一 API 网关与 WebSocket 代理 |
| Nacos | 服务端 8848 | 服务注册发现与配置中心 |
| OpenFeign + Spring Cloud LoadBalancer | 随 Spring Cloud 版本 | 服务间声明式调用与负载均衡 |
| Resilience4j | `spring-cloud-starter-circuitbreaker-resilience4j` | 熔断、降级与指标 |
| Spring Security + JWT | `jjwt 0.11.5` | 登录认证与接口鉴权 |
| MyBatis-Plus | 3.5.15 | 数据访问与 CRUD |
| MySQL | 8，驱动 8.0.33 | 用户、博客、题目、提交记录存储 |
| Redis | `spring-boot-starter-data-redis` | 用户、博客、题目缓存 |
| Guava BloomFilter | 32.1.3-jre | 博客和题目 ID 预判，防止缓存穿透 |
| RabbitMQ | `spring-boot-starter-amqp` | 判题任务分发与结果回传 |
| WebSocket | `spring-boot-starter-websocket` | 判题结果实时推送 |
| Docker / docker-java | docker-java 3.7.1 | 隔离编译和运行用户代码 |
| MinIO | Java SDK | 头像与博客图片对象存储 |
| Hutool | 5.8.44 | 判题服务的文件、计时等工具 |
| Maven | 3.8 及以上 | Java 依赖管理与项目构建 |

## 运行环境

启动项目前建议准备以下环境。

| 组件 | 建议版本 | 默认端口 | 用途 |
| --- | --- | --- | --- |
| Node.js | 16 及以上 | - | 前端开发与单元测试 |
| npm | 8 及以上 | - | 前端依赖管理 |
| JDK | 8 | - | 后端编译与运行 |
| Maven | 3.8 及以上 | - | 后端构建 |
| Nacos | 2.x | 8848 | 服务注册发现与配置中心 |
| MySQL | 8 | 3306 | 业务数据存储 |
| Redis | 6 及以上 | 6379 | 用户、博客、题目缓存 |
| RabbitMQ | 3.x | 5672 | 判题任务与结果消息 |
| Docker | Docker Engine 或 Docker Desktop | - | 判题沙箱 |
| MinIO | 稳定版 | 9000 | 头像与博客图片对象存储 |

所有组件可以运行在同一台开发机上，也可以分开部署。表中端口是默认值，实际值以 Nacos 配置和本地配置文件为准。

## 配置说明

### 从环境变量迁移到 Nacos

早期版本通过 `BLOG_OJ_*` 环境变量注入连接信息。当前代码已迁移到 Nacos 配置中心。`backend` 与 `evaluatesystem` 的 `application.properties` 只保留服务名、端口、Nacos 地址、Nacos 账号和配置导入语句。

`backend` 的核心配置结构如下。

```properties
server.port=3000
spring.application.name=backend
spring.cloud.nacos.server-addr=<nacos-host>:8848
spring.cloud.nacos.username=<nacos-username>
spring.cloud.nacos.password=<nacos-password>
spring.cloud.nacos.discovery.ip=127.0.0.1
spring.config.import=nacos:common.properties,nacos:${spring.application.name}.properties
```

`evaluatesystem` 使用相同的结构，端口为 3001，`spring.application.name` 为 `evaluatesystem`。

`common.properties` 放置多个服务共享的配置，`backend.properties` 与 `evaluatesystem.properties` 放置服务差异配置。Nacos 中的数据 ID 需要与 `spring.config.import` 中声明的名称一致。

`spring.cloud.nacos.discovery.ip` 表示服务注册到 Nacos 的地址。本机联调时可以使用 `127.0.0.1`。跨机器部署时应改为 Gateway 和其他服务能够访问的地址。

### Gateway 配置

`gateway` 不通过 `spring.config.import` 拉取配置，而是在 `application.yml` 中直接声明 Nacos 服务发现、路由规则和跨域配置。

```yaml
server:
  port: 8000

spring:
  application:
    name: gateway
  cloud:
    nacos:
      discovery:
        server-addr: <nacos-host>:8848
        username: <nacos-username>
        password: <nacos-password>
    gateway:
      discovery:
        locator:
          enabled: false
      routes:
        - id: backend-http
          uri: lb://backend
          predicates:
            - Path=/user/**,/oj/**,/manage/**
        - id: backend-ws
          uri: lb:ws://backend
          predicates:
            - Path=/websocket/**
      globalcors:
        cors-configurations:
          '[/**]':
            allowedOrigins:
              - "http://localhost:8080"
            allowedMethods: "*"
            allowedHeaders: "*"
            allowCredentials: true
            maxAge: 3600
      default-filters:
        - DedupeResponseHeader=Access-Control-Allow-Origin Access-Control-Allow-Credentials
```

如果前端改用其他域名或端口，需要同步修改 Gateway 的 `allowedOrigins` 和 `backend` 的 `CorsConfig`。

### Nacos 中需要维护的配置类别

| 配置类别 | 关键配置项 | 说明 |
| --- | --- | --- |
| MySQL 数据源 | `spring.datasource.url`、`spring.datasource.username`、`spring.datasource.password`、`spring.datasource.driver-class-name` | 用户、博客、题目、测试用例与提交记录存储 |
| Redis 连接 | `spring.redis.host`、`spring.redis.port`、`spring.redis.password`、`spring.redis.database` | 用户信息、博客详情、题目详情缓存 |
| RabbitMQ 连接 | `spring.rabbitmq.host`、`spring.rabbitmq.port`、`spring.rabbitmq.username`、`spring.rabbitmq.password`、`spring.rabbitmq.virtual-host` | 判题任务与结果消息传输 |
| RabbitMQ 并发 | `spring.rabbitmq.listener.simple.concurrency`、`spring.rabbitmq.listener.simple.max-concurrency`、`spring.rabbitmq.listener.simple.prefetch` | 判题消费者的监听并发在 `EvaluatePool` 注解中固定为 2，调整时需要同步修改代码 |
| MinIO 对象存储 | `minio.endpoint`、`minio.access-key`、`minio.secret-key`、`minio.bucket` | 头像与博客图片存储。当前实现仍硬编码在 Java 类中，建议迁入 Nacos |
| 文件上传限制 | `spring.servlet.multipart.max-file-size`、`spring.servlet.multipart.max-request-size` | 与头像和博客图片 5 MB 业务限制配合使用 |

### 配置与安全注意

README 中的地址、账号和密钥全部使用占位符。提交代码或公开仓库前，应确认 `backendcloud/backend/src/main/resources/application.properties`、`backendcloud/evaluatesystem/src/main/resources/application.properties` 与 `backendcloud/gateway/src/main/resources/application.yml` 中没有真实环境地址和凭据。

当前 `MinioBlogImageStorage`、`AvatarServiceImpl` 中的 MinIO 参数和 `JwtUtil` 中的 JWT 签名密钥仍为硬编码。部署前建议迁移到 Nacos、环境变量或独立的密钥管理方案，并轮换已经使用过的密钥。

## 后端启动

### 启动前准备

1. 启动 Nacos，并在配置中心创建 `common.properties`、`backend.properties`、`evaluatesystem.properties`。
2. 启动 MySQL、Redis、RabbitMQ、MinIO 和 Docker，确认连接信息与 Nacos 配置一致。
3. 准备 MySQL 数据库和表结构。仓库未包含初始化 SQL 脚本，首次部署需要根据现有环境准备表结构。
4. 确认 Docker 可以拉取 `eclipse-temurin:8-jdk` 镜像，或者提前执行 `docker pull eclipse-temurin:8-jdk`。
5. 确认本机 3000、3001、8000 端口未被占用。

### 方法一，使用 IntelliJ IDEA

1. 使用 IntelliJ IDEA 以 Maven 项目打开 `backendcloud` 目录，选择 JDK 8，等待 Maven 依赖加载完成。
2. 启动主业务服务，入口类为 `backendcloud/backend/src/main/java/com/bao/backend/BackendApplication.java`，默认端口 3000。
3. 启动判题服务，入口类为 `backendcloud/evaluatesystem/src/main/java/com/evaluatesystem/EvaluateSystemApplication.java`，默认端口 3001。
4. 启动网关，入口类为 `backendcloud/gateway/src/main/java/com/bao/backend/gateway/GatewayApplication.java`，默认端口 8000。

三个服务启动后，在 Nacos 服务列表中确认 `backend`、`evaluatesystem`、`gateway` 均已注册。

### 方法二，使用 Maven 命令行

在项目根目录打开三个终端，分别执行以下命令。`-Dspring-boot.run.skip=false` 用于覆盖父 POM 中 Spring Boot Maven 插件的 `skip=true` 默认值。

终端一，启动主业务服务。

```bash
mvn -f backendcloud/backend/pom.xml -Dspring-boot.run.skip=false -Dspring-boot.run.main-class=com.bao.backend.BackendApplication spring-boot:run
```

终端二，启动判题服务。

```bash
mvn -f backendcloud/evaluatesystem/pom.xml -Dspring-boot.run.skip=false -Dspring-boot.run.main-class=com.evaluatesystem.EvaluateSystemApplication spring-boot:run
```

终端三，启动网关。

```bash
mvn -f backendcloud/gateway/pom.xml -Dspring-boot.run.skip=false -Dspring-boot.run.main-class=com.bao.backend.gateway.GatewayApplication spring-boot:run
```

## 前端启动

确认 Gateway 已启动并监听 8000 端口，然后在 `web` 目录执行以下命令。

```bash
cd web
npm install
npm run serve
```

启动成功后访问 `http://localhost:8080`。

前端通过 `web/.env.development` 中的 `VUE_APP_API_BASE` 统一访问 Spring Cloud Gateway。

```properties
VUE_APP_API_BASE=http://127.0.0.1:8000
```

`src/config.mjs` 读取该变量并导出 `API_BASE`，同时通过 `API_BASE.replace(/^http/, 'ws')` 推导 `WS_BASE`。WebSocket 地址会自动从 `http://127.0.0.1:8000` 变为 `ws://127.0.0.1:8000`，前端随后连接 `/websocket/{userId}`。

Gateway 的 CORS 允许来源是 `http://localhost:8080`，`backend` 的 `CorsConfig` 也使用同一来源。如果前端修改端口，需要同步调整这两处配置。

## 常用命令

在 `web` 目录执行以下前端命令。

```bash
# 启动开发服务器
npm run serve

# 运行前端单元测试
npm run test:unit

# 检查代码规范
npm run lint

# 构建生产环境文件
npm run build
```

`npm run test:unit` 实际执行 `node --test tests/unit/*.test.mjs`。

在项目根目录执行后端测试。

```bash
mvn -f backendcloud/pom.xml test
```

## 服务端口与启动顺序

| 组件 | 默认端口 | 默认地址或访问方式 | 说明 |
| --- | --- | --- | --- |
| Vue 前端 `web` | 8080 | `http://localhost:8080` | 浏览器访问入口 |
| Gateway 网关 | 8000 | `http://127.0.0.1:8000` | 前端 HTTP 与 WebSocket 统一入口 |
| 主业务服务 `backend` | 3000 | `http://127.0.0.1:3000` | REST API、WebSocket 与管理接口 |
| 判题服务 `evaluatesystem` | 3001 | `http://127.0.0.1:3001` | 消费判题任务并提供 `/status/` |
| Nacos | 8848 | `http://<nacos-host>:8848/nacos` | 服务注册发现与配置中心 |
| MySQL | 3306 | `<mysql-host>:3306` | 业务数据库 |
| Redis | 6379 | `<redis-host>:6379` | 缓存 |
| RabbitMQ | 5672 | `<rabbitmq-host>:5672` | AMQP 消息端口 |
| MinIO | 9000 | `http://<minio-host>:9000` | 对象存储 API |

### 启动顺序

```text
基础设施
  Nacos (8848) / MySQL (3306) / Redis (6379)
  RabbitMQ (5672) / Docker / MinIO (9000)
        │
        ▼
后端微服务
  backend (3000) + evaluatesystem (3001) + gateway (8000)
        │
        ▼
Vue 前端
  web (8080)
```

建议的实际启动步骤。

1. 启动 Nacos、MySQL、Redis、RabbitMQ、Docker 和 MinIO，确认 Nacos 中的配置可以正常读取。
2. 启动 `backend`，监听 3000 端口。
3. 启动 `evaluatesystem`，监听 3001 端口，并确认 `backend` 与 `evaluatesystem` 都已注册到 Nacos。
4. 启动 `gateway`，监听 8000 端口。
5. 启动 `web`，监听到 8080 端口后访问 `http://localhost:8080`。

### 启动后验证

1. 打开 `http://localhost:8080`，博客首页能够正常加载。
2. 注册并登录，个人空间能够显示用户名、头像和角色。
3. 进入题库，题目列表和题目详情能够正常加载。
4. 在题目详情页提交一段 Java 代码，判题结果能够通过 WebSocket 实时显示。
5. 使用管理员账号访问 `/manage/users/`、`/manage/topics/` 和 `/manage/runtime-status/`，运行状态页能够显示判题服务在线状态和熔断器指标。

## 常见问题

- 网关启动后请求返回 503。检查 Nacos 服务列表中是否包含 `backend`，并确认 `spring.cloud.nacos.discovery.ip` 是 Gateway 能够访问的地址。
- 判题提交后没有结果。确认 `evaluatesystem` 在线，RabbitMQ 中 `evaluate.task.queue` 与 `evaluate.result.queue` 正常，Docker 守护进程可用，并提前拉取 `eclipse-temurin:8-jdk`。
- 图片无法显示。确认浏览器可以访问 MinIO 的 `endpoint`，并检查 Bucket 的读取策略。当前代码返回的是对象直链。
- 登录后接口返回 401。JWT 默认有效期 14 天，令牌过期或 Redis 中用户缓存异常时重新登录。
- `spring-boot:run` 提示找不到主类。确认命令包含 `-Dspring-boot.run.skip=false` 和正确的主类名称。
