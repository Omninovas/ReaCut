<p align="center">
  <img src="public/icons/reacut.png" width="80" height="80" alt="ReaCut icon" />
</p>
<h1 align="center">ReaCut</h1>
<p align="center"><strong>Open-source AI video editor, a CapCut alternative, built with REA</strong><br />
Cut videos on your computer, or edit alongside a Codex chat on your Mac.</p>
<p align="center">
  <strong>
    <a href="https://github.com/Xiangyu-CAS/ReaCut/releases/download/v0.9.0/ReaCut-0.9.0-arm64.dmg">Download for Mac (Apple silicon)</a> ·
    <a href="https://github.com/Xiangyu-CAS/ReaCut/releases/download/v0.9.1/ReaCut-0.9.1-x64-Setup.exe">Download for Windows (x64)</a>
  </strong><br />
  <a href="#download-and-install">Installation</a> ·
  <a href="#use-reacut-in-chatgpt">ChatGPT / Codex plugin</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/source_license-MIT-45d6c0" alt="Source license: MIT" /></a>
  <img src="https://img.shields.io/badge/status-early_development-orange" alt="Status: early development" />
  <img src="https://img.shields.io/badge/verified-Windows_x64_%2B_macOS_arm64-333333" alt="Verified platforms: Windows x64 and macOS arm64" /><br />
  <a href="https://madewithrea.com/builds/reacut-open-source-video-editor-rebuilt-from-rea-assisted-jianying-cap"><img src="https://madewithrea.com/badges/featured.svg" alt="Featured on Made with REA" height="20" /></a>
  <a href="https://github.com/reacher-z/Awesome-REA"><img src="https://raw.githubusercontent.com/reacher-z/Awesome-REA/main/assets/featured-by-awesome-rea-inline.svg" alt="Featured by Awesome REA" width="184" height="20" /></a>
</p>

![ReaCut's editing Agent alongside a timeline with editable English subtitles](docs/screenshots/agent-english-subtitles.png)

## What you can do

- **Cut, mix, and export offline.** Arrange video, photos, and music on a multitrack timeline, add transitions, and export to MP4 or MOV. Manual editing and export work without an account.
- **Edit subtitles on the timeline.** Import an SRT file and fine-tune the words and timing. On an Apple silicon Mac, you can also turn speech into subtitles locally. [Automatic subtitle setup](docs/LOCAL_SPEECH.md)
- **Describe an edit in plain language.** Connect Codex in the Mac editor to trim a clip or translate subtitles. Preview changes before applying them and undo them in one step. [Editing assistant](docs/ASSISTANT.md)
- **Make another video from the same template.** Start with a promo, a talking-head video, or a photo slideshow, then swap in your own footage and text.

## Download and install

- **Mac with Apple silicon · v0.9.0.** Open the downloaded DMG, drag ReaCut into Applications, then open the app.
- **Windows 10/11 x64 · v0.9.1.** Run the downloaded EXE and follow the installer.

These are preview builds. The Windows installer is unsigned, and macOS may show a security prompt on first launch. [All releases and checksums](https://github.com/Xiangyu-CAS/ReaCut/releases)

## Use ReaCut in ChatGPT

The **ReaCut plugin** puts the player, media library, and timeline to the right of your Codex chat. Trim a clip yourself or select one and ask Codex “Cut the first two seconds of this clip and let me preview it.”

![A local Codex chat on the left and the ReaCut editor open on the right in the ChatGPT desktop app](docs/screenshots/reacut-chatgpt-sidebar.png)

On an Apple silicon Mac, send these lines in a **local Codex chat in the ChatGPT desktop app**.

```text
Install ReaCut and open the editor in the right sidebar.
Follow the setup guide at https://github.com/Xiangyu-CAS/ReaCut/blob/main/docs/CODEX_PLUGIN.md
```

The sidebar shown above requires **ReaCut 0.9.1 or newer**. If you downloaded the Mac v0.9.0 preview, follow the plugin guide to build the newer Mac app. [Plugin installation guide](docs/CODEX_PLUGIN.md)

## More

[Website and video demo](https://reacut.app/) · [User guide](docs/USER_GUIDE.md) · [Feature list](docs/FEATURE_MATRIX.md) · [Development and contributions](CONTRIBUTING.md)

ReaCut's own code uses the [MIT License](LICENSE). [Third-party notices](THIRD_PARTY_NOTICES.md)
