# Admin Commands

Admin commands are for server staff. Do not give these permissions to regular players.

# Minecraft Admin Commands

All of them also require `discordbridge.admin.command`.

| Command | What it does | Permission |
| --- | --- | --- |
| `/discordbridge admin reload` | Reloads configuration and messages. Options marked as requiring restart still need a restart. | `discordbridge.admin.command.reload` |
| `/discordbridge admin about` | Shows plugin information. | `discordbridge.admin.command.about` |
| `/discordbridge admin modules` | Lists enabled DiscordBridge modules. | `discordbridge.admin.command.modules` |
| `/discordbridge admin database backup` | Creates a backup of the database in the folder DiscordBridge/Data/Backups. | `discordbridge.admin.command.database` and `discordbridge.admin.command.database.backup` |
| `/discordbridge admin database restore <backup>` | Replaces all data with a backup and restarts the server. With MySQL and MariaDB, the database has to be empty. | `discordbridge.admin.command.database` and `discordbridge.admin.command.database.restore` |

Backups are also created every day and before an update. Change the time and how many are kept at `database.backup` in config.yml.

## Restore a Backup

With SQLite, execute the command and confirm it. The previous database file is kept.

With MySQL and MariaDB, a backup is only restored into an empty database, so nothing is overwritten by accident:

1. Stop all Minecraft servers that use this database.
2. Rename the tables of DiscordBridge, or delete them if you don't need them anymore. They start with `discordbridge_`, unless you changed `table-prefix` in config.yml.
3. Start one server. DiscordBridge creates new tables.
4. Execute `/discordbridge admin database restore <backup>` on it, and repeat the command with `confirm` as shown in the chat. The server restarts afterwards.
5. Start the other servers.

The `/discord` alias may also be available, depending on your server setup.

# Account Migration

| Command | What it does | Permission |
| --- | --- | --- |
| `/discordbridge account admin migrate discordsrv` | Migrates linked accounts from DiscordSRV. | `discordbridge.admin.command` and `discordbridge.admin.command.migrate` |

Run migrations when the linking module is enabled and the source plugin is installed and up to date.

# Discord Admin Commands

Discord settings are managed with the `/config` slash command in Discord.

| Command | What it does |
| --- | --- |
| `/config set <setting> <value-option>` | Sets a DiscordBridge or ticket setting for the current Discord server. Example: `/config set chat_channel textchannel:#minecraft-chat`. |
| `/config set <setting>` | Removes a setting value, if the setting supports being unset. |
| `/config <collection-setting> add/remove ...` | Adds or removes list entries, such as allowed linking roles or linking role sync rules. |
| `/config type ...` | Manages ticket types. |
| `/config field ...` | Manages ticket form fields. |
| `/config option ...` | Manages the options of ticket form fields that are selection menus. |
| `/config link_allowlist ...` | Manages the domains that links in tickets are allowed to have. |
| `/config info ...` | Manages predefined information requests for tickets. |
| `/config reason ...` | Manages predefined ticket action reasons. |

See [Discord Configuration](Discord-Configuration.md) for the available keys and ticket setup commands.

# Ticket Staff Commands

These commands are registered by the ticket module and are used inside ticket channels.

| Command | What it does |
| --- | --- |
| `/ticket add member:<member>` | Adds a Discord member to the current ticket, if the command is available to the user. |
| `/ticket assign [member]` | Assigns the ticket to a support member, or to yourself if no member is given. Requires the configured support role. |
