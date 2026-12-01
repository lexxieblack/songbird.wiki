> Translate text between languages, or read the text inside an image and redraw it translated.

- **Category:** 🛠️ Tools
- **Works in:** servers and DMs
- **Also available as:** a message context-menu command, for text or images
- **Engine:** Google Cloud Translation for text; Tesseract and Google Cloud Translation for images
- **Image limits:** 8 MB per image, with a 30-second cooldown per user

## Usage

### Slash command

```text
/translate text:<text> to_lang:<language> from_lang:<language>
```

| Option | Type | Required | Default | Description |
|---|---|---|---|---|
| `text` | string | no | — | The text to translate |
| `to_lang` | string | no | `english` | Target language |
| `from_lang` | string | no | `auto` | Source language |

If `text` is omitted, the command opens a form with fields for the text, source language, and target language. This is handy for longer text than fits comfortably in chat.

The slash command translates text only. To translate an image, use the message command.

### Message command

Right-click a message → **Apps** → **Translate**.

- If the message has an image attachment, or is just an image link that Discord turns into an embed, Songbird translates the image.
- Otherwise it translates the message text.

The form asks for the target language. For images it also asks for the source language, with **Missing a language? Ask for it with /feedback.** under the field. Leave the target blank for English, and leave the source blank for auto-detection.

The image comes back as an attachment named `translated.png` (or `translated.jpg` when the result is large), captioned `Source > Target`. The translated text is not repeated in the message, so the picture stays readable.

## How it works

### Text

- Languages can be given as a name (`spanish`) or a two-letter code (`es`). Unknown names fall back to what you typed, and the target is looked up with `pycountry`.
- With `auto`, the source language is detected after translation and shown in the result heading.
- The result panel shows `Source > Target` and the translated text. It has a delete button and its components expire after 180 seconds.
- Unsupported target languages produce `Error: target language not supported`.

### Images

- Songbird reads the image with Tesseract, translates every detected block in one request, and draws the translation over the original text. Flat backgrounds are matched to the surrounding colour; busy backgrounds get a dark plate, so the text stays legible.
- Text is wrapped and shrunk to fit each block. Very small, decorative, or stylised text may be missed.
- Set the source language for short text, screenshots, and non-Latin scripts; auto-detection uses the configured packs that are installed on the host (`translation.ocr_languages`).
- If a language pack is missing, Songbird says so and names the installed packs, for example: `The OCR language pack for swedish (swe) is not installed. Installed packs: eng, deu, jpn. Ask for it with /feedback.`
- Images over 8 MB are rejected. Image translation is limited to one every 30 seconds per user.
- A link inside a normal text post is treated as text. Only a message that is just an image link, which Discord embeds, is translated as an image.
- Linked images are fetched through Discord's embed proxy, not from the original host.

## Examples

- `/translate text:Good morning to_lang:ja`
- `/translate text:Bonjour from_lang:fr to_lang:de`
- `/translate text:Hello world` — translates to English
- `/translate` — opens the form
- Right-click a Swedish screenshot → **Apps** → **Translate**, source `swedish`, target blank
- Right-click a message with a menu photo → **Apps** → **Translate**, target `japanese`
- Right-click a message that is only `https://example.com/menu.png` → translate the linked image

## Tips

- Auto-detection is reliable for normal sentences; set the source language for short phrases, single words, or non-Latin scripts.
- The text output is a panel, not a stored message — use Discord's copy button if you need the text later.
- Image translation produces a new attachment; the original message is untouched.
- If your language is missing from the image translator, ask for it with `/feedback`.

## Related

- [Feedback](https://github.com/lexxieblack/songbird/wiki/Feedback)
- [Summary](https://github.com/lexxieblack/songbird/wiki/Summary)
- [Wolfram Alpha](https://github.com/lexxieblack/songbird/wiki/Wolfram-Alpha)
