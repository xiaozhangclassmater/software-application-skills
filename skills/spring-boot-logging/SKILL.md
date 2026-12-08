---
name: spring-boot-logging
description: >-
  Standalone Spring Boot logging skill (independent of any project architecture
  skill): SLF4J + Logback, traceId priority (header trace-id → APM → UUID),
  single [%X{traceId}] in pattern, optional MDC, levels, sanitize. Use when
  adding or reviewing logback, TraceFilter/MDC, access/error logs, or when the
  user mentions 日志规范, traceId, 链路追踪, Logback, SLF4J.
---

# Spring Boot 日志规范（独立 Skill）

**个体 Skill**：只约束「怎么记日志 / 怎么串 traceId」。  
不要求、不假设目标工程采用任何其它开发规范 Skill（含模块化单体、分层模板等）。其它规范与本 Skill 可并存，但**互不强制**。

拷贝本目录到目标工程 `.cursor/skills/spring-boot-logging/` 或个人 `~/.cursor/skills/spring-boot-logging/` 即可单独使用。

人读说明与效果示例：[README.md](README.md) · 模板：[reference.md](reference.md) · 自检：[checklist.md](checklist.md)

## 何时启用

- 新建/改造 Logback、Trace Filter、MDC
- 约定或排查 `trace-id`、日志级别、脱敏
- 任意 Spring Boot 工程需要统一文件日志与链路 id（与是否单体/微服务无关）

## 技术选型（本 Skill 范围）

| 项 | 标准 |
|----|------|
| API | SLF4J（`@Slf4j` / `LoggerFactory`） |
| 实现 | Logback |
| 禁止 | 业务直接依赖 Log4j / log4j-core 作为实现 |

## 能力分层（① 必做；②～⑤ 按工程需要选用）

| 层 | 内容 | 要求 |
|----|------|------|
| **①** | 应用日志 → 文件 / 控制台 | **必做** |
| ② | 访问日志落库（HTTP 审计） | 可选；有管理端/API 网关审计时再做 |
| ③ | 错误日志落库 | 可选；有全局异常与审计表时再做 |
| ④ | 操作日志落库 | 可选；有「谁改了什么」需求时再做 |
| ⑤ | 对接方/开放通道专用审计表 | 可选；有外部对接且不宜进②时再做 |

本 Skill **不规定** URL 前缀、包结构、错误码体系或模块划分；那些属于各工程自己的架构规范。

## TraceId（排障主键）

| 项 | 约定 |
|----|------|
| 请求头 / 响应头 | 仅 `trace-id`（不做别名兼容；由调用方上送） |
| MDC | `traceId` |
| 文件 pattern | **只出现一次** `[%X{traceId}]`，禁止再叠 `%tid` |

### 解析优先级（高 → 低）

| 优先级 | 来源 |
|--------|------|
| **P1** | 请求头 `trace-id` 非空 → 原样用 |
| **P2** | APM TraceId（如 SkyWalking）非空且非 `N/A` |
| **P3** | 服务端生成 UUID |

解析后：`MDC.put` →（若有）访问/错误/操作日志同字段 → 响应头回写 `trace-id` → `finally` 清理 MDC。

硬规则：

- 排障主键 = MDC / 落库的 `traceId`
- P1 覆盖 P2；缺头不拒请求，走 P2→P3
- 若工程另有幂等 `requestId`，与 `traceId` 职责分离（可同值，勿混语义）

### 可选 MDC（非强制）

`userId`、`customerNo`、`tenantId`、`shopId` 等由工程自选；默认 pattern 不含这些字段。

## Log Level

| Level | 何时 |
|-------|------|
| DEBUG | 仅本地/临时；禁止生产 root=DEBUG |
| INFO | 关键状态变更、成功摘要 |
| WARN | 可恢复、鉴权失败、降级、重试 |
| ERROR | 需人工介入；带 throwable |

建议消息带稳定前缀便于检索，例如 `[order] create id={}`；**前缀命名随工程，不绑定其它 Skill 的 domain 规则**。  
禁止：password、secret、sign、token、完整 `Authorization`、空 catch。

## 访问摘要（若打印 HTTP 摘要）

- 默认不打印全部请求头
- `authorization` / `cookie` / `token` 脱敏或省略
- 若做访问日志 DB：建议脱敏 `password`、`token`、`accessToken`、`refreshToken`

## 落地最小集（仅① + TraceId）

1. 启动模块放入 `logback-spring.xml`（见 [reference.md](reference.md)）
2. YAML：`spring.application.name`、`logging.file.path`
3. Filter：P1→P2→P3 → MDC → 响应头 → finally 清理
4. （可选）`getTraceId()` 优先读 MDC，供②③④写入
5. 业务用 `@Slf4j` + 级别约定

②～⑤ 与查询页等见 [checklist.md](checklist.md)「按需项」，**未做不算违反本 Skill**。
