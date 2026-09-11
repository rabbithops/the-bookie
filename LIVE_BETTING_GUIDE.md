# Live Betting Guide - Real Game Data Integration

This guide explains how to use the live betting features with real game data from The Odds API.

## Overview

The bot now supports fetching live game data and odds from The Odds API, making it easier to place bets with accurate, up-to-date information.

## New Features

### 1. Game Caching System
- Games are cached for 15 minutes to minimize API calls
- Automatic cache invalidation
- Cache statistics available via `/checkresults`

### 2. Live Game Fetching
- Fetches upcoming games with current odds
- Filters out games that have already started
- Supports spreads, moneylines, and totals

### 3. Interactive Bet Placement
- Select games from a dropdown menu
- View all available bet types and odds
- Copy-paste ready bet commands

## Commands

### `/betlive` - Interactive Live Betting

Browse upcoming games and see live odds before placing your bet.

**Usage:**
```
/betlive sport:NFL stake:10
```

**What it does:**
1. Fetches upcoming games for the selected sport
2. Shows a dropdown menu with up to 25 games
3. Displays game time and matchup
4. After selection, shows all available bets with current odds
5. Provides a ready-to-use `/bet` command

**Example Flow:**
```
User: /betlive sport:NFL stake:10
Bot: 📊 Found 15 upcoming NFL games. Select one to place your bet:
     [Dropdown menu appears]

User: [Selects "Chiefs @ Bills (Sun 1:00 PM)"]
Bot: **Chiefs @ Bills**

     Available Bets:

     **Spread:**
     • Chiefs -3.5 (-110)
     • Bills +3.5 (-110)

     **Moneyline:**
     • Chiefs ML (-180)
     • Bills ML (+150)

     **Total:**
     • Over 47.5 (-110)
     • Under 47.5 (-110)

     To place your bet, use the regular /bet command with these details.
     Example: `/bet sport:NFL matchup:"Chiefs @ Bills" pick:"Chiefs -3.5" odds:-110 stake:10`
```

### `/bet` - Manual Bet Placement (Original)

Still available for manual entry or when you already know the details.

**Usage:**
```
/bet sport:NFL matchup:"Chiefs vs Bills" pick:"Chiefs -3.5" odds:-110 stake:10
```

## How It Works

### Game Fetching

```typescript
// Fetches games from The Odds API
const games = await oddsService.getUpcomingGames('NFL');

// Games are automatically:
// 1. Filtered (only upcoming games)
// 2. Cached (15 minutes)
// 3. Sorted by start time
```

### Odds Extraction

The system extracts three types of odds:

**1. Spreads (Point Spreads)**
```
Chiefs -3.5 (-110)  // Chiefs must win by more than 3.5
Bills +3.5 (-110)   // Bills can lose by less than 3.5 or win
```

**2. Moneylines (Straight Win)**
```
Chiefs ML (-180)    // Bet $180 to win $100
Bills ML (+150)     // Bet $100 to win $150
```

**3. Totals (Over/Under)**
```
Over 47.5 (-110)    // Combined score over 47.5
Under 47.5 (-110)   // Combined score under 47.5
```

### Caching Strategy

**Why caching?**
- The Odds API free tier has 500 requests/month
- Odds don't change that frequently
- Multiple users can share cached data

**Cache behavior:**
- **TTL**: 15 minutes
- **Per sport**: Each sport has its own cache
- **Auto-refresh**: Cache automatically refreshes when expired
- **Manual clear**: Admins can clear cache with `/checkresults`

**Cache statistics:**
```
NFL: 12 games, 8 minutes old
NBA: 15 games, 3 minutes old
```

## API Integration Details

### The Odds API

**Endpoint used:**
```
GET /v4/sports/{sport}/odds
```

**Parameters:**
- `regions`: us
- `markets`: h2h,spreads,totals
- `oddsFormat`: american

**Response includes:**
- Game ID (for bet tracking)
- Team names
- Start time
- Bookmaker odds for each market

### Supported Sports

| Sport | API Key | Status |
|-------|---------|--------|
| NFL | `americanfootball_nfl` | ✅ Active |
| NBA | `basketball_nba` | ✅ Active |
| MLB | `baseball_mlb` | ✅ Active |
| NHL | `icehockey_nhl` | ✅ Active |

