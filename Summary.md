> Turn a wall of text or a linked page into a short summary.

- **Category:** 🤖 LLM
- **Works in:** servers and DMs
- **History:** none — the text and summary are not stored
- **Output:** chunked at Discord's 2,000-character limit
- **Input:** pasted text, a URL, or both

## Usage

```text
/summary text:<the text to summarise>
```

| Option | Type | Required | Description |
|---|---|---|---|
| `text` | string | no* | The text or URL to summarise |

\* The option is marked optional in Discord, but the command needs text to do anything. Running it without text produces no reply.

## How it works

- The text is sent to the model with the dedicated summary prompt (`llm.summary_prompt_path`), which asks for a concise, neutral summary with no added opinion.
- It is a single model call: nothing is read from or written to a conversation.
- If the input contains URLs, Songbird asks the model to read those pages as URL context. It does not use Google Search for summaries, so a link works by being read directly rather than searched for.
- If a URL cannot be read, the command replies "I could not read that link." When only some links fail, the summary still arrives with a note such as `-# Could not read: https://example.com`.
- Long summaries are split into several messages by the normal reply pipeline. Large code blocks may arrive as a file.

## Examples

- `/summary text:Paste a long article or meeting transcript here...`
- `/summary text:https://example.com/article`
- `/summary text:Three engineers walk into a server room. The first says...`

## Tips

- Summarise a specific section rather than a whole article if you want a tighter result.
- For questions about the text, use `/quickchat` or `/chat` instead.
- A paywalled or bot-blocked page may fail to load; paste the text instead.
- There is no history, so copy the summary into a note if you need it later.

## Related

- [Quick Chat](https://github.com/lexxieblack/songbird/wiki/Quick-Chat)
- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
