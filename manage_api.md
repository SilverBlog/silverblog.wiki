# 管理 API

通過 SilverBlog 的管理 API，你可以輕鬆的對你的博客進行管理，包括添加、編輯、刪除博文等操作。這些 API 也可以用於開發 SilverBlog 客戶端：

* [SilverCreator](https://c.silverblog.org)（[源碼](https://github.com/SilverBlogTeam/SilverCreator)）
* [SilverBlog Android](https://github.com/SilverBlogTeam/SilverBlog_Android) ([Play 商店](https://play.google.com/store/apps/details?id=com.reallct.qwe7002.SilverBlog_client&utm_source=github&pcampaignid=MKT-Other-global-all-co-prtnr-py-PartBadge-Mar2515-1))
* [SilverBlog IOS](https://github.com/SilverBlogTeam/SilverBlog_ios) (需要自己編譯與簽名，如有開發者賬戶能夠幫忙免費上架，感激不盡。)

您可以使用 `python3 watch.py​​ --control`來直接啟動API服務器。

所有http請求都使用POST。

使用Systemd安裝的用戶，安裝時將自動啟用該服務器。您可以使用 `systemctl enable|disable|start|stop|restart silverblog_control` 管理服務器。

SilverBlog 的示例 pm2 配置文件中，包含有 `SilverBlog_Control` 的啟動信息。

您可以使用 pip 安裝 [qrcode_terminal](https://github.com/alishtory/qrcode-terminal) 依賴，之後執行 `python3 control_server.py` 生成自動化配置二維碼。

## 獲取博客信息

* 地址：`/control/system_info`

### 提交參數

該 API 不需要提交參數。

### 返回參數

為 JSON 格式，具體參數如下：

| 參數名 | 說明 |
| - | - |
| `api_version` | API 版本 |
| `author_introduction` | 博主的介紹 |
| `project_description` | 博客介紹 |
| `author_name` | 博主的暱稱 |
| `author_image` | 博主的頭像地址 |
| `project_name` | 博客名稱 |

## 獲取列表

* 地址：`/control/get_list/<list_type>`

### 返回參數

為指定列表文件的內容。

## 獲取文章內容

* 地址：`/control/get_content/<post_type>`

### 提交參數

為 JSON 格式，具體參數如下：

| 參數名 | 必需 | 說明 |
| - | - | - |
| `post_id` | 是 | 希望獲取內容的文章在 `config/page.json` 中的索引 ID |

`post_type` 是要操作的列表名稱(page/menu)

### 返回參數

為 JSON 格式，具體參數如下：

| 參數名 | 說明 |
| - | - |
| `content` | 文章內容（Markdown 源文件內容） |
| `name` | 文章名稱 |
| `status` | 布爾值，請求狀態 |
| `title` | 文章標題 |

### 示例

```bash
$ curl \
-H "Content-Type: application/json" \
-X POST \
-d '{"post_id": 0}' \
https://demo.silverblog.org/control/get_content/post
```

結果返回以下內容：

```json
{
    "title": "Demo Article | \u6f14\u793a\u6587\u7ae0",
    "name": "demo-article",
    "content": "\nThis is SilverBlog's official demo server. Here you can try to add, modify, and delete articles to experience SilverBlog's convenience and speed...",
    "status": true
}
```

## 發布,編輯文章

* 發布地址：`/control/new`
* 編輯地址：`/control/edit/<list_type>`

### 提交參數

為 JSON 格式，具體參數如下：

| 參數名 | 必需 | 說明 |
| - | - | - |
| `content` | 是 | 文章內容（Markdown 源文件內容） |
| `sign` | 是 | 用於校驗身份的 hash |
| `name` | 否 | 文章名稱（為空將自動生成） |
| `title` | 是 | 文章標題 |

`list_type` 是要操作的列表名稱(page/menu)

`sign` 值的獲得步驟可以使用以下偽代碼表示：

`getMD5(文章標題原文 + getMD5(API 密碼))`

### 返回參數

為 JSON 格式，具體參數如下：

| 參數名 | 說明 |
| - | - |
| `name` | 文章名稱 |
| `status` | 布爾值，請求狀態 |

如果提供的 hash 沒有通過驗證（密碼錯誤），則請求不成功。

### 示例

```bash
$ curl \
-H "Content-Type: application/json" \
-X POST \
-d '''{
    "content": "我借助 curl 發布了這篇博文",
    "encode": "8e86b34cf927cc367607f58ad0815022",
    "name": "",
    "title": "我借助 curl 發布了這篇博文"}''' \
https://demo.silverblog.org/control/new
```

結果返回以下內容：

```json
{"name": "wo-jie-zhu--curl--fa-bu-le-zhe-pian-bo-wen", "status": true}
```

## 刪除文章

* 地址：`/control/delete`

### 提交參數

為 JSON 格式，具體參數如下：

| 參數名 | 必需 | 說明 |
| - | - | - |
| `post_id` | 是 | 希望獲取內容的文章在 `config/page.json` 中的索引 ID |
| `sign` | 是 | 用於校驗身份的 hash |

### 返回參數

為 JSON 格式，具體參數如下：

| 參數名 | 說明 |
| - | - |
| `status` | 布爾值，請求狀態 |

## 發佈gitlab-page

* 地址：`/control/git_page_publish`

### 提交參數

空

### 返回參數

為 JSON 格式，具體參數如下：

| 參數名 | 說明 |
| - | - |
| `status` | 布爾值，請求狀態 |
