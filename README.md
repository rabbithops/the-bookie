# The Bookie Discord Bot

The Bookie - A Discord bot that tracks community sports bets, automatically resolves outcomes, and maintains user statistics.

## Features

- 🎯 **Easy Bet Creation** - Interactive slash commands for placing bets
- 🤖 **Auto-Resolution** - Automatically checks game results and settles bets
- 📊 **Stats & Leaderboards** - Track win rates, ROI, and compete with friends
- 💰 **Virtual Currency** - Track bets using "Units" (customizable starting balance)
- 🏈 **Multi-Sport Support** - NFL, NBA, MLB, NHL
- 💬 **Community Features** - Reactions, threads, and social betting

## Tech Stack

- **Backend**: Node.js + TypeScript
- **Discord**: Discord.js v14
- **Database**: PostgreSQL + Prisma ORM
- **Sports Data**: The Odds API
- **Hosting**: Railway.app / Render.com

## Setup

### Prerequisites

- Node.js 18+ installed
- PostgreSQL database (local or cloud)
- Discord Bot Token
- The Odds API key (free tier available)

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
   - Send Messages
   - Embed Links
   - Read Message History
   - Add Reactions
   - Use Slash Commands
9. Use the generated URL to invite the bot to your server

## Commands

- `/bet` - Place a new bet
- `/record [@user]` - View betting record
- `/leaderboard` - View server leaderboard
- `/config` - Configure bot settings (admin only)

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
│   ├── events/         # Discord event handlers
│   ├── services/       # Business logic
│   ├── jobs/           # Scheduled tasks
│   ├── utils/          # Helper functions
│   ├── types/          # TypeScript types
│   └── index.ts        # Entry point
├── prisma/
│   └── schema.prisma   # Database schema
└── package.json
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - see LICENSE file for details

## Support

For issues and questions, please open an issue on GitHub or contact the maintainers.
