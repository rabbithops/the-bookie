# Global Balance Migration Guide

## Overview

This migration converts the betting bot from **per-server balances** to **global balances** that are shared across all servers where the bot is installed.

## What Changed

### Before Migration
- Each user had a separate balance for each server (1000 units per server)
- A user in 3 servers would have 3 separate 1000-unit balances
- Bets were tracked per-server using the `ServerUser` model

### After Migration
- Each user has ONE global balance shared across all servers
- Existing balances from all servers are **summed together**
- Bets still track which server they were placed in for leaderboards
- Leaderboards remain per-server but show global balances

## Migration Steps

### 1. Backup Your Database
```bash
# Create a backup before running migration
pg_dump $DATABASE_URL > backup_before_migration.sql
```

### 2. Run the Migration Script
```bash
# Execute the migration script
npx ts-node src/scripts/migrateToGlobalBalance.ts
```

The script will:
- Sum all `ServerUser` balances for each unique Discord user
- Create or update `User` records with the summed balances
- Preserve the highest streak values across all servers
- Update all existing bets to reference the global `User` model
- Print a detailed log of all changes

### 3. Deploy Updated Code
```bash
# Build the updated code
npm run build

# Deploy to Railway or your hosting platform
git add .
git commit -m "Migrate to global balance system"
git push
```

### 4. Verify the Migration
- Check user balances with `/balance`
- Place a test bet with `/bet`
- Verify leaderboards with `/leaderboard`
- Check that bets settle correctly

## What Users Will Notice

### Balance Changes
Users will see their balances **increase** if they had balances in multiple servers:
- User with 1200 units in Server A + 800 units in Server B = **2000 units globally**
- The balance command now shows "Global Balance" with a note that it's shared

### Leaderboards
- Leaderboards remain per-server (showing only bets placed in that server)
- But display the user's global balance
- This maintains server community while using fair global balances

### Betting
- Users can now bet in any server using their global balance
- A bet in Server A affects their balance in Server B
- Pending bets across all servers count toward "at risk" units

## Technical Changes

### Updated Files

**Core Service:**
- `src/services/betService.ts` - Now uses `User` model instead of `ServerUser`

**Commands:**
- `src/commands/balance.ts` - Shows global balance
- `src/commands/bet.ts` - Uses global balance for betting
- `src/commands/history.ts` - Shows bets filtered by server
- `src/commands/record.ts` - Shows stats filtered by server with global balance
- `src/commands/leaderboard.ts` - Per-server leaderboard with global balances

**Events:**
- `src/events/messageReactionAdd.ts` - Tail/fade uses global balance

**Migration Script:**
- `src/scripts/migrateToGlobalBalance.ts` - One-time migration script

### Database Schema
The `ServerUser` model is kept for backward compatibility but is no longer actively used. The `User` model is now the primary source of truth for balances.

## Rollback Plan

If you need to rollback:

1. Restore the database backup:
```bash
psql $DATABASE_URL < backup_before_migration.sql
```

2. Revert the code changes:
```bash
git revert HEAD
git push
```

## Future Cleanup (Optional)

After confirming the migration works correctly for several days:

1. You can optionally drop the `ServerUser` table
2. Remove `ServerUser` references from the Prisma schema
3. Run `npx prisma migrate dev` to create a cleanup migration

## Support

If you encounter issues:
1. Check the migration script output for errors
2. Verify database connectivity
3. Ensure all bets are settled before migration
4. Contact support with error logs if needed

## Example Migration Output

```
Starting migration to global balance system...

Found 45 server-specific user records

Consolidated into 15 unique users

✓ Updated JohnDoe (123456789): 2500.00 units
✓ Updated JaneSmith (987654321): 1800.00 units
✓ Created NewUser (555555555): 1000.00 units
...

✅ Migration complete!
   - Created: 5 users
   - Updated: 10 users
   - Total: 15 users migrated

Updating bet references...
✓ Updated 127 bet references

🎉 Migration completed successfully!
