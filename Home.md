# Welcome to the BentoBox wiki!

BentoBox is a platform plugin for island-style games like AcidIsland or BSkyBlock. It provides features such a island creation, team management, protection, etc.

Check to the right for pages in the Wiki.

# FAQ

## How do I install BentoBox, BSkyBlock and all those other addon things?
[Click here!](https://github.com/BentoBoxWorld/BentoBox/wiki/Install-Bentobox)

## How do I make my own custom island?
Have a look at this video here: https://youtu.be/4gvaG89uxAs

## My server lags when a new island is created!
The paste speed may be too much for your machine. Try lowering it. Look in the BentoBox config.yml for this setting:
```
# Number of blocks to paste per tick when pasting blueprints.
  # Smaller values will help reduce noticeable lag but will make pasting take slightly longer.
  # On the contrary, greater values will make pasting take less time, but this benefit is quickly severely impacted by the
  # resulting amount of chunks that must be loaded to fulfill the process, which often causes the server to hang out.
  paste-speed: 64
```
And change it to 8 or something.

## What version of MySQL is required? Or any database?

Minimum required versions:
* MySQL versions 5.7 or later
* MariaDB versions 10.2.3 or later
* MongoDB versions 3.6 or later
* SQLite versions 3.28 or later

## How do I start writing addons for BentoBox? Is there an API?

Yes, there is definitely an API! Writing addons is very similar to writing plugins except there is a lot more API available for things like teams, protections, commands, panels and pasting.

Look at the [Getting started with addons](https://github.com/BentoBoxWorld/BentoBox/wiki/Getting-started-with-Addons) page.


# Multilingual

Some pages of this Wiki are available in the following languages:

* :us: English (United States)
* :fr: Français (France)
* :es: Español (España)
 
