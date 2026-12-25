# 云石去水印

**[下载 Windows 64 位版 v1.0.3（ZIP）](https://github.com/suhuanlin76-wq/yunshi-video-downloader/releases/download/v1.0.3/Yunshi-Video-Downloader-Windows-v1.0.3.zip)**　·　[所有版本](https://github.com/suhuanlin76-wq/yunshi-video-downloader/releases)

粘贴抖音、小红书、快手或哔哩哔哩的分享链接或文案，保存有权下载的视频。支持批量添加、预览和移除任务。移除记录会保留已保存的视频。

## 第一次使用

1. 下载上方 ZIP，完整解压到一个新文件夹。
2. 保留 `_internal` 文件夹，双击 `云石去水印.exe`。
3. 粘贴分享文案并开始下载。视频默认保存在 `下载\拾帧`。如果目录无法写入，程序会自动改存到 `%LOCALAPPDATA%\云石去水印\已下载`。点击任务旁的文件夹图标即可定位。

适用于 Windows 10 / 11 x64。已内置 FFmpeg 和 ffprobe，无需安装 Python 或配置 PATH。若电脑缺少 WebView2，请安装 [微软 WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。

## 升级到 v1.0.3

退出旧版，将 ZIP 完整解压到新文件夹，保留 `_internal` 文件夹，再从新文件夹启动。窗口标题会显示 v1.0.3，原有视频和下载记录会保留。

本版补齐了 HTTPS 证书配置文件，修复了旧版解析分享链接时出现“系统错误 2”或误报“无法保存文件”的问题。从本页下载的 ZIP 已用抖音、快手、小红书和哔哩哔哩各一条公开视频验证过下载、预览、另存为和重启恢复。

## 说明

本仓库提供软件下载与使用说明。GitHub 自动生成的 Source code 压缩包只含仓库文档。平台权限和作品状态可能影响下载结果。

第三方组件 FFmpeg 以 GPL v3 分发。[对应源码](https://github.com/FFmpeg/FFmpeg/archive/f8dfad36134d31b03ddeeae99437f158578bb4bd.tar.gz) · [构建脚本和依赖](https://github.com/FFmpeg-Builds/FFmpeg-Builds/tree/a205323295fe2ab7b3b7c459c73cd5b025fdce48)
