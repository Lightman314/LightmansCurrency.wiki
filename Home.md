Welcome to the Lightman's Currency wiki!

Here you will find the most up-to-date tutorials on how to use Lightman's Currency!

This wiki was last updated on 10/20/2021 for lightmanscurrency v1.16.4-0.8.5.1

Note that this wiki is a WIP, so some content may be missing or out of date.

Currently this page is a placeholder until I actually get around to updating the wiki.

### Overview & Features
* Adds 6 different types of coins to the game (copper, iron, gold, emerald, diamond, netherite), that can be obtained in various ways.
* Each coin has a server-defined comparative value. Defaults to each coin being worth 10 of the coin valued below it. Will be show in a tooltip when hovering over each coin.
* Coins can be minted and melted back into their base components at a Coin Mint machine. _Can be disabled/restricted in config_
* Coins can be converted between different types easily by crafting and using an ATM machine.
* Adds 6 levels of wallets with various features being unlocked such as auto-collecting coins that are picked up, and converting coins to higher coin values automatically.
* Adds craftable local and universal traders that can be used to trade items with other players in a safe manner. All traders are owner-protected, meaning that only the owner of the trader can break their trader and access the storage area.
* Netherite wallets, coins, coin piles, and coin blocks are all fireproof like normal netherite.

### Wallet Features
* Wallets can be equipped in the wallet slot in the players inventory (curios not installed)
* **Curios Installed** - Wallets can be equipped in the curios belt slot.
* Equipped wallets can be opened via keybind while equipped (default: V) or by using them from your hotbar.
* Equipped wallets will automatically make payments and accept change while interacting with any type of trader, removing the need to move coins around when making purchases.
* Wallets can store 6 stacks of coin-type items (including coinpiles & coinblocks) per level of wallet, for a total of 36 stacks of coins in the largest wallet size (netherite).
* Gold Wallets and above can convert coins upwards to save wallet space by pressing a button while the wallet inventory is open.
* Emerald Wallets and above will automatically pickup coins and place them in the wallet when the player picks them up. They also have an option to auto-convert coins once picked up to prevent the wallet from overflowing with low level coins. (Should the wallet be full, the player will pick the items up as normal)

Full wallet details can be read [here](https://github.com/Lightman314/LightmansCurrency/wiki/Wallets).

### Trader Features
* Traders log activity so that the owners can see who their biggest customers are, and what items are in the highest demand.
* Trader owners can flag other players as allies so that they can access the trader storage for assistance with restocking & keeping track of the logs.
* Traders can have defined **trade rules** that can change how players can interact with the trades. Trade rules can be applied to the trader as a whole, or only applied to a specific trade.
