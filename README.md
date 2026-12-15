<p align="center"><img src="public/logo.svg" width="76" height="76" alt="赴光 · 红白光圈"></p>
<h1 align="center">赴光 · 摄影手记</h1>
<p align="center">献给 @fùfu</p>

把光圈从 ƒ/1.4 收到 ƒ/16，看一看镜头里的叶片怎样合拢。再把相机拆开，沿着光走过的路，从第一片玻璃一直看到感光面。

**在线阅读：[fu-guang.pages.dev](https://fu-guang.pages.dev/)**　·　**离线分享版：** [Releases 中的 `fuguang.html`](https://github.com/vagureconnor/fuguang/releases)（单个文件，图片、模型、字体和声音均已内嵌，下载后用浏览器打开）

![赴光的开篇，远山前是一枚可以转动光圈的镜头](docs/cover.webp)

## 七章手记

| 章节 | 可以动手试什么 |
| --- | --- |
| 开篇 | 滚动、拖动镜头或按方向键，改变光圈。 |
| 光路 | 观察倒像、对焦、光圈和锐度之间的关系。 |
| 结构 | 转动十台相机，拆开机身，从清单中点选 398 个部件。 |
| 曝光 | 在同一个场景里调整拍摄参数，比较运动和明暗。 |
| 构图 | 看 18 组图例，比较取景和画面里的位置关系。 |
| 后期 | 用 10 组照片练习仿色，比较局部色样，导出 JPEG。 |
| 读本 | 按问题检索 66 篇摄影科普读本，跟着照片和 24 幅互动图解练习。 |

## 拆开一台相机

![结构页，拆开 Nikon F5 并选中竖拍快门按钮](docs/structure.webp)

拖动相机可旋转，滚轮或双指可缩放。按住 Shift 拖动可平移，按 `0` 复位。桌面右侧的清单可滚动，手机上可在转台下方展开。试着点选 Nikon F5 的两枚快门按钮，看看横拍和竖拍时食指分别落在哪里。

398 项部件中有 93 枚按键可单独点选。拆解时，按键随面板或安装座一起移动。拆合前相机会先回正，途中再按一次就能反向。禄来和哈苏先开罩、展柄，初代 Sony α7 先伸出支架再上翻屏幕，Canon EOS 5D Mark IV 的固定屏则向后分离。

## 跟着照片练习仿色

《暮云入湖》排在第一张。调色只作用于整张照片。81 项调节包括光线、颜色、去雾、锐化与降噪、曲线、八色混合、色彩分级、暗角与颗粒和校准。混合器可切换色相、饱和度和明度，每栏有八条色带。色彩分级的四条色相滑杆和校准的七条滑杆也有颜色提示。

点「查看成片」会暂存个人调整，套用可编辑的全局预设。在成片上试调有单独的撤销记录。点「返回调整」、换图或离开后期都会结束试调，恢复个人画面、参数和撤销及重做记录。刷新或关闭页面会清空记录，请先导出 JPEG。分享时请保留[摄影师署名、出处和改动说明](CREDITS.md#后期练习)。

- 按住眼睛图标或 Y 查看原片，松开恢复调整。分屏可比较自己的调整和模拟成片。
- 滚轮、双指捏合或 + / − 缩放，拖动平移。双击切换实际像素与适合画面，按 0 复位视图。缩放不改变导出范围。
- ⌘ / Ctrl + Z 撤销，⌘ / Ctrl + Shift + Z 重做。连续拖动记作一步。
- 每条曲线最多 16 个点。选中后可拖动、填写输入和输出值，或用方向键调节，按住 Shift 每次移动 10 级。双击或按 Delete 删除中间点。

工作台使用从 RAW 预先解码的 8 位 sRGB 底图，在浏览器内生成模拟成片。作者成片用于离线拟合，发布包不含其像素。照片已经过配准、裁切和缩放，细线、暗部与局部颜色仍可能有差异。浏览器无法运行 WebAssembly 时可继续用滑块和曲线，预览仅使用可见参数。

## 声音与动效

默认静音。点右上角的扬声器，从三味线的第一声拨弦听起。切换章节时，配乐《光隙》会接着播放。页面跟随系统的「减少动态效果」设置。

## 本地预览

这是可直接发布的静态网站，无需安装前端依赖或构建。请在包含本 README 的目录中运行以下命令，再用浏览器打开 [本地预览](http://127.0.0.1:8080/)。

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

网站需要通过 HTTP 或 HTTPS 读取分开的模型与图片。双击 `public/index.html` 可能受到本地文件访问限制。需要离线转发时，请使用 [Releases](https://github.com/vagureconnor/fuguang/releases) 中的单文件分享版 `fuguang.html`（GitHub 附件名不支持中文，下载后可改回 `赴光.html`）；它超过 GitHub 仓库的单文件上限，因此作为 Release 附件保存，不在仓库目录中。

## 发布到 Cloudflare

现行网站是 Cloudflare Pages 项目 `fu-guang`（`fuguang.pages.dev` 已被他人占用），地址 [https://fu-guang.pages.dev/](https://fu-guang.pages.dev/)。全部资源同源、无第三方 CDN；带内容指纹的资源在 `_headers` 中设为一周 immutable 缓存，入口页不缓存、每次重新验证，封面三图以高优先级预加载。更新时在仓库根目录运行 `npx wrangler pages deploy public --project-name fu-guang --branch main` 即可。

### 仓库与部署方式

本目录的**内容**就是 GitHub 仓库 [vagureconnor/fuguang](https://github.com/vagureconnor/fuguang) 的根目录，`README.md`、`wrangler.jsonc` 和 `public/` 并列。仓库只放网站这一份；离线单文件版在 Releases 附件里，本机制作工程不进仓库。

Pages 项目 `fu-guang` 是直接上传（Direct Upload）项目，不随 GitHub 提交自动部署。更新网站时，先把新版 `public/` 提交到仓库，再在仓库根目录运行上面的 `wrangler pages deploy` 命令。部署后打开首页，切到「结构」并选择第二台相机，再打开一篇读本，三处都能显示，说明入口、模型与图片目录可用。

也可以在 Pages 的 Direct Upload 中手动拖入 **`public/` 文件夹**，让 `index.html` 位于网站根路径。

### 使用 Workers 静态资源

本仓库也提供了 [wrangler.jsonc](wrangler.jsonc)。如需走 Workers 部署，请先检查配置中的项目名 `fu-guang`，按需更名，再从仓库根目录运行 `npx wrangler deploy`。选择一种部署方式即可。

[Pages 静态网站指南](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/) · [Pages 直接上传](https://developers.cloudflare.com/pages/get-started/direct-upload/) · [Workers 静态资源](https://developers.cloudflare.com/workers/static-assets/)

## 加载和兼容性

**高清首页就绪后即可进入。** 开场外圈只跟踪远山、镜筒、镀膜三张高清图和开篇字体的解码进度。红白光圈转过一圈，六片叶片收拢再张开，随后标志缩回左上角。等标志停稳，首页渐显。启用「减少动态效果」后，首页准备好就直接显示。封面加载中断时，可点「重试加载」。

**打开网站就会自动下载所有章节。** 首台相机和展示代码排在最前，接着下载后期练习的原片。即使一直停在首页，浏览器也会继续读取其他机型、图版、声音和备用帧。使用移动网络时请留意流量。浏览器可以缓存未变动的资源。

提前切页会优先处理所选内容，复用正在进行的请求。新章节尚未就绪时可继续浏览当前页，左上角光圈会转动，也可以改选其他章节。切换相机时，机型、模型、说明与清单会一起更新。加载失败后可重试。音乐文件会提前下载，点扬声器才会播放。

手机与桌面使用相同的高清模型和原图，按屏幕像素比绘制。低配设备减少驻留的三维场景。若 WebGL 2 不可用或绘制失败，「结构」会改用同一批模型预渲染的 864 帧 WebP。每台相机有 36 个转台角度及 36 或 72 帧动作，仍可转动、拆合、点选和查阅部件。

每次更新请同步发布 `public/` 全部内容，包括 `_headers`、`assets/` 和 `notices.txt`。资源名称带有内容指纹，请勿单独改名。`docs/` 只用于展示本页预览。

## 署名

感谢提供照片、图解资料、乐器采样、字体和开源工具的创作者。详见 [素材说明](CREDITS.md)、[365 条图像来源](sources.json) 和 [随站许可文本](public/notices.txt)。各项素材保留各自的使用条件。
