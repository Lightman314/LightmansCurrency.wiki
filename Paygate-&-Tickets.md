## The Paygate
![](https://i.imgur.com/4NztC9H.png)

The Paygate is a unique trading machine in that it doesn't give an item in return for the payment, but it instead activates a redstone signal of the duration defined by the trade. It's also is unique in that it allows the owner to link a master ticket to the trade, and let customers use a matching ticket (or pass) to activate it instead of money. The redstone signal it outputs behaves the same as a redstone block, and redstone will automatically connect to it. While it's outputting a redstone signal, another trade cannot be triggered.

If a player is holding a valid ticket when right-clicking on the paygate, the paygate will automatically trigger a trade using that ticket as payment instead of opening the UI, allowing customers to quickly interact with the paygate.

### The Trading Screen
The trading screen works the same as any other trader. See the original [Trading Screen](https://github.com/Lightman314/LightmansCurrency/wiki/Trading-Machines#the-trading-screen) section for details.

One difference of note, is that there will be an additional button above the "Collect Money" button on both the Trading Screen and the Trader Storage Screen that allows you to collect any stored ticket stubs.

### The Paygate Storage Screen
The general layout of the Paygate's storage screen works the same as any other trader. See the original [Trader Storage Screen](https://github.com/Lightman314/LightmansCurrency/wiki/Trading-Machines#the-trader-storage-screen) section for details.

### The Basic Trade Edit Tab
![](https://i.imgur.com/rDdDpbR.png)

This tab allows you to view your trades, and make the most basic of edits. If you click on the price slot (left of the arrow) with an empty hand you will open the [Advanced Trade Edit Tab](https://github.com/Lightman314/LightmansCurrency/wiki/Paygate-&-Tickets#advanced-trade-edit-tab) for this trade. Clicking on the duration slot will do the same. If you click on the price slot with a valid **Master Ticket**, it will switch the trade to ticket mode, making the trade accept any tickets with said master tickets ID as payment instead of money.

You can take advantage of the +/- buttons in the top-right corner of the screen to add up to 4 trades to the Paygate, allowing you mix & match trade payments and output durations to let players spend a different amount of money for a different duration of redstone, pay with multiple ticket ID's, or give them the option to pay with either a ticket or money.

Note: Paying with a ticket will return a Ticket Stub to the player who interacted with the trade, and otherwise destroy the ticket. You may later buy the ticket stub back in another trader and use said ticket stub to print more tickets.

### Advanced Trade Edit Tab
![](https://i.imgur.com/tr1NLdE.png)
![](https://i.imgur.com/DBOrkqL.png)

This tab allows you to change the price of the trade (if not in ticket mode), and/or change the duration of the Redstone output (in ticks). Note that if the trade is in ticket mode, you cannot set the price as it will only accept tickets, but clicking on the input slot with an empty hand while on this tab will clear the ticket and revert the trade to once again require money. Like the Basic Trade Edit Tab, you can also pair a ticket by clicking on the input slot with a valid Master Ticket.

If the trade is in ticket mode, an additional option will appear where the price widget would normally be, allowing you to toggle its ticket stub handling. Your two options are to either store the Ticket Stubs in the Paygate (to be collected in the same manner that you would collect the stored money), or to return the ticket stub to the customers inventory.

Note: The Paygate limits the redstone duration to be no longer than 1 minute (1200 ticks).

## Ticket Machine
![](https://i.imgur.com/pg8a5sg.png)

The ticket machine is used to craft master tickets and normal tickets.

![](https://i.imgur.com/VcaIgCk.png)

You can craft a master ticket by putting any valid ticket material in the middle-left slot and clicking on the arrow. This master ticket will be unique to all other tickets, and you can view the master ticket's id by holding Shift while hovering over it. Master tickets can only be used to pair paygate(s) to their ticket id, or to craft matching tickets to be used as payment.

![](https://i.imgur.com/7g20d92.png)

Once you've crafted a master ticket, you can place it in the far-left slot and then tickets crafted by the ticket machine will have matching IDs to the master ticket. Tickets crafted this way will be usable with any paygate that's been paired to the master ticket used to craft them.

### Ticket Crafting Materials
* Paper
* Unwanted Master Tickets
* Unwanted Tickets
* Ticket Stub

## Ticket Kiosk
![](https://i.imgur.com/zNjCqDo.png)

The ticket kiosk is a unique trader that can handle 4 trade slots, but can only sell or purchase ticket-related items. However it has the advantage of having a built-in ticket machine, such that you can define a ticket sale with a master ticket and it will be able to print and sell child tickets so long as ticket crafting materials are in stock. It's also unique in that when it prints a ticket, said ticket will be named to the name defined in the Display Name field in the Price Screen.