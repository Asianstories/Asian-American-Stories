# ASIAN AMERICAN STORIES

一个关于亚裔在美国、尤其是纽约的生活、历史与记忆的中文网页项目。欢迎共同核对资料、改善内容和页面体验。

现有公开网站：https://asian-american-stories-nyc.ruralazure64.chatgpt.site/

这个仓库准备包对应当前网站页面文件，不包含原网站账号或发布凭据。把它上传到 GitHub **不会自动改变上面的现有网址**；需要以后由网站管理者另行配置 GitHub 与托管平台之间的部署，或继续使用原来的发布方式。

## 内容与运行

这是一个以静态 HTML、CSS 和 JavaScript 为主的网站，不需要安装依赖或构建。主要文件：

- `index.html`：网站首页、章节、人口地图和纪念区的主要结构与样式。文件较大，包含部分内嵌图片。
- `assets/memorial-stories.html`：纪念人物的独立故事页及关联人物故事。
- `assets/nyc-memory-map.html`：纽约纪念地图、地图标记与地点简介。部分点位是街区示意，必须保留说明。
- `assets/new-memorial.js`：旧版纪念名单数据和相关语言文字。当前可见的按年份排列的名单在 `index.html`，人物故事在 `assets/memorial-stories.html`；更新人物时要一起核对，避免不一致。
- `assets/language-preview.js`、`assets/memorial-en.js`、`assets/chapter1-en.js`、`assets/chapter2-en.js`：现有中英文切换相关文件。英文翻译尚未覆盖所有页面与互动；不要把当前版本描述为完整英文版。
- `assets/` 中的其他图片和脚本：网页所需的图片、地图和功能文件。

本地预览：解压后双击 `index.html` 可以查看大部分页面。为更接近正式网站、避免浏览器对本地文件的限制，推荐在项目文件夹打开终端，运行 `npx --yes serve .` 或其他静态文件服务器，然后打开终端给出的本地地址；这不是发布到互联网。也可以使用编辑器的静态网页预览功能。

`npx` 方式需要已安装 Node.js，并可能联网下载运行工具。直接双击文件不需要安装 Node.js。

## 共同编辑

1. 从 GitHub 下载仓库，或使用 Git 克隆。
2. 针对一项修改创建分支；编辑文件并在电脑、手机尺寸下检查。
3. 提交 Pull Request（合并请求），说明修改内容和资料来源，邀请其他人审阅。
4. 合并到主分支前核对事实、链接、图片授权，以及是否影响网站现有功能。

上传到 GitHub 只是分享源文件。GitHub 上的修改不会自动更新现有公开网站；除非网站所有者另外配置了自动部署，否则需另行发布。请勿将网站账户密码、访问令牌或其他密钥提交到仓库。

## 协作时需要知道

- 纪念名单与故事要区分遇袭、离世日期；案件的指控、认罪、判决和尚未确认的动机应分别表述。尊重人物及其亲友，不编造生平。
- 名单中既有纽约，也有美国其他地区的人；地图仅覆盖纽约市，并非完整纪念名单。新增或改动人物时，核对名单、人物页、地图和资料来源是否一致。
- 纪念区留言与互助表单在这个静态版本中是**当前浏览器的私人草稿**，不是公开留言板，访客之间无法互相看到，也不能用于求助。清除浏览器数据可能删除草稿。
- 部分影像来自新闻截图、馆藏、用户提供或第三方作品；保留原有署名和来源，并在公开再分发前逐项核实使用许可。图片归属与网站代码的许可不同。
- 页面中部分人物信息、案件进展和中文姓名仍需进一步核对；源链接可能失效，部分外部服务或视频可能因地区和网络无法访问。
- 这个包没有替项目选择开源许可证。公开仓库不自动授予他人自由复制、修改和再发布的权利；请项目所有者与协作者确认代码和内容各自的权利后，再选择适当许可证。第三方照片和文章不能因仓库开源而自动获得授权。

## 使用 GitHub 网页上传（初学者）

1. 注册并登录 GitHub。若你的账户仍被暂停，可请可信任的协作者暂时用他们的账号建仓库，但仓库将属于对方的账号；恢复账户后可以讨论转移或加入协作者。
2. 解压 `ASIAN-AMERICAN-STORIES-GitHub.zip`。进入解压后的项目文件夹，确认能看到 `index.html`、`assets` 和本说明文件。
3. 在 GitHub 点击右上角 `+` → `New repository`，仓库名可填 `asian-american-stories`。若希望大家可查看，选择 `Public`。为了避免首次上传时产生多余文件，可以暂不勾选创建 README、`.gitignore` 和许可证。
4. 创建后，在仓库页面点击 `Add file` → `Upload files`。**上传解压后项目文件夹里的内容**，而不是只上传 zip；要保留 `assets` 文件夹及其内部结构。填写提交说明，例如 `Initial website files`，再点击 `Commit changes`。如果浏览器一次选择文件夹有困难，可先上传根目录文件，再进入或创建 `assets` 并上传其内容；也可请协作者使用 Git 或 GitHub Desktop。
5. 上传完成后，在仓库首页检查能看到 `index.html`、`assets/` 和本 README，并打开其中的文件确认内容完整。把仓库地址发给协作者。
6. 如果仓库在你自己的账号下，进入 `Settings` → `Collaborators` → `Add people` 邀请协作者。也可以让其他人通过 fork 和 Pull Request 提出修改。

GitHub 官方文档：[上传已有文件](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)、[邀请协作者](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)。
