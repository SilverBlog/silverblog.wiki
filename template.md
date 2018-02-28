# 模板制作简介

## 综述

SilverBlog 采用了 [Jinja](http://jinja.pocoo.org/) 模板引擎来渲染页面。关于 Jinja 的模板语言，可以通过查阅 [Jinja 的文档](http://jinja.pocoo.org/docs/) 来了解，本知识库仅介绍与 SilverBlog 模板有关的特定内容。

SilverBlog 的模板其实非常容易制作，只要提前写好 HTML，套用对应的模板标记语言，一个 SilverBlog 模板就制作完成了。

## 入口

在制作模版时，你需要考虑两个入口：

* `index.html`：博客的首页（文章列表）
* `post.html`：博客的文章页
