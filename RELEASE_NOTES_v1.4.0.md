# v1.4.0 - Seasonal Copy, Bankroll Reload & Telemetry

## 🎉 New Features

### Seasonal Copy System 🎃
The bot's randomized copy now lives in one place and can be themed by date
without a deploy.

- **18 copy slots** — recap intro, podium roasts, clown roasts, biggest win and
  loss, server stats, hot/cold streaks, records, and first-time moments
- **185 lines** across 18 slots, more than double the 76 they replace, all
  in `src/copy/defaults.json`
- **Deterministic selection** — seeded by guild + ISO week (plus user id for
  per-user lines), so a week renders one stable set and the rotation shifts
  week to week
- **Rare tier** — a small pool of rarer lines drawn ~12% of the time
- **Placeholders** — `{user}`, `{streak}`, `{prev}` work in any line
- **Database-backed seasonal overrides** — a `SeasonalCopy` row replaces a
  slot's pool while its date window is active (America/New_York). Reads are
  cached for 60 seconds and **fail open to defaults** if the database is
  unavailable
- **Admin dashboard editor** — create, edit and delete windows, one textarea
  per slot with the default pool for reference, and a live "resolution right
  now" view

### Bankroll Reload (`/reload`) 💸
`/reset` is now `/reload`, with clearer copy and a cooldown guard.

- Wipes your balance back to the starting bankroll; your record and bet history
  are untouched
- Blocked while you have pending bets, which would otherwise settle against the
  fresh bankroll
- 7-day cooldown tracked by `User.lastResetAt`
- The first reload a user ever takes gets a one-time roast

### Telemetry & Admin Error Reporting 📡
- `BotEvent` records bet-flow steps, failures, and bankroll context
- Failures surface in the admin dashboard instead of only in host logs
- New event kinds cover bankroll context and stake-step affordability

### Parameterless `/bet` Wizard 🎯
`/bet` launches the wizard directly — no command parameters to remember.

### Busted Bankroll Guard 🛑
- `/bet` refuses up front when the minimum stake isn't affordable
- The stake step is balance-aware
- A single minimum-stake rule applies everywhere

### Insights Funnel & Affordability 📈
The admin Insights panel shows where the bet funnel dies and how often users
are priced out of placing a bet.

### Odds API Quota Alert 🔔
The bot DMs the owner when the Odds API quota is exhausted instead of failing
silently.

### Public Stats Endpoint 🌐
`GET /api/public/stats` — unauthenticated aggregate stats for the website.

### Kicked-Server Cleanup 🧹
Data for servers the bot is removed from is cleaned up automatically, with a
manual cleanup endpoint for the stragglers.

## ✨ Improvements

### Discord Embed Guards
Recaps now pass through `fitEmbed()`, which clamps to Discord's 1024-character
field, 4096-character description and 6000-character embed limits. A bad draw
of long lines truncates instead of the whole post being rejected.

### `/weeklyrecap preview`
Admins can render the recap ephemerally for the current server without posting
to every guild.

### First-Time Moments
First settled win, first settled loss, first bet and first reload each get a
one-time line — derived from existing bet history, so no extra state is stored.

### Bankroll Formatting
A shared formatting helper renders sub-unit balances consistently in
`/balance`, embeds and DMs.

### Filterable `GET /api/bets`
The dashboard's All Bets view can filter by status, sport and more.

### Admin Dashboard
Full-width layout, a zero-dependency Lucide icon set (no emoji in the UI), a
non-condensing All Bets table, sortable Top Users, and the new Seasonal Copy
tab.

## 🐛 Bug Fixes

- **Auto-settlement** — pending bets that never resolved are now settled
- **Cache poisoning** — `publicStatsCache` no longer leaks into `/api/servers`
  with the wrong data shape
- **`/bet` timeouts** — root causes fixed (see the 12-27 post-mortem in the repo)
- **`/api/servers` bet counting** — counts query bets directly by `serverId`
- **Prop bet confirmation** — the message now reflects automatic settlement

## 📋 Technical Details

### Schema Changes
```prisma
model SeasonalCopy {
  id        String   @id @default(uuid())
  slug      String   @unique
  label     String
  startsOn  DateTime @db.Date
  endsOn    DateTime @db.Date
  enabled   Boolean  @default(true)
  overrides Json
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([enabled, startsOn, endsOn])
}
```

**Migrations are now tracked.** `prisma/migrations` is committed (baseline plus
`20261228012425_add_botevent_and_bet_columns` and
`20261228013528_add_seasonal_copy`), so a fresh database reproduces
`schema.prisma` exactly. The `BotEvent` table and the `Bet.gameTime`,
`Bet.playerName`, `Bet.propMarket` and `User.lastResetAt` columns that v1.3.0
applied with `db push` are now captured in a migration.

### Files Added
- `src/copy/defaults.json`, `src/copy/index.ts`, `src/copy/seasonalStore.ts` —
  copy pools, selection, seasonal store
- `src/utils/embedLimits.ts` — Discord limit guards
- `src/commands/reload.ts` — renamed from `reset.ts`
- `prisma/migrations/20261228012425_add_botevent_and_bet_columns/`
- `prisma/migrations/20261228013528_add_seasonal_copy/`
- `scripts/publish-public.sh`, `scripts/make-public-readme.py`,
  `scripts/make-social-preview.py` — public release tooling

### Files Modified
- `src/jobs/weeklyRecap.ts` — copy module, embed guards
- `src/services/resultService.ts` — streak copy, first-time notifications
- `src/utils/threadManager.ts` — first-bet line
- `src/api/server.ts` — seasonal endpoints, `/api/bets`, insights, public stats
- `src/commands/bet.ts` — parameterless wizard, bankroll guard
- `src/utils/units.ts`, `src/commands/balance.ts` — bankroll formatting

### New Commands & Options
- `/reload` (replaces `/reset`)
- `/weeklyrecap preview` (boolean option)

### API Endpoints
- `GET /api/seasonal`, `GET /api/seasonal/slots`, `POST /api/seasonal`,
  `PATCH /api/seasonal/:id`, `DELETE /api/seasonal/:id`
- `GET /api/bets` (filterable), `GET /api/public/stats`, server cleanup endpoint

## ⚠️ Upgrade Notes

1. **Back up your database first.**
   ```bash
   pg_dump $DATABASE_URL > backup_before_v1.4.0.sql
   ```

2. Pull and reinstall:
   ```bash
   git pull
   npm install
   ```

3. Apply migrations — **use `migrate deploy`, not `db push`**:
   ```bash
   npx prisma migrate deploy
   ```

4. Restart your bot.

> The seasonal copy read fails open: until the migration is applied the bot keeps
> working on its default pools.

### New Environment Variables
None. `JWT_SECRET`, `WEBSITE_URL` and `BOT_OWNER_DISCORD_ID` are unchanged.

## 📊 Impact

- **185 copy lines** across 18 slots, with rare lines and a rotation that
  shifts each week
- **Seasonal theming without a deploy** — edit in the dashboard, live within 60s
- **A bankroll reload that can't be abused** — pending-bet guard plus cooldown
- **Fewer silent failures** — telemetry and admin-visible errors
- **A bot a database hiccup can't break** — seasonal reads fail open

---

**Full Changelog**: [v1.3.0...v1.4.0](https://github.com/rabbithops/the-bookie/compare/v1.3.0...v1.4.0)
