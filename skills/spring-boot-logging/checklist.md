# 日志规范 Checklist（独立 Skill）

本清单**不依赖**任何架构/分层 Skill。未做「按需项」不算违规。

## 必做（① 应用日志 + TraceId）

- [ ] SLF4J + Logback；未把 Log4j 当实现
- [ ] `spring.application.name`、`logging.file.path` 已配
- [ ] `logback-spring.xml`：CONSOLE / FILE / ERROR_FILE
- [ ] pattern 含 **一次** `[%X{traceId}]`，无重复 tid
- [ ] Trace Filter：仅认 `trace-id` → APM → UUID；MDC + 响应头 + finally 清理
- [ ] `@Slf4j`（或等价）；级别约定清楚；无空 catch
- [ ] 无明文 password / secret / sign / token / 完整 Authorization

## 按需项（工程有该能力再勾）

- [ ] 访问日志落库；范围由本工程自己定（不强制某 URL 前缀）
- [ ] 错误日志落库；`traceId` 与 MDC 一致
- [ ] 操作日志落库（敏感写）
- [ ] 开放/对接通道若不便进访问日志，另有审计存储
- [ ] 访问或错误查询支持按 `traceId` 检索
- [ ] 访问摘要不默认打印全部请求头；敏感头脱敏
- [ ] 可选 MDC（userId / customerNo 等）按需启用
