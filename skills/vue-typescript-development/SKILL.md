---
name: vue-typescript-development
description: >-
  Applies Vue 3 + TypeScript frontend quality, security, architecture, and API
  contract standards for SPAs and admin dashboards. Use when writing or reviewing
  Vue/TS/SFC code, composables, api modules, forms, uploads, routing, styling,
  Less/CSS, or when the user mentions 前端规范、Vue 规范、TypeScript、Less、样式、
  目录分层、接口契约、质量下限.
---

# Vue 3 + TypeScript 开发规范

## 何时启用

- 新建/修改 **Vue 3 + TypeScript** 前端（中后台、看板、SDK 管理端等）
- Code Review、重构、联调接口、权限/表单/上传相关改动
- 用户要求按团队前端规范交付，且未指定更窄 scope 时

## 执行顺序（必须）

1. **读仓库 `README.md`**：接口成功码、环境变量、上传限制、lint 命令 — **以 README 为契约事实来源**
2. **读项目级 Cursor Rule**（若有，如 `essence-admin-vue3.mdc`）：业务域路径、UI 模板、仓库专属约定
3. **按 [reference.md](reference.md) 执行**；冲突时取 **更严** 者

## 核心纪律（摘要）

| 领域 | 要点 |
|------|------|
| 分层 | `api/` 仅 HTTP；页面 → api/hooks/components；禁止 utils → views |
| 接口 | 禁止猜 `res.list`/`res.data`；先按 README + 拦截器判定成功 |
| 类型 | 默认禁止 `any`；禁止未判空访问嵌套属性 |
| 模板 | 禁止同元素 `v-if`+`v-for`；`v-for` 须稳定 `:key` |
| 写操作 | loading + 防重复提交；路由/query 输入须校验 |
| 安全 | 密钥不进源码；日志不上报 token/PII；`redirect` 须白名单 |
| 样式 | **Less** 预处理；SFC 用 `lang="less" scoped`；token 进 `styles/variables.less` |
| 体量 | 单函数建议 ≤80 行；单 `.vue` 警戒 400 行；先 composable 再拆子组件 |

## 反例（禁止）

```ts
const res = await api.getList()
const list = Array.isArray(res) ? res : (res?.list ?? res?.data ?? [])
```

应先理解 README 与拦截器 unwrap 语义，再读取并校验载荷。

## 交付前

走 [checklist.md](checklist.md) 自检；完整条文见 [reference.md](reference.md)。

## 维护同步

规范正文维护在 `.cursor/skills/vue-typescript-development/reference.md`。  
跨项目个人目录同步：在仓库根目录执行 `pnpm sync:vue-skill`。
