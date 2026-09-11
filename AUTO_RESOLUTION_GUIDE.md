# Auto-Resolution System Guide

This guide explains how the auto-resolution system works and how to test it.

## Overview

The auto-resolution system automatically:
1. Checks game results from The Odds API
2. Determines bet outcomes (WIN/LOSS/PUSH)
3. Updates user balances
4. Updates Discord messages with results
5. Sends DM notifications to users

## How It Works

### 1. Scheduled Job

The result checker runs automatically every **30 minutes** after the bot starts.

- First check: 5 seconds after bot startup
- Subsequent checks: Every 30 minutes
- Can be manually triggered with `/checkresults` command (admin only)

### 2. Bet Parsing

The system can parse these bet formats:

**Spreads:**
- `Chiefs -3.5` (Chiefs must win by more than 3.5 points)
- `Bills +7` (Bills can lose by less than 7 points or win)

**Totals (Over/Under):**
- `Over 47.5` (Combined score must be over 47.5)
- `Under 52` (Combined score must be under 52)

**Moneyline:**
- `Chiefs ML` (Chiefs must win outright)
- `Bills ML` (Bills must win outright)

### 3. Result Determination

For each pending bet:
1. Fetch game score from The Odds API
2. Parse the bet pick to understand what was bet
3. Apply the logic:
   - **Spread**: Add line to team's score, compare to opponent
   - **Total**: Add both scores, compare to line
   - **Moneyline**: Check which team won
4. Determine outcome: WON, LOST, or PUSH

### 4. Settlement

When a bet is settled:
- **WON**: User gets stake + profit back
- **LOST**: Stake is already deducted (no refund)
- **PUSH**: User gets stake back (no profit/loss)

### 5. Notifications

After settlement:
- Discord message embed is updated with result
- User receives a DM with bet details
- Embed color changes (green=win, red=loss, yellow=push)

## Testing the System

### Method 1: Using Real API Data

1. **Find a completed game** from The Odds API:
   ```bash
   curl "https://api.the-odds-api.com/v4/sports/americanfootball_nfl/scores?apiKey=YOUR_KEY&daysFrom=1"
   ```

2. **Place a bet** using the actual game ID and teams:
   ```
   /bet
   sport: NFL
   matchup: Chiefs vs Bills
   pick: Chiefs -3.5
   odds: -110
   stake: 10
   ```

3. **Manually trigger check**:
   ```
   /checkresults
   ```

4. **Check the results**:
   - Console will show settlement details
   - Discord message will update
   - You'll receive a DM

### Method 2: Testing with Mock Data

For testing without waiting for real games:

1. **Create a test bet** with a fake game ID:
   ```
   /bet
   sport: NFL
   matchup: Test Team A vs Test Team B
   pick: Test Team A -3.5
   odds: -110
   stake: 10
   ```

2. **Manually settle in database** (for testing):
   ```sql
   -- Connect to your database
   UPDATE "Bet" 
   SET status = 'WON', 
       result = 'Test Team A 31 - 24 Test Team B',
       profit = 9.09,
       "settledAt" = NOW()
   WHERE id = 'your-bet-id';
   ```

3. **Update user balance**:
   ```sql
   UPDATE "User"
   SET units = units + 19.09  -- stake + profit
   WHERE id = 'user-id';
   ```

### Method 3: Using Completed Games

1. **Check for recently completed games**:
   - Visit The Odds API dashboard
   - Look at scores from the last 24 hours
   - Note the game ID, teams, and final score

2. **Place a bet on that game**:
   - Use the exact team names from the API
   - Use the actual game ID if possible
   - Pick a side that you know won/lost

3. **Run result checker**:
   ```
   /checkresults
   ```

## Bet Format Examples

### NFL Examples
```
Chiefs -3.5          (Spread)
Over 47.5            (Total)
Patriots ML          (Moneyline)
Cowboys +7           (Spread)
Under 52             (Total)
```

### NBA Examples
```
Lakers -5.5          (Spread)
Warriors ML          (Moneyline)
Over 220.5           (Total)
Celtics +3           (Spread)
```

