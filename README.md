# <img src="icon.png" alt="" width="42" align="absmiddle"> Just Shot

常驻 Mac 菜单栏的截图和录屏工具。按 **⌃⌥S** 截图，按 **⌃⌥R** 录制一段操作，导出 GIF 动图或 MP4 视频。截图、录制和导出都在本机完成。

**[下载 Just Shot 最新版（DMG）](https://github.com/just-do-apps/Just-Shot-Releases/releases/latest/download/JustShot.dmg)** · [版本与校验值](https://github.com/just-do-apps/Just-Shot-Releases/releases/latest) · [全部版本](https://github.com/just-do-apps/Just-Shot-Releases/releases)

macOS 14 及以上 · Apple 芯片和 Intel Mac

### 安装

打开 `JustShot.dmg`，把 Just Shot 拖入「应用程序」，再从「应用程序」启动。升级前请先保存工作并退出旧版。

v1.1.0（Build 19）使用固定自签名，未经 Apple Developer ID 签名或公证。macOS 可能会拦截首次启动。请确认下载来源并核对校验值。

默认界面为英文。点击菜单栏的取景框图标，在 **Settings → Language** 选择「简体中文」。首次截图或录制时，请按系统提示授予录屏权限。

### 录制操作演示

1. 按 **⌃⌥R**，拖动框选、单击选择窗口，或按 ⌘A 选中整屏。点「开始录制」，听到 3 秒倒计时后的高音即可开始操作。可在「设置」中关闭提示音。
2. 录制范围固定在屏幕上，框内的可见画面和鼠标会被录入，麦克风和系统声音不会录入。你可以按 ⌃⌥S 演示截图和标注，也可以直接复制全屏。要跳过某段操作，先点「暂停」，再点「继续」。
3. 点「结束」或再按一次 **⌃⌥R**，在置顶窗口中循环预览。短演示可选 GIF，较长的操作可选 MP4。调整分辨率、画质和帧率后可查看文件大小或估算值。在「设置 → 录制导出设置」中可为两种格式分别设置默认值。

| 勾选的去向 | 保存时会发生什么 |
| --- | --- |
| 文件夹（默认） | 选择一次保存位置和文件名，剪贴板保持不变。 |
| 剪贴板 | 直接复制，跳过保存对话框。到访达按 ⌘V 可粘贴 GIF 或 MP4 文件，支持动图的应用还能直接粘贴 GIF 动画。 |
| 剪贴板和文件夹 | 只选一次保存位置，保存文件的同时复制到剪贴板。 |

在选择路径或导出过程中复制了其他内容，Just Shot 会保留新的剪贴板内容。只选剪贴板时，导出文件会暂存在本机缓存中。需要长期保留时请勾选文件夹。

[查看录制预览和操作示例](https://hanzhenfang.github.io/?lang=zh#shot)

### 截图与标注

- **区域和窗口**　按 ⌃⌥S，拖动框选或单击预选窗口，按回车复制。窗口截图保留识别到的圆角，PNG 的角为透明，JPEG 的角为白色。
- **全屏**　在菜单栏选择「复制当前屏幕」，或在「设置」中指定全屏截图快捷键。还可为区域截图添加备用键，例如 F6。
- **标注**　框选后用 1、2、3、4 切换矩形、箭头、马赛克和文字工具。按 ⌘S 保存。默认使用 JPEG，目标大小为 2.5 MB，可在「设置」中切换到无损 PNG。
- **长截图**　框选需要滚动的区域，在标注前按 S。滚动后按 C 复制完整长图，或按回车进入标注。
- **贴图**　框选后按 A 将截图置顶。点击图钉可取消或恢复置顶。最多可以保留五张，退出应用前请保存需要的图片。

### 核对下载文件

在终端运行以下命令，将输出与[最新发布页](https://github.com/just-do-apps/Just-Shot-Releases/releases/latest)上的 SHA-256 校验值对照。如果不一致，请勿安装。

```sh
shasum -a 256 ~/Downloads/JustShot.dmg
```

[Just Do](https://github.com/just-do-apps) · 本仓库提供使用说明和安装包。应用源码未公开。请在 Releases 中下载 `.dmg` 文件，GitHub 自动生成的 ZIP 和 TAR.GZ 只包含本仓库的说明和图标。
