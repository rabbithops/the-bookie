# The Bookie Discord Bot

The Bookie - A Discord bot that tracks community sports bets, automatically resolves outcomes, and maintains user statistics with a healthy dose of trash talk.

## Features

- 🎯 **Easy Bet Creation** - Interactive slash commands with live odds from The Odds API
- 🤖 **Auto-Resolution** - Automatically checks game results every 30 minutes and settles bets
- 📊 **Stats & Leaderboards** - Track win rates, profit/loss, streaks, and compete with friends
- 💰 **Virtual Currency** - Track bets using "Units" (customizable starting balance per server)
- 🏈 **Multi-Sport Support** - NFL, NBA, MLB, NHL, NCAA Football, NCAA Basketball
- 🐑 **Tail & Fade System** - React with 👍 to copy bets or 👎 to bet against others
- 💬 **Bet Threads** - Automatic discussion threads for each bet
- 📅 **Weekly Recaps** - Automated Sunday summaries with winners, losers, and roasts
- 🔥 **Streak Tracking** - Automatic notifications for hot and cold streaks
- 🏢 **Multi-Server Support** - Separate economies and stats for each Discord server

## Tech Stack

- **Backend**: Node.js + TypeScript
- **Discord**: Discord.js v14
- **Database**: PostgreSQL + Prisma ORM
- **Sports Data**: The Odds API
- **Scheduling**: node-cron
- **Hosting**: Railway.app / Render.com

## Setup

### Prerequisites

