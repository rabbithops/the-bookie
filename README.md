![The Bookie](social-preview.png)

# The Bookie

The Discord bot that tracks your bets, settles them automatically, and roasts
your bad picks. Free for any server — there is nothing to install on your end.

## Add The Bookie to your server

**[➕ Add to Discord](https://discord.com/oauth2/authorize?client_id=1430215839612928141&permissions=326417607760&scope=bot%20applications.commands)**

Or visit [thebookie.bot](https://thebookie.bot). A server admin accepts the
invite and the bot sets itself up: it creates a betting channel, posts a
welcome message, and everyone can start betting right away.

## What it does

- 🎯 **Bets in seconds** — pick a game from live odds, choose your side, set your stake
- 🎭 **NFL player props** — over/under on 16 player stat markets
- 🤖 **Auto-resolution** — bets settle themselves once games finish (checked every 30 minutes)
- 💰 **Units, not dollars** — a virtual bankroll that follows you across every server
- 🐑 **Tail & fade** — react 👍 to copy a friend's bet, 👎 to bet against them
- 💬 **Bet threads** — every bet gets its own trash-talk thread
- 📅 **Sunday recaps** — a weekly roundup of winners, losers, and the biggest Ls
- 🔥 **Streak callouts** — the bot notices when you're hot, and when you're ice cold

Everyone starts with 1,000 units. Nobody ever loses real money.

## Commands

| Command | What it does |
|---|---|
| `/bet` | Place a bet — interactive picker with live odds, player props, or manual entry |
| `/balance` | Your units, units at risk, and net profit |
| `/record` | Your W-L-P, win rate, and current streak |
| `/history` | Your recent bets, filterable by sport or status |
| `/leaderboard` | Server rankings by profit, win rate, or volume |
| `/cancel` | Refund a bet before its game starts |

Server admins also get `/checkresults`, `/settle`, `/weeklyrecap`, and
`/broadcast` for keeping things honest (and for announcements).

## Tail & fade

See a bet you like? React 👍 and the bot copies it for you — same pick, same
stake, same odds. Think they're wrong? React 👎 and it bets the other side.
You can't tail your own bet, and you need the units to cover the stake.
That's the whole system.

## What's new

- [v1.4.0 — Seasonal Copy, Bankroll Reload & Telemetry](https://github.com/rabbithops/the-bookie/releases/tag/v1.4.0) — **latest**
- [v1.3.0 — Player Props & Global Balances](https://github.com/rabbithops/the-bookie/releases/tag/v1.3.0)
- [v1.2.0 — Feature Expansion & UX Improvements](https://github.com/rabbithops/the-bookie/releases/tag/v1.2.0)
- [v1.1.0 — Odds API Optimization](https://github.com/rabbithops/the-bookie/releases/tag/v1.1.0)

Every release also carries its full notes in this repo, and the
[Releases page](https://github.com/rabbithops/the-bookie/releases) has the complete history.

## Questions, bugs, ideas?

[Open an issue](https://github.com/rabbithops/the-bookie/issues) — bug reports, feature
requests, and documentation fixes are all welcome. This repository is the
public face of the project; the bot itself runs as a hosted service, which is
why the application source is not published here.

---

MIT licensed. Game odds via [The Odds API](https://the-odds-api.com); player
prop settlement via ESPN's public boxscore API.
