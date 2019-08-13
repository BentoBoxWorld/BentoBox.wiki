# Introduction
Islands are protected via a set of flags that determine who can do what on an island. You can set flags using the settings command. There are different types of flag:

* Protection flags
* Island settings flags
* World settings flags

For admins, these flags can also be set in config.yml files for the addon. Admins can also restrict, via permissions, whether players can edit or change flags in the settings GUI and admins can hide flags from view.

## Protection Flags
Protection flags can be set by rank. The GUI enables players to cycle through the various ranks so that flags can be allowed or denied according to rank. By default, most ranks are only available to island members, but some like access to gates are initially allowed for visitors too. Admins can set the default settings for islands in the addon config.yml file.

There are a lot of protection flags and they are growing in number, but here is a short set as an example:

```yaml
  # The value is the minimum island rank required allowed to do the action
  # Ranks are: Visitor = 0, Member = 900, Owner = 1000
  default-island-flags:
    HURT_ANIMALS: 1000
    DRAGON_EGG: 1000
    REDSTONE: 1000
    BUCKET: 1000
    LOCK: 0
    ENDER_PEARL: 1000
    DOOR: 1000
    FURNACE: 1000
    MINECART: 1000
    ANVIL: 1000
    FISH_SCOOPING: 1000
    END_PORTAL: 1000
    BREEDING: 1000
    HURT_VILLAGERS: 1000
    TURTLE_EGGS: 1000
    FROST_WALKER: 1000
```

## Hide flags
As of [1.4.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/1.4.0), admins can hide settings in the GUI by using the settings GUI and shift-left-clicking the icon. That will apply a "curse of vanishing" to the icon and it will not show to players. Do the same to make it visible again.

![Default flags](https://user-images.githubusercontent.com/20014332/62943390-a4634480-bdda-11e9-962f-ad0b33958411.png)

*Player's view of all the basic Flags being allowed to be displayed.*

![Curse of Vanishing](https://user-images.githubusercontent.com/20014332/62943316-77169680-bdda-11e9-8c23-da152f1d8614.png)

*The "Curse of Vanishing" being applied to one of the Flag.*

![A bunch of hidden flags](https://user-images.githubusercontent.com/20014332/62943489-e1c7d200-bdda-11e9-97f0-06bbcb98099f.png)

*Player's view of the basic Flags, with some of them being hidden.*

## Island settings
Island settings are settings or protections that toggle allowed or disallowed and do not operate on ranks. An example is PVP because it can be turned on or off. Some settings have a cool down, like PVP, so that players cannot abuse them. 

## World Settings
These show the broader settings of the world. Players cannot edit world settings in the settings menu. They can only view them. 

# Config.yml settings
The config file enables admins to set the following:

* World flags
* Default island flags
* Default island settings
* Hidden flags

## Default settings for outside an island
To set the default protection flag settings that will apply when outside an island, place them in the world flags section. For example, if you wish to allow item pickup outside an island by default, you can do the following:

```yaml
  # World flags. These are boolean settings for various flags for this world
  flags:
    ITEM_PICKUP: true
```
