> Ask one question and get one answer. Nothing is saved and no past messages are sent, which makes it the fastest way to use the AI.

- **Category:** 🤖 LLM
- **Works in:** servers and DMs
- **History:** none — the question and answer are not stored
- **Model:** Google Gemini with Google Search grounding and a fallback model

## Usage

```text
/quickchat question:<your question>
```

| Option | Type | Required | Description |
|---|---|---|---|
| `question` | string | yes | The question to ask |

## How it works

- The question is sent to the model with a separate, deliberately concise system prompt (`llm.quickchat_prompt_path`) that asks for short, factual, metric-unit answers.
- No conversation history is loaded and nothing is written to the database.
- Google Search grounding is available, so current facts and small research tasks work too. Links in the question can also be read as URL context.
- When the model returns sources, the reply carries link buttons to them.
- Long answers are split into several messages by the normal reply pipeline. Large code blocks may arrive as a file.
- Search, URL context, and source buttons are primary-model only. If the primary model is rate-limited, the fallback still answers but without them.

## Examples

- `/quickchat question:What is the capital of Norway?`
- `/quickchat question:Convert 12 stone to kilograms.`
- `/quickchat question:Who won the 2024 Nobel Prize in Physics?`

## Tips

- For follow-up questions, use `/chat` — quick chat will not remember the previous answer.
- If you want the answer kept in history, use `/chat` instead.
- The prompt requests answers under 2,000 characters, but longer answers are still delivered by splitting.

## Related

- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
- [Summary](https://github.com/lexxieblack/songbird/wiki/Summary)
