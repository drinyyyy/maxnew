# Max Discord Bot

## Deploy on Railway

1. Push these files to a GitHub repo.
2. Railway → New Project → Deploy from GitHub → pick the repo.
3. Variables tab → add:
   - `DISCORD_BOT_TOKEN`
   - `GEMINI_API_KEY` (free at https://aistudio.google.com/apikey)
4. Save. Railway auto-builds and runs. No PORT needed.

## Discord setup

- Developer Portal → Bot → enable PRESENCE, SERVER MEMBERS, MESSAGE CONTENT intents.
- Invite with: Manage Channels, Manage Roles, Send Messages, Read Message History, Use Slash Commands.
- Create a `VIP` role and put the bot's role above it.
