# Persistent Traders
As of v1.0.4.0, there is a new "persistentTraders.json" file that can be found in the "config/lightmanscurrency" folder within your Minecraft installation. This is a configuration option I developed for modpack creators, that will allow you to have predefined creative traders that will automatically be created in any single-player or multi-player world with this config file included with it. By default it will contain no traders, and every trader type will need to be formatted in it's own special way, in a mix of Json and NBT format where applicable.

Note: As persistent traders are always creative, and are always loaded from the persistentTraders.json file, data deemed insignificant such as an Item Traders item storage will be lost when the world is reloaded, or when the /lcreload command is run. Only persistent data (trade logs, and certain trade rule data) will be maintained when reloaded, in order to allow persistent traders to be changed in the config without any repercussions.

Running the /lcreload command will reload the persistent traders from file, removing the need to reboot the server to make changes.

## Example Trader
![Example Trader](https://i.imgur.com/exgbU7i.png)

Example file can be found [here](https://github.com/Lightman314/LightmansCurrency/blob/main/exampleconfig/persistentTraders.json).

## Breakdown
The first thing you'll notice is the base `Traders` json tag. This is a requirement for the file to be loaded properly, and must be an array of valid trader inputs. If this is missing, no traders will be loaded. By default the file will be created with an empty `Traders` input.

## Trader Inputs
Each Trader has it's own format, but regardless of the trader type they **MUST** have the following inputs.

`id`: A string id, used to match and maintain any persistent data associated with the trader. No two traders are allowed to have the same id.

`type`: A resource location string of the traders type. The valid types will be listed in each trader types section below.

In addition to those two mandatory inputs, there are two optional inputs that you may use if you so desire.

`TraderName`: The traders name. If not included, the default name for the traders type will be used.

`OwnerName`: A name to be displayed as the traders owner. Will not make any players described the owner of the trader, this is merely for display purposes.

## Item Trader Inputs
Item Traders are the only trader type supported in the base Lightman's Currency package. Their type is defined as `lightmanscurrency:item_trader`.

Item Traders **MUST** have the following inputs:

`Trades`: A list of item trade inputs.

`TradeRules`: A list of Trade Rules, as defined [here](https://github.com/Lightman314/LightmansCurrency/wiki/Persistent-Traders#trade-rule-inputs). These rules will apply to all trades.

### Item Trade Inputs

`TradeType`: A string input with the traders type. `SALE`,`PURCHASE`,or `BARTER`. If absent, the trade type will be assumed to be a sale.

`SellItem`: And Item Stack NBT input, as used in chests and other item storing block entities. Must have an `id` and `Count` input, and can also 
have a `tag` input for item NBT data.

`Price`: A Coin Value input, as described [here](https://github.com/Lightman314/LightmansCurrency/wiki/Persistent-Traders#coin-value-inputs). Required for SALE and PURCHASE trades.

`BarterItem`: An Item Stack NBT input, same as SellItem. Required for BARTER trades.

`DisplayName`: A custom display name for the Sell Item. Will not persist to the actual item received by the customer.

`TradeRules`: A list of Trade Rules as defined [here](https://github.com/Lightman314/LightmansCurrency/wiki/Persistent-Traders#trade-rule-inputs). These rules will only apply to this trade.

### Coin Value Inputs
Coin Value inputs are unique in that they accept multiple input types. Below is a list of all valid input types.
* Free Flag: (example `"Price":true`). This will flag the price as free. Do not attempt to set the price to false, as this will leave the trade with an invalid price.
* Coin Input Entries: (example `"Price":[{"coin":"lightmanscurrency:copper_coin","count":5}]`). Each coin input entry must contain a `coin` and `count` entry. The `coin` entry must contain an item id for a valid coin item.
* Integer: (example `"Price":150`). Defines the price as the total number of the lowest value coins (usually copper coins).
* Display Value String: (example: `"Price":"10.6"`). Defines the price using the same methods as the Coin Value Input set to "VALUE" mode in the config. Do not include any currency symbols in the string.

### Trade Rule Inputs
Trade Rule inputs require a list of valid Trade Rule data. A few trade rules will save persistent data to the Trading Office such as player usage memory, as detailed below. All trade rules have the following input:

`type`: Trade Rule type. Will listed for each trade rule below.
#### Whitelist
type:`lightmanscurrency:whitelist`

The whitelist trade allows you to limit the players who are allowed to interact with this trade/trader. Not particularly useful for persistent traders, but I'll let you guys decide if it's useful or not. The whitelist rule has the following inputs:

`WhitelistedPlayers`: List of players to be whitelisted. Works with just player names (e.g.`"WhitelistedPlayers":["Lightman314","lookomni"]`), or a list of UUID/Name pairs (e.g. `"WhitelistedPlayers":"[{"id":"UUID-text-here","name":"Lightman314"},{"id":"UUID-text-here","name":"lookomni"}]`).

#### Blacklist
type:`lightmanscurrency:blacklist`

The blacklist trade allows you to ban players from interacting with this trade/trader. The blacklist rule has the following inputs:

`BannedPlayers`: List of players to be blacklisted. Works with just player names (e.g.`"BannedPlayers":["Lightman314","lookomni"]`), or a list of UUID/Name pairs (e.g. `"BannedPlayers":"[{"id":"UUID-text-here","name":"Lightman314"},{"id":"UUID-text-here","name":"lookomni"}]`).

#### Player Trade Limit
type:`lightmanscurrency:player_trade_limit`

The Player Trade Limit rule allows you to limit the number of interactions each player is allowed to have with this trade/trader. The Player Trade Limit rule has the following inputs:

`Limit`: The number of times the player is allowed to interact with this trade/trader.

`ForgetTime`: Length of time in milliseconds before it forgets about a players interaction and allows them to interact with the trader again.

#### Trade Limit
type:`lightmanscurrency:trade_limit`

The Trade Limit rule is similar to the Player Trade Limit, except it does not distinguish between players, and does not have a forget timer. It thus limits the number of interactions ALL players can have with this trade/trader. Useful for making an item a "first to buy it gets it" concept for all players on the server. The Trade Limit rule has the following inputs:

`Limit`: The number of times this trade/trader can be interacted with.

#### Player Discount
type:`lightmanscurrency:discount_list`

The Player Discount Rule allows players on the list to get a percentage-based discount on this trade. For purchases it increases the money given out, for sales it decreases the money collected, and does nothing to barter trades. The Player Discount trade has the following inputs:

`Players`: List of players to give discounts to. Works with just player names (e.g.`"Players":["Lightman314","lookomni"]`), or a list of UUID/Name pairs (e.g. `"Players":"[{"id":"UUID-text-here","name":"Lightman314"},{"id":"UUID-text-here","name":"lookomni"}]`).

`discount`: The percentage discount to apply to the trade(s). Only accepts integer numbers (0 - 100).

#### Timed Sale
type:`lightmanscurrency:timed_sale`

The Timed Sale Rule allows you to pre-load a timed discount on the affected trade(s). When done with a persistent trader, the sale will not activate unless an admin opens the trade rule screen in admin mode to properly start the sale. Probably useful for giving players an "easy-mode" option if you set the sale duration ridiculously long, but aside from that has no particular use for persistent traders. The Timed Sale rule has the following inputs:

`duration`: The duration of the timed sale in milliseconds.

`discount`: The percentage discount to apply to the trade(s). Only accepts integer numbers (0 - 100).

#### Free Sample
type:`lightmanscurrency:free_sample`

The Free Sample Rule makes the first purchase on the affected trade(s) 100% free (applies a 100% discount) for each individual player. Requires no additional inputs.

### Universal Trader Copying
![](https://i.imgur.com/xLdFoMF.png)

While in Admin Mode, a Json Copy button will appear in the bottom-left corner of the Trader Name Setting Tab, that will copy the universal trader to a Json format that can then be copy/pasted into the persistentTraders.json trader list. Note that it will generate an example ID & example owner, and you will need to change these values yourself in order to use this feature multiple times.