> Translate text between languages, with auto-detection when you do not say what the source is.

- **Category:** 🛠️ Tools
- **Works in:** servers and DMs
- **Also available as:** a message context-menu command
- **Engine:** Google Translate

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

If `text` is omitted, the command opens a modal instead of translating: it has fields for the text, source language, and target language. This is handy for longer text than fits comfortably in chat.

### Message command

Right-click a message → **Apps** → **Translate**. Songbird takes the message content, asks for the target language in a modal, and posts the translation.

## How it works

- Languages can be given as a name (`spanish`) or a two-letter code (`es`). Unknown names fall back to what you typed, and the target is looked up with `pycountry`.
- With `auto`, the source language is detected after translation and shown in the result heading.
- The result panel shows `Source > Target` and the translated text. It has a delete button and its components expire after 180 seconds.
- Unsupported target languages produce `Error: target language not supported`.

## Examples

- `/translate text:Good morning to_lang:ja`
- `/translate text:Bonjour from_lang:fr to_lang:de`
- `/translate text:Hello world` — translates to English
- `/translate` — opens the form

## Tips

- Auto-detection is reliable for normal sentences; set `from_lang` for short phrases or single words.
- The output is a panel, not a stored message — use Discord's copy button if you need the text later.
- The message command is quicker than pasting text when the source is already in chat.

## Related

- [Summary](https://github.com/lexxieblack/songbird/wiki/Summary)
- [Wolfram Alpha](https://github.com/lexxieblack/songbird/wiki/Wolfram-Alpha)
