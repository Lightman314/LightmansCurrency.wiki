## How To Craft A Wallet
There are 7 types of wallets that can be crafted.
### Copper Wallet
![](https://i.imgur.com/tkMfpMY.png)
* Default Capacity: 6 stacks.
* Coin Exchanging: NO
* Coin Pickup: NO
* Bank Account: NO
### Iron Wallet
![](https://i.imgur.com/h5DYdFC.png)
* Default Capacity: 12 stacks.
* Coin Exchanging: YES
* Coin Pickup: NO
* Bank Account: NO
### Gold Wallet
![](https://i.imgur.com/c9hhc5N.png)
* Default Capacity: 18 stacks.
* Coin Exchanging: YES
* Coin Pickup:YES
* Bank Account: NO
### Emerald Wallet
![](https://i.imgur.com/fZzjlrG.png)
* Default Capacity: 24 stacks.
* Coin Exchanging: YES
* Coin Pickup: YES
* Bank Account: NO
### Diamond Wallet
![](https://i.imgur.com/tKg6EGk.png)
* Default Capacity: 30 stacks.
* Coin Exchanging: YES
* Coin Pickup: YES
* Bank Account: NO
### Netherite Wallet
![](https://i.imgur.com/bfIQkEs.png)
* Default Capacity: 36 stacks.
* Coin Exchanging: YES
* Coin Pickup: YES
* Bank Account: YES
* Fireproof: YES
### Nether Star Wallet
![](https://i.imgur.com/IwtFucE.png)
* Default Capacity: 54 Stacks.
* Coin Exchanging: YES
* Coin Pickup: YES
* Bank Account: YES
* Indestructible: YES

In addition to the above crafting recipes, wallets can also be upgraded to higher level wallets by crafting them with a higher level material. Doing so will maintain the wallets contents, custom name, and any applied enchantments when upgraded.

## Wallet Features
* Wallets can be equipped in the wallet slot in your Inventory Screen.
* If the Curios API is installed, Wallets may be equipped in the Curios Wallet Slot.
* Non-equipped wallets can still be opened by using them from your hotbar.
* If you crouch while using a wallet, it will automatically equip it in addition to opening the wallet screen for you (disabled while Curios is installed, due to sync issues out of my control).
* Equipped wallets will automatically interface with all traders, allowing you to make payments and collect change without the need to manually move your coins around.
* Coin Magnet enchantment can be added to all wallets capable of coin pickup, and will increase the range from which coins will be collected.

## Equipping your wallet
Automatic collection of coins, and automatic trader interfacing will not work if your wallet is not equipped in an appropriate wallet slot.

By default the wallet can be equipped in a wallet slot visible in your inventory. If this wallet slot overlaps with buttons or slots from another mod, its position can be changed in the [client config](https://github.com/Lightman314/LightmansCurrency/wiki/Mod-Configuration#client-config).

Wallets can also be equipped without opening your inventory by shift-right clicking on them while holding it, if no other wallet is already equipped (disabled if curios is installed).

If Curios is installed, the wallet can be equipped in a wallet slot added to the Curios API.

## Wallet UI
![](https://i.imgur.com/qezpuNE.png)

The wallet UI allows you to add/remove coins from your wallet.

Wallets with Coin Exchanging capabilities will have a button in the top-left allowing you to exchange the coins within the wallet for the highest value coin when pressed. Doing so will allow you to consolidate your coins to consume less space within the wallet.

Wallets with Coin Pickup capabilities will have another button below the exchange button that toggles the Auto-Exchange feature. When enabled (default) the contents of the wallet with automatically be exchanged for the highest coin value whenever a coin is automatically collected by the wallet (allowing you to collect large amounts of small coins without the wallet overflowing).

Wallets with Bank Account capabilities (Netherite Wallets by default) will have an ATM button in the top-left, allowing you to access the Wallet Bank Account UI.

## Wallet Bank Account UI
![](https://i.imgur.com/8oFEfXQ.png)

The Wallet Bank Account UI, allows you to deposit/withdraw coins to/from your currently selected bank account, and/or change which bank account is selected.

Behavior is the same as the ATM's [Account Management Tab](https://github.com/Lightman314/LightmansCurrency/wiki/Bank-Accounts-&-ATM#account-management-tab) & [Account Selection Tab](https://github.com/Lightman314/LightmansCurrency/wiki/Bank-Accounts-&-ATM#account-selection-tab), with the exception that and Admin only features will not work. View those tabs for more details on how Bank Account interactions work.

## Wallet Enchantments

### Coin Magnet
Coin magnet is an enchantment that increases the coin collection range of the wallet, the range of which increases with every level of the enchantment.
This enchantment can only be applied to wallets that are capable of collecting coins.
This enchantment can be put on a wallet by enchanting it in an enchanting table.

### Money Mending
Money mending isn't an enchantment that goes on the wallet itself, but instead got on any damageable tool (same as the vanilla Mending enchantment).
When an item with Money Mending is equipped (main-hand, off-hand, or armor slots) it will be automatically repaired to full durability every second, at a defined money cost that will be taken from your equipped wallet.
The default repair cost is 1 copper coin per unit of durability, but this can be changed in the [server config](https://github.com/Lightman314/LightmansCurrency/wiki/Mod-Configuration#server-config).
If you have no wallet equipped in your wallet slot (or curios wallet slot), or your equipped wallet does not have enough money to repair the tool, no repairs will happen until your wallet is given some money.