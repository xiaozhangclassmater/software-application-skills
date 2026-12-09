---
name: quartz-job-admin
description: >-
  Standalone Spring Boot managed Quartz jobs skill: JobHandler + unified
  Invoker, registry/log tables, SchedulerManager, optional admin HTTP API.
  Use when adding schedulable/ops-managed jobs, Quartz JDBC cluster, job
  presets/repair, or when the user mentions 定时任务, Quartz管理, JobHandler,
  可运维任务, CRON启停.
---

# Spring Boot 可管理定时任务（独立 Skill）

**个体 Skill**：把「定时跑业务」做成可运维、可审计的调度能力。  
不依赖 `java-modular-monolith` 或其它架构 Skill；可单独安装使用。

人读与效果：[README.md](README.md) · 模板：[reference.md](reference.md) · 自检：[checklist.md](checklist.md)

---

## 解决什么问题 · 起什么作用

### 痛点

| 痛点 | 表现 |
|------|------|
| 不可运维 | 改周期要发版；线上难临时停某个任务 |
| 执行黑盒 | 不知上次是否跑过、成功失败、耗时 |
| 多实例重复 | 扩容后 `@Scheduled` 每台各跑一遍 |
| 调度散落 | 无统一入口与登记约定 |

### 作用

| 作用 | 说明 |
|------|------|
| 可运维 | 开启/暂停、改 CRON、立即执行，不必为启停发版 |
| 可审计 | 每次执行落开始/结束/耗时/成败/结果摘要 |
| 可扩展 | 新任务只加 `JobHandler` Bean 再登记 |
| 可多实例 | JDBC JobStore + 可选集群，靠库协调 |
| 职责清 | Quartz=何时触发；登记表=开关与 CRON；Bean=干什么 |

**一句话**：把写死在代码里的时钟，升级成可管理、可观测的调度产品能力。

**不要**用裸 `@Scheduled` 充当运维任务（难启停/改 CRON/统一日志/多实例）。`@Scheduled` 仅适合进程内辅助节奏。

---

## 方案一句话

> **Quartz 当钟表 · `{table_prefix}_job` 当产品目录 · `JobHandler` Bean 当业务 · 统一 Invoker 当调度入口**

硬约定：`@Component("name")` = 登记表 `handler_name` = Quartz JobKey/TriggerKey **三者同名**。

占位：`{table_prefix}`（如 `infra`）、`{base}`（Java 根包）。示例可用中性名，不强制 yshop。

---

## 何时启用

- 新建/改造可启停、可改 CRON、要执行日志的定时任务
- 从 `@Scheduled` 升级为可运维调度
- 多实例下避免重复执行
- 用户提到：定时任务管理、Quartz、JobHandler、CRON 启停

---

## Agent 执行顺序（必须）

1. 阅读本 Skill + [reference.md](reference.md)
2. **先问用户**（见下「可选能力」）；未回答前不要生成管理端 Controller
3. 按「必做」落地最小闭环
4. 仅当用户确认需要时，再生成可选能力
5. 用 [checklist.md](checklist.md) 验收

### 可选能力（必须先问）

向用户确认：

```text
本 Skill 最小闭环 = Quartz 调度内核 + 登记/日志表 + JobHandler + 统一 Invoker。
是否需要一并生成「管理端 HTTP API」
（登记 / 启停 / 改 CRON / 执行一次 / 日志分页 / 未登记处理器列表）？
- 需要：按 reference「管理 API」生成
- 不需要：只交付内核 + 表示例 Job；启停由代码/预置/运维脚本完成
```

可再问（勿一次堆太多）：启动预置 + 调度补挂、集群、只读展示 `@Scheduled` 目录。

---

## 能力分层

| 层 | 内容 | 要求 |
|----|------|------|
| **①** | Quartz + JDBC；`JobHandler`；统一 Invoker；Scheduler 封装；登记表+日志表；日志 SPI | **必做** |
| ② | 管理端 HTTP API | **可选**（先问用户） |
| ③ | 启动预置 `ensurePresets` + `repairMissingQuartzJobs`（只补洞） | 可选 |
| ④ | 集群 `isClustered` | 可选（多实例建议开） |
| ⑤ | 只读 `@Scheduled` 目录 | 可选 |

未做②～⑤ **不算**违反本 Skill。

---

## 必做硬规则

1. 所有可管理任务经 **同一个** `JobHandlerInvoker`（`QuartzJobBean`）触发  
2. Invoker：`getBean(handlerName, JobHandler.class).execute(param)` —— 非字符串反射方法名  
3. 建议 `@DisallowConcurrentExecution`，同 Handler 不并行重入  
4. **新建默认暂停**；暂停仍应支持「执行一次」（若做了管理 API / Scheduler.trigger）  
5. 列表与开关读 **登记表**，不把 `qrtz_*` 当产品目录  
6. 补挂（若做）：表有、Quartz 无则 `addJob`；**已有 Trigger 不重建**（避免覆盖运维 CRON）  
7. 执行日志：开始一条、结束回写；结果摘要建议截断（如 4000）  
8. Handler 要薄：业务进 Service；`execute` 返回短字符串进日志  
9. 框架层只依赖日志 **SPI**；表访问实现放在业务/infra 侧  

重试（`retryCount` / `retryInterval`）可用；知悉 `sleep` 会占用 Quartz 线程池。

---

## 落地最小集（①）

1. 依赖 `spring-boot-starter-quartz`；YAML 见 [reference.md](reference.md)  
2. 建 `{table_prefix}_job` / `{table_prefix}_job_log`；**另行准备**官方 `qrtz_*` DDL（`initialize-schema: NEVER`）  
3. `JobHandler` + `JobHandlerInvoker` + `SchedulerManager` + `JobLogFrameworkService`（接口）及实现  
4. 至少一个示例 `@Component("demoBizJob") implements JobHandler`  
5. 能：登记行入库（代码或 SQL）→ `addJob`+`pauseJob` → `triggerJob` → 日志表有记录 → `resumeJob` 按 CRON 跑  

② 管理 API 字段与路径契约见 [reference.md](reference.md)。
