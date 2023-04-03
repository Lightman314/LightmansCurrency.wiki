## The Trading Core
In order to craft any type of trader, you must first craft (or purchase) a trading core.

![](https://i.imgur.com/DC50zeZ.png)

The trading core is the core part of every trader that handles the automatic distribution of money & items.

## Trading Machine List
### Shelves
![](https://i.imgur.com/0ASMdhZ.png)
* Trade Count: 1
* Special Notes: Can be crafted using any vanilla wood type.
### Display Case
![](https://i.imgur.com/Qv97s5g.png)
* Trade Count: 1
### Card Display
![](https://i.imgur.com/UGGQMDn.png)
* Trade Count: 4
* Special Notes: Can be crafted using any vanilla wood type.
### Vending Machine
![](https://i.imgur.com/tufh6Va.png)
* Trade Count: 6
* Special Notes: Can be dyed to all 16 vanilla colors in a crafting table, and washed white in a crafting table with a bucket of water.
### Freezer
![](https://i.imgur.com/O475iqD.png)
* Trade Count: 8
* Special Notes: The freezer door opens and closes like a chest when being used by a player. Color of the freezer depends on the color of concrete powder used to craft it.
### Large Vending Machine
![](https://i.imgur.com/pjYCLyr.png)
* Trade Count: 12
* Special Notes: Can be dyed to all 16 vanilla colors in a crafting table, and washed white in a crafting table with a bucket of water.

## Specialty Trader list
Specialty traders behave similarly to your standard item trader, but have certain sale item restrictions and behavior.
### Armor Display
![](https://i.imgur.com/Qvwpj0q.png)
* Trade Count: 4
* Special Notes: Can only sell/purchase for 1 of each type of armor piece (Head/Body/Legs/Feet).
### Ticket Kiosk
![](https://i.imgur.com/SpEZAkW.png)
* Trade Count: 4
* Special Notes: Can only sell/purchase ticket materials or tickets. Tickets being sold must be defined by clicking on the slot with a Master Ticket. When selling tickets, it will automatically re-name the sold ticket to the defined custom name, and can/will print the ticket from any ticket materials within the traders storage.


## Trader Features
* Traders are owner-protected, meaning that only the traders owner can access the traders storage or break the trader.
* Traders log activity so that the owners can see who their biggest customers are, and what items are in the highest demand.
* Traders can store any item(s) that are being either sold or purchased. Default item limit is 576 (9x 64), but this can be upgraded by giving the trader some item storage capacity upgrades.
* Traders have varying types of trades, and can be set to sell an item, buy an item, or barter one item for another. Each trade slot on a trader can be a different trade type, such that one trader can sell a bucket of lava and buy the empty bucket back.
* Trader owners can flag other players as allies so that they can access the trader storage for assistance with restocking & keeping track of the logs.
* Traders can be owned by a [team](https://github.com/Lightman314/LightmansCurrency/wiki/Teams), allowing all members of the team to manage the trader as though they were on the ally list, and all team admins to manage the trader as though they were the traders owner.
* Traders can have defined **[Trade Rules](https://github.com/Lightman314/LightmansCurrency/wiki/Trade-Rules)** that can change how players can interact with the trades. Trade rules can be applied to the trader as a whole, or only applied to a specific trade.
* Traders can be linked to their owners bank account in the Trader Settings. Full details can be found [here](https://github.com/Lightman314/LightmansCurrency/wiki/Bank-Accounts-&-ATM#traders).
* Traders can be turned into a [Network Trader](https://github.com/Lightman314/LightmansCurrency/wiki/Network-Traders) by giving it a Network Upgrade.
* When broken, traders will drop all items & coins in storage.
* When broken illegally (through another mods mining machine, setblock commands, etc.) the trader and its contents will be placed into an emergency ejection inventory that you can access through your inventory.

## Trade Types
### Sales
Sales are the default trade type that consist of the item(s) you're selling, and the amount of money you are selling it for. You can sell up two item stacks in one trade (either two stacks of the same item, or two different items), and the price can be set as high as you wish. In order for the trade to go through, you must have enough of the item being sold in storage to actually give to the customer, and once bought the money from the sale will go into the traders coin storage, and the item(s) sold will be removed from storage and given to the customer.
### Purchases
Purchases are the opposite of a sale that consists of the item(s) you're buying and the amount of money you wish to pay for it. In order for the trade to go through, you must have enough money in the traders coin storage to actually pay for the item, as well as enough room in storage to store the purchased item(s). Once bought, the purchased item(s) will go into the traders storage and the money paid will be removed from the traders coin storage and given to the customer.
### Barters
Barters are the most straightforward trade type that consists of the item(s) you wish to receive, and the item(s) you with to give in return. In order for the trade to go through you must have enough of the sell item(s) in storage and enough room in storage to store the item(s) you are receiving. Once bartered, the item(s) you are receiving are put into storage, and the sold item(s) are removed from storage and given to the customer.

## The Trading Screen
The trading screen appears when a user interacts with a trading machine as is what the customers will see when attempting to make a trade.

![](https://i.imgur.com/676YkAQ.png)
* Above the players inventory to the right are 5 coin slots where the player can insert coins should they not have a wallet on their person.
* Below the coin slots is where the currently available money from both the players wallet & any money in the coin slots are displayed.
* At the very top is where the list of trades are displayed. Trades are generally displayed as **Input** -> **Output**, where the input is any money/items that the customer are expected to pay, and the output is what the customer will receive after paying. Hovering over an item with your mouse will show the items details, as well as various information about the trade such as how many trades are in stock, and the items original name should a custom one be defined.
* For owners & allies, a chest button appears in the bottom-left corner allowing them to open the storage screen for the trader.
* For the owner & allies with coin collection permissions, a coin collection button appears above the storage screen button. Hovering over the button will show how much money is in the traders coin storage, and clicking on it will automatically collect the coins and either place them in the players wallet, or in the traders coin slots.
* If the trader is a Network Trader (either via upgrade or natural process), a "Back to Terminal" button will appear below the Storage Button (if applicable), pushing the buttons above it upwards slightly.

## The Trader Storage Screen
The trading storage GUI is where owners & allies can edit & define a traders trades, add coins to storage for purchases, and restock items for sales/barters. It consists of several tabs detailed below.

On every tab the following buttons are above the screen.
* The 1st button along the top will return you to the Trading Screen.
* The 2nd button along the top will show and collect coins from the traders coin storage same as the coin collection button on the trading screen.
* The 3rd button along the top allows you to view the traders log, listing every trade carried out by this trader since it's creation. 
* The 4th button (next to the log button) will appear if there are any trades in the log, and allows you to clear the log.
* The Gear button in the top-right opens the trader settings screen, allowing you to add/remove allies, change the traders name, and many other advanced settings.
* The book button in the top-right allows you to edit the [Trade Rules](https://github.com/Lightman314/LightmansCurrency/wiki/Trade-Rules). If you're on the storage or basic trade edit tab it will edit the Trader-Wide trade-rules, but while a specific trade is opened in the Advanced Trade Edit Tab it will instead edit the trade rule for that trade alone.

There will also be 5 coin slots above the players inventory to the right, and when coins are placed in there a button will appear to the right of them that allows you to deposit those coins in the traders storage (to be used as payment for any purchase trades).

### Basic Trade Edit Tab
![](https://i.imgur.com/Dvkfs3Q.png)

This tab allows you to quickly edit the basics of your trades, such as what items they're selling, etc. If you click on any empty item slot (usually given a placeholder [], but may change depending on a traders restrictions) while holding an item, you can define the item being sold/purchased. Right-clicking with an empty cursor will decrease the quantity by 1, while right-clicking with a matching item will increase it by 1. Clicking on an empty slot with an empty cursor, clicking in the price area, or simply clicking in an empty portion of the button will open the [Advanced Trade Edit Tab](https://github.com/Lightman314/LightmansCurrency/wiki/Trading-Machines#advanced-trade-edit-tab) while automatically selecting the relevant portion of the trade.

### Trader Storage Tab
![](https://i.imgur.com/XqPqqsj.png)

This tab allows you to put items into or out of storage. You can shift-click items in/out of storage, or simply move them with your mouse. By default you can hold 9x64 items of each type in storage (ignoring stack limits of items that normally cannot be stacked such as tools/weapons), but your storage space can be upgraded by crafting an Item Capacity Upgrade and placing it in one of the 5 upgrade slots to the right. Note that the traders storage can only accept items that are being purchased or sold in one of the defined trades.

### Advanced Trade Edit Tab
![](https://i.imgur.com/CwI1wOQ.png)
![](https://i.imgur.com/7X2a5gW.png)

This tab allows you to change the trades type, set the price (if applicable), or set a trades item to an item that you don't have in your inventory. The current trade type is displayed in the button on the top-left, and clicking it will cycle the trade through the valid trade types (sale -> purchase -> barter). The currently selected portion of the trade will have a small arrow above it. If the price is selected, a price selection widget will appear that you can use to define the trades price. If an item is selected, a Custom Name input will appear (if the selected item is an output), and an item selection widget will appear where you can search for items and define the trade with an item from that list.

## The Trader Settings Screen
The trader settings screen, consists of several tabs, each of which includes a different setting or customization option for you to edit. You can always return back to the storage screen by clicking the back button in the top-left corner of the screen.

### Trader Name Tab
![](https://i.imgur.com/PXNRgTW.png)
* On this tab you can change and/or reset the traders custom display name, as would appear in the title of the storage/trader screen.
* If you have the Link bank account permission, a checkmark toggle button will appear, allowing you do enable or disable a bank account link. Full details on what this does can be found [here](https://github.com/Lightman314/LightmansCurrency/wiki/Bank-Accounts-&-ATM#traders).
* If in [Admin Mode](https://github.com/Lightman314/LightmansCurrency/wiki/Administrator-Features#moderation), the Creative toggle button will also appear on this screen in the top-right corner. You can get a better idea of the features of a creative trader [here](https://github.com/Lightman314/LightmansCurrency/wiki/Administrator-Features#creative-traders). While the trader is in creative, you can add/remove trades (between 1 & 16) by clicking the +/- buttons that appear next to it.

### Trader Allies Tab
![](https://i.imgur.com/JUeg4d0.png)
* On this tab you can add/remove other players from the list of allies. Simply type the account name into the text box, and click the Add button to add them to the list of allies, or click the Remove button to the list of allies.

### Ally Permissions Tab
![](https://i.imgur.com/bBxMGXg.png)
* On this tab you can define what permissions players on the ally list have. Note that some permissions require other permissions to work (i.e. they must have permissions to Access Settings in order to be capable of changing the trader's name, etc.)
* The permissions available for edit may/will depend on the traders type (e.g. only item traders will have the "Change Item Settings" permission)

### Ownership Tab
![](https://i.imgur.com/19wpnO3.png)
* On this tab you can transfer the traders ownership to another player, or to a Team. For more details on how to create a team, and how they interact with traders go [here](https://github.com/Lightman314/LightmansCurrency/wiki/Teams).

### Settings Log Tab
![](https://i.imgur.com/yXEJuDt.png)
* On this tab, you can view the history of all changes done on the settings tab. Mostly used for administrative purposes, so that you can tell who did certain behaviors such as giving the trader an inappropriate custom name, etc.

### External Input/Output Tab
![](https://i.imgur.com/iPicTPd.png)
* This tab is unique to Item Traders, and does not exist on universal item traders. It allows you to define sides from which items can be added or extracted from the traders storage. If the green square is shown on that side, input/output is permitted from that side.
* By default input is limited to only allow items to be added if the trader has a valid trade that is selling that item. This can be disabled by unchecking the box next to the Limit Inputs text.
* By default output is limited to only allow items that are being purchased or bartered for to be extracted. This can be disabled by unchecking the box next to the Limit Outputs text, however this is not recommended as it will allow items being sold to be extracted, thus running the trader out of stock.
* **Note**: Due to how the Display Case does not rotate based on your placement angle, it's back will always be north, and left will always be west.

## Network Traders
There are also network traders. Details of which can be found [here](https://github.com/Lightman314/LightmansCurrency/wiki/Network-Traders).