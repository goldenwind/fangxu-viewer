# Fangxu Viewer · Local Image Viewer for Windows, macOS and Linux

[简体中文](README.md) · English

**Fangxu Viewer is a lightweight desktop image viewer for local photos and graphics.** Open a single image to browse its folder in natural filename order, jump between photos with a thumbnail filmstrip, or inspect details at actual size. Image viewing and EXIF inspection work offline.

**[Download the latest release](https://github.com/goldenwind/fangxu-viewer/releases/latest)** · [All releases](https://github.com/goldenwind/fangxu-viewer/releases) · [Report an issue](https://github.com/goldenwind/fangxu-viewer/issues)

![Fangxu Viewer on macOS browsing a Yosemite photo with the folder thumbnail filmstrip open](docs/screenshots/folder-browsing.webp)

## Download and install

Open **Assets** on the [latest GitHub release](https://github.com/goldenwind/fangxu-viewer/releases/latest) and choose a file for your computer.

| Platform | Release asset |
| --- | --- |
| Windows x64 | `_x64-setup.exe` installer or `_windows_x64.exe` standalone executable |
| macOS with Apple silicon | `_aarch64.dmg` |
| macOS with Intel processor | `_x64.dmg` |
| Linux x64 | `_amd64.deb` for Debian or Ubuntu, or `_amd64.AppImage` |

## What you can do

- **Browse a folder of images.** Open any image and flip through its neighbors with the arrow keys. Natural sorting keeps `img1`, `img2`, and `img10` in order. Press `T` to show the thumbnail filmstrip, or enable recursive browsing in Settings.
- **Inspect an image at full size.** Switch between fit to window and actual size, zoom around the pointer, drag to pan, rotate the view, or check transparency against a checkerboard.
- **Read photo properties and EXIF.** Press `I` to inspect dimensions, file size, and modification time. For photos with EXIF, the sidebar can also display the camera, lens, shutter speed, aperture, ISO, and focal length.
- **Present photos in full screen.** Press `Enter` to switch to full screen or `F5` to start a slideshow. Choose a 1.5, 3, 5, or 8 second interval.
- **Convert images on macOS.** Open the conversion dialog from the context menu to save a copy as JPEG, PNG, or HEIF. Keep the original size or limit the longest edge to 640, 1280, or 1920 pixels.

Common formats include **JPG / JPEG, PNG, APNG, GIF, WebP, BMP, SVG, AVIF, HEIC / HEIF, TIFF, and ICO**. Some formats, including HEIC / HEIF, depend on the system WebView decoder.

## Screenshots

### Photo properties and EXIF

![Fangxu Viewer EXIF sidebar showing camera model, aperture, shutter speed, ISO, and focal length next to a photo](docs/screenshots/photo-exif.webp)

### Image conversion on macOS

![Fangxu Viewer conversion dialog on macOS set to PNG with original dimensions and metadata preserved](docs/screenshots/image-conversion-macos.webp)

The screenshots show the macOS app in Chinese. Photo credits, the full shortcut list, and build commands are in the [Chinese README](README.md).
