# Introduction

Plugin exposes several custom commands related to stone machines. Players can see their statistics and customize loot. Administrators can trigger events of globally increased luck.

Commands are limited usage by player's permission. Plugin depends on permission hard-coded in its [plugin.yml](https://www.spigotmc.org/wiki/plugin-yml/).

> **CAUTION:** Above means that **admin commands** are currently available for **everyone**. This behaviour can be changed with Permission Managers (like LuckPerms). This will likely change in future updates.

## General Commands

### /drop

Permission: `stoneage.drop`

> Check and configure Stone Machine's drop

Player command, view all available custom drops. Exclude selected entries drop from loot. Also available in stone machine's GUI.

Aliases:
- dropinfo
- stone

### /dropstat

Permission: `stoneage.drop`

> Miner's drop and grind statistics

Prints-out player's statistics (themselves or selected by name). Including mining level, gained experience and drop count.

Aliases:
- mining
- minerstats

### /drophelp

Permission: `stoneage.drop`

> Help for Stone Machine's drop

Displays guide for using stone machines.

## Admin Commands

### /dropmultiplier

Permission: `stoneage.admin`

> Set drop multiplier, admin only

Triggers global event increasing chance for a good drop loot.

Aliases:
- multiplier
- mnoznik






