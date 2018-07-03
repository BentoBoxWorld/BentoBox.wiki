# Implementation Status

Last updated July 3rd, 2018

## Core Features

### World generation 
- Island world - YES
- Island Nether - YES
- Island End - YES
- Standard Nether - YES (By default)
- Standard End - YES (By default)

### Island World Spawn

- Island world spawn creation and management - NO

### Island protection

- Island protection - YES
- Ban - YES
- Lock - YES
- Changes protection size - NO
- Island settings GUI - YES
- Invincible visitors - Yes

### Island creation

- Creation - YES
- Deletion - YES
- Reseting of of islands - YES

### Storage of island and player data in a database and backups (YAML or MySQL)

- YAML - YES
- MySQL - YES
- MongoDB - YES (via add-on)

### Plugin configuration
- config.yml - YES
- Localization system (languages) - YES

### API
- Firing events, e.g. new island event - PARTIAL

### Teams

- Management of island team - YES
- Coop - NO
- Trusting - NO
- Anti-abuse - (cool downs, etc.)  - NO

### Other

- Island cleanup (purging) - NO
- Chat placeholders - NO
- GUI panels - NO
- Add-ons / Extended API - YES

## Add-on's
This functionality will be put into add-ons and will not be in the core plugin:

- Island levels and Top Ten - /island level, /island topten - YES
- Challenges - /challenge - Shows the GUI for challenges available to the player. - YES, unfinished
- Biomes - /island biomes - open the biomes GUI - NO
- Minishop - /island ms or minishop - Opens the mini-shop where players can buy stuff. Disabled if there is no economy. - NO
- Team chat - /island teamchat - enables teams to chat among themselves without bothering others. Must be enabled in config.yml and player must be in a team to see the command. Chats can be spied on by admins. - NO
- Magic cobble generators. - NO
- Temporary island permissions - NO
- Island Fly - NO
- Running commands when events happen (start commands, reset commands, etc.) - NO
- AcidIsland game mode (acid burn, acid rain, procedural creation of starter island) - Yes
- Entity Limiting (spawn limiting, breeding limits, etc) - NO
- Island stats for admins - NO
- Lag reduction options, (e.g. red stone disabling) - NO
- Welcome warp signs, /is warps, /is warp <name> - YES
- Island visual borders - NO
- Island / Team Chats, /is teamchat, /is islandchat - NO

## Core User Commands
### The /island, /is, /bsadmin or /bsb command

/island - YES

The command /island by itself can perform the following
- Generates default island if the player does not have one - YES
- Shows the new island selection GUI if the player does not have an island - NO
- Shows Control Panel GUI - NO
- Teleports player to their island home location - YES

- help - shows help text - YES
- ban - ban a player from your Island - YES
- create - creates an island if you don't have one - YES (/is does the same thing if you don't have an island)
- go - teleport to your island - YES
- go <number> - teleport to a numbered island home (use /island sethome <number> to set) - YES
- cp - shows a GUI with useful commands so players do not have to type - NO
- expel - Removes a visitor from your island - NO
- reset - restarts an island. - YES
- language - allows player to chose their UI language - YES
- lock - locks an island so none can enter or teleport into - YES
- settings - lists the game settings, allows setting changes - YES
- sethome - sets your island home - YES
- sethome <number> - sets a numbered home point, up to the max the server allows - YES
- spawn - teleport to the island-world spawn, if it exists (set via admin command setspawn) - NO
- team - manage team - YES

### Team-related Commands
- invite - Invite a player to join your team. You can only invite one person at a time. Only the leader can invite. - YES
- accept or reject - Accepts or rejects an invite. If a player has an island already and accepts, the island will be deleted. - YES
- invites - Lists any invites you have pending - NO
- team - lists info on the team - YES
- leave - leave the team. You will need to type it twice to leave. - YES
- kick or remove <name> - only available for the team leader - removes a team member. They are not physically moved. They just are no longer on the team. - YES
- makeleader <name> - Transfers ownership to a team member. Can only be issued by the leader. - YES

### Trust Commands - enables players to help others without having to join their team
- trust <player> - Gives a player full access to your island. Notifies other team members and the leader when this happens. Use it wisely. - NO
- untrust <player> - Removes trust from player. - NO
- trust - lists players you trust. - NO
- expel <player> - Removes trust status. Also ejects player from your island. - NO

## Admin Commands
Access via /bsadmin command: - YES

### Console And Game Available Commands
- reload - reloads all the configuration files. Use this if you have edited the .yml files. - NO
- delete <player> - deletes a player's island. 100% permanent, no undo - *warning* - NO
- purge [TimeInDays] - *warning* very dangerous command. Will remove all old/unused islands where the player has not logged in for X number of days. Strongly recommend you back up the world first and run when no players are online. - NO
- info <player> - Displays info on a player and their island - NO
- unregister <player> - Removes a player from an island without deleting the island blocks - NO
- clearreset <player> - Clears the reset limit for a player - NO
- clearresetall - Resets every player in the game to the value in config.yml. Use if you change the config.yml value. - NO
- setrange <leader> <range> - Sets the protection range of the leader's island up to a maximum of the island distance. - NO

### Team Editing Commands
- team info <player> - lists info on the player's team - YES
- team add <player1> <player2> - adds player1 to player2's team. If player1 has an island, the island will become unowned. - YES
- team kick <player> - removes player from the team. - YES
- team makeleader <player> - makes the player the team leader. The old leader will become a team member. - YES
- team delete <player> - kicks all the players from the team player is in. The leader remains as the island owner. - YES

Note that you do not have to specify the team leader in these commands. It is inferred.

### In-game admin commands
- register <player> - Registers the closest island to <player>. To use, go to an island and execute the command. - NO
- setspawn - Sets the spawn point for the world. The spawn area has special rules and protections. - NO
- tp <player>, tpnether <player>, tpend <player> - Teleports to a player's island - NO
- unregister - Removes any player registration for the island you are standing on. - NO
- deleteisland confirm - Deletes the island you are standing on. Note that you must type the full command. - NO
- info - Provides info on the island that you are standing on. - NO
- setrange - Sets the range of the island you are on. If the area is spawn, the range can be greater than the island range. - NO
- reserve <player> - Reserves the spot you are in for this player's next island. Lasts until server restart. - NO