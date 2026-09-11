# Production Deployment Guide

This guide will help you deploy The Bookie bot and admin website to production.

## Prerequisites

- Railway.app account (for bot hosting)
- Vercel account (for website hosting)
- Domain name (optional, for custom URL)
- All environment variables ready

## Part 1: Deploy the Bot to Railway

### 1. Prepare Your Repository

Ensure your latest changes are committed and pushed:
```bash
git add -A
git commit -m "Prepare for production deployment"
git push
```

### 2. Create Railway Project

1. Go to [Railway.app](https://railway.app)
2. Click "New Project"
3. Select "Deploy from GitHub repo"
4. Choose your `thebookie` repository
5. Railway will auto-detect Node.js and start building

### 3. Configure Environment Variables

In Railway dashboard, go to your project → Variables tab and add:

```env
# Discord Bot Configuration
DISCORD_TOKEN=your_production_discord_token
DISCORD_CLIENT_ID=your_discord_client_id
DISCORD_CLIENT_SECRET=your_discord_client_secret

# Database (Railway will provide this)
DATABASE_URL=postgresql://...

# The Odds API
ODDS_API_KEY=your_odds_api_key

# Bot Configuration
STARTING_UNITS=1000
NODE_ENV=production

# API Configuration
API_PORT=3001
JWT_SECRET=your_secure_jwt_secret
BOT_OWNER_DISCORD_ID=your_discord_user_id

# Website URL (update after deploying website)
WEBSITE_URL=https://your-domain.vercel.app
```

### 4. Add PostgreSQL Database

1. In Railway dashboard, click "New" → "Database" → "PostgreSQL"
2. Railway will automatically set `DATABASE_URL` environment variable
3. The bot will connect automatically

### 5. Deploy

1. Railway will automatically deploy on every push to `master`
2. Check the deployment logs for any errors
3. Once deployed, note your Railway app URL (e.g., `https://thebookie-production.up.railway.app`)

### 6. Update Bot API URL

Your bot's API will be accessible at:
```
https://your-railway-app.up.railway.app
```

## Part 2: Deploy Admin Website to Vercel

### 1. Prepare Website Repository

If your website is in a separate repo, ensure it's pushed. If it's in the same repo:

```bash
cd ../thebookie-web
```

### 2. Create Vercel Project

1. Go to [Vercel.com](https://vercel.com)
2. Click "Add New" → "Project"
3. Import your repository
4. Configure:
   - **Framework Preset:** Astro
   - **Root Directory:** `thebookie-web` (if in monorepo)
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`

### 3. Configure Environment Variables

In Vercel dashboard → Settings → Environment Variables:

```env
# Bot API URL (from Railway)
PUBLIC_BOT_API_URL=https://your-railway-app.up.railway.app

# Discord OAuth (same as bot)
DISCORD_CLIENT_ID=your_discord_client_id
DISCORD_CLIENT_SECRET=your_discord_client_secret

# JWT Secret (same as bot)
JWT_SECRET=your_secure_jwt_secret

# Bot Owner ID (same as bot)
BOT_OWNER_DISCORD_ID=your_discord_user_id
```

### 4. Update API CORS Settings

Update `src/api/server.ts` in your bot to allow your Vercel domain:

```typescript
app.use(cors({
  origin: [
    'http://localhost:4321',
    'https://your-domain.vercel.app',  // Add your Vercel URL
    process.env.WEBSITE_URL || 'http://localhost:4321'
  ].filter((url, index, self) => self.indexOf(url) === index),
  credentials: true,
}));
```

Commit and push this change.

### 5. Update Discord OAuth Redirect

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Select your application
3. Go to OAuth2 → Redirects
4. Add: `https://your-domain.vercel.app/api/auth/callback`

### 6. Deploy

1. Vercel will automatically deploy
2. Your website will be live at `https://your-project.vercel.app`
3. You can add a custom domain in Vercel settings

## Part 3: Update Environment Variables

### Update Bot's WEBSITE_URL

In Railway dashboard, update:
```env
WEBSITE_URL=https://your-domain.vercel.app
```

### Update Website's API URL

In Vercel dashboard, update:
```env
PUBLIC_BOT_API_URL=https://your-railway-app.up.railway.app
```

## Part 4: Final Configuration

### 1. Update API Endpoints in Website

If you hardcoded any API URLs, update them to use environment variables:

```typescript
// Instead of:
const response = await fetch('http://localhost:3001/api/servers', ...)

// Use:
const response = await fetch(`${import.meta.env.PUBLIC_BOT_API_URL}/api/servers`, ...)
```

### 2. Test Everything

1. **Bot Commands:**
   - `/bet` - Place a test bet
   - `/balance` - Check balance
   - `/leaderboard` - View leaderboard

2. **Admin Website:**
   - Visit `https://your-domain.vercel.app/admin`
   - Login with Discord
   - Test announcements tab
   - Test servers tab
   - Try removing bot from a test server

3. **Automatic Features:**
   - Wait for auto-result checking (every 30 min)
   - Check weekly recap (Mondays at 11:45 PM EST)

## Part 5: Monitoring & Maintenance

### Railway Monitoring

1. Check deployment logs regularly
2. Monitor database usage
3. Set up alerts for errors

### Vercel Monitoring

1. Check deployment logs
2. Monitor function execution
3. Review analytics

### Database Backups

Railway provides automatic backups, but you can also:
```bash
# Export database
pg_dump $DATABASE_URL > backup.sql

# Import database
psql $DATABASE_URL < backup.sql
```

## Troubleshooting

### Bot Not Responding

1. Check Railway logs for errors
2. Verify `DISCORD_TOKEN` is correct
3. Ensure bot has proper permissions in Discord

### Website Can't Connect to Bot

1. Verify `PUBLIC_BOT_API_URL` is correct
2. Check CORS settings in bot
3. Ensure Railway app is running

### Database Connection Issues

1. Check `DATABASE_URL` format
2. Verify Prisma schema is up to date
3. Run migrations: `npx prisma migrate deploy`

### OAuth Not Working

1. Verify redirect URLs in Discord Developer Portal
2. Check `DISCORD_CLIENT_SECRET` matches
3. Ensure `JWT_SECRET` is the same in bot and website

## Security Checklist

- [ ] All environment variables are set correctly
- [ ] JWT_SECRET is strong and unique
- [ ] CORS is configured to only allow your domain
- [ ] Discord bot token is kept secret
- [ ] Database credentials are secure
- [ ] OAuth redirect URLs are correct
- [ ] Bot owner ID is set correctly

## Cost Estimates

### Railway (Bot + Database)
- **Hobby Plan:** $5/month
- Includes 500 hours of runtime
- PostgreSQL database included

### Vercel (Website)
- **Hobby Plan:** Free
- Unlimited deployments
- 100GB bandwidth

### The Odds API
- **Free Tier:** 500 requests/month
- **Paid Plans:** Starting at $10/month

**Total Estimated Cost:** ~$5-15/month

## Support

If you encounter issues:
1. Check Railway and Vercel logs
2. Review this guide
3. Check Discord Developer Portal settings
4. Open an issue on GitHub

## Next Steps

After deployment:
1. Invite bot to your Discord servers
2. Share admin dashboard URL with authorized users
3. Monitor usage and costs
4. Set up custom domain (optional)
5. Configure additional features as needed

---

**Congratulations! Your bot is now live in production! 🎉**
