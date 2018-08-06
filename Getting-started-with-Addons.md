# **Table of Contents**
TODO

***

# What are Addons?

Addons are for BentoBox what plugins are for Bukkit. They bring new game modes, worlds, features, etc. In the same way that a bento box has different sections, server admins can customize their server using add-ons!

Addons are fully managed by BentoBox and use the API provided by it. They have to be put in the [addons directory](https://github.com/BentoBoxWorld/bentobox/wiki/List-of-BentoBox-directories#addons). Therefore, they're completely independant from Bukkit, even though they still have access to the entire Bukkit API.

# Create your first addon

Creating an addon for BentoBox is similar to creating a plugin.

## Setup your environment


[TODO: explain how to use maven and how to setup it to have both Bukkit and BSkyBlock as dependency]
[TODO: and tell to create an addon.yml and a main class]

## Setup your addon

Now that you've setupped a basic addon architecture, it's time to make the files that'll make it run !

### Fill in the addon.yml file correctly

[More informations about the addon.yml file are available here](https://github.com/tastybento/bskyblock/wiki/How-to-fill-in-the-addon.yml-file).

An accurately completed addon.yml file serves as a guarantee for a correctly loaded addon.

In order for BentoBox to load your addon, _**addon.yml must be located at the root of the jar file**_, and _**must be filled at least with the following information**_ : 
```yaml
main: path.to.your.main.class.MyClass
name: NameOfYourAddon
version: theversion
```

Failing to include any of these items will cause BentoBox not to load your addon and show an error in the console.

### Setup your main class

Your main class must extend `Addon`. Once done, you should have a class looking like this one : 
```java
package bskyblock.addon;

import world.bentobox.bentobox.api.addons.Addon;

public class MyAddon extends Addon {

  @Override
  public void onLoad() {

  }

  @Override
  public void onEnable() {

  }

  @Override
  public void onDisable() {

  }

  @Override
  public void reload() {

  }
}
```

# Use the Addons API

[TODO: link to the different pages detailing how to use Addons API]