# 参考：日志、配置、开放对接、框架类型

配合 [SKILL.md](SKILL.md)。类名按参考实现；迁到新工程时换成等价类型。

---

## 错误码与消息（完整）

1. **一场景一常量**：每种失败在 `*-api` 独立 `ErrorCode`，msg 中文、可联调定位。
2. **Service 只抛常量**：`throw exception(ERROR_CODE)` 或带 `{}` 占位的 params。
3. **禁止运行时造 msg**：不用 `exception0(code, "临时字符串")`，不封装 `authFailed(String)`。
4. **禁止大类掩盖**：不得把「缺 Header / JSON 非法 / 字段空 / 签名错」写成同一句。
5. **安全例外**：仅签名、token 不匹配可保留笼统 msg，不泄露校验细节。

开放与内管 **分文件**，避免对接方 code 段与内部号段混淆。

Filter 捕获：

```java
catch (ServiceException se) {
    ServletUtils.writeJSON(response, CommonResult.error(se.getCode(), se.getMessage()));
}
```

勿把 `se.getMessage()` 覆盖成固定「签名验证失败」。

---

## 框架类型目录（最小集）

新工程应具备同等能力（类名可不同）：

| 能力 | 典型类型 |
|------|----------|
| 统一响应 | `CommonResult` / `PageResult` / `PageParam` |
| 错误 | `ErrorCode` / `ServiceException` / `ServiceExceptionUtil` |
| 持久化 | `BaseDO` / `BaseMapperX` / `LambdaQueryWrapperX` |
| Web | `GlobalExceptionHandler` / `WebProperties`（包路径→前缀） |
| 请求过滤基类 | `ApiRequestFilter`（按前缀决定是否过滤） |

Starter 一览（按需，见 [scaffolding.md](scaffolding.md) 阶段 3）：

| Starter | 能力 |
|---------|------|
| common | 响应、工具、全局 ErrorCode |
| web | 异常、URL 前缀、访问日志、Swagger |
| mybatis | BaseDO、Mapper 增强、审计填充 |
| security | Token、权限、操作日志 |
| redis / protection / job / mq / excel / monitor | 缓存、限流幂等、任务、消息、Excel、链路 |

结构：`core` + `config`（AutoConfiguration）。业务禁止进入这些模块。

---

## 日志五层

```text
请求
 ├─① 应用日志（SLF4J）     Interceptor 摘要 + Service log → 文件
 ├─② 访问日志 DB           管理端 Filter → infra 表（仅 {admin-prefix}）
 ├─③ 错误日志 DB           GlobalExceptionHandler → 未捕获异常
 ├─④ 操作日志 DB           注解（如 @LogRecord）→ 管理端敏感写
 └─⑤ 集成审计表            域内 ingest/bind log（开放接口幂等+对账）
```

| 类型 | 何时用 | 存储 |
|------|--------|------|
| 应用日志 | 排障、可恢复异常 | `${user.home}/logs/{应用名}.log` |
| 访问日志 DB | 管理端 API 审计 | 框架；可配置开关 |
| 错误日志 DB | 500 / 未预期 | 框架自动 |
| 操作日志 | 管理端关键写 | 显式注解 |
| 集成审计 | 外部对接、幂等 | 域内 `*_ingest_log` 等 |

**重要**：访问日志 Filter 若继承「仅管理端前缀才过滤」，则 `/external/**`、C 端路径 **不会**进访问日志表。开放接口必须自建审计表。

敏感字段：访问日志默认脱敏 `password`、`token`、`accessToken`、`refreshToken`；可按接口扩展。

---

## Filter 顺序（概念）

```text
CORS → Trace → BodyCache → ApiAccessLog → XSS
→ Spring Security（管理端 Token）
→ 开放接口 Auth Filter（自行验签短路）
→ Controller
```

开放 Filter 在 Security 之后，不复用管理端 Bearer。

---

## 外部对接 7 步

1. `controller.{开放名}/` + `@RequestMapping("/external/{系统}")`（非 admin 包）
2. `framework/web/filter/*AuthenticationFilter`
3. `config/*ApiConfiguration` 注册 Filter + `@EnableConfigurationProperties`
4. `{app}.security.permit-all-urls` 白名单该前缀
5. Token 过滤器 skip 该前缀
6. 域内审计表 + `docs/` 联调文档（code + **具体 msg** 对照表）
7. 幂等：Header/body 约定 requestId + 审计表 UNIQUE

审计表建议字段：`requestId`, 对接方身份, `apiType`, `rawJson`, `resultJson`, `createTime`。

鉴权失败：HTTP 200 + `CommonResult.error(code, msg)` + `log.warn("[{domain}Auth] ...", key)`。

---

## ConfigurationProperties

```java
// 启动类：无 @EnableConfigurationProperties

@Configuration
@EnableConfigurationProperties(XxxApiProperties.class)
public class XxxApiConfiguration {
    @Bean
    public FilterRegistrationBean<...> xxxFilter(...) { ... }
}

@Data
@Validated
@ConfigurationProperties(prefix = "{app}.xxx-api")
public class XxxApiProperties {
    @NotBlank
    private String appId;
}
```

YAML kebab-case ↔ Java camelCase。同一业务域多个 Properties 可共用一个 Configuration。

---

## 数据权限（模式）

```java
Long shopId = SecurityFrameworkUtils.getLoginUser().getShopId();
if (shopId != null && shopId > 0) {
    wrapper.eq(XxxDO::getShopId, shopId);
}
```

字段名按域替换（tenantId / storeId / shopId）。无登录上下文的开放接口按对接方身份过滤，不用管理端 LoginUser。

---

## 新能力落地顺序

1. api：ErrorCode + enums + 跨模块 DTO  
2. dal → convert → service  
3. controller（选对通道）  
4. 外部：Filter + Configuration + 文档 + 审计表  
5. Review： [checklist.md](checklist.md)

---

## 待团队拍板（写成 ADR，勿口头约定）

1. C 端是否补与管理端同级的 URL / Method 表  
2. 操作日志覆盖范围（仅系统模块 vs 全管理端写操作）  
3. 开放接口鉴权失败是否落审计表  
4. APM（SkyWalking 等）是否生产启用  
5. 是否用 ArchUnit 校验包路径与依赖方向  

---

## 修订

| 日期 | 说明 |
|------|------|
| 2026-09-02 | 从项目规范抽成通用 Skill：可搭框架、可编码、可迁仓库 |
| 2026-11-19 | SQL 按类型分目录：`sql/fix`、`sql/createTable`、`sql/updateTable`、`sql/tabelDelete` |
