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

## Notice for users in the European Union (EU)

The maintainer offers this community release free of charge for education, research and personal experimentation. This describes the maintainer’s non-commercial distribution. Your rights to use, modify and redistribute the software are governed by the applicable licenses.

Back up important files before running experimental workflows. Use copies of your data and review any permissions you grant. Where a feature runs commands, automates a browser or modifies a system, test it in an isolated environment first. Verify AI-generated output before acting on it. If you enable an external service, review which files, prompts or other data it receives.

The software and any pre-built binaries are provided “as is” to the extent permitted by applicable law. Your mandatory rights under EU law remain unaffected.
