# 1.0.0.7
**Released for 26.1.2 on 12/21/2026**

**Additions**
- Added the Freezer
  - Now crafted from concrete instead of concrete powder
  - Model now uses concrete texture instead of concrete powder texture
- Re-added the "Link to Bank Account" setting so that traders once again have their money storage linked directly to their owners bank account
- Added Jade option to also show the traders ID
- Added Ejection Management Menu
  - Completely redone from previous iteration, it's now a somewhat normal chest menu with a scroll bar that you can use to access extra items if more than 27 items have been ejected
  - Remains open even if all items are taken
- Traders now properly eject when broken by an external source, including updating their world state to a recoverable state
- Re-implemented the ComputerCraft compat
  - Due to internal changes, the types are fairly different from how they used to be, with trader nodes now adding methods instead of having a whole new trader peripheral for each trader type
  - Trader Node ids (with an "lc_node_" prefix) are now included in the trader peripherals additional types
  - Due to changes in how prices are stored, the getPrice/setPrice methods have changed
  - Since Item Trades no longer have a "barter" option, the "set/getBarterItem" methods have been removed from item trade peripherals
    - Pending an API for Trade Price types to add/remove methods for modifying the price. May end up making the Trade Price its own sub-peripheral similar to how trades are their own sub-peripheral.

**Changes**
- Updated mod info to include updated icon/banner files for the reworked mod list
- Owner data no longer writes the backup owner to file if it matches the normal owner
  - Should save a little file space and shrink packet sizes

**Bug Fixes**
- Fixed an issue where the `/lcadmin trader list <searchText>` command would claim the server has no traders when there simply aren't any traders that match the given search filter
- Fixed a crash that occurred when opening the display settings with no custom icon defined
- Fixed an issue where the "Cannot Afford" warning did not display properly for purchase trades
- Fixed an issue where item tooltips did not properly render when they were lenient with enforcing item data

**API Changes**
- Added `IMenuTrackingNode` interface for trader nodes, allowing certain trader types to keep track of what players are currently interacting with the trader in some way
  - Added hook to trigger these calls in all built-in customer and storage menus
  - Added `CustomerTrackingNode` which implements this, tracking all players interacting with the trader on the server and syncing the simpler player count to the client
- Added MachineAccessNode that can be added to normal traders if an addon features machines that can directly modify a traders settings/data
- Added a Bank Account money resource handler wrapper that will generate interaction notifications for the bank account after each successful interaction
  - Requires a new `BankNotificationGenerator` interface to actually generate the notifications
- EjectionDataCache is now server-only and will not sync any data to the client
- Added EjectionDataValidator that can be included in your EjectionEntry to remove items that shouldn't be ejected
  - Always runs on the logical server, and validates every 5 seconds
  - Has an EjectionDataValidatorType with a map codec for encoding/decoding
  - Default implementation can be seen within the `TraderValidator` implementation

# 1.0.0.6
**Released for 26.1.2 on 12/14/2026**

**Additions**
- Added the Ticket Kiosk trader
  - Changed the recipe to require the Ticket Station and a chest to craft
  - Now has 8 trade offers by default instead of its original 4
  - Updated code/durability input methods to match the reworked Ticket Station menu
  
