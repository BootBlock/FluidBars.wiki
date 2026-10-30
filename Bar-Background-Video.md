# Bar Background Video

FluidBars can play a video file behind a bar's contents as a moving background. The feature is part of the bar's [Appearance](Appearance-Themes-and-Backgrounds) settings and is **disabled by default**.

The video runtime is **lazy-loaded**: the underlying native libVLC libraries are not loaded into the process until at least one bar enables a background video, and they are released again when no bar is using one. Bars that do not use video pay no runtime cost for this feature.

## Where to Find It

In the [Bar Manager](Bar-Manager), open a bar and navigate to **Appearance → Background**. Below the existing image-blend slider you will see a new **Background Video** sub-section.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| Background video | Toggle | `Off` | Master switch. When **Off**, the bar does not load the video runtime. When **On**, the controls below become visible. |
| Background Video Path | File path | *(empty)* | Absolute path to a local video file. Use the **Browse** button to choose one with the standard Windows file picker. |
| Video Opacity | Decimal `0.0`–`1.0` | `0.50` | How strongly the video is composited over the bar surface. Lower values let the bar's solid colour, acrylic, and tint show through. |
| Video Brightness | Decimal `0.0`–`2.0` | `1.00` | Brightness applied by libVLC's video-adjust filter. `1.00` is neutral, `0.00` is fully dark, `2.00` is maximum brightness. |
| Video Contrast | Decimal `0.0`–`2.0` | `1.00` | Contrast applied by libVLC's video-adjust filter. `1.00` is neutral. |
| Loop video continuously | Boolean | `On` | Restart the video automatically when it reaches the end so the bar surface never goes blank. |

## Supported File Types

The background-video path accepts any of the following local file extensions:

`.mp4`, `.m4v`, `.mov`, `.mkv`, `.webm`, `.avi`, `.wmv`, `.mpg`, `.mpeg`, `.ts`

Files with other extensions are rejected by the settings UI before they reach the video runtime.

## Audio Behaviour

Background videos **always play silently**. The bar is designed to be a passive ambient surface, so audio output is unconditionally muted. There is no setting to override this.

## Flyouts

Background video is rendered exclusively on the bar surface. It is **never** propagated to panel hover flyouts, popouts, or any other secondary surface. Flyouts retain their normal acrylic/tint appearance.

## Performance and Resource Usage

* The native video runtime (libVLC) is loaded only when the first bar enables a background video, and is released when the last bar disables it. Disabling background video on every bar fully releases the native libraries.
* Hardware-accelerated decoding is enabled by default, so a typical 1080p file uses very little CPU.
* The video pauses while nobody can see the bar: when the bar is hidden, when auto-hide has slid it off the screen, or when it steps aside for a full-screen app. It plays again when the bar shows. A clip that was still starting when the bar hid begins again from the start.
* Use a small, well-compressed video file. A short looping clip in `.mp4` (H.264 or H.265) is the recommended format.
* The video is rendered behind the bar's content but in front of the solid background colour and acrylic. Reduce **Video Opacity** if you want acrylic and tint to remain visible through the video.

## Security Notes

The background-video setting is intentionally restrictive:

* **Local files only.** The path must be an absolute, fully-qualified Windows file path. Network paths (`\\server\share\…`) and URLs (`http://`, `https://`, `file://…`) are rejected.
* **Extension allow-list.** Only the file types listed above are accepted, regardless of the file's actual contents.
* **No audio.** All bars play their background video muted.
* **No URL or streaming sources.** Online video sources, including YouTube and other streaming services, are not currently supported.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Toggle is on but the bar shows no video. | The chosen file does not exist, has an unsupported extension, or libVLC failed to load. | Re-pick the file with **Browse**. Verify the file plays in another media player. Restart FluidBars. |
| Video plays but looks washed out. | Brightness or contrast is set too high. | Reset **Video Brightness** and **Video Contrast** to `1.00`. |
| Video is too dominant over the bar's contents. | Opacity is too high. | Reduce **Video Opacity** towards `0.30`–`0.50`. |
| Toggling the feature off does not free memory immediately. | Garbage-collection is deferred. | Memory is released once .NET runs the next collection. The native runtime is unloaded once no bar still has video enabled. |
