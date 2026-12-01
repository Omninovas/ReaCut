<p align="center">
  <img src="public/icons/reacut.png" width="80" height="80" alt="ReaCut 图标" />
</p>
<h1 align="center">ReaCut · 映刻</h1>
<p align="center"><strong>借助 REA 构建的开源 AI 视频剪辑器，可作为 CapCut 的替代选择。</strong><br />
在本机剪视频、导出成片，也能在 Mac 上一边和 Codex 对话，一边剪片。</p>
<p align="center">
  <strong>
    <a href="https://github.com/Xiangyu-CAS/ReaCut/releases/download/v0.9.0/ReaCut-0.9.0-arm64.dmg">下载 Mac 版（Apple 芯片）</a> ·
    <a href="https://github.com/Xiangyu-CAS/ReaCut/releases/download/v0.9.1/ReaCut-0.9.1-x64-Setup.exe">下载 Windows 版（x64）</a>
  </strong><br />
  <a href="#下载安装">安装步骤</a> ·
  <a href="#在-chatgpt-中使用-reacut">ChatGPT / Codex 插件</a> ·
  <a href="README.md">English</a>
</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/source_license-MIT-45d6c0" alt="源码许可：MIT" /></a>
  <img src="https://img.shields.io/badge/status-early_development-orange" alt="状态：早期开发" />
  <img src="https://img.shields.io/badge/verified-Windows_x64_%2B_macOS_arm64-333333" alt="已验证平台：Windows x64 和 macOS arm64" /><br />
  <a href="https://madewithrea.com/builds/reacut-open-source-video-editor-rebuilt-from-rea-assisted-jianying-cap"><img src="https://madewithrea.com/badges/featured.svg" alt="Featured on Made with REA" height="20" /></a>
  <a href="https://github.com/reacher-z/Awesome-REA"><img src="https://raw.githubusercontent.com/reacher-z/Awesome-REA/main/assets/featured-by-awesome-rea-inline.svg" alt="Featured by Awesome REA" width="184" height="20" /></a>
</p>

![ReaCut 桌面版的剪辑 Agent 与时间线上的可编辑英文字幕](docs/screenshots/agent-english-subtitles.png)

## ReaCut 能做什么

- **离线剪片、配乐、导出。** 把视频、图片和音乐拖到多轨时间线上，加转场，导出 MP4 或 MOV。手动剪辑和导出无需注册账号。
- **在时间线上改字幕。** 导入 SRT 后可以逐句修改文字和时间。搭载 Apple 芯片的 Mac 还能在本机把口播转成字幕。 [自动字幕设置](docs/LOCAL_SPEECH.md)
- **用一句话改视频。** 在 Mac 桌面编辑器里连接 Codex，就能请它裁剪片段或翻译字幕。可以先预览再应用，也能一次撤销。 [剪辑助手](docs/ASSISTANT.md)
- **用同一个模板做下一条。** 从宣传片、口播或图文模板开始，换成自己的素材和文案。

## 下载安装

- **Mac（Apple 芯片）· v0.9.0。** 打开下载的 DMG，把 ReaCut 拖进「应用程序」，然后打开 ReaCut。
- **Windows 10/11 x64 · v0.9.1。** 双击下载的 EXE，按提示完成安装。

当前提供预览版。Windows 安装包未签名，macOS 首次打开时可能会出现安全提示。 [全部版本和校验值](https://github.com/Xiangyu-CAS/ReaCut/releases)

## 在 ChatGPT 中使用 ReaCut

**ReaCut 插件**可以把播放器、素材库和时间线打开在 Codex 对话右侧。你可以自己剪，也可以选中片段后告诉 Codex「把这段开头两秒剪掉，先给我预览」。

![ChatGPT 桌面版左边是本地 Codex 对话，右边打开了 ReaCut 剪辑器](docs/screenshots/reacut-chatgpt-sidebar.png)

在搭载 Apple 芯片的 Mac 上，打开 **ChatGPT 桌面版的本地 Codex 对话**，复制并发送下面这段。

```text
请安装 ReaCut 并在右侧打开剪辑器。
安装指南见 https://github.com/Xiangyu-CAS/ReaCut/blob/main/docs/CODEX_PLUGIN.md
```

截图里的侧栏需要 **ReaCut 0.9.1 或更新版本**。如果下载的是 Mac v0.9.0 预览版，请按指南构建新版 Mac 应用。 [插件安装指南](docs/CODEX_PLUGIN.md)

## 更多

[官网和视频演示](https://reacut.app/zh-cn/) · [使用指南](docs/USER_GUIDE.md) · [功能清单](docs/FEATURE_MATRIX.md) · [开发与贡献](CONTRIBUTING.md)

ReaCut 自行编写的代码采用 [MIT 许可证](LICENSE)。 [第三方组件许可](THIRD_PARTY_NOTICES.md)
