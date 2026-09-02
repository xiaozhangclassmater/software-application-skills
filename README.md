# 工程规范（给 AI 编辑器用）

这是一套写给 Cursor、Claude Code 等 AI 编程工具的规范。

你把它装进**自己正在做的那个项目**里。之后在这个项目里写代码、改 Bug、做 Review，AI 会按你选的规范来写。

现在有两套，安装时勾选即可：

- **Vue**：前端 Vue 3 + TypeScript
- **Java**：后端 Java 模块化单体

只做前端就选 Vue，只做后端就选 Java，全栈可以两个都选。

---

## 安装（网上的开发者用这一条）

1. 电脑上已安装 [Node.js](https://nodejs.org/)（20 或更新即可）。
2. 打开你自己的项目文件夹（不要打开本规范仓库）。
3. 打开终端，运行：

```bash
npx skills add https://github.com/<这个仓库的主人>/<这个仓库的名字>
```

把尖括号整段换成**你现在看的这个 GitHub 页面的地址**。

例如浏览器地址栏是 `https://github.com/acme/software-application-skills`，就运行：

```bash
npx skills add https://github.com/acme/software-application-skills
```

第一次会提示安装 `skills`，输入 `y` 回车。

---

## 终端里怎么选

出现和下面类似的界面是正常的，用键盘操作，不要关窗口。

| 它问什么 | 你怎么做 |
| --- | --- |
| 选哪些规范 | `↑` `↓` 移动，**空格**打勾，**回车**确认。Vue 对应 `vue-typescript-development`，Java 对应 `java-modular-monolith` |
| 装到哪些工具 | 你用 Cursor 就勾 Cursor，用 Claude Code 就勾 Claude Code，可以多选 |
| Project 还是 Global | 选 **Project**，规范和项目一起提交，同事也能用 |
| Symlink 还是 Copy | 选 **Symlink** |
| Proceed? | 选 **Yes** |

装好后，项目里会多出 `.agents/skills/`（或 `.claude/skills/`）目录，不用手改。

已经确定只要 Vue 或只要 Java 时，可以写成：

```bash
npx skills add https://github.com/acme/software-application-skills --skill vue-typescript-development
npx skills add https://github.com/acme/software-application-skills --skill java-modular-monolith
```

把地址同样换成你看到的 GitHub 地址。

---

## 装好以后

直接在这个项目里让 AI 写 Vue / Java 即可，不用再配别的。

规范有更新时，在项目根目录执行：

```bash
npx skills update
```

看自己装过哪些：

```bash
npx skills list
```

---

不要用 `npm install` 或 `pnpm add` 来装本仓库。它不是项目依赖，要用上面的 `npx skills add`。
