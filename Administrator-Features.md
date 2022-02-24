This page is a list of helpful tools and information that Lightman's Currency adds to allow server owners & staff to easily configure and moderate the features of my mod to their servers needs/wants.

## Helpful Config Options
The lightmanscurrency-server.toml & lightmanscurrency-common.toml config files contains many settings that allow you set up and balance your server's economy.

### Configuring Coin Minting & Melting
The `canMintCoins` & `canMeltCoins ` options in the server config allow you disable the minting or melting of coins in their entirety. Should you wish to be more specific about which coins can be minted or melted you can edit the `common.coin_melting` & `common.coin_minting` sub-options to disable the minting or melting of specific coins.

### Configuring Relative Coin Values & Adding Custom Coins
Relative coin values can be defined by editing the MasterCoinList.json config file. More details on how to do so can be found [https://github.com/Lightman314/LightmansCurrency/wiki/Master-Coin-List-Config](here).

### Configuring Wallet Abilities
The `server.wallet` sub-options can be used to define at which level wallets gain each ability. Note that if a wallet has the coin pickup ability it will be automatically given the conversion ability regardless of the defined config value.

### Configuring Entity Loot
The `common.entity_loot` sub-options allow you to edit the list of entities that will drop coins upon death. Should you wish to disable entities from dropping coins in their entirety simply set `enableEntityDrops` to false. Only valid Living Entity id's will work as an entry (e.g. "minecraft:zombie".

### Configuring Chest Loot
The 'common.chest_loot' sub-options allow you to edit the list of loot tables that will spawn coins. Should you wish to disable chests from spawning coins in their entirety simply set `enableChestLoot` to false.

### Configuring Villagers
You can also disable the additional Wandering Villager's trades that are added by setting `addCustomWanderingTrades` to false, or disable the banker and/or cashier villager's trades with the `addCashier` & `addBanker` config options. Note that disabling these will not remove any existing trades, merely prevent them from getting them in the future.

## Moderation
Lightman's Currency adds an `lcadmin` admin command that allows admins to keep an eye out for suspicious behavior.

`/lcadmin toggleadmin` allows an admin to toggle admin mode. While in admin mode, the player can access each trader as though they were its owner allowing them to access their storage, rename the trader (useful for traders with inappropriate names), transfer trader ownership to another player, etc. They can also break traders that aren't their own while in admin mode, allowing them to remove banned players traders, etc.

`/lcadmin universaldata list` allows an admin to view the owner, name, id, and world position/dimension of every universal trader. Useful for locating the world position of suspicious universal traders or removing banned players traders.

`/lcadmin universaldata delete <dataID>` allows an admin to manually delete a universal trader should their world location be somehow inaccessible, or if their world location was removed by something other than a player (note that it does check occasionally to validate each universal trader's world position to confirm that the block is still there, however this only works if the chunk containing it is loaded).

## Creative Traders
While in admin mode, the storage screen will show a creative button in the top-right corner of the Trader Name Tab (as shown [here](https://github.com/Lightman314/LightmansCurrency/wiki/Trading-Machines#trader-name-tab)). Clicking this button will toggle creative mode for this trader. While a trader is in creative mode, it will not require nor take any coins or items from storage to carry out any trades, and will thus have infinite stock for all trades. You can also click the +/- buttons next to the creative button to increase or decrease the number of trades that trader has (limited to 1 -> 16 trades), however keep in mind that for any in-world traders it will still only render the first **X** trades it is normally capable of rendering in the world.

## Persistent Traders
In "config/lightmanscurrency/" there is a persistentTraders.json file that can be customized to create persistent creative traders over multiple worlds. This is intended for use in modpacks, and more details on how to set it up can be found [here](https://github.com/Lightman314/LightmansCurrency/wiki/Persistent-Traders).