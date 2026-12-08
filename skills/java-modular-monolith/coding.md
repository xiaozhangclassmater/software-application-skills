# 编码规范

日常写 Java 时遵守。包名里的 `{base}` `{domain}` `{resource}` 见 [SKILL.md](SKILL.md) §2。

---

## 1. biz 包结构

```text
{base}.module.{domain}/
├── controller.admin.{resource}/vo/
├── controller.app.{resource}/          # 可选
├── controller.{开放名}/                # 可选，勿放 admin
├── service.{resource}/                 # XxxService + XxxServiceImpl
├── convert.{resource}/                 # MapStruct
├── dal.dataobject.{resource}/
├── dal.mysql.{resource}/
├── dal.redis.{resource}/               # 按需
├── framework/                          # 域内 Filter 等
├── config/                             # Properties + Configuration
└── mq/                                 # 可选
```

**依赖**：Controller → Service → Mapper。禁止 Controller 注入 Mapper 写业务（例外须在 PR 说明）。禁止 Mapper 调 Service。跨模块只依赖 `*-api`。

---

## 2. Controller

```java
@Tag(name = "管理后台 - {资源中文名}")
@RestController
@RequestMapping("/{domain}/{resource}")
@Validated
public class XxxController {
    @Resource
    private XxxService xxxService;

    @PostMapping("/create")
    @Operation(summary = "创建")
    @PreAuthorize("@ss.hasPermission('{domain}:{resource}:create')")
    public CommonResult<Long> create(@Valid @RequestBody XxxCreateReqVO req) {
        return success(xxxService.createXxx(req));
    }
}
```

| 操作 | Method | 路径 | 返回 |
|------|--------|------|------|
| 创建 | POST | `/create` | `CommonResult<Long>` |
| 更新 | PUT | `/update` | `CommonResult<Boolean>` + `success(true)` |
| 删除 | DELETE | `/delete?id=` | `CommonResult<Boolean>` |
| 详情 | GET | `/get?id=` | `CommonResult<XxxRespVO>` |
| 分页 | GET | `/page` | `CommonResult<PageResult<XxxRespVO>>` |
| 导出 | GET | `/export-excel` | `void` + `HttpServletResponse` |

- 写操作：`@Valid @RequestBody`；分页：`@Valid XxxPageReqVO`（Query，无 Body）
- 只调 Service；禁止事务、多表、吞异常
- 禁止 `@RequestMapping("{admin-prefix}/...")`

开放接口：

```java
@RequestMapping("/external/{系统}")
@PermitAll
public CommonResult<...> api(@Valid @RequestBody XxxReqVO req) {
    return success(xxxApiService.handle(req));
}
```

路径 `/external/...`；独立 Filter 或 body `token`；**不用**管理端 `Authorization`。

---

## 3. VO 与 Convert

| 类型 | 类名 |
|------|------|
| 创建 | `XxxCreateReqVO` extends `XxxBaseVO` |
| 更新 | `XxxUpdateReqVO` extends `XxxBaseVO`（含 `@NotNull id`） |
| 分页 | `XxxPageReqVO` extends `PageParam` |
| 响应 | `XxxRespVO` |
| 导出 | `XxxExcelVO` / `XxxExportReqVO` |

- `@Schema` + `jakarta.validation`（message 中文）
- 时间范围：`LocalDateTime[]` + `@DateTimeFormat(pattern = FORMAT_YEAR_MONTH_DAY_HOUR_MINUTE_SECOND)`
- BaseVO **只放** Create/Update 共有字段
- 关联数据在 **Service** 填入 RespVO

```java
@Mapper
public interface XxxConvert {
    XxxConvert INSTANCE = Mappers.getMapper(XxxConvert.class);
    XxxDO convert(XxxCreateReqVO bean);
    XxxDO convert(XxxUpdateReqVO bean);
    XxxRespVO convert(XxxDO bean);
    List<XxxRespVO> convertList(List<XxxDO> list);
    PageResult<XxxRespVO> convertPage(PageResult<XxxDO> page);
}
```

只做映射，不写 if / 业务判断；不手写 `XxxConvertImpl`。

---

## 4. Service

```java
public interface XxxService {
    Long createXxx(@Valid XxxCreateReqVO req);
    void updateXxx(@Valid XxxUpdateReqVO req);
}

@Slf4j
@Service
@Validated
public class XxxServiceImpl implements XxxService {
    @Resource
    private XxxMapper xxxMapper;

    @Override
    public Long createXxx(XxxCreateReqVO req) {
        XxxDO d = XxxConvert.INSTANCE.convert(req);
        xxxMapper.insert(d);
        return d.getId();
    }

    @Override
    @Transactional(rollbackFor = Exception.class)
    public void updateXxx(XxxUpdateReqVO req) {
        validateXxxExists(req.getId());
        xxxMapper.updateById(XxxConvert.INSTANCE.convert(req));
    }

    private void validateXxxExists(Long id) {
        if (xxxMapper.selectById(id) == null) {
            throw exception(XXX_NOT_EXISTS);
        }
    }
}
```

