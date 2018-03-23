# 管理 API

通过 SilverBlog 的管理 API，你可以轻松的对你的博客进行管理，包括添加、编辑、删除博文等操作。这些 API 也可以用于开发 SilverBlog 客户端：

* [SilverCreator](https://c.silverblog.org)（[源码](https://github.com/SilverBlogTeam/SilverCreator)）
* [SilverBlog Android](https://github.com/SilverBlogTeam/SilverBlog_Android)
* [SilverBlog IOS](https://github.com/SilverBlogTeam/SilverBlog_ios)

您可以使用 `python3 watch.py --control`来直接启动API服务器。

所有http请求都使用POST。

使用Systemd安装的用户，安装时将自动启用该服务器。您可以使用 `systemctl enable|disable|start|stop|restart silverblog_control` 管理服务器。

SilverBlog 的示例 pm2 配置文件中，包含有 `SilverBlog_Control` 的启动信息。

您可以使用 pip 安装 [qrcode_terminal](https://github.com/alishtory/qrcode-terminal) 依赖，之后执行 `python3 control_server.py` 生成自动化配置二维码。

## 获取博客信息

* 地址：`/control/system_info`

### 提交参数

该 API 不需要提交参数。

### 返回参数

为 JSON 格式，具体参数如下：

| 参数名 | 说明 |
| - | - |
| `api_version` | API 版本 |
| `author_introduction` | 博主的介绍 |
| `project_description` | 博客介绍 |
| `author_name` | 博主的昵称 |
| `author_image` | 博主的头像地址 |
| `project_name` | 博客名称 |

## 获取列表

* 地址：`/control/get_list/<list_type>`

### 提交参数

| 参数名 | 必需 | 说明 |
| - | - | - |
| `list_type` | 是 | 列表名称（menu/post) |

### 返回参数

为指定列表文件的内容。

## 获取文章内容

* 地址：`/control/get_content/<post_type>`

### 提交参数

为 JSON 格式，具体参数如下：

| 参数名 | 必需 | 说明 |
| - | - | - |
| `post_type` | 是 | 文章类型（menu/post) |
| `post_id` | 是 | 希望获取内容的文章在 `config/page.json` 中的索引 ID |

### 返回参数

为 JSON 格式，具体参数如下：

| 参数名 | 说明 |
| - | - |
| `content` | 文章内容（Markdown 源文件内容） |
| `name` | 文章名称 |
| `status` | 布尔值，请求状态 |
| `title` | 文章标题 |

### 示例

```bash
$ curl \
-H "Content-Type: application/json" \
-X POST \
-d '{"post_id": 0}' \
https://demo.silverblog.org/control/get_content/post
```

结果返回以下内容：

```json
{
    "title": "Demo Article | \u6f14\u793a\u6587\u7ae0",
    "name": "demo-article",
    "content": "\nThis is SilverBlog's official demo server. Here you can try to add, modify, and delete articles to experience SilverBlog's convenience and speed...",
    "status": true
}
```

## 发布,编辑文章

* 发布地址：`/control/new`
* 编辑地址：`/control/edit/<list_type>`

### 提交参数

为 JSON 格式，具体参数如下：

| 参数名 | 必需 | 说明 |
| - | - | - |
| `content` | 是 | 文章内容（Markdown 源文件内容） |
| `sign` | 是 | 用于校验身份的 hash |
| `name` | 否 | 文章名称（为空将自动生成） |
| `title` | 是 | 文章标题 |

`sign` 值得获得步骤可以使用以下伪代码表示：

`getMD5(文章标题原文 + getMD5(API 密码))`

### 返回参数

为 JSON 格式，具体参数如下：

| 参数名 | 说明 |
| - | - |
| `name` | 文章名称 |
| `status` | 布尔值，请求状态 |

如果提供的 hash 没有通过验证（密码错误），则请求不成功。

### 示例

```bash
$ curl \
-H "Content-Type: application/json" \
-X POST \
-d '''{
    "content": "我借助 curl 发布了这篇博文",
    "encode": "8e86b34cf927cc367607f58ad0815022",
    "name": "",
    "title": "我借助 curl 发布了这篇博文"}''' \
https://demo.silverblog.org/control/new
```

结果返回以下内容：

```json
{"name": "wo-jie-zhu--curl--fa-bu-le-zhe-pian-bo-wen", "status": true}
```

## 删除文章

* 地址：`/control/delete`

### 提交参数

为 JSON 格式，具体参数如下：

| 参数名 | 必需 | 说明 |
| - | - | - |
| `post_id` | 是 | 希望获取内容的文章在 `config/page.json` 中的索引 ID |
| `sign` | 是 | 用于校验身份的 hash |

### 返回参数

为 JSON 格式，具体参数如下：

| 参数名 | 说明 |
| - | - |
| `status` | 布尔值，请求状态 |