> Play games, earn eddies, and climb the leaderboards. The games hub is the front door to every table.

- **Category:** 🎮 Games
- **Works in:** servers and DMs (open lobbies need a server)
- **Currency:** eddies — virtual money with no monetary value
- **Commands:** one `/games` group with `hub`, `howto`, `wallet`, `claim`, `stats`, `leaderboard`, `challenge`, `lobby`, and `settings`
- **Daily puzzle:** separate command, see [Transmission](https://github.com/lexxieblack/songbird/wiki/Transmission)

## Usage

```text
/games hub
/games howto [game]
/games wallet
/games claim
/games stats [user]
/games leaderboard game:<game> [scope]
/games challenge user:<user> game:<game> [bet]
/games lobby game:<game> [bet]
/games settings
```

| Command | Options | What it does |
|---|---|---|
| `/games hub` | — | Opens the hub: wallet summary, the game list, and the main buttons |
| `/games howto` | `game` (optional, autocomplete) | Opens the rules panel for a game, or the picker when left empty |
| `/games wallet` | — | Balance, lifetime earnings, and your last 10 transactions |
| `/games claim` | — | Claims the once-per-UTC-day eddies |
| `/games stats` | `user` (optional) | Your record, or someone else's, including daily streaks and ratings |
| `/games leaderboard` | `game` (required, autocomplete), `scope` (`Global` or `Server`, default `Global`) | Top players for one game |
| `/games challenge` | `user` (required), `game` (required), `bet` (optional, default `0`) | Challenges one person to a two-player table |
| `/games lobby` | `game` (required), `bet` (optional, default `0`) | Opens a public table anyone can join |
| `/games settings` | — | Server admin panel for games and the daily post channel |

`bet` is a wager for a wagering table, or the opening ceiling for a free versus table such as **Deathroll (Free)**.

## The hub

`/games hub` opens an ephemeral panel showing:

- Your balance and lifetime earnings.
- Every enabled game, with its player count and whether it is rated or a house table.
- A **Play** button beside each game.
- **Wallet**, **Daily**, **Claim** (or **Claimed**), and **How to play** buttons.

**Play** on a two-player game asks for a wager, or for the opening ceiling on a free table, then posts a public lobby in the current channel. On a single-player game it opens the board or bet panel directly. The hub message becomes the board, so dismissing it and pressing **Play** again resumes the live game.

## The games

| Game | Players | Rated | Eddies | Notes |
|---|---|---|---|---|
| 🔴 **Connect 4** | 2 | yes | wager | Four in a row on a shared board |
| 🚢 **Battleship** | 2 | yes | wager | Secret fleets on a 10×10 grid |
| ❌ **Tic-Tac-Toe** | 2 | no | wager | Unrated, but stakes are real |
| 🤖 **Tic-Tac-Toe Solo** | 1 | no | free | Practice against the bot |
| 💀 **Deathroll** | 2 | no | wager | Roll a 1 and lose the pot |
| 🎲 **Deathroll (Free)** | 2 | no | free | The host picks the opening ceiling |
| 🔤 **Hangman** | 1 | no | free | A six-to-ten-letter word and six lives |
| 🃏 **Blackjack** | 1 | no | house | Six decks, dealer stands on every 17 |

The daily word puzzle is separate: see [Transmission](https://github.com/lexxieblack/songbird/wiki/Transmission).

Run `/games howto` for the exact rules of any table. The same panel is available from every lobby and from the public daily post.

## Eddies

- A new wallet starts with **500 eddies** (`games.starting_balance`).
- `/games claim` grants **100 eddies** (`games.claim_amount`) once per UTC day.
- Solving the daily transmission pays a streak bonus of `min(25 × streak, 250)` eddies (`games.streak_bonus`, `games.streak_bonus_cap`). The daily claim and the streak bonus are separate rewards.
- Wagers are escrowed when a table starts and settled when it ends. A resign forfeits the stake.
- The default wager cap is 100% of your balance (`games.wager_cap_percent`); some games also have a minimum bet of 10 eddies.
- Expired lobbies close after 30 minutes (`games.lobby_ttl_minutes`). Live games expire after 24 hours (`games.game_ttl_hours`), and unsettled stakes are refunded. A Blackjack hand that is left alone expires after ten minutes and refunds the stake.

## Challenges and lobbies

- `/games challenge` works in servers and DMs, as long as the game allows DMs and the target can be reached.
- `/games lobby` only works in a server, because a public table needs a channel.
- You cannot challenge yourself or a bot, and you cannot challenge someone who is not in the server.
- Single-player games cannot be challenged; open them from the hub.
- Creating lobbies and challenges is limited to five per minute per user.
- The host can **Kick** a joiner from an open lobby. Their stake is refunded, and they cannot rejoin that table.

## Stats and leaderboards

`/games stats` shows the daily transmission streak and solved count, then each game's wins, losses, draws, and rating. Ratings start at **1000**; rated tables move both your server and global rating, and unrated tables only record the result.

`/games leaderboard` shows ten players per page, with **Previous** and **Next** buttons. `Server` scope needs a server; global rankings work anywhere. The daily transmission has its own leaderboard, ranked by streak and solved count.

## Games settings

`/games settings` is the server admin panel. It is a server-app command and requires **Administrator**.

| Setting | What it does |
|---|---|
| **Games enabled** | Turns games on or off for this server. Off blocks new tables, and the bot replies "Games are turned off in this server." |
| **Daily post channel** | Where Songbird posts each UTC day's transmission. The channel needs View Channel, Send Messages, and Embed Links. |

The instance-level `games.enabled` and `games.disabled_games` settings can disable games for everyone. When the instance toggle is off, every games command replies "Games are currently disabled."

## Errors

| Situation | Reply |
|---|---|
| A game is not enabled | "That game is not available." |
| Games are off in this server | "Games are turned off in this server." |
| The game has one player | "That game is single-player. Open it from the games hub." |
| Challenge yourself | "You cannot challenge yourself." |
| Challenge a bot | "You cannot challenge a bot." |
| Target is not in the server | "That user is not in this server." |
| Open a lobby in a DM | "Open lobbies need a server. Use `/games challenge` in a DM instead." |
| Already claimed today | "You have already claimed today." |
| Not enough eddies | "You do not have enough eddies." |
| Wager above the cap | "That bet is above the wager cap." |
| No games enabled | "No games are enabled yet." |

## Tips

- Press **How to play** before your first wager; the rules panel is the same one `/games howto` opens.
- The hub is ephemeral, so it never clutters the channel.
- Eddies have no cash value and cannot be transferred or cashed out.
- If a board is dismissed, reopen the game from the hub or run its command again; state lives in PostgreSQL.

## Related

- [Transmission](https://github.com/lexxieblack/songbird/wiki/Transmission)
- [Server Settings](https://github.com/lexxieblack/songbird/wiki/Server-Settings)
- [Help](https://github.com/lexxieblack/songbird/wiki/Help)