- Node.js 18+ installed
- PostgreSQL database (local or cloud)
- Discord Bot Token
- The Odds API key (free tier available at https://the-odds-api.com)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/the-bookie.git
cd the-bookie
```

2. Install dependencies:
```bash
npm install
```

3. Copy `.env.example` to `.env` and fill in your credentials:
```bash
cp .env.example .env
```

4. Set up the database:
```bash
npm run db:push
npm run db:generate
```

5. Start the bot in development mode:
```bash
npm run dev
```

## Environment Variables

```env
DISCORD_TOKEN=your_discord_bot_token
DISCORD_CLIENT_ID=your_discord_client_id
DATABASE_URL=postgresql://user:password@localhost:5432/thebookie
ODDS_API_KEY=your_odds_api_key
STARTING_UNITS=1000
```

## Discord Bot Setup

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a new application
3. Go to "Bot" section and create a bot
4. Copy the bot token to your `.env` file
5. Enable these Privileged Gateway Intents:
   - Server Members Intent
   - Message Content Intent
6. Go to "OAuth2" > "URL Generator"
7. Select scopes: `bot`, `applications.commands`
8. Select bot permissions:
   - Manage Channels
   - Send Messages
   - Embed Links
   - Read Message History
   - Add Reactions
   - Manage Messages
   - Create Public Threads
   - Send Messages in Threads
   - Manage Threads
   - Use Slash Commands
9. Use the generated URL to invite the bot to your server

## Commands

### Core Betting Commands

**`/bet`** - Place a new bet on an upcoming game
- **Interactive Mode:** Select from live games with real-time odds
  - Choose sport (NFL, NBA, MLB, NHL, NCAA Football, NCAA Basketball)
  - Select game from upcoming matchups
  - Pick bet type (Spread, Moneyline, Total)
  - Choose your pick
  - Set stake amount
- **Manual Mode:** Enter custom matchup, pick, and odds
  - Useful for prop bets or when odds aren't available
  - Example: `/bet sport:NFL stake:50 matchup:"Chiefs vs Bills" pick:"Chiefs -3.5" odds:-110`

**`/cancel`** - Cancel a pending bet
- Refunds your stake for bets that haven't started yet
- Cannot cancel bets for games that have already begun

### Account Management

**`/balance [@user]`** - Check unit balance
- View available units, at-risk units, and total balance
- See pending bet count and net profit/loss
- Optional: Check another user's balance

**`/record [@user]`** - View betting record and statistics
- Win/Loss/Push record with win rate percentage
- Total units wagered and net profit/loss
- Current streak (wins or losses)
- Longest win and loss streaks
- Optional: Check another user's record

### History & Tracking

**`/history [sport] [status]`** - View recent betting activity
- Shows last 10 bets with full details
- Optional filters:
  - `sport` - Filter by specific sport
  - `status` - Filter by bet status (pending/won/lost/push)

**`/leaderboard [sort]`** - View server rankings
- Default: Sorted by profit (net units won/lost)
- Optional sort options:
  - `profit` - Total profit/loss
  - `winrate` - Win percentage
  - `volume` - Total units wagered
- Shows top 10 users in your server

### Admin Commands

**`/checkresults`** - Manually check for game results (Admin only)
- Forces an immediate check of all pending bets
- Updates bet statuses and user balances
- Useful for testing or when automatic checks are delayed

**`/settle`** - Manually settle a bet (Admin only)
- Force settle a specific bet with custom result
- Parameters:
  - `bet_id` - The bet ID to settle
  - `result` - Won, Lost, or Push
  - `score` - Optional final score for reference
- Used for manual intervention when automatic settlement fails

**`/weeklyrecap`** - Trigger weekly recap manually (Admin only)
- Generates and posts the weekly betting summary
- Shows top winners, biggest losers, and server stats
- Normally runs automatically every Sunday at 8 PM UTC

## Automatic Features

### Weekly Recaps (Sundays at 8 PM UTC)
- 🏆 Top 3 winners with profit and roasts
- 💀 Bottom 3 losers with losses and roasts
- 💰 Biggest win of the week
- 🔥 Biggest loss of the week
- 📊 Server statistics (total bets, win rate, popular sports)

### Result Checking (Every 30 minutes)
- Automatically fetches game results from The Odds API
- Settles completed bets and updates user balances
- Sends DM notifications to users about settled bets
- Updates Discord embeds with final results

### Streak Notifications
- 🔥 Hot streaks (5+ consecutive wins)
- 💀 Cold streaks (5+ consecutive losses)
- Posted automatically to the betting channel
- Includes personalized roasts and encouragement

### Tail & Fade System
- React with 👍 to tail (copy someone's bet)
- React with 👎 to fade (bet opposite)
- Automatically creates matching bets
- Tracks who tailed/faded each bet
- React with 🧾 to view bet details

## Development

```bash
# Run in development mode with hot reload
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Open Prisma Studio (database GUI)
npm run db:studio
```

## Database Migrations

```bash
# Create a new migration
npm run db:migrate

# Push schema changes without migration
npm run db:push

# Generate Prisma Client
npm run db:generate
```

## Project Structure

```
the-bookie/
├── src/
│   ├── commands/       # Slash command handlers
│   │   ├── bet.ts
│   │   ├── balance.ts
│   │   ├── record.ts
│   │   ├── history.ts
│   │   ├── leaderboard.ts
│   │   ├── cancel.ts
│   │   ├── checkresults.ts
│   │   ├── settle.ts
│   │   └── weeklyrecap.ts
│   ├── events/         # Discord event handlers
│   │   ├── ready.ts
│   │   ├── interactionCreate.ts
│   │   ├── messageReactionAdd.ts
│   │   └── guildCreate.ts
│   ├── services/       # Business logic
│   │   ├── betService.ts
│   │   ├── oddsService.ts
│   │   └── resultService.ts
│   ├── jobs/           # Scheduled tasks
│   │   ├── checkResults.ts
│   │   └── weeklyRecap.ts
│   ├── utils/          # Helper functions
│   │   ├── config.ts
│   │   ├── database.ts
│   │   ├── embedBuilder.ts
│   │   ├── betParser.ts
│   │   ├── gameCache.ts
│   │   ├── threadManager.ts
│   │   └── constants.ts
│   ├── types/          # TypeScript types
│   │   └── index.ts
│   └── index.ts        # Entry point
├── prisma/
│   └── schema.prisma   # Database schema
└── package.json
```

## Supported Sports & Seasons

- **NFL** - September to February
- **NBA** - October to June
- **MLB** - March to October
- **NHL** - October to June
- **NCAA Football** - August to January
- **NCAA Basketball** - November to April

## API Usage & Caching

The bot implements intelligent caching to minimize API calls:
- Game odds cached for 5 minutes
- Scores cached for 10 minutes
- Automatic cache clearing every 6 hours
- Pre-fetches scores by sport to batch API calls

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Development Guidelines
- Follow TypeScript best practices
- Add JSDoc comments for public functions
- Test commands thoroughly before submitting
- Update documentation for new features

## License

MIT License - see LICENSE file for details

## Support

For issues and questions:
- Open an issue on GitHub
- Check existing documentation in the `/docs` folder
- Contact the maintainers

## Acknowledgments

- Sports data provided by [The Odds API](https://the-odds-api.com)
- Built with [Discord.js](https://discord.js.org)
- Database powered by [Prisma](https://www.prisma.io)
