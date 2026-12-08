# 自检清单

按场景勾选后再提 PR 或宣布「框架搭完」。

---

## 新工程（搭建框架）

- [ ] 占位符已写入项目绑定（`{app}` `{base}` 前缀）
- [ ] 根 POM + `{app}-dependencies` BOM；子模块无重复版本号
- [ ] `{app}-common`：`CommonResult`（成功 `code === 0`）、ErrorCode、`exception()`
- [ ] `starter-web`：全局异常、按包加 `{admin-prefix}`、启动类未手写前缀
- [ ] `starter-mybatis`：`BaseDO`、`BaseMapperX`、`xxxIfPresent`、审计填充
- [ ] `{app}-server` 是空壳：只依赖 `*-biz` + yaml；启动类无 Properties 堆砌
- [ ] 至少一条管理端 CRUD 返回 `code === 0`
- [ ] 本 Skill + Rule 模板已进仓库 `.cursor/`
- [ ] 密钥未进 Git；local / prod profile 已分开

---

## 新模块

- [ ] `{app}-module-{domain}` 含 api + biz；根 POM / 聚合 POM 已声明
- [ ] server pom 引入 `*-biz`（未改启动类业务逻辑）
- [ ] api 无 Controller / 无 Spring Web
- [ ] ErrorCode 使用新号段并注释分区
- [ ] 跨模块只依赖对方 `*-api`
- [ ] 域内 Configuration 注册本域 Properties，未改启动类
- [ ] 建表脚本在 `sql/createTable`（若本模块新建表）

---

## 新管理端 / C 端接口

### 模块与包

- [ ] 错误码在 `*-api`
- [ ] 包路径：`controller.admin|app` / `service` / `convert` / `dal.dataobject` / `dal.mysql`
- [ ] Controller **未**直接注入 Mapper（例外已在 PR 说明）

### Controller

- [ ] `@Tag` `@RestController` `@RequestMapping` `@Validated`
- [ ] 管理端在 `controller.admin`（自动前缀）；未手写 `{admin-prefix}`
- [ ] HTTP：`POST /create`、`PUT /update`、`GET /get`、`GET /page` 等
- [ ] `@Valid`；写操作 `@PreAuthorize('{domain}:{resource}:{动作}')`
- [ ] `@Operation` / `@Parameter`
- [ ] `CommonResult` + `success(...)`；无业务逻辑
- [ ] `@Resource` 注入 Service

### VO / Convert / Service / DAL

- [ ] `CreateReqVO` / `UpdateReqVO` / `PageReqVO` / `RespVO`；共有字段在 BaseVO
- [ ] `@Schema` + 中文校验 message；分页 `extends PageParam`；时间 `LocalDateTime[]`
- [ ] MapStruct `INSTANCE`；仅映射
- [ ] Service 接口 + Impl；`@Validated`；多表写有事务
- [ ] `throw exception(ERROR_CODE)`；更新前 `validateXxxExists`
- [ ] DO `extends BaseDO`；Mapper `extends BaseMapperX`；`xxxIfPresent`
- [ ] 批量写先判空；删除方式与表设计一致
- [ ] SQL 按类型分目录：修复补丁 `sql/fix`，建表 `sql/createTable`，改表 `sql/updateTable`，删表 `sql/tabelDelete`

### 行为

- [ ] 成功 `code === 0`
- [ ] 参数错误 400 + 可读 msg
- [ ] 业务不存在等用模块错误码（非 500 裸抛）
- [ ] 权限串与菜单配置一致
- [ ] 无密钥硬编码；关键路径有日志（非空 catch）

---

## 新开放接口

- [ ] 不在 `controller.admin`；路径 `/external/{系统}`
- [ ] 独立 Filter + 域内 `*Configuration` + `*Properties`
- [ ] `permit-all-urls` + Token 过滤器 skip
- [ ] 审计表 + requestId UNIQUE
- [ ] 联调文档列出 **code + 具体 msg**
- [ ] 鉴权失败：200 + CommonResult + `log.warn`；Filter 透传 ServiceException msg
- [ ] 每种失败独立 ErrorCode（签名不匹配除外）

---

## 错误码专项

- [ ] 新增失败分支已在 `*-api` 加常量
- [ ] Service 仅 `throw exception(...)`，无 `exception0` / 私有 msg helper
- [ ] 未用一个笼统码覆盖多种原因
- [ ] 仅安全敏感场景使用笼统 msg

---

## Review 反馈格式

- 必须改：分层反了、错误码违规、开放通道鉴权混用、启动类堆配置、secret 入日志、SQL 未按 `sql/fix` · `sql/createTable` · `sql/updateTable` · `sql/tabelDelete` 分目录
- 建议改：命名不一致、日志前缀缺失、可抽 Api 接口
- 可选：注释、文档措辞
