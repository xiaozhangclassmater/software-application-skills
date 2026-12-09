# 可管理定时任务 · 参考（独立 Skill 附件）

配合 [SKILL.md](SKILL.md)。占位：`{table_prefix}`、`{base}`。不依赖其它 Skill。

## 1. JobHandler

```java
package {base}.job;

public interface JobHandler {
    /**
     * @param param 登记表中的处理器参数
     * @return 写入执行日志的短摘要
     */
    String execute(String param) throws Exception;
}
```

```java
@Component("demoBizJob") // 必须与登记 handler_name、Quartz JobKey 同名
public class DemoBizJob implements JobHandler {
    @Resource
    private DemoBizService demoBizService;

    @Override
    public String execute(String param) {
        int n = demoBizService.doWork(param);
        return "handled=" + n;
    }
}
```

## 2. Invoker 职责（伪代码）

```text
JobHandlerInvoker extends QuartzJobBean
  @DisallowConcurrentExecution
  executeInternal(ctx):
    jobId, handlerName, param, retry* ← JobDataMap
    logId ← jobLogService.create(... status=运行中)
    try:
      result ← applicationContext.getBean(handlerName, JobHandler.class).execute(param)
      jobLogService.update(logId, success, truncate(result))
    catch ex:
      jobLogService.update(logId, failure, rootCause)
      if refireCount < retryCount:
        sleep(retryInterval); throw JobExecutionException(ex, refireImmediately=true)
      else throw JobExecutionException(ex)
```

`SchedulerManager.addJob` 约定：

```text
JobDetail = JobHandlerInvoker.class
Identity  = handlerName
JobData   = JOB_ID, JOB_HANDLER_NAME,（Trigger 上 PARAM / RETRY）
Trigger   = CronSchedule(cronExpression)
```

封装：`addJob` / `updateJob` / `pauseJob` / `resumeJob` / `triggerJob` / `deleteJob` / `exists`。

## 3. 日志 SPI

```java
public interface JobLogFrameworkService {
    Long createJobLog(Long jobId, LocalDateTime begin,
                      String handlerName, String handlerParam, Integer executeIndex);
    void updateJobLogResultAsync(Long logId, LocalDateTime end,
                                 Integer durationMs, boolean success, String result);
}
```

实现类负责写 `{table_prefix}_job_log`；结果建议 `substring(0, 4000)`。  
方法名可叫 `updateJobLogResult`；若沿用 `*Async` 后缀，**实现仍可同步**——文档中写清，避免误解。

## 4. 表结构要点

```sql
CREATE TABLE IF NOT EXISTS {table_prefix}_job (
  id              BIGINT PRIMARY KEY AUTO_INCREMENT,
  name            VARCHAR(64)  NOT NULL,
  description     VARCHAR(255) NOT NULL DEFAULT '',
  status          TINYINT      NOT NULL COMMENT '1开启 2暂停',
  handler_name    VARCHAR(64)  NOT NULL,
  handler_param   VARCHAR(255) NULL,
  cron_expression VARCHAR(64)  NOT NULL,
  retry_count     INT          NOT NULL DEFAULT 0,
  retry_interval  INT          NOT NULL DEFAULT 0 COMMENT '毫秒',
  -- 按工程补齐审计字段 / 逻辑删除
  UNIQUE KEY uk_handler_name (handler_name /*, deleted */)
);

CREATE TABLE IF NOT EXISTS {table_prefix}_job_log (
  id            BIGINT PRIMARY KEY AUTO_INCREMENT,
  job_id        BIGINT       NOT NULL,
  handler_name  VARCHAR(64)  NOT NULL,
  handler_param VARCHAR(255) NULL,
  execute_index INT          NOT NULL,
  begin_time    DATETIME     NOT NULL,
  end_time      DATETIME     NULL,
  duration      INT          NULL COMMENT '毫秒',
  status        TINYINT      NOT NULL COMMENT '0运行中 1成功 2失败',
  result        VARCHAR(4000) NULL,
  KEY idx_job_id (job_id)
);
```

`qrtz_*`：使用 [Quartz 官方 JDBC 脚本](http://www.quartz-scheduler.org/)（与所用 Quartz 版本匹配）。YAML 中 `spring.quartz.jdbc.initialize-schema: NEVER`，勿让框架静默建表。

## 5. YAML

```yaml
spring:
  quartz:
    auto-startup: true
    job-store-type: jdbc
    wait-for-jobs-to-complete-on-shutdown: true
    properties:
      org.quartz.scheduler.instanceName: schedulerName
      org.quartz.scheduler.instanceId: AUTO
      org.quartz.jobStore.class: org.springframework.scheduling.quartz.LocalDataSourceJobStore
      org.quartz.jobStore.isClustered: true          # 单机可 false
      org.quartz.jobStore.clusterCheckinInterval: 15000
      org.quartz.threadPool.threadCount: 25
    jdbc:
      initialize-schema: NEVER
```

无 `Scheduler` 时，管理操作应明确失败提示「定时任务已禁用」，避免空指针。

## 6. 管理 API（可选 · 仅用户确认后生成）

路径与鉴权随工程；语义应对齐：

| 能力 | 建议行为 |
|------|----------|
| 登记 create | 校验 CRON、Bean 存在且为 JobHandler、handler 未登记 → insert **暂停** → addJob + pauseJob |
| 改 update | 建议仅「开启」可改 CRON/参数；更新表 + updateJob |
| 启停 update-status | 1=resumeJob，2=pauseJob，再改表 |
| 执行一次 trigger | triggerJob（暂停中也可） |
| 删除 delete | deleteJob（若存在）+ 逻辑删登记行 |
| 分页/详情 | 读登记表 |
| 日志分页 | 读日志表 |
| 未登记 handlers | 容器中 `JobHandler` Bean 名 − 已登记 handler_name |

权限示例（可改名）：`job:query|create|update|delete|trigger`。

## 7. 启动预置（可选）

```text
ApplicationRunner:
  1. ensurePresets()  — 常量名单；表无则 create（默认暂停）
  2. repairMissingQuartzJobs() — 表有 Quartz 无则 add；已有 Trigger 不重建
```

**不要**启动时扫描全部 JobHandler 并自动开启。

## 8. 排障

1. 三个名字是否一致  
2. 登记状态是否暂停却在等 CRON（应先开或 trigger）  
3. `qrtz_*` 是否已建；多环境是否误共用同一套表  
4. `grep` / 查 `{table_prefix}_job_log` 按 job_id、时间