## Usage Examples

### Example 1: Quick NFL Bet

```
1. /betlive sport:NFL stake:10
2. Select "Chiefs @ Bills"
3. Copy the provided command
4. Paste and execute
```

### Example 2: Browse Multiple Sports

```
1. /betlive sport:NFL stake:10
   → See NFL games

2. /betlive sport:NBA stake:10
   → See NBA games

3. Choose your favorite matchup
```

### Example 3: Check Odds Before Betting

```
1. /betlive sport:NFL stake:10
2. Browse available games
3. Compare odds across different games
4. Select the best value bet
```

## Best Practices

### 1. Use Live Data When Available

**Advantages:**
- ✅ Accurate game IDs (works with auto-resolution)
- ✅ Current odds
- ✅ No typos in team names
- ✅ Automatic game time validation

### 2. Check Multiple Games

Browse all available games to find the best odds and matchups.

### 3. Verify Before Betting

Always double-check:
- Game time (make sure it hasn't started)
- Odds (ensure they're current)
- Pick (verify you're betting the right side)
- Stake (confirm the amount)

### 4. Monitor API Usage

**Free tier limits:**
- 500 requests/month
- With caching: ~2,000-3,000 effective requests

**Check usage:**
```
/checkresults
→ Shows cache statistics
→ Indicates API call frequency
```

## Troubleshooting

### No Games Found

**Possible reasons:**
1. **Off-season**: Sport might not be active
2. **No upcoming games**: Check back later
3. **API error**: Check console for errors
4. **Invalid API key**: Verify in `.env` file

**Solutions:**
- Try a different sport
- Check The Odds API dashboard
- Verify API key is valid
- Check console logs

### Odds Not Showing

**Possible reasons:**
1. **No bookmakers**: Game might be too far in future
2. **Market not available**: Some games don't have all markets
3. **API response issue**: Temporary API problem

**Solutions:**
- Try a different game
- Wait and try again later
- Use manual `/bet` command as fallback

### Cache Issues

**Clear cache:**
```
/checkresults
→ Automatically clears old cache
```

**Or restart bot:**
```
npm run dev
→ Clears all cache on restart
```

### Selection Timeout

**If dropdown times out (60 seconds):**
- Run `/betlive` again
- Select faster next time
- Use manual `/bet` if you know the details

## API Rate Limit Management

### Current Usage Estimate

**With caching (15 min TTL):**
- `/betlive` calls: ~4 per hour per sport
- Auto-resolution: ~2 per hour per sport
- **Total**: ~150-200 requests/month (well under limit)

### Optimization Tips

1. **Use cache**: Don't force refresh unless needed
2. **Batch operations**: Check multiple bets at once
3. **Off-peak usage**: Spread out API calls
4. **Monitor dashboard**: Check The Odds API usage

### Upgrade Options

If you hit the limit:
- **Starter**: $10/month, 10,000 requests
- **Pro**: $50/month, 100,000 requests
- **Enterprise**: Custom pricing

## Future Enhancements

Planned features:
- [ ] Fully automated bet placement from `/betlive`
- [ ] Bet type selection buttons
- [ ] Odds comparison across bookmakers
- [ ] Live odds updates during selection
- [ ] Favorite teams/games
- [ ] Bet recommendations based on value

## Technical Details

### Files Added/Modified

**New Files:**
- `src/utils/gameCache.ts` - Caching system
- `src/commands/betlive.ts` - Interactive betting command
- `LIVE_BETTING_GUIDE.md` - This guide

**Modified Files:**
- `src/services/oddsService.ts` - Enhanced with caching and odds extraction
- Game fetching with cache support
- Odds extraction for all bet types
- Game formatting utilities

### Code Examples

**Fetch games with cache:**
```typescript
const games = await oddsService.getUpcomingGames('NFL', true);
// Uses cache if available, fetches if expired
```

**Extract odds:**
```typescript
const odds = oddsService.extractGameOdds(game);
// Returns: { spread, moneyline, total }
```

**Format for display:**
```typescript
const option = oddsService.formatGameOption(game);
// Returns: { label, value, description }
```

## Support

For issues:
1. Check console logs
2.
