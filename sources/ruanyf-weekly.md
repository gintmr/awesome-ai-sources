# 科技爱好者周刊

阮一峰编写的中文周刊，每周五发布，记录一周里值得分享的科技内容。

- 主页：<https://www.ruanyifeng.com/blog/weekly/index.html>
- 原稿仓库：<https://github.com/ruanyf/weekly>
- 语言：中文
- 核实日期：2026-12-28

## 适合查什么

- 最近值得读的科技文章、好用的工具和学习资源
- 某个话题在往期周刊里有没有出现过
- 阮一峰对某个科技现象的看法，通常在每期开头的主题文章里

近几期常见的栏目有：主题文章、科技动态、文章、工具、资源、图片、文摘、言论、往年回顾。每期略有增减。

## 怎么读

首选 GitHub 上的 Markdown 原稿，内容干净，可以直接请求。

**第一步，查目录。** 目录列出全部期数和标题，最新一期排在最前面：

```bash
curl -s https://raw.githubusercontent.com/ruanyf/weekly/master/README.md
```

只取最新一期的期号和标题：

```bash
curl -s https://raw.githubusercontent.com/ruanyf/weekly/master/README.md | grep -m1 '^- 第'
```

**第二步，按期号读正文。** 把 `425` 换成要读的期号：

```bash
curl -s https://raw.githubusercontent.com/ruanyf/weekly/master/docs/issue-425.md
```

**按关键词查往期。** 目录里只有标题，查正文要把仓库克隆下来再搜：

```bash
git clone --depth 1 https://github.com/ruanyf/weekly.git
grep -rn "关键词" weekly/docs
```

备用入口：

- RSS：<https://www.ruanyifeng.com/blog/atom.xml>，包含最近几篇博客文章，周刊也在里面
- 网页版：<https://www.ruanyifeng.com/blog/weekly/index.html>

## 注意事项

- `www.ruanyifeng.com` 会拦截 curl 的默认请求，单期页面和 RSS 都返回 403。命令行读取用上面的 Markdown 原稿，备用入口交给浏览器或 RSS 阅读器打开。
- 给用户的链接用网页版地址，格式是 `https://www.ruanyifeng.com/blog/2026/12/weekly-issue-425.html`。年份和月份以[周刊主页](https://www.ruanyifeng.com/blog/weekly/index.html)的列表为准。
- 周刊里推荐的工具和文章来自第三方，引用时附上周刊给出的原始链接。
