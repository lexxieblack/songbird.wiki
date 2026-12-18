> Turn a short video or a still image into a GIF, from a link or a file you upload.

- **Category:** 🛠️ Tools
- **Works in:** servers and DMs
- **Supported sites:** X/Twitter, Bluesky, TikTok, Instagram, YouTube, and Reddit
- **Limits:** up to 30 seconds per GIF, 10 MB output, 100 MB source
- **Cooldown:** 30 seconds per user

## Usage

```text
/gif link:<url>
/gif video:<attachment>
/gif link:<url> start:<seconds> duration:<seconds>
```

| Option | Type | Required | Description |
|---|---|---|---|
| `link` | string | one of | Video link from a supported site |
| `video` | attachment | one of | Or upload a video or image |
| `start` | integer | no | Seconds into the video to start (default `0`) |
| `duration` | integer | no | GIF length in seconds (default `15`, maximum `30`) |

Provide either `link` or `video`, not both. If you provide neither, or both, Songbird replies:

```text
Give me either a link or an uploaded file, not both.
```

## How it works

1. **Fetch** — for a link, Songbird uses yt-dlp to download only the requested window; for an upload, it reads the attachment. Supported domains come from `gif.sources` in the config.
2. **Convert** — ffmpeg turns the clip into a GIF on Songbird's host, with a palette pass so colours stay clean.
3. **Fit** — if the result is too large to upload, it is re-encoded at a smaller size and frame rate (480 px → 360 px → 240 px) until it fits.
4. **Post** — the finished GIF is attached inside an embed so it plays inline.

GIFs have no audio. The clip is converted on Songbird's host and deleted afterwards; nothing is stored.

### Still images

Upload an image and Songbird returns it as a single-frame GIF, which Discord's GIF picker can save as a favourite. `start` and `duration` are ignored for images, and images are not subject to the 30-second limit. The 100 MB source limit still applies.

## Examples

- `/gif link:https://x.com/Songbird/status/123`
- `/gif link:https://www.tiktok.com/@user/video/123`
- `/gif link:https://www.youtube.com/watch?v=abc123 start:42 duration:5`
- `/gif video:<attached clip>` with a short video attached
- `/gif video:<attached image>` to turn a still into a GIF

## Errors

| Situation | Reply |
|---|---|
| Both inputs, or neither | "Give me either a link or an uploaded file, not both." |
| Duration too long | "A GIF can be at most 30 seconds." |
| Wrong file type | "That attachment isn't a video or an image." |
| Source file too large | "That video is larger than the limit." or "That image is larger than the limit." |
| Conversion failed | "GIF conversion failed." |

## Tips

- `start` is keyframe-aligned, so the GIF can begin a second or two before the timestamp you asked for.
- Long videos work best with an explicit `start`; only the requested window is downloaded.
- If a clip still will not fit, shorten `duration`. Busy footage compresses worse than a static scene.
- Instagram posts and age-restricted videos may fail because the platform requires a login. A `gif.cookies_file` can unlock some of them on a self-hosted instance.
- `/fix` handles link embeds; `/gif` downloads and converts the video itself.

## Related

- [Fix](https://github.com/lexxieblack/songbird/wiki/Fix)
- [File](https://github.com/lexxieblack/songbird/wiki/File)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
