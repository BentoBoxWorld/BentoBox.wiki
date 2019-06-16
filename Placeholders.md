Placeholders allow you to display data from any of BentoBox's addons and gamemodes on other plugins!

## How to use the placeholders?

### Download the placeholder API you need.

As of 1.5.0, BentoBox supports both [**PlaceholderAPI**](https://www.spigotmc.org/resources/placeholderapi.6245/) and [**MVdWPlaceholderAPI**](https://www.spigotmc.org/resources/mvdwplaceholderapi.11182/).

We **highly recommend that you use PlaceholderAPI**. However, plugins from MVdW (such as *Featherboard*) incite you heavily to use MVdWPlaceholderAPI. Yet, you should note that **MVdWPlaceholderAPI provides us less flexibility with our placeholders that PlaceholderAPI**. As such, we may provide **limited support** with issues related to MVdWPlaceholderAPI.

### Launch the server and you're ready to go!

Regardless of the placeholder API you're using, there are no more steps than just launching the server. There are **no expansions to download**: BentoBox handles everything else!

## How to display a placeholder in the chat with EssentialsChat?

If you're using **EssentialsChat** and **PlaceholderAPI**, you **must** install [**ChatInjector**](https://www.spigotmc.org/resources/chatinjector.38327/) in order for placeholders to show up in the chat. Although ASkyBlock was supporting this natively, it was at the cost of a support burden for us developers (it was unstable). That's why we decided not to port this feature into BentoBox.

## How to suggest a new placeholder?

If you think a placeholder for BentoBox or another default placeholder for gamemodes should be added, then please submit us a [placeholder request](https://github.com/BentoBoxWorld/BentoBox/issues/new?assignees=&labels=Status%3A+Pending%2C+Type%3A+Enhancement&template=placeholder_request.md&title=Placeholder%3A+).

## Default placeholders for gamemode addons

As of [BentoBox 1.4.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/1.4.0), all gamemode addons get some default placeholders automatically registered to them.

### 1.4.0
| Placeholder                                   | Description                                      |
|-----------------------------------------------|--------------------------------------------------|
| %bentobox_[gamemode]-world-friendlyname%      | Name of the gamemode's world                     |
| %bentobox_[gamemode]-island-distance%         | Distance between islands of the gamemode's world |
| %bentobox_[gamemode]-island-protection-range% | Size of the island's protection range            |
| %bentobox_[gamemode]-island-owner%            | Name of the island's owner                       |
| %bentobox_[gamemode]-island-creation-date%    | Creation date of the island                      |
| %bentobox_[gamemode]-island-spawnpoint%       | Coordinates of the island's spawnpoint (?)       |
| %bentobox_[gamemode]-island-name%             | Name of the island                               |

### 1.5.0 and above
As of 1.5.0, changes were made (and some placeholders added) to ensure a more fluent and convenient usage of these placeholders.

**Available default placeholders in 1.5.2.**

| Placeholder | Description | Version |
|-------------------------------------------------------|--------------------------------------------------------------------------------|-----------|
| %[gamemode]_world_friendly_name% | Name of the gamemode's world | 1.4.0 |
| %[gamemode]_world_islands% | Number of islands in this gamemode's world | 1.5.0 |
| %[gamemode]_island_distance% | Half the distance between islands' centers of the gamemode's world | 1.4.0 |
| %[gamemode]_island_distance_diameter% | Distance between islands of the gamemode's world | 1.5.0 |
| %[gamemode]_island_protection_range% | Radius of the island's protection range | 1.4.0 |
| %[gamemode]_island_protection_range_diameter% | Diameter of the island's protection range | 1.5.0 |
| %[gamemode]_island_owner% | Name of the island's owner | 1.4.0 |
| %[gamemode]_island_creation_date% | Creation date of the island | 1.4.0 |
| ~~%[gamemode]_island_spawnpoint%~~ | ~~Coordinates of the island's spawnpoint (?)~~. **Will be removed in 1.6.0.** | ~~1.4.0~~ |
| %[gamemode]_island_name% | Name of the island | 1.4.0 |
| %[gamemode]_island_center% | Coordinates of the island's center | 1.5.0 |
| %[gamemode]_island_center_x% | X coordinate of the island's center | 1.5.0 |
| %[gamemode]_island_center_y% | Y coordinate of the island's center | 1.5.0 |
| %[gamemode]_island_center_z% | Z coordinate of the island's center | 1.5.0 |
| %[gamemode]_island_members_max% | Maximum number of members there can be on the island | 1.5.0 |
| %[gamemode]_island_members_count% | Number of members, subowners and owner there are on the island | 1.5.0 |
| %[gamemode]_island_trustees_count% | Number of players trusted to the island | 1.5.0 |
| %[gamemode]_island_coops_count% | Number of players cooped to the island | 1.5.0 |
| %[gamemode]_island_visitors_count% | Number of players currently visiting the island | 1.5.0 |
| %[gamemode]_island_bans_count% | Number of players banned from the island | 1.5.0 |
| %[gamemode]_visited_island_protection_range% | Radius of the protection range of the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_protection_range_diameter% | Diameter of the protection range of the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_owner% | Name of the owner of the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_creation_date% | Creation date of the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_name% | Name of the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_center% | Coordinates of the center of the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_center_x% | X coordinate of the center of the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_center_y% | Y coordinate of the center of the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_center_z% | Z coordinate of the center of the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_members_max% | Maximum number of members there can be on the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_members_count% | Number of members, subowners and owner there are on the island | 1.5.2 |
| %[gamemode]_visited_island_trustees_count% | Number of players trusted on the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_coops_count% | Number of players cooped to the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_visitors_count% | Number of players currently visiting the island the player is standing on | 1.5.2 |
| %[gamemode]_visited_island_bans_count% | Number of players banned from the island the player is standing on | 1.5.2 |
| %[gamemode]_has_island% | Whether the player has an island or not | 1.5.0 |
| %[gamemode]_rank% | Rank the player has on his island | 1.5.0 |
| %[gamemode]_resets% | Number of times the player has reset his island | 1.5.0 |
| %[gamemode]_resets_left% | Number of times the player can reset his island | 1.5.0 |

## Addons placeholders
<table align='center'>
<tr>
<td align='left'><b>Addon</b></td>
<td align='left'><b>Location</b></td>
</tr>
<tr>
<td align='left' nowrap=nowrap>AcidIsland GameMode</td>
<td align='left' nowrap=nowrap>[[Wiki Page|https://github.com/BentoBoxWorld/AcidIsland/wiki/Placeholders]]</td>
</tr>
<tr>
<td align='left' nowrap=nowrap>BSkyBlock GameMode</td>
<td align='left' nowrap=nowrap>[[Wiki Page|https://github.com/BentoBoxWorld/BSkyBlock/wiki/Placeholders]]</td>
</tr>
<tr>
<td align='left' nowrap=nowrap>CaveBlock GameMode</td>
<td align='left' nowrap=nowrap>[[Wiki Page|https://github.com/BentoBoxWorld/CaveBlock/wiki/Placeholders]]</td>
</tr>
<tr>
<td align='left' nowrap=nowrap>SkyGrid GameMode</td>
<td align='left' nowrap=nowrap>[[Wiki Page|https://github.com/BentoBoxWorld/SkyGrid/wiki/Placeholders]]</td>
</tr>
<tr>
<td align='left' nowrap=nowrap>Biomes Addon</td>
<td align='left' nowrap=nowrap>Not Implemented</td>
</tr>
<tr>
<td align='left' nowrap=nowrap>Challenges Addon</td>
<td align='left' nowrap=nowrap>Not Implemented</td>
</tr>
<tr>
<td align='left' nowrap=nowrap>GreenHouses Addon</td>
<td align='left' nowrap=nowrap>Not Implemented</td>
</tr>
<tr>
<td align='left' nowrap=nowrap>Level Addon</td>
<td align='left' nowrap=nowrap>[[Wiki Page|https://github.com/BentoBoxWorld/Level/wiki/Placeholders]]</td>
</tr>
<tr>
<td align='left' nowrap=nowrap>Limits Addon</td>
<td align='left' nowrap=nowrap>Not Implemented</td>
</tr>
<tr>
<td align='left' nowrap=nowrap>Welcome Warp Sign Addon</td>
<td align='left' nowrap=nowrap>Not Implemented</td>
</tr>
</table>
