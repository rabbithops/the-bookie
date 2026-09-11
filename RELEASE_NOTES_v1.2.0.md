# v1.2.0 - Feature Expansion & UX Improvements

## 🎉 New Features

### NCAA Sports Support
- **Added NCAA Football and NCAA Basketball** betting support
- Expands betting options beyond professional leagues
- Full integration with The Odds API for college sports

### Admin Dashboard & Broadcasting
- **New Admin Dashboard API** with Express server
- **`/broadcast` command** for server-wide announcements
- JWT authentication for secure admin access
- CORS support for web dashboard integration
- Supports both local development and production URLs

### Enhanced Weekly Recap
- **`/weeklyrecap` command** for manual recap triggers
- **50+ randomized messages** for variety and entertainment
- Different variations for winners, losers, biggest wins/losses
- 6 intro messages and 10 outro comments
- Server-specific filtering for multi-server bots

## ✨ Improvements

### Better Bet Confirmations
- **Condensed embed layout** from 6 fields to 2-3 fields
- **Potential winnings display** (To Win: X units)
- **Sport-specific emojis** (🏈 NFL, 🏀 NBA, ⚾ MLB, 🏒 NHL, 🏈 NCAAF, 🏀 NCAAB)
- Cleaner game info in description format
- More intuitive and visually appealing

### Configuration & Maintenance
- **Centralized channel name configuration** with shared constants
- **Complete rebranding** from 'Casino' to 'The Bookie'
- Updated README with all current features and commands
- Improved documentation across the board

## 🐛 Bug Fixes

- **Fixed timezone display** to show EST consistently
- **Fixed weekly recap channel detection** for reliable posting
- **Fixed server stats query** to use ServerUser relationship correctly
- **Updated CORS configuration** to support both dev and production environments

## 📋 Technical Details

### Files Modified
- `src/api/server.ts` - New Express API server
- `src/commands/broadcast.ts` - New broadcast command
- `src/commands/weeklyrecap.ts` - Manual trigger and randomized messages
- `src/commands/bet.ts` - Improved confirmation layout
- `src/services/oddsService.ts` - NCAA sports support
- `src/utils/constants.ts` - Centralized configuration
- `src/utils/embedBuilder.ts` - Sport emojis and formatting
- Multiple files - Branding updates and bug fixes

### New Commands
- `/broadcast <message>` - Send announcements to all servers (admin only)
- `/weeklyrecap` - Manually trigger weekly recap in current channel

### API Endpoints
- `POST /api/broadcast` - Broadcast messages via admin dashboard
- JWT authentication required
- CORS enabled for localhost:4321 and thebookie.bot

## 🚀 Upgrade Notes

1. Pull the latest code
2. Run `npm install` to ensure dependencies are up to date
3. Update your `.env` file with new variables if using the admin dashboard:
   - `JWT_SECRET` - Secret key for JWT tokens
   - `WEBSITE_URL` - Your dashboard URL (optional, defaults to localhost:4321)
4. Restart your bot

No breaking changes. All existing functionality remains intact.

## 📊 Impact

- **Expanded betting options** with NCAA sports
- **Better user experience** with improved confirmations and variety
- **Enhanced admin capabilities** with broadcasting and dashboard
- **More reliable** with bug fixes and improved configuration
- **Better maintainability** with centralized constants and updated docs

---

**Full Changelog**: [v1.1.0...v1.2.0](https://github.com/rabbithops/the-bookie/compare/v1.1.0...v1.2.0)
