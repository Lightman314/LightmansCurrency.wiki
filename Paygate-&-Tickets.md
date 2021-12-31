## The Paygate
![](https://i.imgur.com/eMU77nw.png)

The Paygate is a unique trading machine in that it doesn't give an item in return for the payment, but it instead activates a short redstone signal as defined by the paygates owner. It's also is unique in that it allows the owner to link a ticket id to it, and let customers use a ticket to activate it instead of money. When the paygate is outputting a redstone signal, it behaves like a redstone block.

![](https://i.imgur.com/gCEMQsX.png)
* At the very top is the price input (owner only) where the owner can define the price. Set to 0 to only accept tickets.
* On left edge is the coin collection button (owner only), where the owner can view and collect the traders stored money.
* Above the players inventory to the right are 5 coin slots where the player can insert coins should they not have a wallet on their person.
* To the left of the coin slots is the ticket slot where customers can insert their ticket for alternative payment, and where the owner can define the master ticket.
* On the top-right is the activation button, which the customers must click in order to activate the redstone signal.
* To the left of the coin & ticket slots is the duration input (owner only) where the owner can define how long the redstone signal will last when activated. Can be anywhere between 1 - 200 ticks (1/20th - 10s).

When a ticket is consumed as payment, a ticket stub will be returned to the player so that the ticket may be recycled.

For easy access, paygates can also be activated without opening the UI by right-clicking on them with a valid ticket. Doing so will add the ticket stub to the players inventory and activate the paygate.

### Paring Tickets to the Paygate
![](https://i.imgur.com/SpMLPOD.png)

To pair a ticket to the paygate, you simply need to place a master ticket in the ticket slot, and click the "Pair Ticket ID" button that appears to the left of it. From then on, all tickets created from that master ticket will be acceptable as payment for that paygate. Note that you can pair one master ticket to multiple paygates, but you can only pair one master ticket to each individual paygate.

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