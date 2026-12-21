> Find web pages for a topic with titles, snippets, and follow-up links. No AI model sits in the path.

- **Category:** 🛠️ Tools
- **Works in:** servers and DMs
- **Engine:** Brave Search API
- **Limit:** 5 results by default (`search.results_count`), with a 10-second per-user cooldown (`search.cooldown_seconds`)

## Usage

```text
/search query:<your query> [site:<domain>]
```

| Option | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | What to search for |
| `site` | string | no | Only return results from this domain |

## How it works

- The top result is shown in full: title, snippet, and a clickable link on its own line.
- The remaining results become link buttons under the reply, each labelled with the page title.
- Results come from Brave Search exactly as ranked, with no AI model rewriting or summarising them.
- `site` accepts a bare domain (`wowhead.com`) or a full URL, strips `www.`, and keeps results from that host or its subdomains.
- Titles are capped at 100 characters and snippets at 200, with markup that would break the reply defused.
- An empty query is rejected, and a site filter with no matches says `No results on <domain>.`
- If Brave is unavailable or the request fails, Songbird replies `Search is unavailable right now.` or `Search failed.`

## Configuration

- `search.results_count` — number of results returned (default **5**).
- `search.cooldown_seconds` — per-user cooldown (default **10**).
- `search.country` — optional Brave country code, for example `GB`.
- `SEARCH__API_KEY` — Brave Search API key, supplied through the environment.

## Examples

- `/search query:wowhead jaina proudmoore`
- `/search query:python 3.13 release notes`
- `/search query:jaina proudmoore site:wowhead.com`

## Tips

- Use `site:` instead of typing the domain into the query when you want only one site.
- `/search` is stateless and does not save the query to your conversation.
- For an AI answer grounded with web results, use `/quickchat` or `/chat` instead.

## Related

- [Quick Chat](https://github.com/lexxieblack/songbird/wiki/Quick-Chat)
- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
