As of v1.0.2.3, there is a new Team Manager screen that allows you to create & manage teams for use as an easy method of grouping allies for your group. You can open the Team Manager screen by pressing the Team Manager button in the top-right of your inventory (can be moved in the client config).

## How Teams Work
Once a team has been created in the Team Manager screen, they can be defined as a traders owner by any member of the team in the traders [ownership settings](https://github.com/Lightman314/LightmansCurrency/wiki/Trading-Machines#ownership-tab).

Once the trader is owned by that team, team admins/owners will have owner-level permissions for every trader owned by the team.

Team members will be given Ally-level permissions for every trader owned by that team, as defined in each traders [ally permissions](https://github.com/Lightman314/LightmansCurrency/wiki/Trading-Machines#ally-permissions-tab), and may/will vary between different traders.

## Team Manager Screen
Like the Trader Settings Screen, the Team Manager screen consists of several tabs.

### Team Selection Tab
![](https://i.imgur.com/7qGts4v.png)
* The team selection tab is where you select which team to view/edit. A list of teams that you are at least a member of will appear in the top-middle of the screen. If you are a member of more than 5 teams, you can use the scroll-wheel to scroll through the list.
* Clicking on a team will select that team, and the other tabs will appear at the top as appropriate for what you're allowed to do within that team.
* If you'd like to make a new team, simply type a team name into the text box at the bottom, and click the Create button. The team will then be created and auto-selected (may take a few seconds if you have high ping, as it need to wait for the server to actually create it and inform you of the new team's ID).

### Team Member Tab
![](https://i.imgur.com/eiKYR7d.png)
* The team member tab allows you to view all of the teams members. The team owners name appears in green, while team admins appear in dark-green.

### Team Name Tab
![](https://i.imgur.com/SrqcXfj.png)
* The team name tab allows you to rename the team. Can only be accessed by team administrators.

### Team Member Edit Tab
![](https://i.imgur.com/PGxoSwk.png)
* The team member edit tab allows you to add/remove team members as well as adding/promoting members to admin level.
* Can be accessed by anyone, however normal members cannot add other members, they can only remove themselves.
* Admins can add normal members, but cannot promote another player to admin, nor remove other admins (except for themselves).
* Only the teams owner can promote players to admin.

### Team Bank Account Tab
![](https://i.imgur.com/JXKUIpO.png)
* The team bank account tab allows you to create a bank account for this team, and define which members are allowed to access the bank account.
* Can only be accessed by the Team's Owner.
* Bottom button allows you to toggle which members have access to the teams bank account. Defaults to Owner Only, but can be set to Admins Only, or to all Members.
* Note that regardless of the permissions here, any member with permission to link a bank account to a trader owned by the team will be able to do so.
* Team Bank Accounts balance is shown at the below the screen.

### Team Ownership Tab
![](https://i.imgur.com/Fl1ENDe.png)
* The team ownership tab allows the owner to transfer the teams ownership to another player.
* When the owner transfers ownership to another player, the former owner will be added as a team admin.
* The team owner can also choose to Disband the team by clicking the "Disband Team" button at the bottom.
* **Warning**: When a team is disbanded, all traders owned by a team will revert their ownership to the most recent player owner.