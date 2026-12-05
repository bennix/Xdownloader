# Xdownloader

macOS 上的 aria2 桌面客户端。多连接分块可视化、YouTube / X / HLS 清晰度与音画合成，内置页面嗅探。正式 DMG 已内置 `aria2c`、`yt-dlp`、`ffmpeg` / `ffprobe`，并经 Apple 公证。

官网：<https://bennix.github.io/Xdownloader/>  
发布：<https://github.com/bennix/Xdownloader/releases>

## 开发

```bash
npm install
npm run prepare:bins
npm run dev
```

## 打包公证 DMG

需要本机已安装 `Developer ID Application: ZHIPING XU`。公证密码用环境变量，不要写进仓库：

```bash
export APPLE_ID='your-apple-id'
export APPLE_APP_SPECIFIC_PASSWORD='xxxx-xxxx-xxxx-xxxx'
export APPLE_TEAM_ID='5N66S29EK2'
npm run dist
```

产物在 `release/Xdownloader-1.0.7-arm64.dmg`。最新公证包也保留在该目录。

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
