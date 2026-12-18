> Rewrite social media links into versions that embed properly, and strip tracking parameters. The same fixer can also run automatically on messages.

- **Category:** 🛠️ Tools
- **Works in:** servers and DMs (slash command); automatic fixing only in servers
- **Supported sites:** configured per domain in `config.toml` under `[links]`
- **Auto-fix:** only for domains with `chat = true`

## Usage

```text
/fix link:<url>
```

| Option | Type | Required | Description |
|---|---|---|---|
| `link` | string | yes | The link to fix and sanitise |

Songbird extracts every URL from the input, fixes each one, and posts the results as separate link messages.

## What "fixing" means

For each domain the fixer can apply up to four steps, in this order:

1. **Follow** — resolve redirects (TikTok).
2. **Swap** — replace the domain with a better-embedding frontend.
3. **Clean** — remove query parameters, keeping only the configured exceptions.
4. **Paginate** — for galleries, add page links when there are more media items than one page shows.

The default configuration ships with:

| Domain | Becomes | Notes |
|---|---|---|
| `x.com`, `twitter.com` | `vxtwitter.com` | Trackers stripped, galleries paginated |
| `bsky.app` | `fxbsky.app` | Trackers stripped |
| `instagram.com` | `oginstagram.com` | Trackers stripped |
| `reddit.com` | `vxreddit.com` | Trackers stripped |
| `tiktok.com` | `d.tiktokez.com` | Follows the redirect first, then cleans |
| `facebook.com` | `facebed.com` | Trackers stripped, keeps `fbid` |
| `threads.net`, `threads.com` | `fixthreads.seria.moe` | — |
| `youtube.com`, `youtu.be` | unchanged | Keeps `t`, `v`, and `list`; strips other parameters |
| any other domain | unchanged | The wildcard `*` rule strips all query parameters |

## Gallery pagination

For X/Twitter posts with more media than `per_page` (default 10), the bot also posts page links such as `.../p2`. Pagination stops at 10 pages so a huge gallery does not flood the channel. Links that already contain a page suffix are left alone.

## Automatic link fixing

In servers, Songbird watches messages for links to domains marked `chat = true` and fixes them without being asked:

- The original link embed is suppressed.
- The fixed links are reposted as replies to the original message.
- The first reposted link gets a **Restore** button (valid for 60 seconds, author only) that restores the original embed and deletes the fixed messages.

Automatic fixing requires the bot to have **Manage Messages** and a role above the message author. If it cannot suppress the original embed, it says so and continues:

```text
I couldn't remove the original message's link embed due to a missing permission.
Missing 'Manage Messages' permission or my role isn't above the message's author's role.
```

If a message Songbird already fixed is edited, she removes the embed again. Links added later by an edit are left alone; send them as a new message or use `/fix`.

## Examples

- `/fix link:https://x.com/Songbird/status/123`
- `/fix link:https://www.tiktok.com/@user/video/123`
- `/fix link:https://youtu.be/abc123?si=tracker&t=30`

## Tips

- Wrap a link in `<...>` to suppress its embed; automatic fixing ignores angle-bracketed links. `/fix` still processes a link you pass explicitly.
- If a site is not in `[links]`, the wildcard rule still strips its query parameters.
- Self-hosters can add domains, change the swap target, or disable auto-fix with `chat = false`.

## Related

- [Gif](https://github.com/lexxieblack/songbird/wiki/Gif)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
