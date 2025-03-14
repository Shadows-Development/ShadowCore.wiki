# Getting Started with ShadowCore

Welcome to the getting started guide for **ShadowCore**! This section will walk you through the basic setup and configuration to help you get your first bot running using the ShadowCore framework.

## Prerequisites

Before you start, you need the following:

- **Node.js**: Version 16 or higher.
- **npm**: Package manager that comes with Node.js.
- **A Discord bot token**: If you don't have one yet, you can create a bot and get your token [here](https://discord.com/developers/applications).

## Step 1: Install ShadowCore

Start by installing **ShadowCore** via npm. Run the following command in your project directory:

```bash
npm install shadow-core
```

## Step 2: Set Up Your First Bot
Create a new file (e.g., `index.ts`) and set up your bot using the `Bot` class from ShadowCore. Here's an example:
```ts
import { Bot } from "shadow-core";
import { GatewayIntentBits } from "discord.js";

// Replace with your bot's token
const token = "YOUR_BOT_TOKEN";

// Initialize the bot
export const bot = new Bot(
  token,
  [GatewayIntentBits.Guilds, GatewayIntentBits.GuildMessages, GatewayIntentBits.MessageContent],
  false // Debug mode disabled
);

// Log when the bot is ready
bot.getClient().once("ready", () => {
    console.log(`✅ Logged in as ${bot.getClient().user?.tag}`);
    bot.getCommandManager().registerCommands("GUILD_ID");
});
```

## Step 3: Register Commands
Create a `/commands/` folder and organize your commands in different categories (e.g., `general`, `admin`, `moderation`). Each command should be in its own file and export a command object.

For example, create a simple `ping.ts` command inside `/commands/general/`:
```ts
import { Command } from "shadow-core";

export default new Command({
    name: "ping",
    description: "Replies with Pong!",
    run: async (interaction) => {
        await interaction.reply("🏓 Pong!");
    },
});
```
This command replies with "🏓 Pong!" when executed.

## Step 4: Run Your Bot
Once you have everything set up, run your bot with the following command:
```bash
npx ts-node src/index.ts
```
Your bot should log in and be ready to respond to commands. Try the `/ping` command in Discord, and it will reply with "🏓 Pong!".

***
Now your bot is up and running with ShadowCore! From here, you can start exploring more features like dynamic buttons, menus, and middleware to enhance your bot.