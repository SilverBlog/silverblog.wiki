# 配置文件

一个 SilverBlog 实例的配置存储在 `config` 文件夹中。

## 快速设置（推荐）

你可以在项目根目录下执行 `./config.py`，即可在终端中启用基于 whiptails 的管理界面。

在菜单项中选择 `Setting`，即可便捷调整你博客的常见配置项目。

## 手工设置

你也可以使用文本编辑器修改你的 SilverBlog 配置文件。

配置文件均为 JSON 格式。

### 系统设置（`config/system.json`）

| 变量名称 | 用途 | 默认值 |
| - | - | - |
| `Project_Name` | 博客名称 |  |
| `Project_Description` | 博客介绍 |  |
| `Project_URL` | 博客的访问地址。注意不要以斜杠结尾，如 `https://www.example.com` |  |
| `Author_Image` | 博主的头像地址，可以是绝对或相对路径 |  |
| `Author_Name` | 博主的昵称 |  |
| `Author_Introduction` | 博主的介绍 |  |
| `Theme` | 网站主题 |  |
| `API_Password` | 网站 API 密码 |  |
| `Paging` | 每页展示博文数量 | `10` |
| `Time_Format` | 时间输出格式 | `%Y-%m-%d` |
| `Rss_Full_Content` | 输出全文 RSS | `true` |
| `Editor` | 在命令行管理界面使用的编辑器 | `vim` |

### 导航菜单设置（`config/menu.json`）

| 每项变量名称 | 用途 |
| - | - |
| `title` | 菜单显示的名称 |
| `name` | 可选，文章名称，不可与 `absolute` 同时存在 |
| `absolute` | 可选，绝对路径地址，不可与 `name` 同时存在 |

### 文章列表（`config/page.json`）

**通常情况下反对直接使用文本编辑器修改文章列表**，因为你可以通过 SilverBlog 的命令行管理界面、客户端或 API 便捷的更新博文。 

| 每项变量名称 | 用途 |
| - | - |
| `title` | 文章显示的标题 |
| `name` | 文章名称（用于区分不同文章，在文章文件名和链接中显示） |
| `time` | 文章发布时间（UNIX 时间戳） |
| `excerpt` | 文章摘要 |