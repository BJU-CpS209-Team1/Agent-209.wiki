# Gameplay
## Goals
**Overall:** Be the last player alive  
**Short-term:** Upgrade gear, stay alive, eliminate other players

## User Skills
* Use keyboard-based movement controls
* Use the mouse to aim and shoot
* Strategize

## Game Mechanics
### Movement
Players will move their character with WASD and jump with spacebar. There will not be fall-damage.

### Classes
Before a match, players will choose a class to play as. Each class has a different weapon progression. They can pick between three classes: Gunner, Support, and Tank. Each class is identical in every way except weapons and cosmetics.

### Gear
At the beginning of the game, players will only have their classes' starting weapon and no armor. Armor, weapon upgrades, and ammo is scattered across the map. Walking on top of one of these will automatically pick them up. Armor will only be picked up if the player isn't wearing armor. Weapon upgrades will automatically be applied to the player's weapon. If the player already has their classes' maximum weapon, they will not pick up weapon upgrades.

### Weapon Progression
* Gunner
  1. Knife
  2. Assault Rifle
  3. Advanced Assault Rifle
* Support
  1. Knife
  2. Shotgun
  3. Advanced Shotgun
* Tank
  1. Knife
  2. Pistol
  3. Pistol & Shield

### Combat
Players will aim with the mouse and left-click to shoot. When a bullet connects with a player, the player will take damage. The amount of damage is dependent on the weapon. If the player is wearing armor, the armor will negate all damage from a single bullet, then is destroyed. If the player has a shield, they can raise it with right-click. The shield will block all damage when raised, but slows the player's movements and prevents the player from shooting.

## Items
### Weapons
**Knife:** Melee-only weapon. It does 2 hearts of damage. It has a cooldown on how fast the player can swing it.  
**Assault Rifle:** Medium range weapon. Each bullet does half a heart of damage.  
**Advanced Assault Rifle:** Long range weapon. Each bullet does a heart of damage.  
**Shotgun:** Short range weapon. Fires a spread of multiple bullets each shot. Each bullet does half a heart of damage.  
**Advanced Shotgun:** Medium range weapon. Fires more bullets per shot than the shotgun. Each bullet does half a heart of damage.  
**Pistol:** Medium range weapon. Each bullet does a heart of damage.  
**Shield:** Blocks all damage when raised. Player cannot shoot while raising their shield. Player will move slower when raising their shield.  

### Armor
There will only be one type of armor in the game. It will automatically be picked up by the player. It absorbs all damage from a single bullet/attack, then is destroyed.

## Difficulty Levels
The difficulty level will affect multiple parts of the game. A higher difficulty level will mean:
* Enemies will have more health
* Enemies will be more accurate
* Less gear will spawn

## Cheat Mode
Cheat mode will make the player invincible as well as increasing the amount of gear spawned.

## Losing
The player will lose when they run out of health. The game will display their score and position on the highscore board. Once the player is finished on this screen, they will click a button to exit to the main menu.

## Scoring
**Enemy eliminated:** 100 points *(This includes when an enemy eliminates another enemy)*  
**Enemy eliminated by player:** 100 points *(This is in addition to the previous elimination points above)*  
**Weapon upgraded:** 20 points  
**Armor equipped:** 10 points  

## AI Players
Computer controlled players will spawn randomly across the map. Their class will randomly be selected. They will collect upgrades and armor like the player. They will randomly roam the map looking for gear until they a player. Then they will begin chasing the player, shooting at them. Their accuracy is dependent on the difficulty level.

The following more advanced AI may be implemented: If the player breaks line-of-sight with the enemy, they will go to the last place they saw the player and then continue to roam randomly until they find the player again.

# Art Style
This game is a 2D platformer. This means the world will be viewed from the side, not top-down. The map will be using artwork from [Kenney's Platformer Pack Redux](https://www.kenney.nl/assets/platformer-pack-redux). The players will be from [Craftpix's Special Forces Characters Pack](https://craftpix.net/product/2d-game-special-forces-character-sprites-sheets/).

# Music & Sounds
Undecided.

# Technical Description
Initially the game will be Windows-only. It will use the UrhoSharp engine. Android support may be added in the future.

# Marketing & Funding
As this game is a final project, it will not be marketed. All funding will be out-of-pocket and kept to a minimum.

## Demographics
**Age:** 12+  
**Gender:** Everyone  
**Difficulty:** Casual to intermediate players  

## Platforms & Monetization
The game will initially only be on Windows. Possible Android support in the future. The game will not be monetized.

## Localization
English only. The only text in the game will be in the menus, so non-English speakers may be able to play without too much difficulty.

# Other Ideas
* Change art style to something similar to [Nuclear Throne](https://img.itch.zone/aW1hZ2UvNDc0NzYvMjA2MzY1LnBuZw==/original/lW%2FZxI.png).
* Networked multiplayer
* Line-of-sight-based shadows