# Easy & basic addon.yml

# Extended addon.yml

Mandatory attributes aside, there are a few more attributes that can be useful to give more information about your addon to BSkyBlock (if it can be reloaded, e.g.).

- [authors](https://github.com/tastybento/bskyblock/wiki/How-to-fill-in-the-addon.yml-file#authors)
- [description](https://github.com/tastybento/bskyblock/wiki/How-to-fill-in-the-addon.yml-file#description)
- [website](https://github.com/tastybento/bskyblock/wiki/How-to-fill-in-the-addon.yml-file#website)
- [reloadable](https://github.com/tastybento/bskyblock/wiki/How-to-fill-in-the-addon.yml-file#reloadable)

These attributes are optional.

## authors

**Description:** Allows you to list all the super kind devs that made this addon, or just you.

**Code:** 
```yaml
authors: ["Poslovitch", "Tastybento", "you, maybe? :P"]
# Don't hesitate to add our nicknames into the authors list of your addon, we would appreciate that!
```

**Notes:**
1. Gives credit to the developper(s)
2. Displayed when the user types `/bsadmin version YourSuperAddon`.

## description

**Description:** Chicken-friendly description of the functionality your addon provides.

**Code:** 
```yaml
description: "It makes you die when you jump. So 2017."
```

**Notes:**
1. The description can have multiple lines (_cause you need a lot of place to explain what your super addon is doing!_).
2. Displayed when the user types `/bsadmin version YourSuperAddon`.

## website

**Description:**  The plugin's or author's website.

**Code:** 
```yaml
website: "https://github.com/tastybento/bskyblock"
```

**Notes:**
1. If you have no dedicated website, a link to the addon's GitHub repository should do the job.
2. Displayed when the user types `/bsadmin version YourSuperAddon`.

## reloadable

Not implemented yet ^^'