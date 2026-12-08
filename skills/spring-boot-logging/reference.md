# 日志规范 · 参考（独立 Skill 附件）

配合 [SKILL.md](SKILL.md)。可粘贴到任意 Spring Boot 工程；**不依赖**其它开发规范 Skill。

## 1. Filter 伪代码

```java
String HEADER = "trace-id";
String MDC_KEY = "traceId";

String traceId = request.getHeader(HEADER);
if (isBlank(traceId)) {
  traceId = apmTraceIdOrNull(); // 排除 N/A / 空；无 APM 则跳过
}
if (isBlank(traceId)) {
  traceId = randomUuidWithoutDash();
}
MDC.put(MDC_KEY, traceId);
try {
  response.setHeader(HEADER, traceId);
  chain.doFilter(request, response);
} finally {
  MDC.remove(MDC_KEY);
}
```

若有落库：`getTraceId()` 先 `MDC.get("traceId")`，再 APM，再 `""`。

## 2. 推荐 LOG_PATTERN

```text
%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{traceId}] [%thread] %-5level %logger{50} - %msg%n
```

禁止：`[%X{traceId} %tid]`、`[%tid %tid]`。

## 3. `logback-spring.xml` 模板

放到启动模块 `src/main/resources/logback-spring.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="60 seconds">
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>

    <springProperty scope="context" name="APP_NAME" source="spring.application.name" defaultValue="your-app-name"/>
    <springProperty scope="context" name="LOG_PATH" source="logging.file.path" defaultValue="${user.home}/logs"/>

    <property name="LOG_FILE" value="${LOG_PATH}/${APP_NAME}.log"/>
    <property name="ERROR_LOG_FILE" value="${LOG_PATH}/${APP_NAME}-error.log"/>
    <property name="LOG_ARCHIVE_PATTERN" value="${LOG_PATH}/%d{yyyy-MM-dd}.log"/>
    <property name="ERROR_LOG_ARCHIVE_PATTERN" value="${LOG_PATH}/%d{yyyy-MM-dd}-error.log"/>

    <property name="LOG_PATTERN"
              value="%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{traceId}] [%thread] %-5level %logger{50} - %msg%n"/>

    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_FILE}</file>
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
            <charset>UTF-8</charset>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_ARCHIVE_PATTERN}</fileNamePattern>
            <maxHistory>15</maxHistory>
            <totalSizeCap>3GB</totalSizeCap>
        </rollingPolicy>
    </appender>

    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${ERROR_LOG_FILE}</file>
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>WARN</level>
        </filter>
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
            <charset>UTF-8</charset>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${ERROR_LOG_ARCHIVE_PATTERN}</fileNamePattern>
            <maxHistory>30</maxHistory>
            <totalSizeCap>5GB</totalSizeCap>
        </rollingPolicy>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
        <appender-ref ref="ERROR_FILE"/>
    </root>
</configuration>
```

| Appender | 用途 | 保留建议 |
|----------|------|----------|
| CONSOLE | 控制台 | — |
| FILE | 全量 | 15 天 / 3GB |
| ERROR_FILE | WARN+ | 30 天 / 5GB |

## 4. YAML

```yaml
spring:
  application:
    name: your-app-name
logging:
  file:
    path: ${user.home}/logs
```

访问日志、tracer 等开关名由各工程自定，本 Skill 不规定配置前缀。

## 5. 排障闭环

1. 调用方上送或从响应头取 `trace-id`
2. （若有）审计库按 `traceId` 查
3. `grep <traceId> ${LOG_PATH}/${APP_NAME}.log`

## 6. 建议组件（名称与包路径自定）

| 职责 | 说明 |
|------|------|
| Trace Filter | 优先级解析、MDC、回写响应头 |
| Trace 工具方法 | `getTraceId()` 优先 MDC |
| 访问日志（可选） | 范围自定；落库含 `traceId`；脱敏 |
| 全局异常 → 错误日志（可选） | 同一 `traceId` |
| HTTP 摘要日志（可选） | 禁止全文 Authorization |
