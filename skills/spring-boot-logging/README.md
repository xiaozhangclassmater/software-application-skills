# spring-boot-logging

独立的 Spring Boot **日志规范 Skill**（个体能力包）。  
只约束：SLF4J + Logback、`trace-id`、MDC、级别与脱敏。  
**不依赖** `java-modular-monolith` 或其它架构规范；任意 Spring Boot 工程可单独使用。

| 文件 | 用途 |
|------|------|
| [SKILL.md](./SKILL.md) | Agent 执行规范（触发后按此落地） |
| [reference.md](./reference.md) | Logback 模板、Filter 伪代码 |
| [checklist.md](./checklist.md) | 必做 / 按需自检 |

---

## 1. 落地后日志长什么样

### 1.1 行格式（通式）

```text
{时间} [{traceId}] [{线程}] {LEVEL} {logger} - {消息}
```

对应 Logback pattern：

```text
%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{traceId}] [%thread] %-5level %logger{50} - %msg%n
```

`[{traceId}]` **只出现一次**，禁止再叠 `%tid` 打成 `[id id]`。

### 1.2 前端接口完整示例

假设前端请求：

```http
GET /admin-api/product/store-product/page?pageNo=1&pageSize=10&storeName=凉皮 HTTP/1.1
Authorization: Bearer eyJhbGciOi...
trace-id: 6528ab3494df639a749cda5684ef7ee4
Content-Type: application/json
```

响应头回写同一份：

```http
HTTP/1.1 200
trace-id: 6528ab3494df639a749cda5684ef7ee4
```

服务端文件 / 控制台日志（同一请求串在同一 id 下）：

```text
2026-12-08 14:39:10.101 [6528ab3494df639a749cda5684ef7ee4] [http-nio-48080-exec-3] INFO  c.u.y.f.a.c.i.ApiAccessLogInterceptor - ====================================== 请求开始 ======================================
2026-12-08 14:39:10.102 [6528ab3494df639a749cda5684ef7ee4] [http-nio-48080-exec-3] INFO  c.u.y.f.a.c.i.ApiAccessLogInterceptor - [请求信息获得商品分页] 接口: http://www.sit.example.com/admin-api/product/store-product/page | 方法: GET | URI: /admin-api/product/store-product/page
2026-12-08 14:39:10.103 [6528ab3494df639a749cda5684ef7ee4] [http-nio-48080-exec-3] INFO  c.u.y.f.a.c.i.ApiAccessLogInterceptor - [客户端信息] IP: 125.111.10.87 | User-Agent: Mozilla/5.0 ...
2026-12-08 14:39:10.104 [6528ab3494df639a749cda5684ef7ee4] [http-nio-48080-exec-3] INFO  c.u.y.f.a.c.i.ApiAccessLogInterceptor - [请求头] Content-Type: application/json | Authorization: *** | trace-id: 6528ab3494df639a749cda5684ef7ee4
2026-12-08 14:39:10.105 [6528ab3494df639a749cda5684ef7ee4] [http-nio-48080-exec-3] INFO  c.u.y.f.a.c.i.ApiAccessLogInterceptor - [请求参数-Query] {pageNo=1, pageSize=10, storeName=凉皮}
2026-12-08 14:39:10.210 [6528ab3494df639a749cda5684ef7ee4] [http-nio-48080-exec-3] INFO  c.u.y.m.p.s.s.StoreProductServiceImpl - [product] page query storeName=凉皮 total=1
2026-12-08 14:39:10.281 [6528ab3494df639a749cda5684ef7ee4] [http-nio-48080-exec-3] INFO  c.u.y.f.a.c.i.ApiAccessLogInterceptor - [响应]获得商品分页 接口: .../page | 状态码: 200 | 耗时: 180 ms
```

排障：

```bash
grep 6528ab3494df639a749cda5684ef7ee4 ${LOG_PATH}/${APP_NAME}.log
```

### 1.3 其它常见行

无请求头（服务端生成 P3）：

```text
2026-12-08 14:30:01.102 [a1b2c3d4e5f6789012345678abcdef01] [http-nio-48080-exec-5] WARN  ...OrdersApiAuthFilter - [ordersAuth] signature mismatch appId=1087382262
```

业务错误：

