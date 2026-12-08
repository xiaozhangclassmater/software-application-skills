# 搭建框架

从零建模块化单体，或从参考仓库裁剪复制。占位符见 [SKILL.md](SKILL.md) §2。

---

## 决策：复制 vs 自建

| 情况 | 做法 |
|------|------|
| 团队已有本规范的参考仓库（含 `{app}-framework`） | **复制 framework + dependencies + server 空壳**，改占位符；不要重写 Starter |
| 全新团队、无参考实现 | 按下方「最小集」自建，先跑通一条 CRUD，再补 Starter |
| 已有单体但无分层 | 先落地文档 + Rule + 新功能按规范；旧代码触达再改 |

**不要**把业务模块（订单、支付、柜机……）一并复制到新域工程。

---

## 阶段 0：占位与父工程

确定并写进项目绑定（见 [adapt.md](adapt.md)）：

- `{app}` `{base}` `{admin-prefix}` `{app-prefix}`
- Java 17、Spring Boot 3.x、Maven

```text
{root}/
├── pom.xml                    # packging=pom；modules 声明下列子模块
├── {app}-dependencies/        # BOM：第三方 + 内部模块版本
├── {app}-framework/
├── {app}-server/
└── {app}-module-{domain}/     # 第一个业务域，阶段 2 再建
```

根 POM：`dependencyManagement` import `{app}-dependencies`；子模块不写版本号。  
`{app}-server` **只依赖需要的 `*-biz`**，不依赖 `*-api`（由 biz 传递）。

启动类：

```java
@SpringBootApplication(scanBasePackages = {
    "{base}.server",
    "{base}.module"
})
public class ServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ServerApplication.class, args);
    }
}
```

禁止在启动类堆 `@EnableConfigurationProperties`。

---

## 阶段 1：framework 最小集（必须先有）

没有这 3 块，后面的编码规范无法落地。

| 模块 | 必须提供 |
|------|----------|
| `{app}-common` | `CommonResult` / `PageResult` / `PageParam` / `ErrorCode` / `ServiceException` / `exception()` / `invalidParamException()` / 全局错误码（0 成功、400 参数） |
| `starter-web` | `GlobalExceptionHandler`（异常→CommonResult）；按包名加 `{admin-prefix}`；Swagger；访问日志（可关） |
| `starter-mybatis` | `BaseDO`（审计 + `@TableLogic`）；`BaseMapperX`；`LambdaQueryWrapperX`（`eqIfPresent` 等）；`MetaObjectHandler` 填 createTime |

每个 Starter 结构：`core`（实现）+ `config`（`*AutoConfiguration` + `spring.factories` / `AutoConfiguration.imports`）。

YAML 关键项（名称可按 `{app}` 换前缀）：

```yaml
{app}:
  info:
    base-package: {base}
  web:
    admin-api:
      prefix: {admin-prefix}
      controller: "**.controller.admin.**"
    app-api:
      prefix: {app-prefix}
      controller: "**.controller.app.**"
  security:
    permit-all-urls:
      - /{admin-prefix}/**/auth/login   # 按实际登录口
```

---

## 阶段 2：第一个业务模块 + 一条 CRUD

```text
{app}-module-{domain}/
├── pom.xml                    # packaging=pom；子模块 api、biz
├── {app}-module-{domain}-api/
│   └── .../enums/ErrorCodeConstants.java
└── {app}-module-{domain}-biz/
    └── .../module/{domain}/
        ├── controller.admin.{resource}/vo/
        ├── service.{resource}/
        ├── convert.{resource}/
        └── dal.dataobject|mysql.{resource}/
```

顺序（强制）：

1. api：ErrorCode 段（按域分段编号，如 `1_008_007_000`）+ 必要 enum  
2. dal：建表脚本写入 `sql/createTable` → DO → Mapper  
3. convert：MapStruct  
4. service：接口 + Impl  
5. controller：管理端通道  
6. `{app}-server/pom.xml` **增加**对该 `*-biz` 的依赖  
7. 启动，用 Swagger / curl 验证 `POST {admin-prefix}/{domain}/{resource}/create`，body `code === 0`

编码模板见 [coding.md](coding.md)。自检见 [checklist.md](checklist.md)「新工程 / 新模块 / 新接口」。

---

## 阶段 3：按需加 Starter（不要一次上齐）

| 何时 | 加什么 |
|------|--------|
| 要登录、权限、操作日志 | `starter-security`（Token 过滤器、`@PreAuthorize`、登录用户上下文） |
| 要缓存 / 分布式锁 | `starter-redis` |
| 要定时任务 | `starter-job` |
| 要 MQ | `starter-mq` |
| 要导入导出 | `starter-excel` |
| 要限流 / 幂等 | `starter-protection` |
| 要链路 trace | `starter-monitor` |
| 要多租户 / 门店隔离 | 数据权限 Starter 或 Mapper 内按 LoginUser 过滤 |

新增 Starter：只放横切能力；在 framework 的 POM 与 BOM 注册；业务模块按需依赖，**禁止**业务 DO 进 framework。

---

## 阶段 4：开放通道（有外部系统再做）

按 [reference.md](reference.md)「外部对接 7 步」。最低要求：

- Controller **不在** `controller.admin`  
- 独立 Filter + 域内 `*Configuration` + `*Properties`  
- `permit-all-urls` + Token 过滤器 skip 该前缀  
- 域内审计表（幂等 UNIQUE）+ `docs/` 联调文档  

---

## 新模块（已有工程）

已有 server / framework 时，只做：

1. 新建 `{app}-module-{domain}`（api + biz），根 POM / 聚合 POM 声明  
2. biz 依赖本域 api + 需要的 starter（通常 web / security / mybatis 已由 server 传递，biz 仍显式依赖所用 API）  
3. **跨模块**只依赖对方 `*-api`  
4. server pom 增加 `*-biz`  
5. 错误码占用新号段，在 `ErrorCodeConstants` 注释分区  
6. 不改启动类、不把 Properties 注册到启动类  

---

## 配置治理（搭框架时一并落地）

```text
启动类          → 只启动 + 扫包
域内 Configuration → @EnableConfigurationProperties + Filter/Bean
*Properties     → @ConfigurationProperties(prefix = "{app}.xxx")，无逻辑
```

YAML 用 kebab-case，Java 用 camelCase。Profile：`application.yaml` 默认值，`application-local.yaml` / `dev` / `prod` 覆盖。密钥不进 Git。

---

## 日志与可观测（搭框架时定目录）

```yaml
logging:
  file:
    name: ${user.home}/logs/${spring.application.name}.log
{app}:
  access-log:
    enable: true    # 生产建议 true；仅管理端前缀
```

五层职责见 [reference.md](reference.md)。开放接口从第一天就准备审计表，不要事后补。

---

## 复制参考仓库时的改名清单

全局替换（先文档后代码）：

| 参考仓库常见值 | 换成 |
|----------------|------|
| 旧 `{app}`（artifact、YAML 根） | 新 `{app}` |
| 旧 `{base}` 包名 | 新 `{base}` |
| 权限串 `旧域:旧资源:动作` | 新域权限 |
| 示例业务表 / 开放路径 | **删除**，不要带进新域 |

复制后立刻删掉：业务 `module-*`、业务 SQL、业务联调文档。只保留 framework、dependencies、server 空壳、本 Skill、Rule 模板。
