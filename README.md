# 🛡️ Compact Discord Moderation Bot

A production-ready, secure, and modular Discord moderation bot built with **discord.js v14**.

## ✨ Features

- **Slash Commands Only**: Modern interaction system.
- **Admin Control Panel**: Interactive `/panel` command with buttons.
- **Advanced Role Management**:
    - Give/Remove roles for one user.
    - Give/Remove roles for multiple users (Bulk selection).
    - Give/Remove roles for **everyone** in the server.
- **Moderation Tools**:
    - Ban, Kick, and Timeout with interactive modals for reasons and durations.
- **Security First**:
    - Hardcoded **OWNER_ID** check to prevent unauthorized access.
    - Role hierarchy checks (prevent bot from giving roles higher than itself).
    - Self-moderation and owner-moderation protection.

## 🚀 Setup Instructions

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v16.11.0 or higher)
- A Discord Bot Token (from [Discord Developer Portal](https://discord.com/developers/applications))

### 2. Installation
Clone or download this folder, then open your terminal in the project directory:

```bash
npm install
```

### 3. Configuration
1. Open `src/config.js` and set your **OWNER_ID**:
   ```javascript
   OWNER_ID: "YOUR_DISCORD_USER_ID"
   ```
2. Create a `.env` file in the root directory (or rename `.env.example`) and fill in your credentials:
   ```env
   TOKEN=your_bot_token_here
   CLIENT_ID=your_bot_client_id_here
   GUILD_ID=your_development_server_id_here
   ```

### 4. Deploy Commands
Register the slash commands to your Discord server:

```bash
npm run deploy
```

### 5. Start the Bot
```bash
npm start
```

## 🛠️ Usage
- Type `/panel` in your server to open the moderation dashboard.
- Only the user with the ID matching `OWNER_ID` will be able to interact with the bot.

## 📁 Project Structure
- `src/index.js`: Entry point, client setup, security middleware, and interaction handling.
- `src/deploy-commands.js`: Script to register slash commands.
- `src/config.js`: Configuration and constants.
- `src/commands/panel.js`: Main command containing all UI and moderation logic.
