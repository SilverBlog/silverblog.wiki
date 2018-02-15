# 模板制作简介

## 综述

SilverBlog 采用了 [Jinja](http://jinja.pocoo.org/) 模板引擎来渲染页面。关于 Jinja 的模板语言，可以通过查阅 [Jinja 的文档](http://jinja.pocoo.org/docs/) 来了解，本知识库仅介绍与 SilverBlog 模板有关的特定内容。

SilverBlog 的模板其实非常容易制作，只要提前写好 HTML，套用对应的模板标记语言，一个 SilverBlog 模板就制作完成了。

你可以查阅 SilverBlog [已有的模板](https://github.com/SilverBlogTheme) 边看边学习。

## 快速上手

这里以 [kico](https://github.com/SilverBlogTheme/kico) 模板为例。

打开项目文件夹，我们可以看到有许多文件，别犯愁，其实我们只需要考虑这些文件：

```
+--- index.html          # 首页模板
+--- post.html           # 文章页模板
+--- install.sh          # 主题安装脚本
|
+--- include             # 存放嵌入页面的文件夹
|    +--- header.html    # 头部模板
|    +--- footer.html    # 尾部模板
|
+--- static              # 存放 HTML 所需资源的文件夹
|    +---（所有使用到的资源文件，如 CSS、JS 等）
```

本指南只会介绍构建一个 SilverBlog 模板必需的内容，其它在实际项目中出现的模板标记语言，请查阅其它相关页面。

### public/header.html

顾名思义，这个当然是页面的头部啦。

首先，我们需要针对首页和文章页，为渲染的 HTML 指定不同的 title 和 description。

```
{% if page_info.title=="index" %}
    {# 如果是首页，则设置 title 变量为网站名称，description 变量为网站介绍 #}
    {% set title=system_config.Project_Name %}
    {% set description=system_config.Project_Description %}
{% else %}
    {# 如果是文章页，则设置 title 变量为文章标题，description 变量为文章简介 #}
    {% set title=page_info.title %}
    {% set description=page_info.excerpt %}
{% endif %}
```

然后应用这些变量：

```
<meta name="description" content="{{ description }}">
<title>{{ title }}</title>
```

接下来引用 `static` 目录下的资源文件：

```
<link href="/static/{{ system_config.Theme }}/css/index.css" rel="stylesheet" type="text/css"/> 
```

之所以使用 `/static/{{ system_config.Theme }}`，是因为这样可以访问到主题根目录下的 `static` 文件夹下的所有内容。

> 其实 `system_config` 变量中，已经提供了整个 `config/system.json` 配置文件中的设定，你可以在任何时候调用里面的值。

在 `<head>` 的最后还需要引用用户自定义头部：

```
{% include "include/head.html" ignore missing %}
```

我们接下来在 header.html 中添加导航菜单：

```
<header>
    <div class="wrap min">
        <div class="head-title">
            {# 项目名称，使用了在 config/system.json 中指定过的 Project_Name 值 #}
            <h3 class="site-title"><a href="/">{{ system_config.Project_Name }}</a></h3>
            <div class="toggle-btn"></div>
        </div>
        <ul class="head-menu" id="head-menu">
            {# 对菜单列表进行循环，并通过判断是否为绝对路径 (absolute) 来输出不同的 url #}
            {% for item in menu_list %}
                {% if "absolute" in item %}
                    {% set url = item.absolute %}
                {% else %}
                    {% set url = "/"+item.name %}
                {% endif %}
                <li><a href="{{url}}{% if static %}.html{% endif %}">{{ item.title }}</a></li>
            {% endfor %}
            <li><a href="/rss" target="_blank">订阅</a></li>
        </ul>
    </div>
</header>
```