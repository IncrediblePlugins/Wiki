# Usage

Runs the Discord bot and registers Discord slash commands.

The bot module is required for Discord-side features such as `/config`, `/online`, chat forwarding, tickets, events, and Lands Discord channels.

# Setup

You can click on the images to make them larger.

1. Create an application in your [Discord developer portal](https://discord.com/developers/applications). 
2. Required privileged gateway intents: Server Members Intent, Message Content Intent\
   ![Intents](https://i.imgur.com/GhPA0So.png)
3. Required scopes: ``applications.command, bot``\
   ![Scopes](https://i.imgur.com/N7UdnBY.png)
4. The bot needs the following bot permissions: Manage Channels, Manage Roles, Manage Nicknames, Manage Webhooks, Read Messages/View Channels, Send Messages, Manage Messages, Embed Links, Attach Files, Read Message History, Add Reactions\
   ![Permissions](https://i.imgur.com/RjCCYCK.png)\
   Manage Nicknames is missing in the picture. It's only needed for the name sync of the [Linking](Linking.md) module.\
   Alternatively you can use the following URL to add the bot with the required permissions. Replace ``CLIENT_ID`` with your bot's client ID: [Invite Link](https://discord.com/api/oauth2/authorize?client_id=CLIENT_ID&permissions=3087133776&scope=bot+applications.commands)
5. Copy the bot token and paste it at the ``token`` option in DiscordBridge/Modules/bot.yml.
6. Turn off `Public Bot` in the developer portal, so nobody else can add your bot to their own Discord server.
7. Restart the server. Slash commands are registered after the bot logs in.

# Status

Edit `general.status` in DiscordBridge/Modules/bot.yml to choose how Discord displays the status of the bot: `CUSTOM` (only the text), `PLAYING`, `WATCHING` or `LISTENING`. The text is the option `status` in DiscordBridge/Locale/en-US_discord.yml. It can contain PlaceholderAPI placeholders, and `{online}` and `{max}` for the players of all your servers.

If you use [Lands](Lands.md), new Lands announcements are shown as the status for a few minutes. Disable `general.status.lands-announcement` if you don't want this.

# Messages of the Bot

* `general.embed-color` in DiscordBridge/Modules/bot.yml changes the color of the messages.
* `webhooks.default` changes the name and avatar of messages that don't belong to a player, such as server started or Lands announcements.

# Player Count Channel

Shows the amount of online players in the name of a text channel.

1. Execute ``/config set player_count_channel textchannel:<channel>`` in your Discord server. The current name of the channel is replaced.
2. Optional: Edit `player-count` in DiscordBridge/Modules/bot.yml to change the name and how often it's updated. Discord only allows two renames in 10 minutes, so 5 minutes is the minimum.

The bot needs the permission Manage Channels.

# Console Channel

Sends the log of the Minecraft server that runs the bot to a text channel. It's not possible to execute commands from there.

1. Create a channel that only your team can see. The log can contain IP addresses, private messages and the codes for linking an account.
2. Enable the developer mode in Discord, right-click the channel and copy its ID.
3. Paste it at `console.channel-id` in DiscordBridge/Modules/bot.yml.
4. Optional: Change which messages are sent at `console.min-level`. By default, only warnings and errors are sent.
5. Restart the server.

Messages of DiscordBridge itself are never sent, as sending them could cause new ones. To leave out messages of other plugins, add their loggers at `console.exclude-loggers`.

# Multiple Servers

In a Redis setup, only the master DiscordBridge instance should run the bot module. Set `database.redis.master: true` on the bot instance and keep the Bot module disabled on non-bot instances.

Without Redis, each server can run its own bot instance.

# Discord Commands

| Command | What it does |
| --- | --- |
| `/config` | Configures DiscordBridge settings for the current Discord server. |
| `/online` | Shows online Minecraft players. Vanished players are included, also in the player count. |

# Ingame Commands

`/discordbridge invite`\
Get the Discord server invite. Only available if ``invite-url`` is configured in the module config.\
_Permission: discordbridge.command.invite_

# PlaceholderAPI Placeholders
Requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to be installed.

## Format
The format is always as follows: `%discordbridge_module_bot_server_<server>_<placeholder>`\
You need to replace ``<server>`` with the ID of the server. You can retrieve the server ID by enabling the developer mode in Discord.
You can use ``total`` as the server ID to display information for all servers combined, such as the user count on all servers combined.
The ``<placeholder>`` argument needs to be replaced with the specific placeholder.

`%discordbridge_module_bot_server_<server>_members_amount%`\
Returns the amount of members.
Example usage:
* ``%discordbridge_module_bot_server_total_members_amount%`` -> Returns the combined amount of members on all servers.
* ``%discordbridge_module_bot_server_1234567891012131415_members_amount%`` -> Returns the amount of members on the server with the ID ``1234567891012131415``.
  
`%discordbridge_module_bot_server_<server>_boosters_amount%`\
Returns the amount of boosts. A member can boost a server several times.

`%discordbridge_module_bot_server_<server>_boosters_contains_<userId>%`\
Returns whether user with the ID ``<userId>`` has boosted the server or any server if ``<server>`` equals ``total``.

`%discordbridge_module_bot_server_<server>_boosters_contains_<userId>_bool%`\
Returns ``true``, if the user with the ID ``<userId>`` has boosted the server or any server if ``<server>`` equals ``total``. Otherwise, returns ``false``.
