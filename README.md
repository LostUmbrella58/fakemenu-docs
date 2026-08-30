# fakemenu-docs

FakeMenu 的配置手册。站点本体就是 `index.html` 一个文件 —— 零构建、零依赖、零外链，
字体走系统栈，样式和脚本全部内联。

线上地址：<https://lostumbrella58.github.io/fakemenu-docs/>

## 仓库里有什么

| 文件 | 作用 |
| --- | --- |
| `index.html` | 整个站点。改文档就是改这一个文件。 |
| `.nojekyll` | 让 GitHub Pages 跳过 Jekyll，否则下划线开头的文件会被吞掉。 |

> 这里**只有文档**。插件源码在另一个私有仓库，不在这里。

页面 `<head>` 里带了 `<meta name="robots" content="noindex, nofollow">`，
搜索引擎不会收录。**这里没有 `robots.txt`** —— robots.txt 只有放在域名根目录
（`lostumbrella58.github.io/robots.txt`）才生效，放在项目站的子路径里会被直接无视，
所以对 project pages 来说 meta 标签是唯一管用的办法。

## 本地预览

双击 `index.html` 就行，不需要起服务器。

## 发布

推到 `main` 就自动上线，Pages 配置是 **Deploy from a branch → `main` → `/ (root)`**，
没有 Actions，没有构建步骤。

```bash
git add -A
git commit -m "docs: 更新 xxx"
git push
```

## 改文档

`index.html` 的结构：

- `<style>` —— 全部样式。颜色都是 `:root` 上的 CSS 变量，深浅两套主题，
  改配色只动变量即可。
- `.rail nav` —— 左侧目录。加章节时这里要同步加一条 `<a href="#新id">`。
- `<section id="...">` —— 每个章节，`id` 必须和目录链接对得上。
- 底部 `<script>` —— 槽位网格、表格筛选、目录高亮、主题切换。

给一个表格加筛选框：给 `<table>` 一个 id，然后在脚本末尾加一行

```js
wireFilter('输入框id', '表格id', '计数id', '量词')
```

改完在浏览器里过一遍，确认目录链接没有断掉。
