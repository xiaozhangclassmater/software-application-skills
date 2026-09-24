# software-application-skills

给 Cursor、Claude Code 等 AI 编程工具用的工程规范。装进**你自己的项目**后，AI 会按你勾选的规范写代码或写需求。

## 有哪些规范

| 安装时看到的名字 | 做什么用 |
| --- | --- |
| `vue-typescript-development` | Vue 3 + TypeScript 前端规范：目录分层、接口契约、类型、表单/上传、安全、Less 样式 |
| `java-modular-monolith` | Java 模块化单体后端规范：怎么搭工程、模块拆分、分层、错误码、日志和配置 |
| `write-requirement` | 以产品经理身份编写开发前的需求说明书（Word）：一份文档只写一个需求，状态为待开发，可按功能贴入原型 |

按项目需要勾选，可多选。

## 怎么安装

电脑需已安装 [Node.js](https://nodejs.org/)。打开**你自己的项目**根目录，在终端执行：

```bash
npx skills add xiaozhangclassmater/software-application-skills
```

第一次会提示安装 `skills`，输入 `y` 回车。

接着用键盘操作：

- `↑` `↓` 移动
- **空格**勾选上面表格里的规范
- **回车**确认
- 装到哪些工具：用 Cursor 就勾 Cursor
- 范围选 **Project**，方式选 **Symlink**，最后选 **Yes**

只要其中一套时：

```bash
npx skills add xiaozhangclassmater/software-application-skills --skill vue-typescript-development
npx skills add xiaozhangclassmater/software-application-skills --skill java-modular-monolith
npx skills add xiaozhangclassmater/software-application-skills --skill write-requirement
```

规范有更新时，在项目根目录执行 `npx skills update`。