```text
2026-12-08 14:31:15.441 [6528ab3494df639a749cda5684ef7ee4] [http-nio-48080-exec-2] ERROR ...S3FileClient - [file] presign failed path=...
java.lang.RuntimeException: ...
```

### 1.4 反例（不符合本 Skill）

```text
# traceId 打两遍
2026-12-08 11:28:27.613 [2c0890b6... 2c0890b6...] [http-nio-...] INFO  ...

# 明文 Token
... Authorization: Bearer 9e2d7e3e88a042f990c523bd48691b9a ...
```

### 1.5 日志文件

| 文件 | 内容 |
|------|------|
| `${logging.file.path}/${spring.application.name}.log` | 全量 |
| `${logging.file.path}/${spring.application.name}-error.log` | 仅 WARN / ERROR |
| 按日归档 | `yyyy-MM-dd.log` / `yyyy-MM-dd-error.log` |

---

## 2. TraceId 约定（核验要点）

| 项 | 约定 |
|----|------|
| 请求头 / 响应头 | 仅 `trace-id`（不做别名兼容） |
| MDC | `traceId` |
| 优先级 | **P1** 请求头 → **P2** APM → **P3** 服务端 UUID |
| 缺头 | 不拒请求，降级生成并回写响应头 |

前端：每个 HTTP 请求带 `trace-id`；报错提示/上报带上该值即可对上日志。

---

## 3. 怎么作用于工程

### 3.1 装上 Skill（让 Agent 按规范改）

**方式 A · 仅本仓库**

```text
目标工程/.cursor/skills/spring-boot-logging/
  ├── SKILL.md
  ├── README.md          ← 本文
  ├── reference.md
  └── checklist.md
```

把本目录整体拷过去即可。

**方式 B · 个人全局（所有工程可用）**

```text
~/.cursor/skills/spring-boot-logging/   # Windows: %USERPROFILE%\.cursor\skills\...
```

对话里提到「按日志规范 / traceId / Logback」时，Agent 应加载本 Skill；也可 `@SKILL.md` 显式引用。

本 Skill **不强制**工程再安装 `java-modular-monolith`。

### 3.2 工程侧最小改造（运行时真正生效）

按 [checklist.md](./checklist.md)「必做」项，对照 [reference.md](./reference.md)：

1. **YAML**

```yaml
spring:
  application:
    name: your-app-name
logging:
  file:
    path: ${user.home}/logs
```

2. **Logback**  
   启动模块放入 `src/main/resources/logback-spring.xml`（直接用 `reference.md` 模板，改应用名）。

3. **Trace Filter**  
   读 `trace-id` → 写 MDC → 回写响应头 → `finally` 清理（伪代码见 `reference.md`）。

4. **业务日志**  
   `@Slf4j`；建议 `[模块] 动作 key={}`；禁止打密钥 / 完整 Authorization。

5. **前端**  
   请求拦截器统一加请求头 `trace-id`（UUID 即可）。

可选：访问日志 DB、错误日志 DB、操作日志、开放通道审计表——有再做，不做不算违反本 Skill。

### 3.3 与本仓（essence-service-admin）的关系

本仓库已按本 Skill 对齐过示例实现，便于对照：

| 能力 | 参考位置 |
|------|----------|
| Logback | `yshop-server/src/main/resources/logback-spring.xml` |
| TraceFilter | `yshop-framework/.../tracer/core/filter/TraceFilter.java` |
| TracerUtils | `yshop-framework/yshop-common/.../monitor/TracerUtils.java` |
| 人读长文 | `docs/规范/开发规范-日志规范.md` |

其它工程**不必**复制上述包名或模块结构，按 `reference.md` 在自己项目里实现等价能力即可。

### 3.4 验收

- [ ] 带 `trace-id` 的前端请求，日志行中为 `[{同一id}]` 且只出现一次  
- [ ] 响应头 `trace-id` 与日志一致  
- [ ] `Authorization` 不落明文  
- [ ] 存在 `{app}.log` 与 `{app}-error.log`  
- [ ] `grep <traceId> *.log` 能串起该请求相关行  

---

## 4. 维护

- 改规范：先改 `SKILL.md` / `reference.md` / `checklist.md`，再同步本文效果示例  
- 若同时维护个人目录，拷贝后覆盖 `~/.cursor/skills/spring-boot-logging/`
