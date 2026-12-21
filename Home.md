![Songbird command index](https://raw.githubusercontent.com/lexxieblack/songbird/main/assets/songbird_command_index.png)

**Songbird** is a Discord bot built around **Song So Mi — Songbird** from *Cyberpunk 2077*. She chats with memory, fixes social media links, translates text and images, converts currencies, turns short videos and images into GIFs, answers Wolfram Alpha queries, runs games and a daily word puzzle, and runs a honeypot channel for stray bots. Her personality is dry, sarcastic, and a little unfiltered; the system prompt is configurable by whoever hosts her.

This wiki is the detailed reference for every command Songbird offers, including the owner-only management commands. It covers more than the in-Discord `/help` menu: what each command actually does, every option, examples, and the caveats worth knowing.

## Start chatting

- **`/chat message:<text>`** — the main conversation command. Songbird remembers the conversation per user.
- **DM the bot** — DMs join the same private conversation as `/chat`.
- **@mention the bot in a server** — uses a separate conversation per server, shared by everyone in it.
- **Play a game** — open `/games hub`, or try today's word in `/transmission`.

Quick, stateless questions work too: `/quickchat question:<text>` answers without touching any history.

## Command reference

### 🤖 LLM

- [Chat](https://github.com/lexxieblack/songbird/wiki/Chat)
- [Quick Chat](https://github.com/lexxieblack/songbird/wiki/Quick-Chat)
- [Summary](https://github.com/lexxieblack/songbird/wiki/Summary)

### 🛠️ Tools

- [Translate](https://github.com/lexxieblack/songbird/wiki/Translate)
- [Wolfram Alpha](https://github.com/lexxieblack/songbird/wiki/Wolfram-Alpha)
- [Convert](https://github.com/lexxieblack/songbird/wiki/Convert)
- [Search](https://github.com/lexxieblack/songbird/wiki/Search)
- [Fix](https://github.com/lexxieblack/songbird/wiki/Fix)
- [Gif](https://github.com/lexxieblack/songbird/wiki/Gif)
- [File](https://github.com/lexxieblack/songbird/wiki/File)
- [Ping](https://github.com/lexxieblack/songbird/wiki/Ping)

### ℹ️ Bot

- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
- [Changelog](https://github.com/lexxieblack/songbird/wiki/Changelog)
- [About](https://github.com/lexxieblack/songbird/wiki/About)
- [Support](https://github.com/lexxieblack/songbird/wiki/Support)
- [Feedback](https://github.com/lexxieblack/songbird/wiki/Feedback)

### 👤 Personal

- [User Settings](https://github.com/lexxieblack/songbird/wiki/User-Settings)

### ⚙️ Settings

- [Server Settings](https://github.com/lexxieblack/songbird/wiki/Server-Settings)

### 🛡️ Moderation

- [Blackwall](https://github.com/lexxieblack/songbird/wiki/Blackwall)

### 🎮 Games

- [Games](https://github.com/lexxieblack/songbird/wiki/Games)
- [Transmission](https://github.com/lexxieblack/songbird/wiki/Transmission)

### 🔒 Management (owner only)

- [Management](https://github.com/lexxieblack/songbird/wiki/Management)

## Before you use Songbird

- Slash commands work in servers and DMs unless a page says otherwise.
- `/blackwall` and `/server-settings` require server administrator permissions.
- `/user-settings` requires a personal install; add Songbird to your account to use it.
- Games need games enabled on the instance and in the server; server admins can toggle the server setting with `/games settings`.
- Bot-owner commands (`/ban-user`, `/ban-guild`, and the other management commands) are hidden from `/help` and only registered in the server set by `BOT__MANAGEMENT_GUILD_ID`; they are documented on the [Management](https://github.com/lexxieblack/songbird/wiki/Management) page.
- Songbird's replies are sent through a shared message splitter: long answers arrive in several messages, and large code blocks are attached as files.

## Links

- [Source code](https://github.com/lexxieblack/songbird)
- [Report a bug or request a feature](https://github.com/lexxieblack/songbird/issues)
- [Privacy policy](https://github.com/lexxieblack/songbird/blob/main/PRIVACY.md)
- [Terms of service](https://github.com/lexxieblack/songbird/blob/main/TERMS.md)