### MLB Examples
```
Yankees -1.5         (Run line)
Red Sox ML           (Moneyline)
Over 8.5             (Total runs)
```

### NHL Examples
```
Bruins -1.5          (Puck line)
Maple Leafs ML       (Moneyline)
Under 6.5            (Total goals)
```

## Troubleshooting

### Bets Not Settling

**Check 1: Is the game completed?**
- Games must be marked as "completed" in The Odds API
- Usually takes 5-10 minutes after game ends

**Check 2: Does the game ID match?**
- Currently using fake game IDs (`sport_timestamp`)
- For real resolution, need actual API game IDs

**Check 3: Can the system parse the pick?**
- Check console for parsing errors
- Ensure pick format matches examples above

**Check 4: Do team names match?**
- System uses fuzzy matching
- "Chiefs" should match "Kansas City Chiefs"
- Check console for team matching errors

### Discord Messages Not Updating

**Check 1: Does bet have message ID?**
```sql
SELECT "messageId", "channelId" FROM "Bet" WHERE id = 'bet-id';
```

**Check 2: Can bot access the channel?**
- Bot needs "View Channel" permission
- Bot needs "Send Messages" permission
- Bot needs "Embed Links" permission

**Check 3: Is message still there?**
- Message might have been deleted
- Channel might have been deleted

### DMs Not Sending

**Common reasons:**
- User has DMs disabled
- User blocked the bot
- User is not in a mutual server

**This is normal** - the system will log a message but continue.

## Configuration

### Adjust Check Frequency

Edit `src/jobs/checkResults.ts`:

```typescript
// Every 30 minutes (default)
this.task = cron.schedule('*/30 * * * *', async () => {

// Every 15 minutes (more frequent)
this.task = cron.schedule('*/15 * * * *', async () => {

// Every 5 minutes (testing)
this.task = cron.schedule('*/5 * * * *', async () => {

// Every hour
this.task = cron.schedule('0 * * * *', async () => {
```

### Adjust Cache Duration

Edit `src/services/resultService.ts`:

```typescript
// 1 hour (default)
private readonly CACHE_TTL = 60 * 60 * 1000;

// 30 minutes
private readonly CACHE_TTL = 30 * 60 * 1000;

// 2 hours
private readonly CACHE_TTL = 2 * 60 * 60 * 1000;
```

### Disable Notifications

Edit `src/jobs/checkResults.ts`:

```typescript
// Comment out this line to disable DMs
// await this.sendNotifications();
```

## API Rate Limits

The Odds API free tier has **500 requests/month**.

### Optimization Tips:

1. **Cache aggressively** (already implemented)
   - Results cached for 1 hour
   - Reduces duplicate API calls

2. **Only check active games**
   - System only fetches scores for games with pending bets
   - Doesn't check all games

3. **Batch checking**
   - All bets checked in one cycle
   - Minimizes API calls

4. **Monitor usage**
   - Check API dashboard regularly
   - Upgrade to paid tier if needed ($10-50/month)

### Estimated Usage:

- **30-minute checks**: ~48 checks/day = ~1,440/month
- **With 10 pending bets**: ~14,400 requests/month
- **With caching**: ~2,000-3,000 requests/month

**Recommendation**: Start with 30-minute checks, monitor usage, adjust as needed.

## Console Output

When result checker runs, you'll see:

```
🔍 Starting result check...
Checking 5 pending bets...
✓ Settled bet abc123: WON (Chiefs 31 - 24 Bills)
✓ Settled bet def456: LOST (Lakers 98 - 105 Warriors)
📊 Results: 5 checked, 2 settled
Updating 2 Discord messages...
✓ Updated message for bet abc123
✓ Updated message for bet def456
Sending 2 notifications...
✓ Sent notification to user1
Could not send DM to user2
```

## Next Steps

1. **Test with completed games** from The Odds API
2. **Monitor console output** for errors
3. **Check Discord messages** update correctly
4. **Verify user balances** are updated
5. **Adjust check frequency** based on needs

## Support

If you encounter issues:
1. Check console logs for errors
2. Verify API key is valid
3. Ensure database is accessible
4. Check bot permissions in Discord
5. Review this guide for troubleshooting steps
