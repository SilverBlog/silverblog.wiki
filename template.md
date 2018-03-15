# 模板制作简介

## 综述

SilverBlog 采用了 [Jinja2](http://jinja.pocoo.org/) 模板引擎来渲染页面。关于 Jinja 的模板语言，可以通过查阅 [Jinja 的文档](http://jinja.pocoo.org/docs/) 来了解，本知识库仅介绍与 SilverBlog 模板有关的特定内容。

SilverBlog 的模板其实非常容易制作，只要提前写好 HTML，套用对应的模板标记语言，一个 SilverBlog 模板就制作完成了。

## 入口

在制作模版时，你只需要考虑两个入口：

* `index.html`：博客的首页（文章列表）
* `post.html`：博客的文章页

其余的页面部分（头部和尾部等），均可使用 `include` 语句自由引用，但是路径前面**务必**要包含 `system_config.Theme`。

```html
{# 引用了主题根目录的 /include/header.html #}
{% include system_config.Theme+"/include/header.html" %}
```

## 通用参数

为了便于开发模板，SilverBlog 会传输一些参数给模板引擎，这些可用的参数有：

| 变量名称 | 用途 | 来源 | 适用范围 |
| - | - | - | - |
| `system_config{}` | SilverBlog 配置项目 | `config/system.json` | 全局 |
| `template_config{}` | 主题配置项目 | `templates/你的主题名称/config.json` | 全局 |
| `menu_list[]` | 菜单列表 | `config/menu.json` | 全局 |
| `template_config{}` | 主题配置项目 | `templates/你的主题名称/config.json` | 全局 |
| `page_list[]` | 文章列表（已分页的） | `config/page.json`（分页后的列表） | `index` |
| `now_page` | 当前页数 | 程序 | `index` |
| `page_row` | 总计页数 | 程序 | `index` |
| `page_info{}` | 当前文章详情 | `config/page.json`（单一列表项） | `post` |
| `content` | 当前文章内容 | `document/当前文章.md` | `post` |

## 用户自定义头部和尾部

用户可能需要在主题的头部和尾部插入一些自定义代码（网站统计、网页特效、挂件等），那么在开发主题时需要在合适的位置进行引用。

```html
{# 用户自定义头部 HTML，建议放于 </head> 之前 #}
{% include "include/head.html" ignore missing %}
{# 用户自定义尾部 HTML，建议放于 </body> 之前 #}
{% include "include/foot.html" ignore missing %}
```

同样是 `include` 语句，但是与主题内其它页面部分的引用不同，这里多了 `ignore missing` 参数，因为自定义头部和尾部作为一项可选配置，应该在引用时考虑到它们不存在的情况。

## 常见用例

### 输出页面标题和介绍

```html
{# 针对不同页面输出适合它们的标题和介绍，这样就可以安心的把整个网站的 header 写在一个单一的文件内 #}
{% if page_info.title=="index" %}
    {% set title=system_config.Project_Name %}
    {% set description=system_config.Project_Description %}
{% else %}
    {% set title=page_info.title %}
    {% set description=page_info.excerpt %}
{% endif %}
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>{{ title }}</title>
    <meta name="description" content="{{ description }}">
    {% include "include/head.html" ignore missing %}
</head>
```

### 输出本页文章列表

```html
{# 对本页每一篇文章信息进行渲染 #}
{% for page_info in page_list %}
<article>
    {# 输出单项的标题 #}
    <h1 class="title">
        <a href="/{{ page_info.name }}">{{ page_info.title }}</a>
    </h1>
    {# 输出单项的时间 #}
    <time data-date="{{ page_info.time }}">{{ page_info.time }}</time>
    {# 输出单项的文章摘要 #}
    <div class="content">{{ page_info.excerpt }}</div>
</article>
{% endfor %}
```

### 输出导航菜单

```html
<ul>
    {% for item in menu_list %}
        {% if "absolute" in item %}
            {% set url = item.absolute %}
        {% else %}
            {% set url = "/"+item.name %}
        {% endif %}
        <li><a href="{{url}}">{{ item.title }}</a></li>
    {% endfor %}
</ul>
```

### 输出页码

```html
<nav class="pagination" role="navigation">
    {% if now_page !=1 %}
        <a class="newer-posts"
           href="/index/{{ now_page - 1 }}">&larr;
            上一页</a> {% endif %}
    <span class="page-number">第 {{ now_page }} 页 ⁄ 共 {{ page_row }} 页</span>
    {% if now_page != page_row and page_row != 1 %}
        <a class="older-posts"
           href="/index/{{ now_page + 1 }}">下一页 &rarr;</a> {% endif %}
</nav>
```

### 输出文章

```html
<article>
    <h1 class="title">{{ page_info.title }}</h1>
    <time>{{ page_info.time }}</time>
    <div class="content">{{ content|safe }}</div>
    <section class="comment">{% include "include/comment.html" ignore missing %}</section>
</article>
```

### 输出版权信息

```html
<footer>
    <div class="wrap clearfix">
        <span class="left">© {{ now_time|datetimeformat("%Y") }} <a href="/">{{ system_config.Project_Name }}</a></span>
        <span class="right">Powered by <a href="http://github.com/SilverBlogTeam/SilverBlog" target="_blank">SilverBlog</a></span>
    </div>
</footer>
```