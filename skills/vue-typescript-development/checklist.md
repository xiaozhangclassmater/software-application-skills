# Vue 3 + TypeScript 交付自检清单

实现或 Review 完成后逐项确认（与 [reference.md](reference.md) 对应）。

## 结构与分层

- [ ] 新文件放在正确目录（`api/` / `views/` / `components/` / `hooks/` / `utils/`）
- [ ] 无跨业务页 deep import；无 utils → views 反向依赖
- [ ] 页面内无散落裸 axios URL；请求经 `api/` 封装

## 类型与模板

- [ ] 无滥用 `any`；嵌套访问已判空或可选链
- [ ] 无同元素 `v-if` + `v-for`；列表 `:key` 稳定
- [ ] 单文件/单函数体量可控，必要时已拆 composable 或子组件

## 接口与状态

- [ ] 已读 README 接口契约；未猜响应形状
- [ ] 列表数据经 `Array.isArray` 或约定守卫后再渲染
- [ ] loading / 错误态 / 空数据态已处理；无空 `catch`
- [ ] 写操作有 loading 且防连点重复提交

## 路由与安全

- [ ] `route.params` / `query` 已校验后再用于请求或跳转
- [ ] 未把未验证的 `redirect` 或外链用于 `router.push` / `location`
- [ ] 无硬编码密钥；`.env*` 未提交秘密
- [ ] 日志/上报不含 token、完整 Cookie、未脱敏 PII

## 上传下载

- [ ] 上传前校验类型/大小/个数（阈值以 README 为准）
- [ ] 下载 Blob 前确认非错误 JSON/HTML 伪装

## 样式与 Less

- [ ] 新业务样式使用 `<style lang="less" scoped>`，未新增裸 CSS
- [ ] 颜色/间距等 token 来自 `src/styles/variables.less`（或项目约定变量文件）
- [ ] Less 嵌套 ≤3 层；无大面积 inline 静态样式
- [ ] 穿透子组件使用 `:deep()`，未使用 `>>>` / `/deep/`

## 工程基座

- [ ] 风格与仓库 ESLint / Prettier / **Stylelint（Less）** 一致
- [ ] 提交信息符合 Commitlint（若仓库已配置）
