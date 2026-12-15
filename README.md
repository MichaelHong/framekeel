**English** · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [Português](README.pt.md)

# FrameKeel Studio

**An infinite canvas for films, commercials and 3D animation.** FrameKeel Studio brings the script, visual references, shot list and edit into one local project. Follow a scene from the first sketch to the final cut, or go straight to the one shot that needs another take.

[Download FrameKeel Studio (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Release notes](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

![Last Signal · Script and character reference on the left, shot list in the middle, three imported framing studies on the right.](screenshots/canvas.png)

*Last Signal · Script and character reference on the left, shot list in the middle, three imported framing studies on the right.*

## The infinite canvas: see the story and the work behind it

Drag a script, image or video node into place. Connect it to show what a shot draws on. Zoom out to see a sequence, then follow a line back to the drawing that defined the character. When the board gets crowded, arrange nodes by production stage or snap them into a grid.

Keep a separate canvas for each scene, or duplicate a canvas to try a different opening. Reuse character, location and prop references from the project library. The timeline sets playback order, so moving a card never recuts your film.

### Film & TV | Give each shot a reason to exist

In Last Signal, a voice breaks through the static: “Pip, come home.” Start wide to show how far Pip is from home. Push in as the voice reaches him. Cut to a single blue light on the receiver. That last insert gives the audience an answer without another line of dialogue.

- Break a script into editable story beats or go straight to a shot list. Set framing, camera movement, light, dialogue, sound and duration for each shot.
- Describe the opening image separately from the movement that follows. Choose an AI video take, use existing footage, or move the camera through layered stills for a 2.5D sequence.
- Play and switch takes in Shot production. Pick a version and swap just that shot on the timeline. Keep the earlier take for comparison.

### Advertising | One product, from key visual to spot

Start with a still in Image ad. Give each reference a job: a layout for composition, the product photo for shape and finish, and a scene for lighting. Switch to Video ad in the same project to reuse the archived assets.

![Sunbeam · A full view of the camera, a close-up of the lens and a final shutter detail.](screenshots/ad.png)

*Sunbeam · A full view of the camera, a close-up of the lens and a final shutter detail.*

“Keep the orange body. Soften the reflection in the lens.” Compare two versions of shot 02 against the product photo. Replace the insert without touching the opening or the click that ends the spot. When the geometry must match, bring the product model into Virtual Studio.

### 3D animation | Plan the move, then light the shot

Use Blender previs to check blocking, occlusion and camera paths before the final look is ready. Keep a clay frame as a composition guide, separate from the finished artwork that defines color and material.

![Virtual Studio · Actual Cycles preview of the camera at frame 1, with a 50 mm lens and camera keys at frames 1 and 96.](screenshots/studio.png)

*Virtual Studio · Actual Cycles preview of the camera at frame 1, with a 50 mm lens and camera keys at frames 1 and 96.*

Import a prepared .blend file. Keyframe a camera orbit, turn a product or sweep a light across glass. Check framing in Workbench, lighting in Eevee and reflections in Cycles. Test six frames at final settings to estimate render time, then render locally and return the clip to its shot. Blender is installed separately; build and rig your models there.

### Post-production | Change one shot, deliver the right cut

Trim on the timeline, line up dialogue and subtitles, mix music and export an MP4 locally with FFmpeg. Jump from a quality check to the timecode and source shot. After a revision, export the client package separately from the editable project archive.

Compare image, video, voice, music and language model options by capability and reference price. Use your own samples for A/B checks. The illustrations here are original Blender renders imported for demonstration, not bundled projects or a benchmark of a generation service.

[FrameKeel Studio comparing video model capabilities, reference prices and local ratings](screenshots/compare.png)

## Download and run on macOS

Free community download · Tested on Apple silicon with macOS and Chrome · UI and guides in seven languages. English is the default. Switch languages under the logo or in Canvas settings. Your browser remembers the choice. No account or API key is required to start. Cloud generation is billed separately.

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

- Start a film project, add a script and an image, then connect the nodes. Try the workflow layout and zoom to fit. Save and reopen the project from All projects.
- Open `Model settings` → `Compare models`. Select `Images`, choose two models and load two different local samples. Rate them without sending a generation request.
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

FrameKeel Studio · Community v63 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
