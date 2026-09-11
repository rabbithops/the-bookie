# Step-by-Step Migration Instructions

## Prerequisites

Before starting, ensure you have:
- [ ] Railway CLI installed (`npm i -g @railway/cli`)
- [ ] Logged into Railway (`railway login`)
- [ ] Linked to your project (`railway link`)
- [ ] All pending bets are settled (optional but recommended)

## Step 1: Backup Your Database

**CRITICAL: Do not skip this step!**

Open your terminal in the project directory and run:

```bash
railway run pg_dump $DATABASE_URL > backup_before_migration_$(date +%Y%m%d_%H%M%S).sql
```

**What this does:**
- Connects to your Railway PostgreSQL database
- Creates a complete backup file with timestamp
- Saves it locally (e.g., `backup_before_migration_20241124_201500.sql`)

**Verify the backup:**
```bash
ls -lh backup_*.sql
```

You should see a file with a size greater than 0 bytes. If the file is empty or doesn't exist, **STOP** and troubleshoot before proceeding.

---

## Step 2: Run the Migration Script

Once you have confirmed the backup exists, run:

```bash
railway run npx ts-node src/scripts/migrateToGlobalBalance.ts
```

**What this does:**
- Connects to your database
- Reads all ServerUser records
- Groups them by Discord user ID
- Sums balances for each unique user
- Updates or creates User records with summed balances
- Updates all bet references to use the global User model

**Expected Output:**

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

Next steps:
1. Test the application thoroughly
2. Monitor for any issues
3. Once confirmed working, you can optionally drop the ServerUser table
```

**If you see errors:**
- Copy the full error message
- Check that your DATABASE_URL is correct
- Verify database connectivity
- Restore from backup if needed (see Step 5)

---

## Step 3: Build and Deploy

After successful migration, deploy the updated code:

```bash
# Build the TypeScript code
npm run build

# Commit the changes
git add .
git commit -m "Migrate to global balance system"

# Push to Railway (triggers automatic deployment)
git push
```

**Wait for deployment:**
- Go to your Railway dashboard
- Watch the deployment logs
- Ensure the build succeeds
- Wait for the service to restart

---

## Step 4: Verify the Migration

Once deployed, test the following in Discord:

### Test 1: Check Balance
```
/balance
```
**Expected:** Should show "Global Balance" with your summed balance

### Test 2: Place a Test Bet
```
/bet sport:NFL stake:10
```
**Expected:** Should work normally, deducting from global balance

### Test 3: Check Leaderboard
```
/leaderboard
```
**Expected:** Should show users with their global balances

### Test 4: Check History
```
/history
```
**Expected:** Should show your bets from this server

### Test 5: Check Record
```
/record
```
**Expected:** Should show your stats with global balance

---

## Step 5: Rollback (If Needed)

If something goes wrong, you can rollback:

### Restore Database:
```bash
# Find your backup file
ls backup_*.sql

# Restore it (replace with your actual filename)
railway run psql $DATABASE_URL < backup_before_migration_20241124_201500.sql
```

### Revert Code:
```bash
git revert HEAD
git push
```

---

## Troubleshooting

### Error: "railway: command not found"
**Solution:** Install Railway CLI
```bash
npm i -g @railway/cli
railway login
railway link
```

### Error: "pg_dump: command not found"
**Solution:** Install PostgreSQL client tools
- **Mac:** `brew install postgresql`
- **Ubuntu/Debian:** `sudo apt-get install postgresql-client`
- **Windows:** Download from postgresql.org

### Error: "Connection refused" or "Database not found"
**Solution:** 
1. Check Railway dashboard for DATABASE_URL
2. Verify your project is linked: `railway status`
3. Try: `railway variables` to see if DATABASE_URL is set

### Error: "Permission denied"
**Solution:** Ensure you have write permissions in the current directory

### Migration runs but shows 0 users
**Possible causes:**
- No ServerUser records exist (fresh install)
- Database connection issue
- Wrong database selected

**Check:** Run `railway run psql $DATABASE_URL -c "SELECT COUNT(*) FROM \"ServerUser\";"`

---

## Post-Migration Monitoring

For the first 24-48 hours after migration:

1. **Monitor Discord for user reports**
   - Balance discrepancies
   - Betting errors
   - Leaderboard issues

2. **Check logs regularly**
   ```bash
   railway logs
   ```

3. **Verify bet settlements work correctly**
   - Wait for some games to complete
   - Check that balances update properly

4. **Keep the backup file for at least 1 week**
   - Don't delete `backup_*.sql` files immediately
   - Store them safely in case rollback is needed

---

## Success Checklist

- [ ] Database backup created and verified
- [ ] Migration script ran successfully
- [ ] No errors in migration output
- [ ] Code built successfully
- [ ] Deployed to Railway
- [ ] `/balance` shows global balance
- [ ] `/bet` works correctly
- [ ] `/leaderboard` displays properly
- [ ] `/history` shows bets
- [ ] `/record` shows stats
- [ ] No user complaints after 24 hours

---

## Need Help?

If you encounter issues:
1. Check the error message carefully
2. Review the troubleshooting section above
3. Verify your backup exists before attempting fixes
4. Check Railway logs: `railway logs`
5. Test database connection: `railway run psql $DATABASE_URL -c "SELECT 1;"`

Remember: **Always keep your backup file until you're 100% confident the migration succeeded!**
