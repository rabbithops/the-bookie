# v1.3.0 - Player Props & Global Balances

## 🎉 New Features

### NFL Player Prop Betting 🎭
The headline feature of this release. A complete new betting flow built into `/bet`.

**Interactive prop flow:** `Player → Prop Line → Over/Under → Stake`

- **16 supported prop markets** pulled live from The Odds API:
  - Passing Yards, Passing TDs, Completions, Pass Attempts, Interceptions Thrown
  - Rushing Yards, Rush Attempts, Longest Rush
  - Receptions, Receiving Yards, Longest Reception
  - Touchdowns (total), Kicking Points, Field Goals Made
  - Tackles + Assists, Sacks, Defensive INTs
- **Quota-efficient fetching** — all prop markets are requested in a single
  per-event API call. The Odds API only charges for markets that return data,
  so requesting the full list costs no more than requesting one.
- **Automatic settlement via ESPN** — new `espnService` settles props from
  ESPN's free boxscore API, mapping each prop market to the matching player stat.
  No additional paid API required.
- **Smart game-time skipping** — bets now store `gameTime`, so the result checker
  skips games that haven't started yet with **zero API calls**.
- **Prop fading** — reacting 👎 to a prop bet correctly flips Over ↔ Under.
- Players are pre-sorted with the most available prop lines first (Discord
  select menus cap at 25 options).

> **Note:** Props are currently **NFL only**. Props usually appear closer to
> game time — if none are available you'll get a friendly message rather than an error.

### Global Balance System 💰
Balances are now **global across all servers** instead of per-server.

- Your units, win/loss record, and streaks now follow you from server to server
- All `ServerUser` balances were summed into the global `User` balance
- Updated commands: `/balance`, `/bet`, `/history`, `/record`
- **Leaderboards remain per-server** but display global balances
- Migration script included: `src/scripts/migrateToGlobalBalance.ts`

## ✨ Improvements

### Better Broadcast Reporting 📢
`/broadcast` and the admin announcement API no longer report a bare failure count.
Failures are now categorized with specific reasons:

- Guild unavailable to the bot
- Missing bookie channel
- Channel is not a text channel
- Bot lacks View Channel or Send Messages permissions
- Send errors

Summaries are grouped and surfaced in the API response, host logs, and the
`/broadcast` reply (capped to Discord's 2000-char limit). The channel cache is
also refreshed when empty, so a missing channel is no longer misreported.

### Weekly Recap Scheduling 📅
- Moved from Monday to **Sunday at 11:45 PM EST**
- Removed unreliable memory-based duplicate prevention that caused missed recaps
- Consistent weekly execution


## 🐛 Bug Fixes

- **Railway deployment** — added `prisma generate` as a `postinstall` hook plus `railway.toml`
- **Reproducible CI builds** — `package-lock.json` is now tracked. Railway was
  resolving newer `@types/express` than local (5.1.0 → 5.1.3), where
  `ParamsDictionary` widened to `string | string[]`, causing a TS2345 build
  failure that did **not** reproduce locally. Replaced unsafe `as string` casts
  with a `toSingleString()` helper that narrows correctly under both type
  definitions — the cast compiled but silently yielded `'a,b'` at runtime.
- **Hardened admin auth** — dotenv is now loaded via side-effect import first so
  `process.env` is populated before any module reads it. Admin IDs resolve at
  request time via `getAdminIds()`, supporting a comma-separated allow-list.
  Returns 500 (not a misleading 403) when the allow-list is empty, signalling
  server misconfiguration instead of an auth failure.
- **Express 5 compatibility** — `req.params.serverId` cast fixed for Express 5
- Added explicit radix to `parseInt` calls

## 📋 Technical Details

### Schema Changes
```prisma
model Bet {
  gameTime    DateTime?  // Scheduled kickoff — lets the checker skip unstarted games
  playerName  String?    // e.g. "Patrick Mahomes"
  propMarket  String?    // e.g. "player_pass_yds"
}
```

### Files Added
- `src/services/espnService.ts` — ESPN boxscore prop settlement
- `src/scripts/migrateToGlobalBalance.ts` — balance migration script
- `railway.toml` — Railway deployment config

### Files Modified
- `src/commands/bet.ts` — prop bet flow
- `src/services/oddsService.ts` — `getEventPlayerProps()`, `NFL_PROP_MARKETS`
- `src/services/resultService.ts` — `checkAllPendingPropBets()`, prop settlement
- `src/services/betService.ts` — global balance handling
- `src/utils/embedBuilder.ts` — `createPropBetEmbed`
- `src/utils/betParser.ts` — prop pick parsing/normalization
- `src/events/messageReactionAdd.ts` — Over/Under flip on fade
- `src/jobs/checkResults.ts` — prop checking, ESPN cache clearing
- `src/api/server.ts` — broadcast failure reporting, auth hardening
- `src/commands/broadcast.ts` — grouped failure summaries
- `src/commands/balance.ts`, `history.ts`, `record.ts` — global balance

## ⚠️ Upgrade Notes — Breaking Change

This release includes a **data model change**. Follow these steps in order:

1. **Back up your database first.**
   ```bash
   pg_dump $DATABASE_URL > backup_before_v1.3.0.sql
   ```

2. Pull the latest code and reinstall:
   ```bash
   git pull
   npm install
   ```

3. Push the schema changes (adds `gameTime`, `playerName`, `propMarket` to `Bet`):
   ```bash
   npm run db:push
   ```

4. **Run the global balance migration.** This sums all per-server `ServerUser`
   balances into the global `User` balance:
   ```bash
   npx tsx src/scripts/migrateToGlobalBalance.ts
   ```

5. Restart your bot.

See `MIGRATION_INSTRUCTIONS.md` for full details and `GLOBAL_BALANCE_MIGRATION.md`
for the technical breakdown.

### New Environment Variables
No new required variables in this release. Existing `JWT_SECRET`,
`WEBSITE_URL`, and `BOT_OWNER_DISCORD_ID` from v1.2.0 are unchanged, but
`BOT_OWNER_DISCORD_ID` now supports a **comma-separated allow-list** for
multiple admins.

## 📊 Impact

- **New betting surface** with 16 NFL player prop markets
- **Zero extra API cost** for props — ESPN's free boxscore API handles settlement
- **Fewer wasted API calls** — unstarted games are skipped with zero requests
- **Portable balances** — your bankroll follows you across servers
- **More reliable deploys** — reproducible builds, hardened auth, Railway-ready
- **Better admin visibility** — broadcast failures now explain themselves

---

**Full Changelog**: [v1.2.0...v1.3.0](https://github.com/rabbithops/the-bookie/compare/v1.2.0...v1.3.0)

- `src/jobs/weeklyRecap.ts` — Sunday scheduling
