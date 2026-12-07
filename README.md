# 雪落中戏 · A SUYEE WORK

中央戏剧学院校门的可交互 Three.js 微缩场景。当前版本不显示树木，保留四季天气、三座长廊、日昏夜灯光、全幅画面与静态艺术字。

## GitHub Pages 部署

1. 在 GitHub 新建公开仓库，例如 `snowfall-at-cad`。
2. 解压“雪落中戏-GitHub-Pages部署包.zip”。通过仓库的 **Add file → Upload files** 上传解压后的全部内容；`index.html` 与 `assets` 文件夹必须直接放在仓库根目录，不要再套一层文件夹，也不要只上传 ZIP。
3. 打开仓库 **Settings → Pages**，在 **Build and deployment** 中选 **Deploy from a branch**，选择 `main` 分支与 `/(root)`，点击 **Save**。
4. 部署完成后，使用 Pages 页面显示的 **Visit site** 链接访问。项目网址形式为 `https://你的账号.github.io/snowfall-at-cad/`。

无需 GitHub CLI 登录或 npm 构建。仍需登录 GitHub 网页，账户启用的两步验证无法由部署文件跳过。

官方说明：[创建 GitHub Pages 网站](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)、[上传文件](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)。

## 文件结构

`index.html` 为页面；`assets/app-*.js` 为带版本指纹的场景脚本；`assets/` 中的图片为本地材质。各文件低于 GitHub 网页单文件上传限制，避免上传过大的离线 HTML。

本部署版需要通过网站访问。若要本地预览，在该目录运行 `python -m http.server 8000`，再打开 `http://127.0.0.1:8000/`。直接双击离线使用，请用另行提供的“雪落中戏.html”单文件版。

代码和材质均由当前微缩场景导出，不含作者电脑路径、登录凭证、聊天记录或私人参考照片。Three.js 的 MIT 声明见 `three-LICENSE.txt`。材质来自场景自带的 CC0 素材，署名为 A SUYEE WORK；页面花体字体使用设备可用字体，未打包商业系统字体。
