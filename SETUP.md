# The Bookie Setup Guide

This guide will walk you through setting up The Bookie Discord bot from scratch.

## Prerequisites

Before you begin, make sure you have:

- Node.js 18+ installed
- A Discord account
- A PostgreSQL database (local or cloud)
- The Odds API key (free tier available at https://the-odds-api.com)

## Step 1: Discord Bot Setup

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application" and give it a name (e.g., "The Bookie")
3. Go to the "Bot" section in the left sidebar
4. Click "Add Bot" and confirm
5. Under "Privileged Gateway Intents", enable:
   - Server Members Intent
   - Message Content Intent
6. Click "Reset Token" and copy your bot token (save this securely!)
7. Go to "OAuth2" > "General" and copy your Client ID

## Step 2: Database Setup

### Option A: Local PostgreSQL

1. Install PostgreSQL on your machine
2. Create a new database:
   ```sql
   CREATE DATABASE thebookie;
   ```
3. Your connection string will be:
   ```
   postgresql://username:password@localhost:5432/thebookie
   ```

### Option B: Cloud Database (Railway.app - Recommended)

1. Go to [Railway.app](https://railway.app)
2. Sign up/login with GitHub
3. Click "New Project" > "Provision PostgreSQL"
4. Click on the PostgreSQL service
5. Go to "Connect" tab and copy the "Postgres Connection URL"

## Step 3: Get The Odds API Key

1. Go to [The Odds API](https://the-odds-api.com)
2. Sign up for a free account
3. Copy your API key from the dashboard
4. Free tier includes 500 requests/month

## Step 4: Configure Environment Variables

1. In the project root, copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and fill in your credentials:
   ```env
   DISCORD_TOKEN=your_bot_token_here
   DISCORD_CLIENT_ID=your_client_id_here
   DATABASE_URL=your_postgresql_connection_string
   ODDS_API_KEY=your_odds_api_key_here
   STARTING_UNITS=1000
   ```

## Step 5: Install Dependencies

```bash
npm install
```

## Step 6: Set Up Database

Generate Prisma client and push the schema to your database:

```bash
npm run db:generate
npm run db:push
```

This will create all the necessary tables in your database.

## Step 7: Invite Bot to Your Server

### Method 1: Using OAuth2 URL Generator (Recommended)

1. Go back to Discord Developer Portal
2. Navigate to "OAuth2" in the left sidebar
3. Click on "URL Generator" 
4. Under "SCOPES", check these boxes:
   - ✅ `bot`
   - ✅ `applications.commands`
5. Under "BOT PERMISSIONS" (appears after selecting bot scope), check:
   - ✅ Send Messages
   - ✅ Embed Links
   - ✅ Read Message History
   - ✅ Add Reactions
   - ✅ Use Slash Commands
6. Scroll to the bottom - you'll see a "GENERATED URL"
7. Click "Copy" button next to the URL
8. Paste the URL in your browser and select your server
9. Click "Authorize" and complete the captcha

### Method 2: Manual URL Construction

If the URL Generator isn't working, you can manually create the invite URL:

```
https://discord.com/api/oauth2/authorize?client_id=YOUR_CLIENT_ID&permissions=277025508416&scope=bot%20applications.commands
```

Replace `YOUR_CLIENT_ID` with your actual Client ID from the "OAuth2" > "General" page.

**Permissions value breakdown:**
- 277025508416 = Send Messages + Embed Links + Read Message History + Add Reactions + Use Slash Commands

### Troubleshooting

- **Can't find URL Generator?** Make sure you're in the "OAuth2" section, not "Bot"
- **No permissions showing?** You must select the "bot" scope first
- **URL not working?** Verify your Client ID is correct
- **Bot not appearing in server?** Check that you have "Manage Server" permission

## Step 8: Start the Bot

### Development Mode (with hot reload):
```bash
npm run dev
```

### Production Mode:
```bash
npm run build
npm start
```

## Step 9: Test the Bot

Once the bot is running, you should see:
```
✓ Database connected
✓ Bot is ready! Logged in as The Bookie#1234
✓ Serving 1 server(s)
```

In your Discord server, try these commands:

1. `/bet` - Place a test bet
2. `/record` - View your betting stats
3. `/leaderboard` - View the server leaderboard

## Troubleshooting

### Bot doesn't respond to commands

1. Make sure the bot is online in your server
2. Check that you've enabled the required intents in Discord Developer Portal
3. Verify the bot has proper permissions in your server
4. Check the console for any error messages

### Database connection errors

1. Verify your `DATABASE_URL` is correct
2. Make sure your database is running
3. Check that your IP is whitelisted (for cloud databases)
4. Try running `npm run db:push` again

### TypeScript errors

1. Make sure all dependencies are installed: `npm install`
2. Generate Prisma client: `npm run db:generate`
3. Try deleting `node_modules` and `package-lock.json`, then run `npm install` again

### API rate limits

The free tier of The Odds API has 500 requests/month. To optimize:
- Cache game data when possible
- Only fetch scores for games with pending bets
- Consider upgrading to a paid tier for production use

## Next Steps

### Deploying to Production

For production deployment, consider:

1. **Railway.app** (Recommended - Easy)
   - Connect your GitHub repo
   - Add environment variables
   - Deploy automatically on push

2. **Render.com** (Alternative)
   - Similar to Railway
   - Free tier available

3. **AWS/DigitalOcean** (Advanced)
   - More control but requires more setup
   - Use PM2 for process management

### Adding Auto-Resolution

To enable automatic bet resolution:

1. Implement the scheduled job in `src/jobs/checkResults.ts`
2. Use node-cron to run it every 15-30 minutes
3. The job should:
   - Fetch scores for games with pending bets
   - Determine win/loss/push
   - Update bet status and user balances
   - Update Discord messages with results

### Customization

- Modify `STARTING_UNITS` in `.env` to change starting balance
- Add more sports in `src/services/oddsService.ts`
- Customize embed colors in `src/utils/embedBuilder.ts`
- Add custom reactions or features

## Support

For issues or questions:
- Check the logs in your console
- Review the README.md for additional documentation
- Open an issue on GitHub

## Security Notes

- Never commit your `.env` file
- Keep your Discord bot token secret
- Use environment variables for all sensitive data
- Regularly update dependencies for security patches
