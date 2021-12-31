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
### Armor Display
![](https://i.imgur.com/kWUkJoY.png)
* Trade Count: 4
* Storage Slots: 36
* Special Notes: Can only sell/purchase/barter for 1 of each type of armor piece.

## Trader Features
* Traders are owner-protected, meaning that only the traders owner can access the traders storage or break the trader.
* Traders log activity so that the owners can see who their biggest customers are, and what items are in the highest demand.
* Traders have a given number of trade slots (varies per trader) and a storage area of a matching size (9 times the number of trade slots)
* Trader have varying types of trades, and can be set to sell an item, buy an item, or barter one item for another. Each trade slot on a trader can be a different trade type, such that one trader can sell a bucket of lava and buy the empty bucket back.
* Trader owners can flag other players as allies so that they can access the trader storage for assistance with restocking & keeping track of the logs.
* Traders can have defined **[Trade Rules](https://github.com/Lightman314/LightmansCurrency/wiki/Trade-Rules)** that can change how players can interact with the trades. Trade rules can be applied to the trader as a whole, or only applied to a specific trade.
* When broken, traders will drop all items & coins in storage.

## Trade Types
### Sales
Sales are the default trade type that consist of the item you're selling, and the amount of money you are selling it for. You can sell up to a stack of an item in one trade, and the price can be set as high as you wish. In order for the trade to go through, you must have enough of the item being sold in storage to actually give to the customer, and once bought the money from the sale will go into the traders coin storage, and the item(s) sold will be removed from storage and given to the customer.
### Purchases
Purchases are the opposite of a sale that consists of the item you're buying and the amount of money you wish to pay for it, and can be distinguished from a sale as their button will be blue instead of gray. In order for the trade to go through, you must have enough money in the traders coin storage to actually pay for the item, as well as enough room in storage to store the purchased item. Once bought, the purchased item will go into the traders storage and the money paid will be removed from the traders coin storage and given to the customer.
### Barters
Barters are the most straightforward trade type that consists of the item you wish to receive, and the item you with to give in return. In order for the trade to go through you must have enough of the return item in storage and enough room in storage to store the item you are receiving. Once bartered, the item you are receiving is put into storage, and the return item is removed from storage and given to the customer.

## The Trading Screen
The trading screen appears when a user interacts with a trading machine as is what the customers will see when attempting to make a trade.

![](https://i.imgur.com/Ffc6igs.png)
* Above the players inventory to the right are 5 coin slots where the player can insert coins should they not have a wallet on their person.
* Above the coin slots is where the currently available money from both the players wallet & the coin slots are displayed.
* To the left of the coin slots are 3 item slots where items will be dispensed once bought, and where items that are being sold to the trader via a PURCHASE trade will be taken from.
* At the very top is where the list of trades are displayed. Both the item and the price text are displayed, however should the customer have insufficient funds (or for purchases/barters insufficient items) the price will display in red. Hovering over an item with your mouse will show the items details, as well as various information about the trade such as how many trades are in stock, and the items original name should a custom one be defined.
* For owners & allies, a chest button appears in the top-left corner allowing them to open the storage screen for the trader.
* For the owner, a coin collection button appears below the storage screen button. Hovering over the button will show how much money is in the traders coin storage, and clicking on it will automatically collect the coins and either place them in the players wallet, or in the traders coin slots.

## The Trader Storage Screen
The trading storage GUI is where owners & allies can edit & define a traders trades, add coins to storage for purchases, and restock items for sales/barters.

![](https://i.imgur.com/a0eMJQQ.png)
* Above the players inventory is the traders storage, which is where items will be taken from and deposited to when a trade is made.
* Along the left & right edges of the screen are the trade definition slots, which double as previews of the traders trades. From this screen you can define a trades item by left-clicking with a held item to define the stack, or right-click with a held item to increase the stack size by 1.
* Clicking the **$$** button next to a trade, will open the Trade Price Screen for that trade, allowing you to set the trades price, change it's type, give a sale/barter item a custom name, and define it's [Trade Rules](https://github.com/Lightman314/LightmansCurrency/wiki/Trade-Rules).
* Clicking on a trade item with an empty cursor will clear the item, and clicking on an empty slot with an empty cursor will open the Item GUI which will allow you to set the item from a list of all known items, allowing you to define purchases for items you do not have on-hand.
* To the right of the players inventory are 5 coin slots. Placing coins in those slots and clicking the button allows you to store coins in the traders storage to be used to fund Purchase trades.
* The 1st button along the top will return you to the Trading Screen.
* The 2nd button along the top will show and collect coins from the traders coin storage same as the coin collection button on the trading screen.
* The 3rd button along the top (**Aa**) allows you to change the traders name. Useful for players that don't want to lose a level to name the trader in an anvil.
* The 4th button along the top (**Log**) allows you to view the traders log, listing every trade carried out by this trader since it's creation. Clicking the **CL** button will clear the log data.
* The 5th button along the top opens an ally menu that allows you to add/remove allies for this trader, allowing them to access the storage screen and all the items within.
* The book button in the top-right allows you to edit the trader-wide [Trade Rules](https://github.com/Lightman314/LightmansCurrency/wiki/Trade-Rules).
* For players in admin mode, the yellow **C** button in the top-right allows you to enable creative mode for this trader. More details on creative mode can be found in the [Administrator Features](https://github.com/Lightman314/LightmansCurrency/wiki/Administrator-Features) page.

## The Item Price Screen
The item price screen appears when the trader owner/ally clicks the **$$** button for a trade, and is where they can set the trades price, custom names for items, as well as change the traders types and [Trade Rules](https://github.com/Lightman314/LightmansCurrency/wiki/Trade-Rules).

![](https://i.imgur.com/mUTgay2.png)
* At the very top of the screen is the price input area. You can click the up/down arrow above/below each coin to increase/decrease the price by 1 of that coin. Holding shift while clicking on the button will increase/decrease the price by 5 instead.
* Below the price input are 3 buttons labeled **Sale Purchase** and **Barter**. Clicking one of these will change the trade type to the type on that button, and you can tell which type the trade is currently by which button cannot be clicked on.
* The input field labeled **Display Name** is where you may define a custom name for the item being sold, although it will not make any changes to purchase items.
* The book button on the right side allows you to edit the [Trade Rules](https://github.com/Lightman314/LightmansCurrency/wiki/Trade-Rules) that affect this trade only. **Note**: Clicking this button will lose any changes to the price/trade type/custom name that you may have made.
* The button on the bottom labeled **Save** will set the price and other changes that you have made and return to the Trader Storage Screen.
* The button on the bottom labeled **FREE!** will flag the price as free, and save any other changes you have made and then return to the Trader Storage Screen.
* The button on the bottom labeled **Back** will return to the Trader Storage Screen without saving any changes.

## Universal Traders
There are also universal traders. Details of which can be found [here](https://github.com/Lightman314/LightmansCurrency/wiki/Universal-Traders).