- 多表写 / 退款 / 流水：必须 `@Transactional(rollbackFor = Exception.class)`
- 部分更新：先 `selectById` 再 merge，避免 null 覆盖
- 新接口返回 RespVO，不返回 DO
- 删除：`@TableLogic` 用 `deleteById`；业务删除字段用 `updateById`
- 复杂流程可拆 `*TxService`，不必上全套 DDD

---

## 5. DAL

```java
@TableName("表名")
@Data
@EqualsAndHashCode(callSuper = true)
public class XxxDO extends BaseDO {
    @TableId
    private Long id;
}

@Mapper
public interface XxxMapper extends BaseMapperX<XxxDO> {
    default PageResult<XxxDO> selectPage(XxxPageReqVO reqVO) {
        return selectPage(reqVO, new LambdaQueryWrapperX<XxxDO>()
                .eqIfPresent(XxxDO::getStatus, reqVO.getStatus())
                .likeIfPresent(XxxDO::getName, reqVO.getName())
                .betweenIfPresent(XxxDO::getCreateTime, reqVO.getCreateTime())
                .orderByDesc(XxxDO::getId));
    }
}
```

- 审计字段由 `MetaObjectHandler` 填充，勿手填 `createTime`
- 条件只用 `eqIfPresent` / `likeIfPresent` / `betweenIfPresent`
- 批量：`if (CollUtil.isEmpty(list)) return;` 再 `insertBatch` / `saveBatch`
- 数据权限（若有登录上下文）：在 Mapper 或 Service 按 LoginUser 的租户 / 门店过滤
- 少量复杂统计可用 `@Select`，避免大段 XML

---

## 6. 错误码

**定义**（`*-api`，按域分文件）：

```java
ErrorCode XXX_NOT_EXISTS = new ErrorCode(1_008_007_000, "xxx不存在");
ErrorCode OPEN_DEVICE_ID_BLANK = new ErrorCode(4001, "deviceId 不能为空");
ErrorCode OPEN_TIMESTAMP_SKEW = new ErrorCode(4001, "timestamp 超出允许时间范围（±{} 秒）");
ErrorCode OPEN_SIGN_FAILED = new ErrorCode(4001, "签名验证失败"); // 仅签名不匹配
```

**抛出**（Service）：

```java
import static {base}.framework.common.exception.util.ServiceExceptionUtil.exception;

throw exception(XXX_NOT_EXISTS);
throw exception(OPEN_TIMESTAMP_SKEW, skewSeconds);
throw invalidParamException("参数{}无效", x); // 全局 400
```

| 场景 | 文件 | code |
|------|------|------|
| 管理端 / 域内业务 | `ErrorCodeConstants` | 域号段（如 `1_008_007_xxx`） |
| 开放对接 | `{域}OpenErrorCodes` | 对接方约定 |
| 通用参数非法 | 无单独常量 | `invalidParamException` → 400 |

禁止：

```java
// ❌ 运行时拼 msg
throw exception0(4001, "deviceId 不能为空");
throw authFailed("timestamp 非法");

// ❌ 多种原因共用笼统码
if (blank(id) || badFormat(id)) {
    throw exception(OPEN_SIGN_FAILED);
}
```

状态用 enum / 常量，禁止魔法数字。

---

## 7. 日志（应用层）

- 类上 `@Slf4j`；禁止空 catch
- 格式：`[{domain}] {动作} key={}`
- **warn**：可恢复 / 鉴权失败 / 重试；**error**：需人工关注；**info**：关键状态变更
- 禁止打印 password、secret、sign、token

---

## 8. 安全

| 能力 | 管理端 | 开放接口 |
|------|--------|----------|
| 鉴权 | Header `Authorization` + Token | 独立 Filter 或 body `token` |
| 权限 | `@PreAuthorize("{domain}:{resource}:{动作}")` | 业务层校验对接方身份 |
| 数据范围 | LoginUser 租户 / 门店 | 对接方 appId / device 范围 |

密钥、证书不进源码；走配置中心或环境变量。

---

## 9. SQL 脚本目录

脚本放在仓库 `sql/` 下，按变更类型分目录，禁止混放或另建目录。

| 变更 | 目录 |
|------|------|
| 修复补丁 | `sql/fix` |
| 创建表结构 | `sql/createTable` |
| 更新表结构 | `sql/updateTable` |
| 删除表 | `sql/tabelDelete` |

- 新建表的 `CREATE TABLE` 只放 `sql/createTable`
- 改字段、改索引、改约束放 `sql/updateTable`
- `DROP TABLE` 放 `sql/tabelDelete`
- 数据修复与缺陷补丁放 `sql/fix`
