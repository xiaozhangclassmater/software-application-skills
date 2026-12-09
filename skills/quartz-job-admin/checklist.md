# 可管理定时任务 Checklist（独立 Skill）

未做「按需项」不算违规。管理 API 仅在用户确认需要后勾选。

## 必做（调度内核）

- [ ] 依赖 Spring Quartz；YAML：`job-store-type: jdbc`，`initialize-schema: NEVER`
- [ ] 官方 `qrtz_*` 表已建（版本匹配）
- [ ] `{table_prefix}_job` / `{table_prefix}_job_log` 已建
- [ ] `JobHandler` 接口 + 至少一个 `@Component("固定名")` 实现（薄 Handler）
- [ ] 统一 `JobHandlerInvoker`（建议 `@DisallowConcurrentExecution`）
- [ ] `SchedulerManager`：add / pause / resume / trigger / delete / exists
- [ ] 日志 SPI + 实现；结果截断；开始/结束都有记录
- [ ] 三个名字同名：Bean = handler_name = Quartz JobKey
- [ ] 新建默认暂停；能 trigger 一次并在日志表看到结果
- [ ] 开启后按 CRON 触发；暂停后不再按 CRON 跑

## 按需（用户确认后）

- [ ] 管理端 HTTP：登记 / 启停 / 改 CRON / trigger / 分页 / 日志 / handlers
- [ ] 鉴权与错误码按工程规范
- [ ] 启动预置 ensurePresets（默认暂停）
- [ ] repairMissingQuartzJobs（只补洞、不覆盖已有 Trigger）
- [ ] 集群 `isClustered: true`（多实例）
- [ ] 只读 `@Scheduled` 目录（与可管理任务分离说明）

## 已知注意点

- [ ] 文档已说明：日志回写方法即使名含 Async 也可能是同步
- [ ] 重试 sleep 会占用 Quartz 线程池
- [ ] 未把 `qrtz_*` 当业务任务列表
