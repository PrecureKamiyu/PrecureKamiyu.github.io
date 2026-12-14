# 写带公式的文章

在博客根目录运行 `mkdir -p _org` 后创建 `_org/2026-12-14-example.org`，用文件名指定日期和网址末段。

```org
#+title: 我的第一篇数学笔记

行内公式 \(x_1 + x_2\)。

\[\frac{a}{b}\]
```

用 Python 3 和 Pandoc 导出，再用 Jekyll 预览。

```sh
python3 _tools/org-post.py _org/2026-12-14-example.org
bundle exec jekyll serve
```

修改 Org 后重新导出。脚本会更新自己生成的同名 HTML，遇到同名手写文章会停止。
发布时将生成的 `_posts/2026-12-14-example.html` 纳入 Git。GitHub Pages 无需运行 Pandoc。
`_org/` 中的源稿只保存在本地，Git 和 Jekyll 都会忽略这个目录。

直接写 Markdown 时，Kramdown 使用双美元符号。行内写成 `正文 $$x_1$$ 正文`，
独立公式写成单独一段，前后留空行。遇到连续两个左花括号时可用空格隔开，避免 Liquid 解析。

站点通过 `_includes/head.html` 从 jsDelivr 加载 MathJax。无需手改生成的页面。
