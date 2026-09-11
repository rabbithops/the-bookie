# Fix: Database Connection Error

## Problem
The error `could not translate host name "postgres.railway.internal"` means you're trying to use Railway's internal database URL from your local machine, which won't work.

## Solution: Get the Public Database URL

### Option 1: Use Railway Dashboard (Recommended)

1. Go to your Railway project dashboard
2. Click on your **PostgreSQL** service
3. Go to the **Variables** tab
4. Look for these variables:
   - `PGHOST` (should be a public hostname like `postgres.railway.app` or similar)
   - `PGPORT` (usually 5432)
   - `PGDATABASE`
   - `PGUSER`
   - `PGPASSWORD`

5. Construct the public URL:
   ```
   postgresql://PGUSER:PGPASSWORD@PGHOST:PGPORT/PGDATABASE
   ```

6. Or look for `DATABASE_URL` - if it contains `.railway.internal`, you need the public one

### Option 2: Use Railway CLI to Get Public URL

```bash
# Get all variables
railway variables

# Look for DATABASE_PUBLIC_URL or similar
# If not available, construct it from the individual variables
```

### Option 3: Create Public URL in Railway

1. Go to your PostgreSQL service in Railway
2. Click **Settings**
3. Under **Networking**, enable **Public Networking**
4. Copy the new public connection string

---

## Running the Migration with Public URL

Once you have the public DATABASE_URL:

### Method 1: Set it temporarily in your terminal

```bash
# Replace with your actual public URL
export DATABASE_URL="postgresql://user:password@postgres.railway.app:5432/railway"

# Now run the backup
pg_dump $DATABASE_URL > backup_before_migration_$(date +%Y%m%d_%H%M%S).sql

# And the migration
npx ts-node src/scripts/migrateToGlobalBalance.ts
```

### Method 2: Update your local .env file temporarily

1. Open `.env` file
2. Replace the DATABASE_URL with the public one
3. Run the commands:
   ```bash
   pg_dump $DATABASE_URL > backup_before_migration_$(date +%Y%m%d_%H%M%S).sql
   npx ts-node src/scripts/migrateToGlobalBalance.ts
   ```
4. **Important:** Don't commit the public URL to git!

### Method 3: Run directly on Railway (Safest)

Instead of running locally, you can run the migration directly on Railway:

```bash
# This runs the migration in Railway's environment where internal URLs work
railway run npx ts-node src/scripts/migrateToGlobalBalance.ts
```

**For backup, you'll need the public URL:**
```bash
# Get public URL from Railway dashboard, then:
pg_dump "postgresql://user:pass@postgres.railway.app:5432/db" > backup.sql
```

---

## Recommended Approach

**Best practice:** Use Method 3 for migration, Method 1 for backup

1. **Backup using public URL:**
   ```bash
   # Get public URL from Railway dashboard
   pg_dump "postgresql://your-public-url-here" > backup_$(date +%Y%m%d_%H%M%S).sql
   ```

2. **Run migration on Railway:**
   ```bash
   railway run npx ts-node src/scripts/migrateToGlobalBalance.ts
   ```

This way:
- Backup is saved locally (safe)
- Migration runs in Railway's environment (has access to internal network)
- No need to expose database publicly if you don't want to

---

## Security Note

If you enable public networking for the database:
- Make sure to use strong passwords
- Consider IP whitelisting if Railway supports it
- Disable public access after migration if not needed
- Never commit public URLs to version control

---

## Quick Fix Command

Try this single command that runs the migration directly on Railway:

```bash
railway run npx ts-node src/scripts/migrateToGlobalBalance.ts
```

For the backup, you'll need to get the public URL from Railway dashboard first.
