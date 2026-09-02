# 复制到其它工程

把本规范变成目标仓库的「全员默认」。不要复制业务模块。

---

## 1. 复制这些路径

| 源（本 Skill） | 目标仓库 |
|----------------|----------|
| `.cursor/skills/java-modular-monolith/` 整目录 | `.cursor/skills/java-modular-monolith/` |
| [templates/java-backend-standards.mdc](templates/java-backend-standards.mdc) | `.cursor/rules/java-backend-standards.mdc`（`alwaysApply: true`，`globs: "**/*.java"`） |

可选：再写一份 **项目绑定** Skill（示例见下），填占位符，方便 Agent 不再猜包名。

人读文档可另存 `docs/`，但 **Agent 以本 Skill 为准**，避免两套条文分叉。

---

## 2. 填写项目绑定

在目标仓库新建 `.cursor/skills/{app}-architecture-standards/SKILL.md`：

```markdown
---
name: {app}-architecture-standards
description: >-
  Project binding for the java-modular-monolith skill in this repo.
  Use when coding or reviewing this backend, or with 单体架构、工程规范.
---

# 项目绑定

本仓库实例化 `../java-modular-monolith/SKILL.md`。先读该 Skill，再套用下表。

| 占位 | 本仓库 |
|------|--------|
| `{app}` | （填写） |
| `{base}` | （填写） |
| `{admin-prefix}` | `/admin-api` |
| `{app-prefix}` | `/app-api` |
| YAML 根 | `{app}.` |
| 权限串 | `{domain}:{resource}:{动作}` |

## 本仓库补充

- 已有模块列表、错误码号段、开放路径
- framework 类的实际包名（若与通用名不同）
```

绑定文件 **只写差异**，不复制通用正文。

---

## 3. 替换占位

在 Rule 与示例代码中替换：

- `{base}` → 目标根包
- `{app}` → artifact / YAML 前缀
- 权限示例 `{domain}:{resource}` → 目标第一模块

若目标暂无本规范的 framework：先实现 [scaffolding.md](scaffolding.md) 最小集（`CommonResult` + 全局异常 + 分层包名 + VO/Service/Mapper 命名），再写业务。

| 本规范能力 | 目标没有时 |
|------------|------------|
| `CommonResult` | 实现统一包装，成功码约定为 **0** |
| `GlobalExceptionHandler` | 异常 → 同一 JSON |
| `BaseMapperX` + `xxxIfPresent` | MyBatis-Plus 扩展或团队等价物 |
| `BaseDO` + 字段填充 | 审计 + 逻辑删除 |
| 包名加 `{admin-prefix}` | 或网关统一前缀（须在绑定里写明） |
| `@PreAuthorize` + Token | 或自有鉴权，通道仍要隔离 |

---

## 4. 落地顺序

1. Skill + Rule 进仓库，填写绑定表  
2. 选一个 **新 CRUD 或新开放接口** 按 [checklist.md](checklist.md) 做样板  
3. Review 强制对照清单  
4. 旧模块 **改到时再对齐**  

---

## 5. 给开发者的使用方式

- 对话中提到「按单体规范 / 搭模块 / 新接口」时，Agent 应自动读本 Skill
- 也可 `@java-modular-monolith` 或 `@项目绑定`
- Java 文件编辑时 Rule（`.mdc`）始终生效，管日常分层与命名
- Skill 管架构决策、搭框架步骤、开放通道与 Review
