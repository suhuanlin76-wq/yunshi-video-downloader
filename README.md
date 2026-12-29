# 云石去水印

| Windows 10 / 11 x64 | 支持平台 |
| --- | --- |
| [下载国内版 v1.0.6（安装包）](https://github.com/suhuanlin76-wq/yunshi-video-downloader/releases/download/v1.0.6/Yunshi-Video-Downloader-Setup-x64-v1.0.6.exe) | 抖音、快手、小红书、B 站 |
| [下载海外版 v1.0.3（安装包）](https://github.com/suhuanlin76-wq/yunshi-video-downloader/releases/download/v1.0.6/Yunshi-Global-Setup-x64-v1.0.3.exe) | TikTok、YouTube、X、Instagram、Facebook |

[安卓版与项目介绍](https://suhuan.one/yunshi/) · [历史版本](https://github.com/suhuanlin76-wq/yunshi-video-downloader/releases)

粘贴分享文案或链接，一次最多添加 8 条作品。视频按原标题保存，支持预览和批量移除任务。移除记录会保留已保存的视频。

## 安装与升级

1. 等下载完成后退出旧版，运行对应的 `Setup` 安装包。两个版本可同时安装，分别管理下载记录。
2. 从开始菜单或安装时新建的桌面快捷方式启动。旧版 ZIP 的快捷方式仍指向旧程序。安装完成后可删除安装包。
3. 粘贴分享文案，点击「开始下载」。国内版默认保存到 `下载\拾帧`，海外版保存到 `下载\云石海外版`。点击任务旁的文件夹图标可定位文件。海外版默认使用系统网络设置。

适用于 Windows 10 / 11 x64。内置 Python、FFmpeg 和 ffprobe，无需修改 PATH。若电脑缺少 WebView2，可安装 [微软 WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。

## 修复与错误记录

- 缺少运行组件时，退出应用，重新运行同版本安装包并选择「修复」。升级直接运行新版安装包。卸载可在 Windows 设置的「应用」中完成。修复、升级和卸载均保留已保存的视频和下载记录。
- 应用内下载失败后，在任务列表下方展开「错误记录」，可复制或清空最近 10 条记录。记录仅保存在本机，不含链接、作品标题或文件路径。
- 安装包尚未数字签名。遇到系统安全提示时，请核对来源和 [发布页的 SHA-256 校验值](https://github.com/suhuanlin76-wq/yunshi-video-downloader/releases/tag/v1.0.6)。如有异常请停止安装。

## 说明

本仓库提供软件下载与使用说明。GitHub 自动生成的 Source code 压缩包只含仓库文档。请仅保存自有或获授权的作品。平台权限和作品状态可能影响下载结果。

第三方组件 FFmpeg 以 GPL v3 分发。[对应源码](https://github.com/FFmpeg/FFmpeg/archive/f8dfad36134d31b03ddeeae99437f158578bb4bd.tar.gz) · [构建脚本和依赖](https://github.com/FFmpeg-Builds/FFmpeg-Builds/tree/a205323295fe2ab7b3b7c459c73cd5b025fdce48)
