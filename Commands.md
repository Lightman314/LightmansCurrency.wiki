# Commands

Lightman's Currency adds a few commands to the game. Most of which are admin-only, but there are a few commands that are not. The commands are as follows:

### Public Commands
`/lcbaltop [<page>]` Lists the top bank account balances of all players on the server. Only displays 10 entries per page.

### Admin Commands
`/lcadmin help` List helpful info on what the /lcadmin sub-commands do.

`/lcadmin toggleadmin` Enables or Disabled `ADMIN MODE`, which is required to access admin features such as accessing other players bank accounts, accessing another players trader's storage, or making a Creative Trader.

`/lcadmin universaldata list` Lists helpful info on all network traders in existence, such as world position, owner, etc.

`/lcadmin universaldata search <searchText>` Similar to `/lcadmin universaldata list`, but it filters the traders based on the searchText (useful for finding all traders owned by a player, or with an inappropriate name, etc.)

`/lcadmin universaldata delete <dataID>` Allows you to forcibly delete a network trader. Note that doing so will forfeit all items/money within the trader, so manually locating and breaking the traders block is preferred. You may use `/lcadmin universaldata list` to get a traders UUID for deletion.

`/lcreload` Reloads all Lightman's Currency json configuration files, such as the persistentTraders.json, the MasterCoinList.json, and the ATMData.json.