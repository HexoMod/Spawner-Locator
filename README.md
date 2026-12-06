![Spawner Locator](https://raw.githubusercontent.com/HexoMod/Spawner-Locator/master/img/mod.png)

**Spawner Locator** highlights the spawners around you, even through blocks, with a color that depends on their distance and on the mob they spawn. Useful when you know there is a spawner nearby for your next XP farm but don't want to dig everywhere to find it.

![Spawner Locator](https://raw.githubusercontent.com/HexoMod/Spawner-Locator/master/img/screenshot01.png)

## Features

- Mob spawners and trial spawners, vanilla or modded
- Each spawned mob (zombie, skeleton, cave spider, blaze...) gets its own entry the first time you find one, so you can give it its own colors or hide it
- Spawners stay visible through blocks
- 3 distance tiers (short, close, far), each with its own colors
- Edge, outline and fill colors (with transparency) and line width are configurable
- A small notification tells you when a new version is available

![Spawner Locator](https://raw.githubusercontent.com/HexoMod/Spawner-Locator/master/img/screenshot02.png)

## How to use

Nothing to set up: open a world and the spawners are highlighted.

| Key / command | Action |
|---|---|
| **L** | Open the options screen |
| *(no default key)* | Show / hide the overlay, bind it in *Options > Controls* |
| `/spawnerlocator toggle` | Show / hide the overlay |
| `/spawnerlocator enable <mob>` / `disable <mob>` | Show or hide the spawners of one mob (e.g. `zombie`) |
| `/spawnerlocator color <mob> <tier> <edge/outline/fill> <#RRGGBBAA>` | Change a color |
| `/spawnerlocator color reset` | Restore the default colors |

![Spawner Locator](https://raw.githubusercontent.com/HexoMod/Spawner-Locator/master/img/screenshot03.png)

## Installation

| | |
|---|---|
| **Minecraft** | 1.21.1 to 26.3 (except 1.21.9) |
| **Loaders** | Fabric, Quilt, NeoForge, Forge |
| **Dependencies** | [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) on Fabric / Quilt, none on NeoForge / Forge |
| **Side** | Client only |

Put the jar for your Minecraft version and loader in your `mods` folder.

## Single player only

Spawner Locator is not meant for cheating: it only works in single player and stays disabled on servers.

## Other mods by HexoMod

- [Chest Locator](https://www.curseforge.com/minecraft/mc-mods/chest-locator): highlights chests, barrels and shulker boxes
- [Mob Locator](https://www.curseforge.com/minecraft/mc-mods/mobs-locator): highlights mobs through walls
- [WorldEditCUI Forge Edition 3](https://www.curseforge.com/minecraft/mc-mods/worldeditcui-forge-edition-3): shows your WorldEdit selections in-game
