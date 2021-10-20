## The Trading Core
In order to craft any type of trader, you must first craft (or purchase) a trading core.

![](https://i.imgur.com/DC50zeZ.png)

The trading core is the core part of every trader that handles the automatic distribution of money & items.

## Trading Machine List
### Shelves
![](https://i.imgur.com/9l438do.png)
* Trade Count: 1
* Storage Slots: 9
* Special Notes: Can be crafted using any vanilla wood type.
### Display Case
![](https://i.imgur.com/Qv97s5g.png)
* Trade Count: 1
* Storage Slots: 9
### Card Display
![](https://i.imgur.com/gzSB3g6.png)
* Trade Count: 4
* Storage Slots: 36
* Special Notes: Can be crafted using any vanilla wood type.
### Vending Machine
![](https://i.imgur.com/Fha9ohH.png)
* Trade Count: 6
* Storage Slots: 54
* Special Notes: Can be dyed to all 16 vanilla colors in a crafting table, and washed white in a crafting table with a bucket of water.
### Freezer
![](https://i.imgur.com/tcMra3u.png)
* Trade Count: 8
* Storage Slots: 72
* Special Notes: The freezer door opens and closes like a chest when being used by a player. Currently only comes in the one color.
### Large Vending Machine
![](https://i.imgur.com/B0UodZN.png)
* Trade Count: 12
* Storage Slots: 108
* Special Notes: Can be dyed to all 16 vanilla colors in a crafting table, and washed white in a crafting table with a bucket of water.

## Trader Features
* Traders are owner-protected, meaning that only the traders owner can access the traders storage or break the trader.
* Traders log activity so that the owners can see who their biggest customers are, and what items are in the highest demand.
* Traders have a given number of trade slots (varies per trader) and a storage area of a matching size (9 times the number of trade slots)
* Trader have varying types of trades, and can be set to sell an item, buy an item, or barter one item for another. Each trade slot on a trader can be a different trade type, such that one trader can sell a bucket of lava and buy the empty bucket back.
* Trader owners can flag other players as allies so that they can access the trader storage for assistance with restocking & keeping track of the logs.
* Traders can have defined **[Trade Rules](https://github.com/Lightman314/LightmansCurrency/wiki/Trade-Rules)** that can change how players can interact with the trades. Trade rules can be applied to the trader as a whole, or only applied to a specific trade.

## Trade Types
### Sales
Sales are the default trade type that consist of the item you're selling, and the amount of money you are selling it for. You can sell up to a stack of an item in one trade, and the price can be set as high as you wish. In order for the trade to go through, you must have enough of the item being sold in storage to actually give to the customer, and once bought the money from the sale will go into the traders coin storage, and the item(s) sold will be removed from storage and given to the customer.
### Purchases
Purchases are the opposite of a sale that consists of the item you're buying and the amount of money you wish to pay for it, and can be distinguished from a sale as their button will be blue instead of gray. In order for the trade to go through, you must have enough money in the traders coin storage to actually pay for the item, as well as enough room in storage to store the purchased item. Once bought, the purchased item will go into the traders storage and the money paid will be removed from the traders coin storage and given to the customer.
### Barters
Barters are the most straightforward trade type that consists of the item you wish to receive, and the item you with to give in return. In order for the trade to go through you must have enough of the return item in storage and enough room in storage to store the item you are receiving. Once bartered, the item you are receiving is put into storage, and the return item is removed from storage and given to the customer.

## The Trading UI
![](https://i.imgur.com/Ffc6igs.png)

The trading GUI appears when a user interacts with a trading machine as is what the customers will see when attempting to make a trade.
Above the players inventory to the right are 5 coin slots where the player can insert coins should they not have a wallet on their person.
Above the coin slots is where the currently available money from both the players wallet & the coin slots are displayed.
To the left of the coin slots are 3 item slots where items will be dispensed once bought, and where items that are being sold to the trader via a PURCHASE trade will be taken from.
At the very top is where the list of trades are displayed. Both the item and the price text are displayed, however should the customer have insufficient funds (or for purchases/barters insufficient items) the price will display in red. Hovering over an item with your mouse will show the items details, as well as various information about the trade such as how many trades are in stock, and the items original name should a custom one be defined.

For owners & allies, a chest button appears in the top-left corner allowing them to open the storage screen for the trader.
For the owner, a coin collection button appears below the storage screen button. Hovering over the button will show how much money is in the traders coin storage, and clicking on it will automatically collect the coins and either place them in the players wallet, or in the traders coin slots.