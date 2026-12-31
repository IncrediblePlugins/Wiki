# Economy

This page covers the Lands economy systems that server owners usually need to tune together: banks, claim costs, taxes, upkeep, rent payments, and nation economy.

Note: The option lists on this page highlight the most important config options. They are not complete lists; check your generated config files for every available option.

# Economy Provider

Configure the provider in `config.yml` under `integration.economy`.

Available providers:

* `integration.economy.vault.enabled_10`: use Vault and a Vault economy plugin.
* `integration.economy.exp.enabled_15`: use player experience.
* `integration.economy.items`: use the configured currency item if no other provider is enabled or available.

Taxes require Vault economy. If you use item or experience economy, keep taxes disabled.

The display format is configured in `general.eco-format`.

## Which economy am I using?

Lands logs the economy it uses on startup:

* `Successfully integrated Vault economy into economy system. Name: ...`: Vault economy.
* `No economy plugin found that hooks into Vault.`: Vault is installed, but no economy plugin registered with it. Lands uses the item currency instead. Make sure your economy plugin supports Vault and enables without errors.
* `Using default item currency for economy. ...`: the item currency.

## Item Currency

The item currency is used if Vault and experience economy are both disabled or unavailable. Players pay with the currency item from their inventory.

**Where to set the currency item:** the item is the same for every player, whatever their language. Set it under `physical` > `currency` in the GUI file of the language in `general.language`, for example `Locale/en-US_gui.yml`. The GUI files of other languages don't change the currency. If you use a definitions file (`gui.definitions-file`), set it in `Locale/definitions_gui.yml` instead.

```yaml
physical:
  currency:
    material: GOLD_INGOT
    # optional, for custom textures
    model-data: 1001
```

