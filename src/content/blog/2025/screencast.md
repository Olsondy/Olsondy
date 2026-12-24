---
title: '[译] macOS 屏幕录制转 GIF 动画指南'
description: 译自 GitHub Gist：在 macOS 上仅用 QuickTime Player、ffmpeg 和 gifsicle 免费完成屏幕录制并生成轻量 GIF 动画。
pubDate: '2025-01-02T10:00:31.050Z'
lastModDate: '2025-12-26T10:17:01.081Z'
category: tech
tags:
  - translate
  - tutorial
  - tools
  - macos
---

> 原文出处：[dergachev/screencast.md（GitHub Gist）](https://gist.github.com/dergachev/4627207)

写技术文档、提 Pull Request 或做产品演示时，一段小巧流畅的 GIF 往往比几张静态截图更直观。在 macOS 上其实不必专门安装付费录屏软件，仅靠系统自带的 **QuickTime Player**，再配合 `ffmpeg` 和 `gifsicle` 两个免费的命令行工具，就能把十几 MB 的录屏视频压缩成几十 KB 的 GIF 动画。

下面是原指南提供的转换效果示例：

![屏幕录制 GIF 示例](https://user-images.githubusercontent.com/135904/160882711-d80baad8-f033-4ad0-b6ff-d4d6122e1b24.gif)

## 安装依赖工具

视频转 GIF 与体积优化需要依赖两个命令行工具：

- **ffmpeg**：负责解码屏幕录制视频并按指定帧率、尺寸输出 GIF 流
- **gifsicle**：负责调整帧间延迟并做无损级别的 GIF 体积优化

如果本地使用 Homebrew 与 Homebrew Cask 管理软件包，可以在终端中安装：

```bash
brew install ffmpeg
# gifsicle 的依赖项，仅在 OS X Mountain Lion 及较早版本环境中需要
brew install --cask xquartz
# 运行 XQuartz 安装程序（路径中的版本号需按实际安装版本调整）
open /usr/local/Cellar/x-quartz/2.7.4/XQuartz.pkg
brew install gifsicle
```

## 录制与转换步骤

整个流程分为录制原始视频、命令行转换压缩以及导出分享三步。

### 录制原始视频

先使用系统自带的 **QuickTime Player** 录制一段源视频（原示例为 13 秒，文件大小约 `19MB`）：

1. 打开 **QuickTime Player**。
2. 在顶部菜单选择 **文件 -> 新建屏幕录制**。
3. 拖动选框划定录制区域，完成录制后停止。
4. 前往 **文件 -> 导出 -> 为影片...**，以**最高质量**保存并命名为 `in.mov`。

### 将 MOV 转换为轻量 GIF

打开终端（Terminal），切换到存放 `in.mov` 的目录，用管道将 `ffmpeg` 与 `gifsicle` 串联起来直接输出 `out.gif`（原示例压缩后仅 `48KB`）：

```bash
ffmpeg -i in.mov -s 600x400 -pix_fmt rgb24 -r 10 -f gif - \
  | gifsicle --optimize=3 --delay=3 > out.gif
```

几个核心参数的含义如下：

- `-r 10`：让 `ffmpeg` 将帧率从默认的 `25 fps` 降到 `10 fps`，显著减小体积
- `-s 600x400`：设置输出 GIF 的目标尺寸（单位：像素）
- `--delay=3`：让 `gifsicle` 将每帧之间的间隔设为 `3`（每单位代表 `10` 毫秒，即 `30` 毫秒）
- `--optimize=3`：开启 `gifsicle` 最高级别（3 级）优化，耗时略长但压缩率最好

### 导出与分享

原作者在日常工作流中搭配 [Dropbox](http://dropbox.com) 和 [Copy Public URL](https://github.com/dergachev/copy-public-url) 分享生成的 GIF，命令如下（将文件复制到 Dropbox 公共目录并按时间戳命名）：

```bash
cp out.gif ~/Dropbox/Public/screenshots/Screencast-`date +"%Y.%m.%d-%H.%M"`.gif
```

## 延伸工具与参考资料

原作者后来将这套流程封装成了 Ruby 脚本工具 [**screengif**](https://github.com/dergachev/screengif)，在输出画质和功能上都做了进一步增强。

此外，原作者也留下了一些后续自动化设想，例如扩展 [copy-public-url](https://github.com/dergachev/copy-public-url) 的文件夹操作（Folder Action），在复制公开链接前自动触发转换，将对应操作绑定到 `~/Dropbox/Public/Screenshots/gif`，并探索更简化的依赖安装方式。

原文列出的主要参考资料：

- [Use GIFs in Your Pull Requests for Good, Not Evil](http://schneems.com/post/41104255619/use-gifs-in-your-pull-request-for-good-not-evil)（主要灵感来源）
- [Reddit 讨论：Use GIFs in your pull requests for good, not evil](http://www.reddit.com/r/programming/comments/16zu7d/use_gifs_in_your_pull_requests_for_good_not_evil/)
- [Super User：How can I get ffmpeg to convert a .mov to a .gif](http://superuser.com/questions/436056/how-can-i-get-ffmpeg-to-convert-a-mov-to-a-gif#_=#)
- [Creating Animate GIF with Free Software](http://gnuski.blogspot.ca/2012/06/creating-animate-gif-with-free-software.html)

## 小结

虽然原 Gist 写于较早的 OS X 时期，但 **QuickTime Player 录屏 + `ffmpeg` 降帧缩放 + `gifsicle` 极限压缩** 这条命令行组合至今依然简洁好用。把命令存成别名或脚本后，平时给文档和 PR 配动图会省心不少。
