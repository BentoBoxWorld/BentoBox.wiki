# **Table of Contents**
TODO

***

# What are Addons?

Addons are for BSkyBlock (also known as the "core") what plugins are for Bukkit. They bring new features, they change some behaviours of the core functionnalities and, most important, they act like bricks server owners can put together the way they want in order to customize their experience with BSkyBlock. And therefore create an entirely different Skyblock "plugin", based on ours!

Addons are fully managed by BSkyBlock. They have to be put in the [addons directory](https://github.com/tastybento/bskyblock/wiki/List-of-BSkyBlock-directories#addons). Therefore, they're completely independant from Bukkit, even though they still have access to the entire Bukkit API.

# Create your first addon

Creating an addon for BSkyBlock is far as simple as creating a plugin. And it's even easier, thanks to the results of our numerous tests to design an efficient, complete and easy-to-understand API.

## Setup your environment

[TODO: explain how to use maven and how to setup it to have both Bukkit and BSkyBlock as dependency]
[TODO: and tell to create an addon.yml and a main class]

## Setup your addon

Now that you've setupped a basic addon architecture, it's time to make the files that'll make it run !

### Fill in the addon.yml file correctly

[More informations about the addon.yml file are available here](https://github.com/tastybento/bskyblock/wiki/How-to-fill-in-the-addon.yml-file).

An accurately completed addon.yml file serves as a guarantee for a correctly loaded addon.

In order for BSkyBlock to load your addon, _**addon.yml must be located at the root of the jar file**_, and _**must be filled at least with the following information**_ : 
```yaml
main: path.to.your.main.class.MyClass
name: NameOfYourAddon
version: theversion
```

Failing to include any of these items will cause BSkyBlock to not load your addon and to mark it as "INVALID_DESCRIPTION".

### Setup your main class

Your main class must extend `BSAddon`. Once done, you should have a class looking like this one : 
```java
package bskyblock.addon;

import us.tastybento.bskyblock.api.addons.BSAddon;

public class MyAddon extends BSAddon {

  @Override
  public void load() {

  }

  @Override
  public void enable() {

  }

  @Override
  public void disable() {

  }

  @Override
  public void reload() {

  }
}
```

# Use the Addons API

[TODO: link to the different pages detailling how to use Addons API]