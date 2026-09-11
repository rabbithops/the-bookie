# Admin Dashboard Setup Guide

This guide explains how to set up and use the admin dashboard for broadcasting announcements to all servers.

## Overview

The admin dashboard allows you to create and send richly formatted announcements to all servers the bot is in, with full Discord embed support including:
- Custom titles and descriptions
- Color customization
- Multiple fields
- Images and thumbnails
- Live preview before sending
- Announcement history

## Architecture

### Bot API (thebookie repo)
- Express API server running on port 3001 (configurable)
- Discord OAuth verification
- JWT token authentication
- Announcement creation and broadcasting
- Database storage of announcement history

### Website Admin Panel (thebookie-web repo)
- Admin page at `/admin`
- Discord OAuth login
- Rich text announcement composer
- Live Discord embed preview
- API integration with bot

## Bot Setup (Current Repo)

### 1. Environment Variables

Add these to your `.env` file:

```env
# Admin API Configuration
API_PORT=3001
JWT_SECRET=your_random_secret_key_here_change_this
BOT_OWNER_DISCORD_ID=your_discord_user_id_here
WEBSITE_URL=http://localhost:4321  # Use https://thebookie.bot for production

# Discord OAuth (get from Discord Developer Portal)
DISCORD_CLIENT_SECRET=your_discord_client_secret_here
```

**Note:** The API now accepts requests from both `http://localhost:4321` (development) and `https://thebookie.bot` (production) by default. You can set `WEBSITE_URL` to add additional origins if needed.

**Important:**
- `JWT_SECRET`: Generate a strong random string (e.g., use `openssl rand -base64 32`)
- `BOT_OWNER_DISCORD_ID`: Your Discord user ID (right-click your profile → Copy User ID)
- `DISCORD_CLIENT_SECRET`: From Discord Developer Portal → OAuth2 section
- `WEBSITE_URL`: Update to your production URL when deploying

### 2. Discord Developer Portal Setup

1. Go to https://discord.com/developers/applications
2. Select your bot application
3. Go to **OAuth2** section
4. Add redirect URL: `http://localhost:4321/api/auth/callback` (and production URL)
5. Copy the **Client Secret** to your `.env` file

### 3. Database Migration

The Announcement table has already been created. If you need to run it again:

```bash
npx prisma migrate dev
```

### 4. Start the Bot

```bash
npm run dev
```

You should see:
```
✓ Database connected
✓ API server running on port 3001
```

## API Endpoints

### POST /api/auth/verify
Verifies Discord user and issues JWT token.

**Request:**
```json
{
  "discordId": "123456789",
  "username": "YourUsername"
}
```

**Response:**
```json
{
  "token": "jwt_token_here",
  "user": {
    "id": "123456789",
    "username": "YourUsername"
  }
}
```

### POST /api/announcements
Creates and broadcasts announcement (requires JWT token).

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Request:**
```json
{
  "title": "🎉 Announcement Title",
  "description": "Your announcement text here",
  "color": "#3498db",
  "fields": [
    {
      "name": "Field Name",
      "value": "Field value",
      "inline": false
    }
  ],
  "thumbnail": "https://example.com/image.png",
  "image": "https://example.com/banner.png",
  "footer": "The Bookie"
}
```

**Response:**
```json
{
  "success": true,
  "announcement": {
    "id": "uuid",
    "serversReached": 5,
    "serversFailed": 0
  }
}
```

### GET /api/announcements
Retrieves announcement history (requires JWT token).

**Query Parameters:**
- `limit`: Number of announcements to return (default: 20)
- `offset`: Pagination offset (default: 0)

**Response:**
```json
{
  "announcements": [...],
  "pagination": {
    "total": 50,
    "limit": 20,
    "offset": 0,
    "hasMore": true
  }
}
```

## Website Setup (thebookie-web repo)

### Next Steps

You'll need to implement the following in your Astro website:

1. **Discord OAuth Integration**
   - Create `/api/auth/discord` endpoint
   - Handle OAuth callback
   - Store JWT token in session/localStorage

2. **Admin Page** (`/admin`)
   - Protected route (requires authentication)
   - Announcement composer form
   - Live Discord embed preview
   - Send button that calls bot API

3. **Components Needed**
   - `DiscordLoginButton.astro` - OAuth login
   - `AnnouncementComposer.astro` - Form for creating announcements
   - `DiscordEmbedPreview.astro` - Live preview of how embed will look
   - `AnnouncementHistory.astro` - List of past announcements

### Example Astro API Route

Create `src/pages/api/auth/discord.ts`:

```typescript
import type { APIRoute } from 'astro';

export const GET: APIRoute = async ({ redirect }) => {
  const clientId = import.meta.env.DISCORD_CLIENT_ID;
  const redirectUri = `${import.meta.env.PUBLIC_SITE_URL}/api/auth/callback`;
  
  const authUrl = `https://discord.com/api/oauth2/authorize?client_id=${clientId}&redirect_uri=${encodeURIComponent(redirectUri)}&response_type=code&scope=identify`;
  
  return redirect(authUrl);
};
```

### Example Admin Page

Create `src/pages/admin.astro`:

```astro
---
// Check if user is authenticated
const token = Astro.cookies.get('auth_token')?.value;
if (!token) {
  return Astro.redirect('/api/auth/discord');
}
---

<html>
  <head>
    <title>Admin Dashboard - The Bookie</title>
  </head>
  <body>
    <h1>Announcement Dashboard</h1>
    <AnnouncementComposer token={token} />
    <AnnouncementHistory token={token} />
  </body>
</html>
```

## Security Considerations

1. **JWT Secret**: Use a strong, random secret key
2. **HTTPS**: Always use HTTPS in production
3. **CORS**: The API only accepts requests from your website URL
4. **Owner Verification**: Only the bot owner (your Discord ID) can access the admin panel
5. **Token Expiration**: JWT tokens expire after 7 days

## Testing

### Test the API Locally

1. Start the bot: `npm run dev`
2. Test health endpoint:
   ```bash
   curl http://localhost:3001/api/health
   ```

3. Test authentication (replace with your Discord ID):
   ```bash
   curl -X POST http://localhost:3001/api/auth/verify \
     -H "Content-Type: application/json" \
     -d '{"discordId":"YOUR_DISCORD_ID","username":"YourName"}'
   ```

4. Test announcement creation (use token from step 3):
   ```bash
   curl -X POST http://localhost:3001/api/announcements \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_JWT_TOKEN" \
     -d '{
       "title": "Test Announcement",
       "description": "This is a test",
       "color": "#3498db"
     }'
   ```

## Troubleshooting

### API Server Not Starting
- Check if port 3001 is already in use
- Verify all environment variables are set
- Check bot logs for errors

### Authentication Failing
- Verify `BOT_OWNER_DISCORD_ID` matches your Discord user ID
- Check JWT_SECRET is set
- Ensure Discord OAuth is configured correctly

### Announcements Not Sending
- Verify bot has permission to send messages in betting channels
- Check bot logs for specific server errors
- Ensure betting channels exist in servers

## Production Deployment

1. Update environment variables:
   ```env
   WEBSITE_URL=https://thebookie.bot
   API_PORT=3001
   NODE_ENV=production
   ```

2. Set up reverse proxy (nginx/caddy) if needed
3. Use process manager (PM2) to keep bot running
4. Enable HTTPS for both bot API and website
5. Set up monitoring and logging

## Support

For issues or questions:
1. Check bot logs for errors
2. Verify all environment variables are correct
3. Test API endpoints individually
4. Review Discord Developer Portal settings
