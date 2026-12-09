# quartz-job-admin

独立的 Spring Boot **可管理定时任务** Skill（个体能力包）。  
把「定时跑业务」从写死在代码里的时钟，做成可启停、可改 CRON、可审计的调度能力。

**不依赖** `java-modular-monolith` 或其它架构规范；可单独安装。

| 文件 | 用途 |
|------|------|
| [SKILL.md](./SKILL.md) | Agent 执行规范（含「先问是否要管理 API」） |
| [reference.md](./reference.md) | 接口、Invoker、表、YAML、可选管理 API |
| [checklist.md](./checklist.md) | 必做 / 按需验收 |

---

## 1. 解决什么问题 · 起什么作用

### 痛点

- 改调度周期要改代码发版；线上难临时停任务  
- 不知道任务跑没跑、成功失败、耗时多少  
- 多实例部署时 `@Scheduled` 容易每台各跑一遍  
- 调度逻辑散落，没有统一登记与入口  

### 作用

- **可运维**：开启/暂停、改 CRON、立即执行一次  
- **可审计**：每次执行落日志（开始/结束/耗时/成败/摘要）  
- **可扩展**：新任务只加 `JobHandler` Bean 再登记  
- **可多实例**：JDBC JobStore + 可选集群  

**一句话**：可管理、可观测的调度产品能力，而不是进程内固定闹钟。

---

## 2. 方案怎么做（效果预期）

```text
Quartz（钟表）
    → 唯一 JobHandlerInvoker
        → getBean("xxxJob") → JobHandler.execute(param)
登记表 {table_prefix}_job     = 开关、CRON、参数（产品目录）
日志表 {table_prefix}_job_log = 执行历史
qrtz_*                        = 引擎内部表（勿当业务列表）
```

### 2.1 一次「执行一次」后日志表应类似

| job_id | handler_name | status | duration | result |
|--------|--------------|--------|----------|--------|
| 1 | demoBizJob | 1 成功 | 12 | handled=3 |

### 2.2 若启用管理 API（可选）后的操作流

```text
GET  /handlers          → 未登记的 JobHandler 名
POST /create            → 入库且暂停 + Quartz add/pause
PUT  /trigger?id=       → 立刻跑一轮，查 job_log
PUT  /update-status {1} → 开启，按 CRON 跑
PUT  /update-status {2} → 暂停
```

**Agent 默认不生成管理 API**；读完 Skill 后必须先问使用者要不要。

---

## 3. 怎么作用于工程

### 3.1 安装 Skill

**本仓库 / 归档**

```text
.cursor/skills/quartz-job-admin/
```

**个人全局**

```text
~/.cursor/skills/quartz-job-admin/
```

或：

```bash
npx skills add xiaozhangclassmater/software-application-skills --skill quartz-job-admin
```

对话中说明「按可管理定时任务 / Quartz JobHandler 规范落地」；也可 `@SKILL.md`。

### 3.2 Agent / 开发者落地顺序

1. 确认占位：`{table_prefix}`、`{base}`  
2. **回答是否需要管理端 HTTP API**  
3. 必做：依赖 + `qrtz_*` + 登记/日志表 + Handler + Invoker + Scheduler + 日志 SPI  
4. 示例 Job → 手动或代码登记（暂停）→ trigger → 查日志 → resume  
5. 仅当需要：管理 API、预置/补挂、集群等  

细节与粘贴模板见 [reference.md](./reference.md)；勾选 [checklist.md](./checklist.md)。

### 3.3 与本仓（essence-service-admin）对照（可选阅读）

| 能力 | 参考 |
|------|------|
| 技术共享 | `docs/需求/定时任务/定时任务-Quartz管理-技术共享.md` |
| 迁工程 | `docs/需求/定时任务/定时任务-Quartz管理-跨工程实现方案.md` |
| 管理 API | `docs/需求/定时任务/定时任务-内管-前端对接说明.md` |
| starter | `yshop-framework/yshop-spring-boot-starter-job/` |
| 管理实现 | `yshop-module-infra/.../service/job/` |

其它工程**不必**复制包名；按本 Skill 的占位与契约实现即可。

---

## 4. 验收

- [ ] 三个名字一致，trigger 能进业务 `execute`  
- [ ] 日志表有成功/失败记录  
- [ ] 暂停后不按 CRON 跑；开启后按 CRON 跑  
- [ ] 未要求管理 API 时，工程中无强行生成的 Job Controller  
- [ ] `qrtz_*` 与登记表职责未混用  

---

## 5. 维护

改契约先改 `SKILL.md` / `reference.md` / `checklist.md`，再同步本文与个人 `~/.cursor/skills/quartz-job-admin/`。
