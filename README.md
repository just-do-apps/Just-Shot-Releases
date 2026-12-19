# <img src="icon.png" alt="" width="42" align="absmiddle"> Just Shot

常驻 Mac 菜单栏的截图工具。按 **⌃⌥S** 框选区域，按 **回车** 复制。截图和标注都在本机处理。

**[下载 Just Shot 最新版（DMG）](https://github.com/just-do-apps/Just-Shot-Releases/releases/latest/download/JustShot.dmg)** · [版本与校验值](https://github.com/just-do-apps/Just-Shot-Releases/releases/latest) · [全部版本](https://github.com/just-do-apps/Just-Shot-Releases/releases)

macOS 14 及以上 · Apple 芯片和 Intel Mac

### 安装

打开 `JustShot.dmg`，把 Just Shot 拖入「应用程序」，再从「应用程序」启动。升级前请先保存工作并退出旧版。

v1.0.2 使用自签名，未经 Apple Developer ID 签名和公证。macOS 可能会拦截首次启动。请确认下载来源并核对校验值。

### 快速上手

- **首次截图**　按 ⌃⌥S，按系统提示授予录屏权限。可以在菜单栏中更改快捷键。
- **标注**　框选后用 1、2、3、4 切换矩形、箭头、马赛克和文字工具。按 ⌘S 保存 PNG。
- **长截图**　框选需要滚动的区域，在标注前按 S。滚动后按 C 复制完整长图，或按回车进入标注。
- **贴图**　框选后按 A 将截图置顶。最多可以保留五张，退出应用前请保存需要的图片。

### 核对下载文件

在终端运行以下命令，将输出与[最新发布页](https://github.com/just-do-apps/Just-Shot-Releases/releases/latest)上的 SHA-256 校验值对照。如果不一致，请勿安装。

```sh
shasum -a 256 ~/Downloads/JustShot.dmg
```

[Just Do](https://github.com/just-do-apps) · 本仓库提供使用说明和安装包。应用源码未公开。请在 Releases 中下载 `.dmg` 文件，GitHub 自动生成的 ZIP 和 TAR.GZ 只包含本仓库的说明和图标。
