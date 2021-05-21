RPGHeim Prototype Design Notes
======================================
# Classes
1. ## Fighter:
   * **Lv 1** - _+33% dmg passive, +75 carry weight passive (for player only)_
   * **Lv 2** - _Rally War Cry, +50% stamina regen for 30 seconds (self/allies within 25 meters)_
   * **Lv 3** - _+50% block passive (for player only)_
   * **Lv 4** - _Strength Wielding (player can equip two handed weapons in one hand)_
   * **Lv 5** - _All weapon/shield skills always at Lv 100_

2. ## Healer:
   * **Lv 1** - _Heal Area (heals all nearby players)_
   * **Lv 2** - _Regen Aura (passively heals all players in area every x seconds)_
   * **Lv 3** - _Cleanse Area (removes all negative status effects from all players in the area)_
   * **Lv 4** - _Shield Area (creates a dmg shield for all players in the area)_
   * **Lv 5** - _Revive Area (revives all dead players in the area, long cooldown)_

3. ## Wizard:
   * **Lv 1** - _Magic Missile_
   * **Lv 2** - _Fireball/Frostbolt/Lighting Ball/Poison Ball_
   * **Lv 3** - _Spell Shield (create a dmg shield for player only)_
   * **Lv 4** - _Portal Ability (can set portal anchors and create linked portals to them)_
   * **Lv 5** - _Meteor/Ice Storm/Chain Lightning/Poison Fog_

4. ## Rogue:
   * **Lv 1** - _+20% crit rate / +20% crit damage_
   * **Lv 2** - _Stealth mode causes invisibility (passive, always active)_
   * **Lv 3** - _Improved Dodge (reduced stamina cost, increased speed/distance/invincibility frames?)_
   * **Lv 4** - _Teleport Strike (teleport to targeted enemy and deal insane damage)_
   * **Lv 5** - _Poison Strikes (all weapon attacks apply poison/poison dmg passively)_

# Talents
1. ## Blacksmithing:
   * _Allows player to craft better armor/weapons/items_
   * _Levels up as you craft stuff and smelt/mine ore_

2. ## Gathering:
   * _Increases the yields from gathering plants/resources in the world (does not apply to mineral nodes)_
   * _Levels up as you gather things like blueberries, raspberries, thistles, dandelion, etc_

3. ## Cooking:
   * _Allows you to cook better food items and use high level ingredients_
   * _Levels up by crafting (cooking) food items_

4. ## Find Hidden:
   * _Allows the player to be notified of hidden items (same as wishbone, but a talent now)_
   * _Levels up by finding hidden items_

# Enemy Modifications
1. ## Difficulty Balancing:
   * _All existing enemy stats individually tailored for a more difficult but consistent/linear scaling as players progress through each biome_

2. ## New Enemies/Types/Features
   * _Random elite spawning feature to spawn random elite enemies with extra abilities/boosted stats (think diablo elites)_
   * _New enemies for every biome_
   * _New world bosses/boss events_

3. ## New Enemy Behaviors?
   * _Hunt players_
   * _Heal allies_
   * _Class specific aggro priorities_
   * _Usage of stealth mechanic to disappear from minimap and sneak up on or away from players_

# Item Modifications
1. ## Armor Reworks
   * _All existing armor stats individually tailored for consistency and balance with the mod_
   * _Addition of an armor class system. Armors will be categorized by 3 different types (Light, Medium, Heavy). Certain classes will not be able to equip certain armors (standard RPG rules)_

2. ## New Items/Types/Features
   * _Tons of new weapons, armors, capes, tools, foods, resources, etc. The goal is to add a lot more tiers of items to allow for a longer experience/grind through the biomes and world tiers (again thing diablo, NG plus items look the same but different name and stats are adjusted for that world tier, bronze armor tier 0 weaker than bronze armor tier 1 but also more expensive and can only be built in world tier 1 etc)_
   * _Addition of trap type items/pieces that can be built and do aoe damage on trigger then despawn? (great for rogue class maybe)_
   * _New metal tiers built from combining two or more metals like bronze (allows for more progression tiers essentially without needing to go through the efforts of actually implementing a full new metal into the game which would require resource node generation)_

# Hud Modifications
1. ## Ability Bar
   * _Addition of a new ability bar(s) that can be configured with learned abilities from this mod. The goal is to give the player access to a decent sized pool of class related abilities and then let them combine them into a limited number of slots to create their preferred build/playstyles._

2. ## Enemy Icons on Minimap
   * _In favor of the difficulty increase and to match other MMORPG formats enemies will now show on the minimap unless in stealth mode or they have some other type of perk/buff/feature/trait that makes them not show (might introduce a radar ghost buff for example for elites, idk yet)_

# World Modifications
1. ## World Tiers
   * _Introduction of world tier feature. All new worlds start at world tier 1 and can be moved up to higher tiers using an item (probably yagaluth's head, but maybe a new harder end game boss idk yet) at the players discretion. Upon doing so all enemies are scaled to the new world tier but you then unlock a new set of recipes for that world tier for all the new tier of weapons, items, armors, etc._

2. ## More Buried Treasures/Traps
   * _To support the new Find Hidden talent there will be more items spawned into buried terrain or placed throughout the world (maybe not even buried but randomly spawned through out the world) as well as invisible trap pieces (if that development endeavor was successful)_

3. ## Scripted World Events
   * _Random events that play out in the world that players can join and complete for rewards. Some ideas are rescue NPC events, kill elite/minions mob events, maybe some little scripted stuff if we are feeling froggy_

# Gameplay Modifications
1. ## Death Reworks
   * _Change of the death mechanics to prevent the player from automatically respawning. Instead they will be able to spectate over their body, and after a short timer choose to respawn or they can choose to use a new rez item (if carrying one) or they can be resurrected via spells or items from other players (only if they haven't choosen to respawn yet)_

# Combat Modifications
1. ## Elemental Combat System/Tweaks
   * _Add new elemental types/status effects into the game that interact with each other. (For example water damage reduced on burning targets, but increased on shocked targets, etc.)_

# 3rd Party Mod Integrations/Modifications
1. ## Epic Loot
   * _Integration with all the new items from this mod_
   * _Stat tweaks to make sure the stat bonuses provided to items are truly meaningful and take world scale into account_
   * _More stat options/perks and maybe even some negative consequence perks to keep things interesting_
   * _Adjust drop rates and tables as needed to account for new enemies and the new scaling_

2. ## Better Trader
   * _Integration with all the new items from this mod_
   * _Price/Buy/Sell tweaks_
   * _Maybe a living economy feature down the line (great for dedi servers)?_

3. ## Valheim+
   * _Mainly just configuration tweaks to disable any conflicting features (if applicable)_