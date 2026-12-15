**English** · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [Português](README.pt.md)

# FrameKeel Studio

**From script to screen, one shot at a time.** FrameKeel Studio is a local-first video workspace for independent filmmakers, animation teams and product studios. If the client changes one shot, compare its takes, swap just that clip and keep the rest of the cut.

[Download FrameKeel Studio (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Release notes](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

Free community download · Tested on Apple silicon with macOS and Chrome · UI and guides in seven languages. English is the default. Switch languages under the logo or in Canvas settings. Your browser remembers the choice. No account or API key is required to start. Cloud generation is billed separately.

![FrameKeel Studio comparing video model capabilities, reference prices and local ratings](screenshots/compare.png)

## What you can make

- Turn a script into editable story beats and shots. Keep camera moves, first-frame prompts and continuity notes separate. Reuse character, location and prop references.
- Choose how each shot is made: move across layered artwork, edit existing footage or request a generated clip. Optional Blender tools let you plan cameras and light a product.
- Compare image, video, speech, music and language models using reference prices and your own A/B samples. Choose the version that works for the shot.
- Trim clips, align dialogue and subtitles, mix music and export locally. Review issues by timestamp, then separate client deliveries from project archives.

## Download and run on macOS

[Node.js 24 LTS](https://nodejs.org/en/download) · [FFmpeg](https://ffmpeg.org/download.html)

Install Node.js 24 LTS. Download `FrameKeel-Studio.zip` above, not GitHub’s `Source code` archive. Double-click to extract. In Terminal, type `cd` followed by a space, drag in the folder containing `start.mjs`, then press Return. Run the two commands below. No `npm install` is needed.

```sh
node --version
node start.mjs
```

[http://127.0.0.1:5489/](http://127.0.0.1:5489/) · Open this address in Chrome and leave Terminal running. The home page’s `Quick start` opens these guides locally. For a later session, run `node start.mjs` again in the same folder.

For local media inspection and export, install FFmpeg with ffprobe and make both available on PATH. Check them in the same Terminal before starting the app. Blender and Edge TTS are separate, optional tools.

```sh
ffmpeg -version
ffprobe -version
```

## Try it without spending credits

- Open `Model settings` → `Compare models`. Select `Images`, choose two models and load two different local samples. Rate them without sending a generation request.
- Choose `New film project` for a film or `Video ad` for a product spot. Reopen saved projects from `All projects`.
- Once a video is approved, open `Production` → `Timeline`, add it with + and trim. Choose `Render and export` → `Render video locally` to review and confirm the local render.

## Your files and providers

Optional: after the first launch, edit `$HOME/.ai-video-board-community/providers.env` as plain text. Fill only the entries for your own services, for example `DEEPSEEK_API_KEY`. Run the following command to restrict file access, then restart. Do not paste keys into prompts or model IDs.

```sh
chmod 600 ~/.ai-video-board-community/providers.env
```

Local storage is not the same as offline generation. Online features send the relevant material to the selected service. Check the provider and price before confirming. Suno opens separately; create there and import the downloaded track. No credentials or credits are included.

Save, wait for jobs to finish and press `Ctrl+C` in Terminal. Before upgrading, back up the whole `$HOME/.ai-video-board-community/` folder privately. It contains your workspace and secrets. Never share it, expose ports 5489/5490 or publish private logs.

## Troubleshooting

- If `node --version` fails, install Node.js 24 and reopen Terminal. If `start.mjs` cannot be found, check the extracted folder.
- If the page will not open, read the Terminal message. Stop any previous instance and check that ports 5489 and 5490 are free. Use the local address above instead of opening index.html.

FrameKeel Studio · Community v62 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
