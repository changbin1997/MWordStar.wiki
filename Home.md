MWordStar 是一个基于 Bootstrap4 开发的响应式双栏 Typecho 博客主题。

之前的使用说明都是放在 `README.md`中，在 Github 的仓库首页就能看到使用说明。但是随着功能的增加，使用说明也越来越长，对于只想看主题介绍的人来说也不方便阅读。所以这里就把主题介绍和使用说明分开。

主题介绍：[https://www.misterma.com/archives/812/](https://www.misterma.com/archives/812/)

Github 项目首页：[https://github.com/changbin1997/MWordStar](https://github.com/changbin1997/MWordStar)

主题演示地址：[https://www.misterma.com](https://www.misterma.com)

主题下载地址：[https://github.com/changbin1997/MWordStar/releases](https://github.com/changbin1997/MWordStar/releases)

## 安装

在 Github 的 [Releases](https://github.com/changbin1997/MWordStar/releases) 下载的主题是一个 `zip` 格式的压缩包，把压缩包上传到您的 `Typecho` 目录下的 `usr/themes/` 目录，上传完成后解压。

注意，需要直接解压到 `themes` 目录下，在 `themes` 目录下必须保证有一个 `MWordStar` 目录。

登录 Typecho 的后台管理，进入 `外观`，如果之前没有错误的话就能看到 `MWordStar` ，点击 `启用`。

## 站点 Logo & 副标题

在 `设置外观` 中可以设置 Logo 和 副标题。进入设置外观的方法可以看下图：

![Typecho进入主题设置的截图](https://www.misterma.com/img/Typecho%E8%BF%9B%E5%85%A5%E4%B8%BB%E9%A2%98%E8%AE%BE%E7%BD%AE%E7%9A%84%E6%88%AA%E5%9B%BE.jpeg)

站点 Logo 会显示在浏览器标签页 网站名称的前面。

站点副标题 会显示在浏览器标签页 网站名称的后面。

## 文章归档

文章归档分为按月份的侧边栏显示 和 按时间线的独立页面显示，默认为 `侧边栏显示`。

侧边栏显示的效果如下：

![MWordStar主题侧边栏文章归档截图](https://www.misterma.com/img/MWordStar%E4%B8%BB%E9%A2%98%E4%BE%A7%E8%BE%B9%E6%A0%8F%E6%96%87%E7%AB%A0%E5%BD%92%E6%A1%A3%E6%88%AA%E5%9B%BE.jpeg)

独立页面文章归档效果如下：

![MWordStar主题独立页文章归档截图.jpeg](https://www.misterma.com/img/MWordStar%E4%B8%BB%E9%A2%98%E7%8B%AC%E7%AB%8B%E9%A1%B5%E6%96%87%E7%AB%A0%E5%BD%92%E6%A1%A3%E6%88%AA%E5%9B%BE.jpeg)

如需开启 独立页文章归档 可以创建一个独立页面，把 `自定义模板` 设置为 `文章归档` ，然后 `发布页面`。

侧边栏文章归档 和 独立页文章归档 可以同时开启。

目前 独立页文章归档 和 侧边栏的 `最新文章` 会有一些冲突，所以进入 `文章归档` 的时候侧边栏的 `最新文章` 就不会显示。

## 友情链接

友情链接分为 `全站友情链接`、`首页友情链接`、`内页友情链接`。`全站友情链接` 会在每个页面的侧边栏显示，`首页友情链接` 会在首页的侧边栏显示，`内页友情链接` 只会在 友情链接 的页面显示。

### 设置全站友情链接

在 ` 设置外观` 的 `全站友情链接` 的输入框中填写 `JSON` 数据，如下：

```json
[
    {
        "url": "https://www.baidu.com",
        "name": "百度",
        "title": "百度一下，你就知道。"
    },
    {
        "url": "https://www.misterma.com",
        "name": "Mr Ma`s Blog",
        "title": "我的编程学习笔记和一些计算机的实用教程"
    }
]
```

其中 `url` 和 `name` 是必填项。

`全站友情链接`的效果如下：

![MWordStar主题全站友链截图](https://www.misterma.com/img/MWordStar%E4%B8%BB%E9%A2%98%E5%85%A8%E7%AB%99%E5%8F%8B%E9%93%BE%E6%88%AA%E5%9B%BE.jpeg)

### 设置首页友情链接

设置 `首页友情链接` 的方法和 `全站友情链接` 差不多，在 `首页友情链接` 的输入框中输入`JSON` 数据，数据格式和 `全站友情链接` 是一样的。

`首页友情链接` 的效果和 `全站友情链接` 的效果差不多，只是 `首页友情链接` 只会在首页显示。

### 设置内页友情链接

新建一个独立页面，把 `自定义模板` 设置为 `友情链接`。

在 `设置外观` 的 `独立页友情链接` 填写 `JSON` 数据，如下：

```json
[
    {
        "url": "https://www.baidu.com",
        "name": "百度",
        "title": "百度一下，你就知道。",
        "logoUrl": "https://tupp.xyz/2019/08/05/15650063025d4819debebc6.jpg"
    },
    {
        "url": "https://www.misterma.com",
        "name": "Mr Ma`s Blog",
        "title": "我的编程学习笔记和一些计算机的实用教程",
        "logoUrl": "https://www.misterma.com/img/%E5%8D%9A%E5%AE%A2Logo.png"
    }
]
```

其中 `url` 和 `name` 是必填项。

下面是内页友情链接的效果：

![MWordStar主题内页友链截图](https://www.misterma.com/img/MWordStar%E4%B8%BB%E9%A2%98%E5%86%85%E9%A1%B5%E5%8F%8B%E9%93%BE%E6%88%AA%E5%9B%BE.jpeg)

## 巨幕

`巨幕` 就是导航条下方的站点标题和站点副标题，您可以选择 开启 或 关闭。您还可以自己设置巨幕的背景图片，如果背景图片为空会使用默认图片。

## 显示社交信息

`社交信息` 会显示在巨幕站点副标题的下方，默认是关闭的。如需开启 `显示社交信息` 可以在外观设置中的 `社交信息` 输入框输入 `JSON` 格式的信息。

社交信息 `JSON` 如下：

```json
[
    {
        "name": "facebook",
        "url": "https://www.facebook.com"
    },
    {
        "name": "twitter",
        "url": "https://twitter.com"
    },
    {
        "name": "weibo",
        "url": "https://weibo.com"
    }
]
```

其中 `name` 就是社交网站的名称，`url` 就是社交网站中你的主页的 `url`，社交网站名称需要用 **英文小写**。

下面是支持的社交网站和英文小写名称：

| 网站名称  | 英文小写  |
| --------- | --------- |
| Facebook  | facebook  |
| Twitter   | twitter   |
| 微博      | weibo     |
| Instagram | instagram |
| Github    | github    |
| Telegram  | telegram  |
| Linkedin  | linkedin  |
| Steam     | steam     |

社交信息效果如下：

![MWordStar主题社交信息截图](https://www.misterma.com/img/MWordStar%E4%B8%BB%E9%A2%98%E7%A4%BE%E4%BA%A4%E4%BF%A1%E6%81%AF%E6%88%AA%E5%9B%BE.jpeg)

注意！只有在开启 `巨幕` 显示的情况下才能显示社交信息。

## 自定义 CSS

通过自定义 CSS 您可以很方便的设置页面样式，自定义 CSS 不会影响网站源代码。

## 自定义 HTML

自定义 HTML 分为 自定义 `head` 区域的 HTML 和 自定义 `body` 区域的 HTML。

### 自定义 head 区域的 HTML

自定义 `head` 区域的 HTML 会在 `</head>` 之前输出。您可以用来定义网站统计的 JS 或者 自定义 JS。

### 自定义 body 区域的 HTML

自定义 `body` 区域的 HTML 会在 `</footer>` 之后 `</body> 之前输出。`。您可以用来定义网站统计的 JS 或者 自定义 JS。

## ICP 备案号

如果您的博客需要显示 ICP 备案号 的话，可以在主题的外观设置中的 `ICP 备案号` 的输入框内输入 ICP 备案号。ICP 备案号会显示在网站的底部。

## 文章头图

如果需要显示文章头图的话，在编辑文章的时候在下方的 `文章头图` 字段中输入图片的 url 。图片尺寸比例建议使用 8 比 3 的图片。

## 文章版权声明

文章版权声明会显示在文章的底部，在文章的编辑页面可以选择 `显示` 或 `不显示`，默认为 `显示`。

下面是文章版权声明的截图：

![MWordStar主题文章版权信息截图](https://www.misterma.com/img/MWordStar%E4%B8%BB%E9%A2%98%E6%96%87%E7%AB%A0%E7%89%88%E6%9D%83%E4%BF%A1%E6%81%AF%E6%88%AA%E5%9B%BE.jpeg)

## 代码高亮

代码高亮的样式使用的是 VS2015 的暗色主题，和 Visual Studio Code 的默认主题差不多。目前支持 30 多种语言的代码高亮。

下面是支持代码高亮的语言：

- Apache
- AppleScript
- Bash
- C#
- C++
- CSS
- CoffeeScript
- Diff
- D
- Delphi
- Dockerfile
- Excel
- GO
- HTML/XML
- HTTP
- Ini/TOML
- JSON
- Java
- JavaScript
- Kotlin
- Less
- Makefile
- Markdown
- Nginx
- Objective-C
- PHP
- Python
- Perl
- Properties
- PowerShell
- Rust
- Ruby
- SQL
- Shell Session
- Swift
- SCSS
- TypeScript
- VB.NET
- YAML

如需更改代码高亮的样式可以上 [https://github.com/highlightjs/highlight.js/tree/master/src/styles](https://github.com/highlightjs/highlight.js/tree/master/src/styles) 下载 `css` 样式，下载完成后复制到主题的 `css` 文件夹，重命名为 `vs2015.css` 替换原来的文件。

## 其它

如果您在使用本主题时遇到 Bug 或有任何问题和建议都可以在 [博客评论区](https://www.misterma.com/archives/812/#comments) 留言，也可以在 Github 的 [issues](https://github.com/changbin1997/MWordStar/issues) 反馈。

一般情况下在博客留言可以很快得到回复。