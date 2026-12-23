# 尘叙阁 · share-system

> **一句话**：Java 17 / Spring Boot 3 图文分享社区后端，60 个 REST 端点、11 张表，业务代码 100 个类约 6900 行。
> **设计看点**：事务提交后再失效缓存、Redis + Lua 原子点赞、图片 EXIF/GPS 剥离与像素炸弹防护、DFA 敏感词树、好友关系成对唯一约束。
> **配套前端**：[76we/share-frontend](https://github.com/76we/share-frontend)（Vue 3 + Vite）；本项目提供 REST API 与服务端渲染的分享页。
> **本地启动**：建库 → 注入 `DB_PASSWORD` / `JWT_SECRET` → `mvn spring-boot:run`，详见下方「本地启动」。

一个图文分享社区的后端服务：用户注册登录、发布图文动态、话题、评论、点赞、收藏、好友、通知、相册与照片墙。

---

## 技术栈

| 类别 | 选型 |
|---|---|
| 语言 / 运行时 | Java 17 |
| 框架 | Spring Boot 3.2.10（Web、Validation、Actuator、Mail） |
| 持久层 | MyBatis-Plus 3.5.18 + MySQL 8.0 |
| 缓存 | Redis 7（缓存、Redis + Lua 原子计数、限流、验证码） |
| 认证 | JWT（jjwt 0.11.5，无状态）+ Spring Security Crypto（BCrypt） |
| 数据库迁移 | Flyway（`V1` → `V2`，禁止改历史脚本） |
| 图片处理 | ImageIO + metadata-extractor（EXIF 方向转正、重编码、双尺寸） |
| 接口文档 | springdoc-openapi 2.6.0（OpenAPI 3 + Swagger UI） |

---

## 功能模块

| 控制器 | 路径 | 能力 |
|---|---|---|
| `UserController` | `/users` | 注册、登录、邮箱验证码、找回密码、资料查询与修改 |
| `MomentController` | `/moments` | 发布（多图上传）、列表、详情、删除、可见性 |
| `CommentController` | `/comments` | 评论、回复、楼中楼查询、删除 |
| `LikeController` | `/likes` | 点赞 / 取消（关系与计数分离） |
| `CollectController` | `/collects` | 收藏 / 取消、我的收藏 |
| `FriendController` | `/friendships` | 好友申请、接受、拒绝、好友列表 |
| `NotificationController` | `/notifications` | 未读数、标记已读、全部已读 |
| `AlbumController` | `/albums` | 相册增删改、往相册加照片、删除照片 |
| `PhotoWallController` | `/profile/photos` | 照片墙按年 / 月分组、周年分组 |
| `TopicController` | `/topics` | 话题创建、列表、话题下动态 |
| `ProfileController` | `/profile` | 个人中心聚合、修改密码 |
| `ShareController` | `/share` | 动态分享页（服务端拼 OG 标签，给微信 / 搜索引擎） |

对外共 60 个端点。

---

## 请求链路

```
JWT 拦截器校验 → Controller（Bean Validation 参数校验）
  → Service（@Transactional 业务事务）
  → Mapper（MyBatis-Plus → MySQL 8）
  → 事务提交 → TxHooks.afterCommit 失效缓存 → Result 统一响应
```

- 缓存与限流走 Redis 7，图片落本地磁盘（原图 + 缩略图），事务提交后才失效缓存避免脏读回写。
- 异常统一由 `GlobalExceptionHandler` 转成 `Result`，业务异常抛 `BusinessException`，不往外抛堆栈。
- 线上由 nginx 剥 `/api` 前缀后反代到后端，详见文末「部署」。

---

## 核心设计

这一节是项目里最值得看的部分，每一条都对应一个真实的坑。

### 1. 缓存失效必须发生在事务提交之后

`common/TxHooks.afterCommit()`

在事务方法体里删缓存是错的：删除后、提交前有一小段窗口，并发请求会重新查库并把**旧数据**写回缓存，于是脏数据被固定住一整个 TTL。正确做法是注册 `TransactionSynchronization`，提交后才失效；无事务时立即执行。钩子内的异常只记日志，不能反过来影响已成功的业务。

### 2. 点赞：关系与计数分离

`service/service/impl/LikeServiceImpl.java`、`src/main/resources/scripts/like.lua`

用两个 key：`like:rel:{userId}:{momentId}` 判断是否已赞，`like:count:{momentId}` 存计数，Redis + Lua 保证「查关系 + 改计数」原子执行，避免每次列表渲染 `COUNT(*)` 扫表。并发下的最终一致性由数据库唯一约束兜底，不依赖缓存。

### 3. 图片处理管线

`entity/FileUtil.java`（383 行）

上传不是「存下来」那么简单，顺序很关键：

```
校验体积/扩展名 → 校验文件头（防改后缀）→ 只读文件头查像素数（防解压炸弹）
  → 读 EXIF 方向 → 解码 → 按方向真正转正 → 取转正后的宽高
  → 缩放到长边 1600 → 重编码（剥离 EXIF）/ 生成 720 缩略图
```

四个关键点：

- **必须先读方向再解码。** 先解码后旋转，转的是一张已经丢了方向信息的图，方向无从判断。
- **宽高必须在转正之后取。** 转 90° 会交换宽高，用转正前的值做宽高比会得到横图，前端占位塌陷（CLS）。
- **一律重编码，不做「小图原样落盘」。** 原图里带着 GPS 坐标、设备型号、精确拍摄时间，任何人都能下载读到。
- **像素炸弹防护**：几十 KB 的 PNG 可以声明 20000×20000，`ImageIO.read` 全解码要几 GB 堆内存，一个请求就能打挂 `-Xmx512m` 的进程。所以解码前只读文件头拿宽高，超过 4000 万像素直接拒绝。

### 4. 敏感词：DFA 字典树

`common/SensitiveWordFilter.java`、`src/main/resources/sensitive-words.txt`

不用 `String.contains` 逐个词扫 —— 那是 O(词数 × 文本长度)。把词库建成 Trie，一次遍历文本即可，复杂度只与文本长度有关，词库扩到几千条也不影响响应时间。

### 5. 好友关系：成对记录 + 唯一约束

`service/service/impl/FriendshipServiceImpl.java`、`db/migration/V1__init_schema.sql`

`friendship` 表不存「我关注了你」这种单向边，而是每个关系只存一行，`user_a` 固定放较小的 id、`user_b` 放较大的 id，配合 `UNIQUE KEY uk_pair (user_a, user_b)`。

这样设计的直接收益：**A 反复点「加好友」不可能插出第二行**，重复申请由数据库拦住，不依赖应用层先查后插（那在并发下必然漏）。`from_user` 单独记录谁发起的，用来区分「我申请的你」和「你申请的我」。查询时 `(user_a = me OR user_b = me)` 一次拿到双方关系。

### 6. 好友照片墙：把 2N 次查询压成 4 次固定查询

`service/service/impl/PhotoWallServiceImpl.java`

「好友可见」的照片墙如果逐个好友查动态、再逐条查图片，请求数随好友数线性增长。改成批量取 owner → 过滤可见性 → 批量查动态 → 批量查图片 → 内存聚合，查询次数与好友数脱钩。

---

## Java 技术点速查

按技术点定位到源码，方便对照阅读：

| 技术点 | 源码位置 |
|---|---|
| Spring `TransactionSynchronization` 提交后回调 | `common/TxHooks.java` |
| Redis + Lua 原子操作、缓存与计数分离 | `service/service/impl/LikeServiceImpl.java`、`resources/scripts/like.lua` |
| JWT 无状态鉴权 + BCrypt 密码加密 | `utils/JwtUtil.java`、`interceptor/LoginInterceptor.java` |
| MyBatis-Plus 批量查询、分页上限 | `config/MybatisPlusConfig.java`、`service/service/impl/PhotoWallServiceImpl.java` |
| Bean Validation + 全局异常处理 | `dto/*`、`common/GlobalExceptionHandler.java` |
| 图片解码 / EXIF 方向 / 重编码 / 缩略图 | `entity/FileUtil.java` |
| DFA 字典树敏感词过滤 | `common/SensitiveWordFilter.java` |
| Redis 固定窗口限流、登录失败限流 | `common/RateLimiter.java`、`common/LoginGuard.java` |
| Flyway 版本化建表 | `src/main/resources/db/migration/` |
| springdoc OpenAPI 分组与公开端点清单 | `config/OpenApiConfig.java`、`common/PublicEndpoints.java` |

---

## 数据表

11 张：`user`、`moment`、`moment_image`、`moment_comment`、`user_like`、`user_collect`、`friendship`、`notification`、`album`、`topic`、`photo`。

`moment_image` 除 URL 外还存 `width` / `height`（`V2__add_moment_image_size.sql` 新增），前端据此先占住正确比例的盒子再加载图片，避免列表因图片到达而跳动。

---

## 目录结构

```
src/main/java/com/we/sharesystem/       业务代码：100 个类，约 6900 行
├── common/          Result、业务异常、全局异常处理、限流、事务钩子、敏感词、启动自检
├── config/          Web（CORS、静态资源映射）、Redis、MyBatis-Plus、OpenAPI
├── controller/      12 个 REST 控制器
├── dto/             入参对象（带 Bean Validation 注解）
├── entity/          数据实体 + FileUtil（图片处理）
├── interceptor/     JWT 校验拦截器
├── mapper/          MyBatis-Plus Mapper
├── service/         业务接口与实现
├── utils/           通用工具
└── vo/              出参对象

src/main/resources/
├── application.yml         公共配置
├── application-dev.yml     本地开发
├── application-prod.yml    生产
├── db/migration/           Flyway 脚本
└── scripts/like.lua        点赞 Lua 脚本

deploy/              部署脚本与手册（见文末「部署」）
```

---

## 接口约定

- 统一响应体 `Result`：`{ code, message, data }`，`code = 200` 为成功
- 业务失败抛 `BusinessException`，由 `GlobalExceptionHandler` 转成对应 `code`
- 分页统一走 `PageParam`（页码从 1 开始），服务端限制单页上限 50
- 认证：请求头 `Authorization: Bearer <token>`，由 `interceptor` 校验，无状态
- 生产环境接口带 `/api` 前缀，由 nginx 剥掉后转发（后端自身不认识 `/api`）

### 在线接口文档

启动后打开 [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)（规范原文 `/v3/api-docs`）。

用法：先调 `POST /users/login` 拿 token → 点右上角 **Authorize** 填入（只填 token 本身，不要带 `Bearer ` 前缀）→ 之后所有请求自动带 `Authorization` 头，可以直接点 **Try it out** 试。

两处设计说明：

- **哪些接口公开，只维护一份。** `common/PublicEndpoints` 是唯一事实来源，`WebConfig` 的拦截器按它放行，`OpenApiConfig` 按同一份清单去掉文档里的锁标。分两处写会出真事：今天放行了一个接口忘了同步文档，页面上它带着锁，看的人以为要登录，试一下发现能通 —— 比没有文档更糟。
- **生产默认关闭。** 文档等于把全部接口和参数结构挂在公网上，对演示项目也没必要。需要时用 `SPRINGDOC_ENABLED=true` 临时打开，并确认 nginx 没有把 `/swagger-ui` 反代出去（默认配置只反代 `/api/` 与静态文件，天然进不来）。

> 只能用 springdoc，不能用 springfox —— 后者依赖 `javax.*`，在 Spring Boot 3（`jakarta.*`）上根本起不来，这是 Boot 3 升级时最常见的坑之一。

---

## 本地启动

**前置**：JDK 17、MySQL 8、Redis 7。邮件功能可选 —— 不配 SMTP 时验证码会打印到日志。

```bash
# 1. 建库（表结构由 Flyway 自动创建，不需要手工建表）
mysql -uroot -p -e "CREATE DATABASE sharing DEFAULT CHARSET utf8mb4;"

# 2. 按需改本地配置（默认连 localhost:3306/sharing、redis 6379）
#    数据库密码、JWT 密钥请用环境变量注入：
#    DB_PASSWORD=你的本地库密码 JWT_SECRET=本地随机串 mvn spring-boot:run

# 3. 启动
mvn spring-boot:run
```

服务跑在 `8080`。前端开发时由 Vite 代理 `/api` 和 `/images` 过来。

**发送验证码（可选）**：设置 `MAIL_USERNAME`（QQ 邮箱）与 `MAIL_AUTH_CODE`（SMTP 授权码）两个环境变量。

---

## 测试

```bash
mvn test
```

6 个测试类、25 个用例：`JwtUtilTest`、`IpUtilTest`、`PageParamTest`、`SensitiveWordFilterTest`、`FileUtilTest`，以及 `ShareSystemApplicationTests`（加载完整的 Spring 上下文，能兜住 Bean 装配、配置绑定这类「编译通过但起不来」的问题）。

`FileUtilTest` 用真实生成的图片验证四件事：

- 带 EXIF 方向标记的照片，落盘后像素真的被转正，且返回的是**转正后**的宽高
- 没有 EXIF 时保持原方向（不能因为读不到方向就乱转）
- 落盘文件里读不到元数据（EXIF 已被剥离）
- 缩略图与原图同时生成，文件名符合 `xxx_t.jpg` 约定

这是唯一能覆盖「图片处理顺序」这类时序 bug 的手段 —— 顺序反了不会报错，只会让照片躺着显示。

---

## 工程实践

- **启动自检**（`common/StartupCheck`）：上传目录必须是绝对路径，否则启动失败 —— Linux 上写 `D:/uploads` 会被当成相对路径，图片写进工作目录下的 `D:` 文件夹，全站破图且不报错；`prod` 下缺发件邮箱或 `JWT_SECRET` 不足 32 位直接启动失败；非 `prod` 打醒目警告，提醒不要用 dev 配置上线。
- **Flyway 迁移纪律**：脚本一旦执行过就不要改内容（校验 checksum，改一个字符就启动失败），要调整结构只能新增 `V3__xxx.sql`；`clean-disabled: true` 防止误清空库。
- **图片回收**（`service/PhotoPurgeTask`）：软删满 30 天后定时物理删除数据库行与磁盘文件（原图 + 缩略图一起删），参数全部可配。
- **健康检查的取舍**：只暴露 `health` 且不显示细节，并主动关掉邮件探针 —— 它每次都会真连一次 SMTP，SMTP 抖一下整个 health 变 DOWN，监控就会去重启一个其实完全正常的服务。

---

## 已知限制

- 好友关系只有「申请中 / 已同意」两种状态，没有拉黑，也没有「解除好友」后的历史
- 通知只落库，既没有 WebSocket 推送也没有前端轮询 —— 未读数只在进入页面或触发操作时刷新
- 限流是 Redis 固定窗口，多实例之间计数共享，但固定窗口在窗口边界处允许双倍突发（换滑动窗口或令牌桶才能消除）
- 图片存本地磁盘，水平扩展前必须先抽成对象存储接口
- 未接入链路追踪与结构化日志，排查跨服务问题只能靠日志时间线
- 接口没有写 `@Operation` 描述，Swagger 上看到的是方法名和参数名，没有业务说明

## 后续计划

- 补压测数据（QPS / P95 / 连接池占用），确定单机容量上限
- 补并发一致性测试（同一条动态并发点赞的最终计数）
- 图片存储抽象成接口，支持本地磁盘 / 对象存储切换
- 给核心接口补 `@Operation` / `@Schema`，让文档说出「这个接口干什么」而不只是「它叫什么」

---

## 部署

项目配套一套可落地的部署方案：Docker Compose + 宿主机 nginx + GitHub Actions 自动发布 + 备份/恢复与图片巡检脚本。完整步骤见 [`deploy/DEPLOY.md`](deploy/DEPLOY.md)。

`deploy/` 目录：`DEPLOY.md`（完整手册）、`nginx-share-system.conf` / `nginx-share-system-ip.conf`（nginx 配置）、`share-system.env.example`（环境变量模板）、`backup.sh` / `restore.sh`（备份与恢复）、`photo-maintenance.sh`（图片巡检）。
