# software-application-skills

给 Cursor、Claude Code 等 AI 编程工具用的工程规范。装进**你自己的项目**后，AI 会按你勾选的规范写代码。

## 有哪些规范

| 安装时看到的名字 | 做什么用 |
| --- | --- |
| `vue-typescript-development` | Vue 3 + TypeScript 前端规范：目录分层、接口契约、类型、表单/上传、安全、Less 样式 |
| `java-modular-monolith` | Java 模块化单体后端规范：怎么搭工程、模块拆分、分层、错误码、日志和配置 |

只做前端选 Vue，只做后端选 Java，全栈可以两个都选。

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
```

规范有更新时，在项目根目录执行 `npx skills update`。