You can [apply custom model data](https://wiki.incredibleplugins.com/general/menus/gui-menus#set-custom-model-data) to the currency item.

**Which items count as currency:** this depends on `integration.economy.items.strict`:

* `false` (default): every item of the configured type counts. If the currency item has model data, only items with the same model data count.
* `true`: only items with the same name, lore etc. count. Use this if players can get items of the same type that shouldn't be money.

**Things to know:**

* Costs are paid in whole items. Decimals are dropped, so a cost of `12.5` takes 12 items. When claiming several chunks at once, they are dropped for each chunk, so the chunks cost the same as if they were claimed one by one.
* If `general.eco-format.normal` is unchanged, amounts are shown with the currency item's name, or its type if it has no name (`5 GOLD INGOT`). Set your own format to change that, for example `'# gold ingot(s)'`. With experience economy, the unchanged format shows `5 experience`.
* Taxes and upkeep are disabled with the item currency, Lands logs a warning on startup if they're enabled.
* With land banks enabled, deposits take the items from the player's inventory and the land keeps the amount. Rent payments always go to the land bank.

# Global Collection Schedule

Taxes, land upkeep, and nation upkeep use `economic` in `config.yml`.

Important options:

* `economic.interval.days_2`: days between collections.
* `economic.interval.time`: time of day for collection.
* `economic.interval.change-cooldown_time`: minimum time between a tax or upkeep change and the next collection.
* `economic.insufficient-altert_time`: how early Lands warns about missing funds.

If you synchronize claims across servers with Redis, only the Redis master server should run these tasks. Configure this with `database.redis.master`.

# Land Bank

Land banks are configured in `land.bank`.

Important options:

* `land.bank.enabled_13`: enables land banks and the `/lands bank deposit`, `/lands bank withdraw`, and `/lands bank balance` commands.
* `land.bank.max-balance`: maximum money a land (or nation) bank can hold. `0` disables the cap. Players can't deposit more than that. Income that doesn't fit into a full bank (taxes, rent, teleport fees, nation taxes, war loot, refunds) goes to the land owner or nation leader instead, and the land or nation gets an inbox message when its bank becomes full.
* `land.bank.fallback-personal`: lets Lands use the player's personal balance if the land bank cannot pay an action.

Useful commands:

* `/lands bank balance`
* `/lands bank deposit <amount>`
* `/lands bank withdraw <amount>`
* `/lands admin land <land or all> bank set <amount>`
* `/lands admin land <land or all> bank modify <amount>`

Deposits require the role flag `BALANCE_DEPOSIT`, withdraws the role flag `BALANCE_WITHDRAW`.

# Claim Costs

Chunk claim costs are configured in `chunk`.

Important options:

* `chunk.costs_2`: base cost per claimed chunk.
* `chunk.cost-increase.mode`: `DEFAULT`, `ADD`, or `PERCENTAGE`.
* `chunk.cost-increase.value`: increase value.
* `chunk.cost-increase.max_2`: maximum claim cost. `0` disables the cap.
* `chunk.cashback.mode_2`: refund mode for unclaiming.
* `chunk.cashback.value_2`: refund amount or percentage.

Claim costs may be bypassed by free chunk permissions, initial land creation claims, admin permissions, or claim blocks.

# Land Creation and Other Costs

Common cost options in `config.yml`:

* `land.creation.costs`: cost for `/lands create`.
* `land.name.rename.costs_5`: cost to rename a land.
* `land.creation.mainblock.reposition-costs`: cost to move the main block.
* `land.spawn.creation.cost.set`: cost to set the first spawn.
* `land.spawn.creation.cost.change`: cost to change the spawn.
* `land.spawn.teleport.costs.value_3`: cost to teleport to a land spawn.
* `land.setowner.costs_6`: cost to transfer land ownership.
* `chunk.teleport.costs_3`: cost to teleport to a chunk from the claims menu.
* `cost` in `Modules/RandomTeleport/rtp.yml`: cost for `/lands rtp`. Can be set per world.

# Taxes

Taxes are configured in `features.taxes` and `taxes`.

Important options:

* `features.taxes`: enables land and area taxes.
* `taxes.min_2`: minimum tax value.
* `taxes.max_3`: maximum tax value for one area.
* `taxes.untrust-member`: untrust a member from the area if they cannot pay.
* `taxes.taxes-announcement_time`: how often players are warned about upcoming taxes.

Player command: `/lands eco taxes`

Taxes can be edited through the land menu by players with the required role permissions.

# Land Upkeep

Land upkeep is configured in `features.upkeep` and `upkeep`.

Important options:

* `features.upkeep`: enables land upkeep.
* `upkeep.per-chunk`: upkeep cost per claimed chunk, for lands without a nation. New nations also start with this value as their tax.
* `upkeep.flat`: flat upkeep every land pays on top of the per-chunk cost (also if it has no claims). Useful to discourage tiny one-chunk lands. If `upkeep.unclaim` is enabled, a missing flat amount unclaims chunks like missing per-chunk upkeep.
* `upkeep.unclaim`: unclaim chunks if the land cannot pay.
* `upkeep.nopay_time`: grace period for newly created lands.
* `upkeep.upkeep-reminder_time`: reminder interval while a land has insufficient funds.

Player command: `/lands eco upkeep`

# Nation Economy

Nation economy is configured in `nations.yml`.

Important options:

* `nation.creation.costs`: cost for `/nations create`.
* `nation.name.rename.costs_2`: cost to rename a nation.
* `taxes.min`: minimum nation tax per chunk.
* `taxes.max`: maximum nation tax per chunk.
* `taxes.remove-land`: remove a land from the nation if it cannot pay nation taxes.
* `upkeep.enabled_4`: enables nation upkeep.
* `upkeep.per-chunk`: nation upkeep cost per chunk.
* `upkeep.flat-per-land`: flat nation upkeep per member land (capital and vassals included), on top of the per-chunk cost. Counterpart to the land `upkeep.flat`, which lands in a nation don't pay. Part of the regular upkeep, so `upkeep.delete-nation` applies if it can't be paid.
* `upkeep.delete-nation`: delete the nation if it cannot pay upkeep.
* `upkeep.nopay_time`: grace period for newly created nations.

When a land is part of a nation, it pays taxes to the nation instead of paying land upkeep to the server. The nation can then pay nation upkeep to the server. The capital doesn't pay taxes.

## Changed the upkeep, but the old value is still shown?

There are three separate values per chunk:

| Who pays | Value |
| --- | --- |
| Lands without a nation | `upkeep.per-chunk` in `config.yml` |
| Lands in a nation | The tax of their nation |
| Nations | `upkeep.per-chunk` in `Modules/Nations/nations.yml` |

The tax of a nation is set when the nation is created, to the value of `upkeep.per-chunk` in `config.yml` at that time. Changing the config later doesn't change it. The nation can edit its tax in the nation menu (`/nations`), but not shortly before the next collection (`economic.interval.change-cooldown_time`).

Vassal lands pay a separate vassal tax. For new nations, it starts with the nation upkeep per chunk (or `taxes.vassal.min`, if that's higher).

# Rent and Sell Payments

Rent and sell options are configured in `land.rent`.

Important options:

* `land.rent.rent`: lets players create rent offers.
* `land.rent.sell`: lets players create sell offers.
* `land.rent.bank`: sends rent and sell payments to the land bank instead of the owner's personal balance.
* `land.rent.holograms`: replaces rent signs with clickable holograms if the hologram plugin supports it.
* `land.rent.teleport.costs_7`: cost to teleport to a rentable area.
* `land.rent.teleport.rent-tp-cooldown_time`: cooldown for rentable area teleports.

See the player-facing [Rent & Sell System](../../players/advanced/Rental.md) page for gameplay behavior.

# Permission Notes

Economy command permissions are listed on the [Permissions](../permissions/Permissions.md) page.

Limit permissions and `player-limits.yml` can affect costs indirectly. For example, free land and free chunk limits can make land creation or claiming free for some players.
