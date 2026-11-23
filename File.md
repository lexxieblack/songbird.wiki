> Send text as a file attachment instead of a wall of chat.

- **Category:** 🛠️ Tools
- **Works in:** servers and DMs
- **Opens:** a modal
- **Limit:** 4,000 characters per file

## Usage

```text
/file
```

No options. A modal opens with two fields:

| Field | Required | Notes |
|---|---|---|
| **Text to send** | yes | 1–4,000 characters |
| **File extension** | no | Defaults to `txt` |

The file is uploaded as `file.<extension>`.

## Examples

- Paste a code snippet and set the extension to `py`.
- Paste Markdown and set the extension to `md`.
- Leave the extension empty for a plain `file.txt`.

## Tips

- Use `/file` when a message would be too long, or when the recipient needs a real file.
- Discord's own 2,000-character message limit does not apply to the modal; the file limit is 4,000 characters.
- The modal sends the file to the current channel; there is no history or preview step.

## Related

- [Ping](https://github.com/lexxieblack/songbird/wiki/Ping)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
