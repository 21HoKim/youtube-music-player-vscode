<p align="center"><img src="media/icon.png" width="96" alt=""></p>

# YouTube Music Player for VS Code

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **简体中文**

在 VS Code 中用 YouTube Music 和 YouTube 听音乐，或用 YouTube 看视频。（非官方扩展）

![侧边栏中的播放器、列表、播放队列和 YouTube](docs/images/screenshots-en.png)

## 功能

- **搜索并播放**：找到想听的歌曲和想看的视频并播放。
- **类似 YouTube Music 的界面**：在侧边栏中使用熟悉的播放器和播放队列，支持随机播放和循环播放。
- **在 VS Code 标签页中看 YouTube**：在编辑器标签页中播放 YouTube 视频。
- **你的媒体库**：登录一次，即可查看你的播放列表、喜欢的内容和订阅。
- **状态栏控制**：通过状态栏或快捷键播放、暂停、切换到下一首。

## 开始使用

1. 点击活动栏中的图标打开侧边栏。
2. 点击 `打开 YouTube Music` 或 `打开 YouTube`。
3. （可选）点击右上角的人像图标登录 Google 账号。

扩展的界面提供简体中文、English、한국어、日本語（VS Code 为简体中文时自动显示中文）。

**需要**：Chrome、Edge、Whale、Brave、Vivaldi 中的任意一个。如果默认浏览器是其中之一就使用它，否则查找 Chrome 或 Edge（Windows 自带 Edge）。浏览器在屏幕外播放 YouTube，不会弹出额外的窗口，也不会改动你日常使用的浏览器配置文件。

## 设置

| 设置 | 默认值 | 说明 |
| --- | --- | --- |
| `vscodeYoutube.player.display` | `vscode` | `vscode`：在 VS Code 内播放 · `window`：单独的小窗口 |
| `vscodeYoutube.browser.path` | 自动 | 用作播放器的浏览器可执行文件 |
| `vscodeYoutube.statusBar.enabled` | `true` | 状态栏播放器 |
| `vscodeYoutube.language` | 自动 | 界面语言（`zh-cn`、`en`、`ko`、`ja`）。留空则跟随 VS Code 的语言 |
| `vscodeYoutube.video.fitToWindow` | `true` | 在视频页面中只显示视频并铺满 |
| `vscodeYoutube.window.closeWithVSCode` | `true` | 关闭 VS Code 时同时关闭播放器浏览器 |

## 命令

在命令面板中搜索 `YouTube Music Player:`：打开、播放/暂停、下一首、上一首、随机播放、循环播放、静音、音量调高/调低/设置、账号、界面语言、画中画、复制诊断信息。也可以绑定快捷键。

## 隐私

- 所有操作都在你的电脑上进行。不使用外部服务器或 API，也不发送任何数据。
- 登录信息只保存在本扩展专用的浏览器配置文件中。退出登录只会清除这些 Cookie。
- 没有屏蔽广告、下载或绕过播放限制等功能。与在浏览器中观看 YouTube 相同。

## 遇到问题？

在命令面板中运行 `YouTube Music Player: 复制诊断信息（用于报告问题）`，状态和最近的日志会复制到剪贴板（用户名和邮箱会被隐藏）。请连同发生的情况一起提交到 [GitHub Issue](https://github.com/21HoKim/youtube-music-player-vscode/issues)。

> YouTube 和 YouTube Music 是 Google LLC 的商标。本扩展是独立的个人项目，与 Google 或 YouTube 无关。
