# Server Commands
## Scoreboard
* `/asb toggle on` -  enable the scoreboard
* `/asb toggle off` - disable the scoreboard
## Protections
* `/ps get [block]` - Get a protection. Can be charged with currency.
* `/ps info members|owners|flags` - Use this command inside a ps region to see more information about it.
* `/ps add|remove [playername]` - Use this command to add or remove a member of your protected region. Add -a (/ps add -a [name] to add to all regions you own.
* `/ps addowner|removeowner [playername]` - Use this command to add or remove an owner of your protected region.
* `/ps flag [flag] [value|null|default]` - Allows players to set their region flags.
* `/ps rent [lease|rent|stopleasing|stoprenting]` - Allows players to lease out their own regions, and rent other regions.
* `/ps tax` - Allows players to pay and manage tax payments.
* `/ps buy`- Buy the region you are currently in.
* `/ps sell [price|stop]` - Sell the region you are currently in.
* `/ps hide` - Use this command to hide your protectionstones block.
* `/ps unhide` - Use this command to unhide your protectionstones block.
* `/ps name [name|none]` - Nickname your region to help identify it easily.
* `/ps home [name/id (optional)]` - Teleports you to one of your owned protected regions.
* `/ps sethome` - Set the home location of an owned region.
* `/ps tp [id/player] [num (optional)]` - Teleports you to a region, or one of a given player's regions.
* `/ps toggle|on|off` - Use this command to turn on or off placement of protection stones blocks for yourself.
* `/ps view` - Use this command to view the region's boundaries.
* `/ps unclaim [id (optional)]` - Use this command to pickup a placed protection stone and remove the region.
* `/ps priority [number|null]` - Use this command to set your region's priority.
* `/ps list [playername (optional)]` - List the regions you or another player owns.
* `/ps count [playername (optional)]` - Count the number you or another player owns.
* `/ps merge` - Merge the region you are in into a neighbouring region.
## Teams
* `/team join` - Joins the specified team
* `/team create` - Creates a new team with that name
* `/team leave` - Leaves the current team
* `/team home` - Teleports to the teams home location
* `/team chat` [message] - If a message is included, it will send a single message to the team chat, if no message is included the player will be moved to the team chat (all further messages will go there)
* `/team info [team/player]` - Provides information on the team or the team that the specified player is in.
* `/team top` - View the top teams
* `/team baltop` - View the richest teams
* `/team rank [team]` - View the rank of a team
* `/team bal` - View your teams balance
* `/team deposit` - Deposit money into the teams balance
* `/team allychat [message]` - Send a message that only team allies can see
* `/team warp [password]` - Warp to a location set by your team
* `/team echest` - Open your team's ender chest
* `/team help` - Provides a personalised help page, which will only show the commands that the user has access to
## Homes
* `/sethome [name]` - Create a Home
* `/home [name]` - Teleport to a Home
* `/delhome [delhome]` - Delete a Home  
## TPA
* `/tpa [player]` - Request to teleport to the specified player
* `/tpy` - Accept a teleport request
* `/tpdeny` - Deny a teleport request
* `/tpahere [player]` - Request for the specified player to teleport to you
## WARPS
* `/warp [name]` - Teleport to a warp
* `/warps` - See the list of all the warps available
## Chat
* `/msg|whisper|w [player] [message]` - Send a private message to a player
* `/reply|r [message]` - Reply to the last person who sent you a message
* `/msgtoogle` - Enable or disable the private messages
## Economy
* `/balance|money` - See the current amount of money you have
* `/balancetop` - See the top 10 of the players with the most money
* `/pay [player] amount` - Pay someone a specific amount of money
## Shop
* `/ah` - See the public shop where you can sell and buy things to other players
* `/ah sell [price] [amount]` - Sell the object you have in your hand
* `/ah cancel` - Cancel the items you are selling
* `/shop` - Open the server's shop 
