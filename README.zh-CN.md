[English](README.md) · **简体中文** · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [Português](README.pt.md)

# FrameKeel Studio

**从剧本到成片，每一镜都能单独打磨。** FrameKeel Studio 是面向独立导演、动画团队和广告创作者的本地视频工作台。客户想换一个镜头？把不同版本并排看，只替换时间线上选中的那一段，保留其余剪辑。

[下载 FrameKeel Studio（ZIP）](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [版本说明](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

社区版免费下载。已在 Apple 芯片 Mac、macOS 和 Chrome 上验证。界面和入门指南提供七种语言，社区版默认英文。可在首页标志下方或「画板设置」切换，浏览器会记住选择。启动无需登录或密钥，云端生成按服务商另行计费。

![FrameKeel Studio 对比视频模型的能力、参考价格与本机评分](screenshots/compare.png)

## 能用来做什么

- 把剧本拆成可编辑的动作大纲和分镜。首帧、运镜与衔接说明分开，角色、场景和道具参考图可以跨镜头复用。
- 按镜头选制作方式：给分层插画做视差运镜、剪辑已有视频，或确认后调用生成模型。也可以另装 Blender 预演机位和拍摄产品。
- 比较图像、视频、语音、音乐和大语言模型。先看能力与参考价，再用自己的两份样片做 A/B 评分。
- 剪短片段、对齐对白和字幕、混合音乐并本机导出。质检发现问题后按时间点返工，客户交付与内部工程分开归档。

## 在 Mac 上下载安装

[Node.js 24 LTS](https://nodejs.org/en/download) · [FFmpeg](https://ffmpeg.org/download.html)

安装 Node.js 24 LTS。下载上方 `FrameKeel-Studio.zip`，不要下载 GitHub 自动生成的 `Source code`。双击解压。打开「终端」，输入 `cd` 加一个空格，把含有 `start.mjs` 的文件夹拖进去，按回车。逐行执行下方命令，无需 `npm install`。

```sh
node --version
node start.mjs
```

[http://127.0.0.1:5489/](http://127.0.0.1:5489/) · 在 Chrome 打开左侧地址，保持终端运行。首页 `快速入门` 可离线查看七语指南。下次进入同一目录执行 `node start.mjs` 即可。

本机媒体检查和导出需要另外安装 FFmpeg 与 ffprobe，并加入 PATH。启动前可在同一终端验证这两条命令。Blender 和 Edge TTS 按需另装。

```sh
ffmpeg -version
ffprobe -version
```

## 不花额度，先试一次

- 在首页打开「模型设置 → 模型对比」，点「图像」，为两个型号各选一张不同的本地样片，试着打分。不会提交生成请求。
- 点「新建影视项目」制作短片，或选「广告视频」制作产品片。保存后从「全部项目」重新进入。
- 有已确认视频后，进入「制作进度 → 时间线」，点加号加入片段并裁剪。在「合成与导出 → 本机合成视频」核对并确认。

## 工程和账号配置

可选：首次启动后，用纯文本编辑器打开 `$HOME/.ai-video-board-community/providers.env`，只填写要用的服务，例如 `DEEPSEEK_API_KEY`。执行以下命令限制文件权限后重启。密钥不要填进提示词或模型 ID。

```sh
chmod 600 ~/.ai-video-board-community/providers.env
```

工程保存在本机。在线功能会把对应素材传给所选服务，确认前请核对供应商和费用。Suno 需本人到官网创作，下载后导入配乐。安装包不含账号、密钥或生成额度。

先保存，等待任务结束，在终端按 `Ctrl+C` 停止。升级前请私下备份整个 `$HOME/.ai-video-board-community/`。里面有工程和密钥，不可分享。不要把 5489、5490 端口暴露到公网，也不要公开私人日志。

## 常见问题

- 找不到 node：安装 Node.js 24 后重开终端。找不到 `start.mjs`：检查是否进入解压后的应用目录。
- 页面打不开：先查看终端提示，停止旧实例，确认 5489 和 5490 未被占用。不要直接打开 index.html。

FrameKeel Studio · Community v62 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
