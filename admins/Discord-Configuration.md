# Discord Configuration

DiscordBridge stores per-Discord-server settings through the Discord `/config` command.

Run these commands inside your Discord server, not in DMs. They require the Discord permission Administrator, or a [role that you allow](#allow-a-role). Use Discord's autocomplete after `/config set` to select the exact key and value type.

Non-list values are set with `/config set <setting> <value-option>`. For example:

```text
/config set chat_channel textchannel:#minecraft-chat
```

Values can be removed by running the same `/config set <setting>` command without a value.

List values are managed with their own command groups:

```text
/config linking_allowed_roles add role:@Member
/config linking_allowed_roles remove role:@Member
```

# Allow a Role

Members of a role can use `/config` without the Discord permission Administrator. These settings stay limited to administrators:

* `administrator_role`
* `linking_groups`, as it gives ingame groups to players
* ticket types with their fields, options, reasons and predefined info

The bot gives the roles of `linking_roles` and `banned_role` to players. Everyone except the owner of the Discord server can only choose roles that aren't higher than their own highest role. Members who aren't administrators also can't choose roles with the permission Administrator, the role of `administrator_role` or roles used in `linking_groups`.

1. Execute ``/config set administrator_role role:<role>``.
2. Discord hides `/config` from everyone who isn't an administrator. Open the settings of your Discord server, then `Integrations`, select your bot, select `/config` and add the role there.

# Core Settings

| Setting | Command shape | Use it for |
| --- | --- |
| `chat_channel` | `/config set chat_channel textchannel:<channel>` | Channel used by the chat module for Discord-to-Minecraft and Minecraft-to-Discord chat. |
| `event_channel` | `/config set event_channel textchannel:<channel>` | Channel used by the events module for server and player event messages. |
| `player_count_channel` | `/config set player_count_channel textchannel:<channel>` | Channel whose name shows the amount of online players. |

# Linking Settings

| Setting | Command shape | Use it for |
| --- | --- |
| `linking_allowed_roles` | `/config linking_allowed_roles add role:<role>` | Limits account linking to Discord members with one of these roles. Leave empty to allow all members to link. |
| `linking_roles` | `/config linking_roles add ingame_permission:<permission> discord_role:<role>` | Gives Discord roles to linked players based on in-game permissions. |
| `linking_groups` | `/config linking_groups add discord_role:<role> ingame_group:<group>` | Gives LuckPerms groups in Minecraft based on Discord roles. |
| `linking_name_sync_ignore_roles` | `/config linking_name_sync_ignore_roles add role:<role>` | Excludes members with these roles from Discord nickname sync. |
| `banned_role` | `/config set banned_role role:<role>` | Role that linked players have while they're banned in-game. |

Use the matching `remove` subcommand to remove entries from these lists.

# Lands Settings

| Setting | Command shape | Use it for |
| --- | --- |
| `lands_chat_category` | `/config set lands_chat_category category:<category>` | Category where land and nation channels are created. |
| `lands_broadcast_channel` | `/config set lands_broadcast_channel textchannel:<channel>` | Channel for Lands broadcast messages, such as land deletions, relationship changes, and war updates. |
| `lands_notify_<broadcast_category>` | `/config set lands_notify_<broadcast_category> role:<role>` | Role to mention for one Lands broadcast category. Replace `<broadcast_category>` with the category shown by autocomplete. |

# Ticket Settings

| Setting | Command shape | Use it for |
| --- | --- |
| `tickets_category_closed` | `/config set tickets_category_closed category:<category>` | Category where closed tickets are moved before deletion. |
| `tickets_creation_channel` | `/config set tickets_creation_channel textchannel:<channel>` | Channel where DiscordBridge posts the ticket creation message. |
| `tickets_role_support` | `/config set tickets_role_support role:<role>` | Staff role that can see and work on all tickets. |
| `tickets_member_max_tickets` | `/config set tickets_member_max_tickets number:<amount>` | Maximum active tickets per Discord member. |
| `tickets_deletion_time` | `/config set tickets_deletion_time time:<time>` | How long closed tickets remain before deletion. Supports `d`, `h`, `m`, and `s`. |
| `tickets_remind_submitter` | `/config set tickets_remind_submitter boolean:<true|false>` | Whether the submitter is reminded after staff responds and the submitter has not replied. |
| `link_allowlist` | `/config link_allowlist add domain:<domain>` | Only allows links to these domains and their subdomains in tickets. Without an entry, all links are allowed. |
| `tickets_staff_unavailable` | `/config set tickets_staff_unavailable text:<message>` | Optional message sent when no support staff is available. |

`tickets_category_open` is deprecated for new setups. Set the open category on each ticket type with `/config type upsert`.

# Ticket Structure Commands

Ticket types decide what users can open. Fields decide what the user must fill out.

| Command | What it does |
| --- | --- |
| `/config type upsert` | Creates or updates a ticket type. This also sets the open-ticket category for that type. |
| `/config type delete` | Deletes a ticket type. |
| `/config field upsert` | Creates or updates a form field for a ticket type. |
| `/config field delete` | Deletes a form field from a ticket type. |
| `/config option create` | Adds an option to a form field, which turns it into a selection menu. |
| `/config option delete` | Deletes an option from a form field. |
| `/config info create` | Adds predefined information that staff can request from a ticket submitter. |
| `/config info delete` | Deletes predefined requestable information. |
| `/config reason create` | Adds a predefined reason for a ticket action, such as closing a ticket. |
| `/config reason delete` | Deletes a predefined reason. |

# Recommended Setup Order

1. Configure the channels and roles needed by the modules you enabled.
2. If tickets are enabled, create ticket types and fields.
3. Set `tickets_creation_channel` with `/config set tickets_creation_channel textchannel:<channel>` after ticket types exist, so the ticket creation message can include them.
4. Test with a non-admin account when possible.
