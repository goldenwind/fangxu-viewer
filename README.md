# 方序看图（Fangxu Viewer）

简体中文 · [English](README_EN.md)

**方序看图是一款面向 Windows、macOS 和 Linux 的轻量本地图片查看器。** 打开一张照片，就能按自然文件名顺序翻看同目录的图片，用缩略图快速跳转，放大检查细节，或查看相机拍摄参数。看图和读取 EXIF 可离线完成，适合整理照片、检查设计素材和全屏放映。

**[下载最新版](https://github.com/goldenwind/fangxu-viewer/releases/latest)** · [查看历史版本](https://github.com/goldenwind/fangxu-viewer/releases) · [反馈问题](https://github.com/goldenwind/fangxu-viewer/issues)

![方序看图 macOS 主界面，中央显示风景照片，底部可用缩略图浏览同一文件夹](docs/screenshots/folder-browsing.webp)

*打开任意一张照片后，按方向键翻页，或按 `T` 展开缩略图并点击跳转。*

## 下载安装

在 [GitHub Releases](https://github.com/goldenwind/fangxu-viewer/releases/latest) 展开 **Assets**，选择设备对应的文件。

| 平台 | 下载哪个文件 |
| --- | --- |
| Windows x64 | `_x64-setup.exe` 安装版，或 `_windows_x64.exe` 独立可执行版 |
| macOS（Apple 芯片） | `_aarch64.dmg`，打开后将应用拖入「应用程序」 |
| macOS（Intel 芯片） | `_x64.dmg`，打开后将应用拖入「应用程序」 |
| Linux x64 | Debian / Ubuntu 选 `_amd64.deb`，也可使用 `_amd64.AppImage` |

## 功能与使用场景

- **连续浏览文件夹**。打开一张图片即可浏览同目录照片，`img1`、`img2`、`img10` 按数字顺序排列。可从设置开启子目录扫描，用底部缩略图直接跳到目标图片。
- **放大检查图片细节**。在适应窗口和 1:1 实际大小之间切换，按住 `Ctrl` / `⌘` 滚动鼠标可围绕光标缩放。支持拖拽平移、旋转和镜像翻转，透明素材可用棋盘格背景检查边缘。
- **查看图片属性和 EXIF**。边看照片边核对像素尺寸、文件大小和修改时间。文件含有拍摄信息时，还能查看相机、镜头、快门、光圈、ISO 和焦距。
- **全屏浏览和幻灯片放映**。按 `Enter` 进入全屏，或按 `F5` 自动轮播。放映间隔支持 1.5、3、5、8 秒，适合逐张审阅和展示照片。
- **按习惯调整界面和操作**。滚轮可设为翻页或缩放，双击可设为切换缩放状态或全屏。也可调整首尾循环、缩略图显示方式和画布背景。
- **在 macOS 上转换图片**。右键打开「转换图像」，用系统图像处理引擎将支持的源图另存为 JPEG、PNG 或 HEIF，可同时限制长边尺寸。

## 界面截图

### 照片属性和 EXIF

![方序看图的 EXIF 侧栏，在照片旁显示相机型号、光圈、快门、ISO 和焦距](docs/screenshots/photo-exif.webp)

*按 `I` 展开右侧属性栏，查看照片的文件信息和拍摄参数。*

### 图片格式转换（macOS）

![方序看图的 macOS 图片转换窗口，当前选择转换为 PNG、保留原尺寸和元数据](docs/screenshots/image-conversion-macos.webp)

*从右键菜单进入转换窗口，可保留原尺寸或将长边限制为 640、1280 或 1920 像素，新文件保存在源图所在的文件夹。*

## 支持的图片格式

常用格式包括 **JPEG / JPG、PNG、APNG、GIF、WebP、BMP、SVG、AVIF、HEIC / HEIF、TIFF 和 ICO**，也可浏览 TGA、HDR、OpenEXR、QOI、PNM 等格式。HEIC / HEIF 等格式的显示取决于系统 WebView 的解码支持。

## 快捷键

| 按键或操作 | 功能 |
| --- | --- |
| `Ctrl` / `⌘` + `O` | 打开本地图片 |
| `←` / `→`，`PageUp` / `PageDown`，`A` / `D` | 上一张 / 下一张 |
| `Home` / `End` | 跳到首张 / 末张 |
| `Space` | 下一张，或暂停 / 继续幻灯片 |
| 滚轮 | 翻页或缩放，可在设置中切换 |
| `Ctrl` / `⌘` + 滚轮 | 以光标为中心缩放 |
| 鼠标左键拖拽，双击图片 | 平移图片，或切换缩放状态 / 全屏 |
| 双击标题栏 | 最大化 / 还原窗口 |
| `↑` / `+` / `=`，`↓` / `-` | 放大 / 缩小 |
| `1` / `0` | 1:1 实际大小 / 适应窗口 |
| `L` / `R`，`H` / `V` | 向左 / 向右旋转，水平 / 垂直翻转 |
| `T` / `I` | 切换缩略图栏 / 图片属性栏 |
| `Enter` 或 `F11`，`F5` | 切换全屏，开启或退出幻灯片 |
| `Ctrl` / `⌘` + `,` | 打开设置 |
| `Ctrl` / `⌘` + `S`，`Ctrl` / `⌘` + `C` | 另存为 / 复制图片 |
| `Delete`（macOS 也支持 `⌘` + `Backspace`） | 将当前图片移入系统回收站 |
| `Esc` | 关闭弹窗、退出放映或全屏，或关闭当前窗口 |

## 开发与构建

方序看图使用 Tauri 2、Rust 和原生 JavaScript。请准备 Node.js 20.19+（20.x）或 22.12+、Rust stable 和当前系统的 [Tauri 2 构建依赖](https://v2.tauri.app/start/prerequisites/)。

```bash
npm ci
npm run tauri dev
npm run check
npm run tauri build
```

`npm run check` 会运行 JavaScript 测试、前端构建和 Rust 测试。

图片浏览、缩略图、EXIF 侧栏和放映界面在 [`src/viewer/`](src/viewer)，目录扫描、元数据读取和系统集成在 [`src-tauri/src/viewer.rs`](src-tauri/src/viewer.rs)。

截图拍摄于 macOS 版。示例照片来自 Wikimedia Commons，已进入公有领域或以 CC0 发布。[山谷远眺](https://commons.wikimedia.org/wiki/File:Tunnel_view,_Yosemite.jpg) · [优胜美地山谷](https://commons.wikimedia.org/wiki/File:Yosemite_Valley_%28Unsplash%29.jpg) · [默塞德河](https://commons.wikimedia.org/wiki/File:Yosemite_Valley,_United_States_%28Unsplash_8BFWBUkSqQo%29.jpg) · [山间瀑布](https://commons.wikimedia.org/wiki/File:Waterfall_on_Yosemite_cliff_%28Unsplash%29.jpg)