**Changes**
- Removed the various "bonus tooltips" from the trader items tooltips (the "Hold SHIFT to view details tooltips)
  - Said information is now visible through JEI's info tab instead

**Bug Fixes**
- Fixed an issue where item trades don't properly save/load their trade's direction (sale/purchase)
- Fixed an issue where stock calculations ignored items in storage that were placed immediately after other matching storage items due to improper transaction usage

**API Changes**
- Made various changes and abstractions to allow Item Trades to support different `TradeItem` implementations

# 1.0.0.5
**Released for 26.1.2 on 12/11/2026**

**Additions**
- Added the paygate conflict mode setting
- Added Jade integration for the following:
  - Paygate (same as previously available in older LC versions, displaying the time remaining on the redstone outputs)
  - All Traders (displays a preview of the available trades and, by default, hides the traders item/fluid/energy storage from the customer)
  - Cash Register (displays title of linked traders or how many traders it's linked to if it's linked to more than can be feasibly be displayed)
- Added the Discount Codes trade rule
- Added the Apply Discount Codes trader menu tab
- Added the Wallet Bank Access menu
- Added Golden Tickets
  - Now requires a gold nugget instead of a gold ingot to craft golden tickets
- Re-added Teams and the Team Management menu
  - Team Selection now shows the teams icon
  - Team admins can now customize the teams icon as well as determine if the icon should include the teams member count as part of the icon
    - Since the Team Management menu doesn't show the players inventory, you will only be able to define this with JEI ghost slots at the present moment (or items cheated in from JEI)
  - The customized icon is now displayed for both Bank Account selection & Ownership selection (if not customized, the default alex head will still be used)
  - Name & Icons are now their own independent settings tab, with Ownership/Disbanding being alone in their own owner-only tab.
  - Clicking the "Disband Team" button now shows a pair of Yes/No confirmation buttons to make it easier to avoid accidental mis-clicks.
- Added the `/lcadmin trader prepareForStructure <traderPos>` command.
- Added a new `/lcadmin trader forceState <trader> <state>` command that you can use to force traders into a specific world state (normal, held as item, etc.) if the trader data gets desynced from the actual in-game status via external world editing.
- Added the `/lcbank` command and most of it's sub-commands
  - Have not yet added the "delete" commands
  - All account targeting commands now using resource-location safe names (i.e. "all_players" instead of "allPlayers", etc.
  - All "player" account arguments now require an additional online/offline sub-argument (instead of only the delete command).
    - For multi-account commands, the offline section will still only accept a single account
  - Added new "query" sub-command which only contains an "amount" argument. Returns 1 if the account has the money available, returns 0 otherwise (and also presents this info in text form for players running the command)

**Changes**
- Unused tickets (current uses = max uses) will no longer show a durability bar
- Damaged ticket-like items (current uses < max uses) can no longer be stacked (to prevent the durability bar from covering the count)
  - Undamaged ticket-like items can still be stacked to the default max stack size
- Ticket Station can now have items inserted/removed with hoppers and other item moving machines
- Bank Accounts now only sync critical data (the account balance) unless the "advanced" data is requested
  - Should help optimize initial log-in packets as the client no longer is spammed with every single bank accounts notification list, etc.
  - Added API methods to request the bank accounts advanced data (uses the existing tracking systems)
  - Added methods to the `BankAccount` and `BankReference` to initiate and abort advanced data tracking

**Bug Fixes**
- Fixed an issue that resulted in the Paygate resetting back to a full 16 trades when reloaded
- Fixed an issue that prevented you from toggling the wallets sound option
- Fixed an issue that resulted in the wallet slot also appearing in your inventory while curios is present
- Fixed an issue that resulting in the Ticket Price display item showing a durability bar
- Fixed an issue where unlimited ticket storage doesn't properly revert back to its snapshots properly, resulting in the client constantly incrementing the ticket stub storage count when displaying the trades info
= Fixed an issue where I forgot to register the item handler for the Armor Display trader
- Fixed an issue with how coupond codes were encrypted, making all previously crafted coupons invalid (fortunately the recipe allows recycling, so no resources will actually be lost)

**API Changes**
- Added `#lightmanscurrency:uses_coupon_codes` tag for both Trader Nodes and Trade Rules that determines if the coupon code input tab should be present
- Added new TradeCustomer.PREVIEW constant (and matching TradeCustomer.CustomerType.PREVIEW type)
  - Used for customer-displays that don't have the full context (like Jade information)
  - By default this customer flag blocks the collection of the trade messages so that no `!!!` is drawn over the arrow because of the non-existent customers lack of payment.
- BankAccountSource now has an additional method for registering bank account arguments so that modded bank accounts can be seamlessly added to bank-related commands
  - "Single Account" arguments are for commands that only target a singular bank account (like /lcbank view)
  - "Multi Account" arguments are for commands that can target multiple bank accounts (like /lcbank give)
  - "Wildcard" arguments are simple multi-account arguments that don't require any additional arguments (i.e. "all_players","all_teams", etc.)
- Removed BankAccount stream codec and FancyPacketType.
  - Added `BankAccount#getInitialSimplePacket` and `BankAccount#getInitialAdvancedPacket` to be used for syncing a bank accounts data
  - Added `BankAPI#setAccountsAdvancedDataChanged` to inform the system that a sync packet should be sent
  - BankAccount#setListener now requires a `BankAccountListener` instead of a `Runnable`, which includes extra data such as whether the changed data was tracking-only data or not.

# 1.0.0.4
**Released for 26.1.2 on 11/13/2026**

**Additions**
- Added the Paygate
  - Did not implement any special ticket handling as ticket prices are now a universal feature.
- Added the Ticket Stub Storage to all "normal" traders for convenience
  - Collect Ticket Stub button will only appear if a ticket stub is currently stored, or if a ticket trade is present that requests that the ticket stubs be collected by the trader.

**Bug Fixes**
- Fixed an issue where the server didn't properly forget your tracking status when you left, resulting in it assuming you already have the traders data when you later re-join.
- Fixed a crash that would occur when successfully completing a free trade.

**API Changes**
- TradeContext builders now require a `Level` instead of an `ISidedContext` instance
  - The level may be null if a non-null trader is provided
  - The sided context is now obtained from the level directly when available (and from the trader if not)
  - Added TradeContext#getLevel to obtain the level from the trade's context. Required for Paygate Trade's to obtain their Block Entity and check its activation state, activate the paygate, etc.

# 1.0.0.3
**Released for 26.1.2 on 11/08/2026**

**Additions**
- Re-implemented persistent trader's
  - Persistent Trader Settings tab will appear within the traders settings if the player is in admin mode allowing you to make a persistent trader copy
    - When a persistent trader is copied, it will no longer reload all persistent traders, it will instead only load the new trader.
  - Persistent Traders are now loaded as 1 trader per .json file. All files within the `config/lightmanscurrency_persistent_traders/` folder will attempt to be loaded.
  - Disclaimer: The formatting of the persistent trader file has changed.
- Added the coin data and persistent traders to the `/lcconfig reload <file>` command as file options.
- Added the Ticket Station
  - Reworked the UI to allow recipe selection by clicking a button (similar to the vanilla stonecutter) instead of requiring that you scroll over a display slot
  - If only one valid recipe is present, that recipe will be selected automatically.
  - Ticket Station output slot now spawns the resulting item for collection in the same manner that vanilla crafting tables do, removing the need to manually click a button to craft tickets (aside from selecting the recipe if multiple options are present).
- Added the Master Ticket, Ticket, and the Ticket Stub
  - Normal Tickets can now have their durability/uses defined in the Ticket Station when crafted
  - Because of this the Pass is no longer needed, and will not be re-added.
  - Internal Rework of how tickets are handled
    - Master Tickets obtain the ticket to be displayed for ticket trades from a data map.
	- Tickets obtain the ticket stub they should spawn when consumed from a data map
	- Ticket related tags are now for informational purposes only and have no in-game function
	- Ticket Stub Collection & Ticket Consumption now have their own `Resource`-style interface for custom collection implementations
- Added a "Ticket Collection" trade price option (behaves similar to ticket prices from the Paygate trader)
  - You can now define how many ticket uses are required by scrolling in the advanced edit tab, or by right-clicking on the price input with the same master ticket
  - Ticket Collectors will automatically wrap any item resources provided by the trader and customer, so this will be compatible with any trader that supports item trades.
- Added the Coupon
  - Similar to the Ticket rework, Coupons now have their own `Resource`-style interface for custom collection implementations
  - Discount Code rule and manual code inputs are still WIP and not yet available, making coupons not particularly functional at this time.

**Bug Fixes**
- Fixed a crash that occurred when launching on a dedicated server
- Fixed an issue where money trades didn't properly take the customers money if the admin trader wasn't also storing the money to its storage (but still completed the rest of the trade)

**API Changes**
- TraderAPI now includes `getTrader` methods for getting them from the traders persistent ID.
- `TradePrice` instances must now implement `supportsModification` to indicate to rules as to whether it can be modified by a price-modifying rule.
- TradeRuleHolder now has `canPotentialPriceBeModified` and `canCurrentPriceBeModified` methods for price modifying rules to query and determine if they can be properly activated.
  - `canCurrentPriceBeModified` is now properly implemented by the abstract `TradeDataWithRules` class.

# 1.0.0.2
**Released for 26.1.2 on 10/18/2026**

**Additions**
- Added Allies and Ally Permissions settings tabs
- Re-implemented the Villager Merchant Menu compatbility that auto-moves coins to/from your wallet when they're involved in a villager's trade offer.
- Portable ATM/Terminal can now be equipped to the curio charm slot and accessed via key-bind
- Added all remaining Trade Rule's except for the Discount Code rule (as coupons have not yet been implemented)
- Added the Armor Display trader
- Setting for pushing notifications to members is now accessible at all times, not only for team-related owners.
- Added the button to the inventory menu that opens your personal notifications
  - Now also has an additional tab that displays your personal stats.

**API Changes**
- `PermissionType` now has two new methods that must be implemented.
  - `getValueClass` to obtain the class of the value so that we can detect if an object is a valid value for this permission type
  - `getValueText` to obtain a text component representing the given value
- Made helper classes for UUID -> thing tracking, which is now used for Player Stats and Player Notification tracking.
  - Changed the PlayerStatsAPI tracking methods to reflect these changes. They now also utilize tracking keys similar to how trader tracking works (just without the complexities of multiple tracking tiers)
  - Added start/stop tracking methods to the NotificationAPI to track player notifications.
    - By default players always track their own notifications so that the "View Notifications" button can display the unread messages sprite correctly.

# 1.0.0.1
**Released for 26.1.2 on 10/11/2026**

**Additions**
- Gave ownable blocks the `#dragon_immune` and `#wither_immune` block tags so that they can no longer be griefed by those bosses.
- Re-implemented the search API, giving the search bar in the Terminal actual functionality.
- Players in Admin Mode can now add/remove trades to traders via +/- buttons that appear in the simple trade edit tab.
  - These buttons will also function for other traders with a flexible number of trade offers like the Paygate or Energy Trader, etc.
- Players in Admin Mode can now access the "Admin Settings" tab, which has a toggle for the "Unlimited Stock" and "Store Price" settings.
  - Add/Remove Trade buttons no longer exist in this tab unlike older versions.
- Added the Cash Register
- Money given to the player after a trade interaction that does not fit in your wallet will now go into the coin slots first and your inventory second.
- Entities and Chests should now drop/spawn coin loot as configured in the common config
- Various wallets will now spawn in chests (old end city and bastion spawns plus some new spawns just because)
- Added Banker & Cashier Professions
  - Only Banker has trade offers at this time
  - Tweaked some of the Banker's Trade Offers
    - Money Mending Trade Offer now offers a random enchantment with the `#lightmanscurrency:money_mending` tag.

**Removed**
- Removed the `addCustomWanderingTrades`, `addBanker`, and `addCashier` config options as villager trades are handled by data packs now and thus these options are no longer necessary.
  - If you wish to disable these trades, vanilla provides methods to remove entries via data-packs (and the banker/cashier trades can be removed by simply overriding the relevant villager trade tag with an empty set)

**Bug Fixes**
- Fixed an issue where the Clipboard Settings didn't properly have access to the correct data when writing the data to text (i.e. books)
- Fixed an issue where Item Network Traders crashed when placed
- Fixed several issues with the ATM's Bank Account Related tabs
- Tweaked a couple of things with how my Block Entities sync data to nearby players.
- Fixed an issue that broke the positioning of various text displays

**API Changes**
- Replaced all `BiConsumer<ItemStack,TransactionContext>` overflow handlers with a proper `OverflowHandler` interface in the `MoneyAPI` methods.
- Replaced the `boolean allowOverflow` argument for `MoneyAPI#getPlayersMoneyHandler` with a new `OverflowHandler.Modifier` argument that allows you to instead modify the item overflow handler to inject your custom item intercepts more safely.
  - Results of this getter will not be cached, however it does accept a nullable modifier which will return the "normal" cached money handler.

# 1.0.0.0
**Released for 26.1.X on 10/2/2026**

First public *Beta* release of the 26.1 port and rework. Below is a list of all of the currently ported features and any changes made from the 1.21 and 1.20.1 versions:

### Wallets
- All 6 "normal" wallets (copper -> netherite) + the Ender Dragon & Nether Star wallets.
- Wallets do not currently have functional bank access, though I have *theoretically* implemented this on the ATM.
- Ender Dragon wallet is now craftable via Netherite Wallet + Dragon Head.
- Curios API integration is also implemented for players who prefer to keep all their extra equipables in one place.
- `lightmanscurrency:keep_wallet` game rule is still present and functions as normal.
- Replaced the `coinDropPercent` game rule with a new server config option within the wallet section that allows for a more precise percentage of coin drop rate to be defined.
  - Coin Drop Rate is now followed regardless of the keep_wallet/keep_inventory game rules state (allowing the wallet to drop in addition to some of its contents)
### Coins
- All 6 coins are present along with their Coin Pile and Coin Block equivalents
- All 6 chocolate coins are present along with their Coin Pile and Coin Block equivalents
- Emeralds are still qualified as coins
- Coin Mint is implemented and functioning as intended (I will revisit 1.21/1.20 to fix a minor issue with the coin mint)
- Coin Entity Drops are implemented, however coin chest spawns are not yet implemented.
- Re-worked the `MasterCoinList.json` into a set of `chain_name.json` files that are located within the `config/lightmanscurrency_coin_data/` folder. Format is mostly the same, however most entries are now lowercase instead of upper case, and each file only contains one chain entry (with the chain id being determined by the name of the file).
  - Chocolate Coin chain is now actually written to the coin list data config instead of being hard-coded unless overwritten.
  - A "main" chain is still required, and if none is detected the default "main" chain will be forcibly loaded before other chain data is loaded.
### ATM
- ATM Tabs are now dual-sided instead of being purely client-sided.
- ATM's are now *partially* functional within quarantined dimensions (you can exchange coins in them, but you cannot access bank accounts/salaries)
- I did implement the bank account tabs of the ATM (but not salaries), but I completely forgot to test them so... let me know if something broken I guess.
### Traders
- All original "normal" item traders are present (display case, shelves, vending machines, etc.)
- Trader Blocks now drop as the linked block item instead of being fully dismantled when broken by the player.
  - Said item is now also placed directly into your inventory for anti-theft purposes.
  - Previous "Pick up as item" button has been replaced with a "Delete Trader" button.
- Admins who select blocks with Ctrl + Middle Mouse will now obtain a trader item with a "Copied Trader" data component which will create a brand-new trader when placed that is an exact copy of the original at the time that it was copied.
- Item Position resource pack data is implemented exactly as it was previously.
- Item Capacity Upgrades and Network Upgrades are present and functional.
- Network Terminal is present and mostly functional. (Search box is currently ignored, and sorting has not yet been implemented).
- Trade Rules back-end is implemented, however only the "Free Sample" and "Player Trade Limit" rules are implemented at this time for testing purposes.
- Settings Clipboard is implemented, and since it's implemented so early in the port it will be *significantly* easier to make sure that every trader part will be properly compatible with this method of copying traders.
- Reworked and hopefully optimized the scrolling trade area. Scrolling is now handled on a per-pixel basis (with a new client config option for a scroll multiplier/sensitivity option), and when multiple traders are present each traders name will now appear in-between the trades to indicate which trader those trades belong to.
  - When a title is scrolled off of the top it will become "pinned" to the top in its normal position.
### Back-end/Nerdy Stuff
#### Trader Data Division
- There is now only a singular final `TraderData` class that will encompass all traders.
- Each Trader's data has now been divided into smaller "Trader Nodes", each of which stores only the data relevant to itself.
- The Trader's `TraderType` defines what nodes should be present in the traders data.
  - The `TraderType` **and** the TraderData constructor can also accept additional arguments to the node before its nodes are constructed so that singular nodes can have varying initial data.
  - Used by Trader Blocks to define a traders initial trade count. Used by the TraderType to define how many upgrade slots the data supports.
- Trader Node's can implement various interfaces to modify a traders functionality. You can obtain a list of all nodes attached to the trader that implement a certain interface/extend a certain class via various helper methods.
#### Improved/Optimized Trader Packets
- Players must now request to track a trader before non-basic data is sent to the client (the basic data being the traders ID and type so that they at least **exist** on both sides at all times).
  - Trader nodes may also define additional data that should be synced regardless of tracking status if necessary to avoid errors (i.e. the upgrade node syncs how many upgrade slots it has 
- When a player is not tracking a trader, they do not receive any update packets for that trader, avoiding unnecessary packet bloat for in-world only traders.
- Traders can now filter packets depending on who it's actually relevant for (i.e. it won't send Player #2 the interaction timestamps of Player #1 for the Player Trade Limit rule as it will have no effect on their gameplay)
- Tracking is automatically requested when relevant blocks are nearby or interacted with:
  - Loading the chunk with a trader's block entity will initiate tracking the trader as a customer and will receive the majority of relevant data that's needed for rendering (storage for stock calculations, the trades and trade rules, the owner so we know if you can break the thing, etc.)
  - Opening the trader's customer menu will further enforce a customer-level tracking of the trader.
  - Opening the Network Terminal menu will request customer-level tracking of all traders accessible via network-trader.
  - Opening the trader's storage menu will request a "storage-level" tracking of the trader which will further synchronize settings that are not needed on the client to interact with the trader (such as the traders notifications/logs, various settings that aren't relevant client-side, etc.)