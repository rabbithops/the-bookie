# Timezone and Broadcast Updates

## Summary
This document outlines the changes made to fix timezone display issues and add a broadcast announcement system.

## Changes Made

### 1. Fixed Timezone Display to EST (America/New_York)

#### `src/services/oddsService.ts`
- Updated `formatGameTime()` method to use EST timezone
- Added "EST" label to all game time displays
- Times now consistently show in Eastern Time regardless of server location

**Example output:**
- Before: `7:00 PM` (ambiguous timezone)
- After: `7:00 PM EST` (clear timezone)

#### `src/commands/history.ts`
- Updated bet history date formatting to use EST timezone
- Added "EST" label to all date displays in bet history

**Example output:**
- Before: `Nov 11, 7:00 PM` (ambiguous timezone)
- After: `Nov 11, 7:00 PM EST` (clear timezone)

#### `src/jobs/weeklyRecap.ts`
- Updated weekly recap date range to use EST timezone
- Added "EST" label to the week date range in recap embeds

**Example output:**
- Before: `Week of 11/4/2025 - 11/11/2025`
- After: `Week of 11/4/2025 - 11/11/2025 EST`

### 2. Fixed Weekly Recap Schedule

#### Changed Schedule
- **Old:** Sunday at 8:00 PM (cron: `0 20 * * 0`)
- **New:** Monday at 11:45 PM EST (cron: `45 23 * * 1`)

#### Added Timezone Support
- Cron job now explicitly uses `America/New_York` timezone
- Ensures consistent execution time regardless of server timezone

#### Added Duplicate Prevention
- Implemented tracking system to prevent multiple recaps per week
- Minimum interval: 6 days between recaps per guild
- Prevents duplicate recaps if bot restarts or job triggers multiple times

**Implementation details:**
- Uses in-memory Map to track last run timestamp per guild
- Checks elapsed time before sending recap
- Logs skipped guilds with time remaining until next allowed run

### 3. Created Broadcast Command

#### New Command: `/broadcast`
- **Permission:** Administrator only
- **Purpose:** Send announcements to all servers the bot is in

#### Parameters:
- `message` (required): The announcement text to send
- `embed` (optional): Whether to send as an embed (default: true)

#### Features:
- Automatically finds the betting channel in each server
- Sends to all servers simultaneously
- Provides detailed feedback on success/failure
- Lists failed servers (up to 5) if any errors occur

#### Example Usage:
```
/broadcast message:"🎉 New feature: You can now bet on NCAAF games!"
```

#### Output Format (with embed=true):
- Blue embed with "📢 Announcement from The Bookie" title
- Message content in description
- Timestamp and footer

#### Response:
```
✅ Broadcast sent to 3 servers
⚠️ Failed to send to 1 server:
• Server Name (no betting channel found)
```

## Testing Recommendations

1. **Timezone Display:**
   - Use `/bet` command and verify game times show "EST" label
   - Use `/history` command and verify dates show "EST" label
   - Manually trigger `/weeklyrecap` and verify date range shows "EST"

2. **Weekly Recap Schedule:**
   - Wait until next Monday at 11:45 PM EST to verify automatic execution
   - Or manually trigger with `/weeklyrecap` to test functionality
   - Check logs to confirm duplicate prevention is working

3. **Broadcast Command:**
   - Use `/broadcast message:"Test announcement"` to test
   - Verify message appears in betting channels of all servers
   - Test with both embed=true and embed=false options

## Files Modified

1. `src/services/oddsService.ts` - Timezone formatting for game times
2. `src/commands/history.ts` - Timezone formatting for bet history
3. `src/jobs/weeklyRecap.ts` - Schedule change, timezone support, duplicate prevention
4. `src/commands/broadcast.ts` - New file for broadcast functionality

## Technical Notes

- All timezone conversions use `America/New_York` which automatically handles EST/EDT transitions
- Cron job timezone is explicitly set to prevent issues with server timezone differences
- Duplicate prevention uses 6-day minimum interval (slightly less than 7 days to account for timing variations)
- Broadcast command uses the same `findBookieChannel()` utility as other features for consistency

## Deployment

After deploying these changes:
1. Restart the bot to load the new code
2. The new cron schedule will take effect immediately
3. The `/broadcast` command will be available after slash commands are re-registered
4. All timezone displays will show EST consistently

## Rollback Plan

If issues arise:
1. Revert to previous commit
2. Restart bot
3. Previous Sunday 8 PM schedule will resume
4. Timezone displays will revert to system timezone
