# Mod Configuration
As a Currency/Economy mod, Lightman's Currency has a lot of configuration options to help you balance your economy in any way you wish. Below is a more detailed list of all configuration options and what they change.

## Client Config
Found in `FOLDER/config/lightmanscurrency-client.toml`

`client.settings.traderRenderType` Allows a player to change how many items are rendered on an item trader. Useful for if you're experiencing lag in a trader-heavy area.

FULL - Renders as many items as are in stock (up to the physical limit of the trader).

PARTIAL - Renders only 1 item per valid trade.

NONE - No items will be rendered.

`client.walletSlot.*` Various Inputs that let you customize the location of the wallet slot in your inventory menu. Useful if another mod places their own item slots or buttons where the wallet slot is placed.

`slotX` the X position of the wallet slot (pixels from the top-left corner).

`slotY` the Y position of the wallet slot (pixels from the top-left corner).

`creativeSlotX` the X position of the wallet slot in the creative inventory (pixels from the top-left corner).

`creativeSlotY` the Y position of the wallet slot in the creative inventory (pixels from the top-left corner).

`buttonX` the X offset of the wallet button (pixels from the top-left corner of the wallet slot).

`buttonX` the Y offset of the wallet button (pixels from the top-left corner of the wallet slot).

`client.inventory_buttons.*` Various inputs that let you customize the location of the notification & team manager buttons in your inventory menu. Useful if another mod places their own buttons where my buttons are placed.

`buttonX` the X position of the left-most button (pixels from the top-left corner).

`buttonY` the Y position of the buttons (pixels from the top-left corner).

`buttonCreativeX` the X position of the left-most button in the creative inventory (pixels from the top-left corner).

`buttonCreativeY` the Y position of the buttons in the creative inventory (pixels from the top-left corner).

`client.notification.notificationsInChat` Whether notifications should be received from the server and posted in chat. Will not disable the notification screen in any way. Note that there are ways to disable this per-trader in the traders notification settings.

`client.sounds.moneyMendingClink` Whether the Money Mending enchantment should make a coin clink noise whenever something is mended. Useful if you have items taking passive damage and the clinking noise is getting annoying.

## Common Config
Found in `FOLDER/config/lightmanscurrency-common.toml`

`common.debugLevel` The debug level of the mod. Useful if you don't want to see log messages from me in the server console. Note that even if disabled, logs will still appear in the debug.log file.

`common.villagers.*` Allows you to disable the added villager trades that my mod adds. Also the only way to disable the banker/cashier trader, as their professions cannot be disabled in a config file, but giving them any trades can.

Note: Server restart is required for these to take effect.

`common.entity_loot` Allows you to define the coins dropped by any living entity in the game.

`common.entity_loot.enableEntityDrops` Setting this to false will quickly and simply disable all coin drops from all entities.

`common.entity_loot.enableSpawnerEntityDrops` Whether entities spawned from a vanilla spawner will drop coins. False by default.

`common_entity_loot.copper/iron/gold/emerald/diamond/netherite` List of entity id's (e.g. "minecraft:zombie" or "somemod:some_entity") that will drop coins on death. Place the entry in the list matching the value of coins you want them to drop. Entries in these categories require a player kill to drop coins.

`common.entity_loot.boss_copper/boss_iron/boss_gold/boss_emerald/boss_diamond/boss_netherite` List of entity id's that will drop a large amount of coins on death. Entries in these categories will _NOT_ require a player kill to drop coins.

`common.chest_loot` Allows you to define the coins spawned in loot chests in the game.

`common.chest_loot.enableChestLoot` Setting this to false will quickly and simply disable all coin spawns in all chests (unless added manually via datapack).

`common.chest_loot.copper/iron/gold/emerald/diamond/netherite` List of loot tables (e.g. "minecraft:chests/ruined_portal" or "somemod:chests/some_chest") that will generate coins in them. Place the entry in the list matching the value of coins you want them to spawn.

## Server Config
Found in `WORLD/serverconfig/lightmanscurrency-server.toml`

`server.logLimit` The maximum number of text log entries allowed before older entries are deleted. Required to keep logs from getting too large for trader's network packets.

`server.notificationLimit` The maximum number of player notifications allowed before old entries are deleted. Required to keep notification sync packets from getting too large.

`server.canMintCoins` Whether coin mint recipes of mintType `MINT` will be craftable in the Coin Mint. Set to false to disable the minting of coins (unless added by a datapack using mintType `OTHER`).

`server.canMeltCoins` Whether coin mint recipes of mintType `MELT` will be craftable in the Coin Mint. Set to false to disable the melting of coins (unless added by a datapack using mintType `OTHER`).

`server.coin_minting.*` Allows the disabling of the minting of a specific default coin.

`server.coin_melting.*` Allows the disabling of the melting of a specific default coin.

`server.wallet.*` Allows you to change what types of wallet gain which features. The number indicating each wallet level is listed in the config file.

`server.wallet.convertLevel` Defines which level of wallet gains the ability to exchange coins to those of higher values to conserve wallet space. Must be less than or equal to the pickup level.

`server.wallet.pickupLevel` Defines which level of wallet gains the ability to automatically collect coins that are picked up.

`server.wallet.bankLevel` Defines which level of wallet gains the ability to access your bank account from within the Wallet Menu.

`server.coin_value_display.*` Allows you to change how coin values are displayed in text format, and how coin values are set in the Coin Value widget used throughout the mod.

`server.upgrades.*` Allows you to change the amount of items that the Item Capacity Upgrades increase the item storage by.

`server.enchantments` Allows you to customize various attributes of the enchantments added by Lightman's Currency.

`server.enchantments.moneyMendingCost` The coin item that defines the cost of repairing a single point of damage.

`server.enchantments.coinMagnetRangeBase` The radius around the player that the Coin Magnet I enchantment will have.

`server.enchantments.coinMagnetRangeLevel` The increase in radius each additional level of the Coin Magnet enchantment will add.

`server.auction_house.enabled` Whether the Auction House will appear in the Trading Terminal. Note that disabling this will require a re-log to take effect, and any items or money currently in the AH will be inaccessible until this is re-enabled.

`server.auction_house.maxDuration` The maximum allowed duration of an Auction House auction in days.

`server.discord` Options for the Lightman's Discord Integration "Trade Bot" addon. Requires Lightman's Discord Integration to have any effect.

`server.discord.channel` The channel ID of the Trade Bot channel where trade-related commands & announcements will be made.

`server.discord.prefix` The prefix required for a message in the Trade Bot channel to be handled as a Trade Bot command.

## Other

The [Master Coin List](https://github.com/Lightman314/LightmansCurrency/wiki/Master-Coin-List-Config) and [Persistent Traders](https://github.com/Lightman314/LightmansCurrency/wiki/Persistent-Traders) config files have their own page.