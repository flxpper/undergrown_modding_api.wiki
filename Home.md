Welcome to the Undergrown Modding api wiki!

This wiki is for the Undergrown Modding api.  
It is a work in progress, and will be updated as the api is updated.

## Index

* [Getting Started](#getting-started)
* [Creating your first mod](#creating-your-first-mod)
* [Debugging your mod](#debugging-your-mod)
* [How to Upload a Mod](#how-to-upload-a-mod)
* [Legend](#modding-api-legend)
* [Index](#modding-api-index)
* [Modding API Reference](#modding-api-reference)
* [Examples](#modding-api-examples)
* [Tutorials](#modding-api-tutorials)
* [How to translate your mod](#how-to-translate-your-mod)
* [FAQ](#modding-api-faq)
* [Changelog](#modding-api-changelog)
* [Roadmap](#modding-api-roadmap)

## Getting Started

To create a new mod
1. open Undergrown.
2. click on the "mods" button on the titlescreen.
3. click on the "create mod" button.
4. enter a name for your mod.
5. click on the "create" button.
6. click on the "open mod folder" button.  
 (this will open the folder where your mod is stored)  
 (by default this is in your documents folder, it can be changed in the settings)  
 (c:/Users/`yourname`/Documents/My Games/Undergrown/mods/`yourmodname`/)  



## Creating your first mod

To create your first mod, you will need to create a new file in your mod folder called `mod.json`.  
This file will contain information about your mod, such as the name, version, and description.  
```json
{
   "name": "My Mod",
   "version": "1.0.0",
   "description": "This is my mod"
}
```

## Debugging your mod

If you press F3 in game, a console will open.
This console you can print messages to, to help you debug your mod.
```gdscript
func mod_init():
   debug.log("Hello World")

```
[img]undergrown_debug_console.png[/img]


## How to Upload a Mod

### using steam workshop

1. open Undergrown.
2. click on the "mods" button on the titlescreen.
3. click on the steam button.
4. click on the "upload mod" button.
5. enter a name for your mod.
6. click on the "upload" button.

### using github

1. open Undergrown.
2. click on the "mods" button on the titlescreen.
3. click on the github button.
4. click on the "upload mod" button.
5. enter a name for your mod.
6. click on the "upload" button.

## Modding API Legend

| Symbol | Meaning |
| --- | --- |
| :white_check_mark: | Implemented |
| :x: | Not Implemented |
| :warning: | Partially Implemented |
| :question: | Not Started |

## Modding API Index

| Function | Description |
| --- | --- |
| [mod_init()](#mod_init) | Called when your mod is loaded. |
| [mod_update()](#mod_update) | Called every game frame. |
| [event_on_player_move(move_type=VALUES.move_type)](#event_on_player_move) | Called when the player moves. (by various means) |
| [event_on_player_interact()](#event_on_player_interact) | Called when the player interacts with something. |

## Modding API Reference

### MODDER class

#### get_item_name(item_id, item_amount, item_metadata)

#### get_item_description(item_id, item_amount, item_metadata)

#### get_item_data(item_id, item_amount, item_metadata)

#### get_item_sprite(item_id, item_amount, item_metadata)

#### get_item_type(item_id, item_amount, item_metadata)

#### get_player(player_id)

#### get_player_name(player_id)

#### get_player_pos(player_id)

#### get_player_sprite(player_id)

#### get_player_inventory(player_id)

#### get_player_inventory_size(player_id)

#### get_player_inventory_item(player_id, slot)

#### get_player_inventory_item_id(player_id, slot)

#### get_player_inventory_item_amount(player_id, slot)

#### get_player_inventory_item_metadata(player_id, slot)

#### set_player_inventory_item(player_id, slot, item_id, item_amount, item_metadata)

#### get_player_equipment(player_id)

#### get_player_equipment_size(player_id)

#### get_player_equipment_item(player_id, slot)

#### get_player_equipment_item_id(player_id, slot)

#### get_player_equipment_item_amount(player_id, slot)

#### get_player_equipment_item_metadata(player_id, slot)

#### set_player_equipment_item(player_id, slot, item_id, item_amount, item_metadata)

#### get_player_stats(player_id)

#### get_player_stat(player_id, stat) # TODO, stat enum ATTACK, DEFENSE, etc

#### set_player_stat(player_id, stat, value)

#### get_player_health(player_id)

#### set_player_health(player_id, value)

#### get_player_max_health(player_id)

#### set_player_max_health(player_id, value)

#### increase_player_max_health(player_id, value)

#### player_heal(player_id, value)

#### player_damage(player_id, value, damage_type=VALUES.damage_type.NORMAL, damage_direction=VALUES.UP)

#### get_player_hunger(player_id)

#### set_player_hunger(player_id, value)

#### get_player_max_hunger(player_id)

#### set_player_max_hunger(player_id, value)

#### get_player_current_level(player_id)

#### set_player_current_level(player_id, value)

#### add_player_level(player_id, value)

#### get_player_skill_points(player_id)

#### set_player_skill_points(player_id, value)

#### add_player_skill_points(player_id, value)

#### get_player_skill(player_id, skill_id)

#### set_player_skill_level(player_id, skill_id, value)

#### add_player_skill_level(player_id, skill_id, value)

#### set_player_skill_level_current(player_id, skill_id, value)

#### add_player_buff(player_id, buff_id, buff_duration)

#### get_player_buff(player_id, buff_id)

#### get_player_buff_duration(player_id, buff_id)

#### set_player_buff_duration(player_id, buff_id, value)

#### add_player_debuff(player_id, debuff_id, debuff_duration)

#### get_player_debuff(player_id, debuff_id)

#### get_player_debuff_duration(player_id, debuff_id)

#### set_player_debuff_duration(player_id, debuff_id, value)

#### get_player_equipped_buffs(player_id)

#### add_item_to_player_inventory(player_id, item_id, item_amount, item_metadata)


## Mod-ability

#### create_new_item(item_id, item_name, item_description, item_type, item_sprite)

#### set_item_data(item_id, item_data)

#### set_item_sprite(item_id, item_sprite)

#### set_item_type(item_id, item_type)

#### set_item_alias(item_id, item_alias)



#### create_new_buff(buff_id, buff_name, buff_description, buff_duration, buff_icon, buff_sprite, buff_on_apply, buff_on_tick, buff_on_remove)


## Mod Base

### mod_init()

This function is called when your mod is loaded.

example:
```gdscript
func mod_init():
   # will print "Hello World" when your mod is loaded
   debug.log("Hello World")
```
  
### mod_update()

This function is called every game frame.

example:
```gdscript
func mod_update():
   # will print "Hello World" every frame
   debug.log("Hello World")
```
  
### event_on_player_move(move_type=VALUES.move_type)

This function is called when the player moves.

example:
```gdscript
func event_on_player_move(move_type=VALUES.move_type):
   if move_type == VALUES.move_type.CONVEYOR_BELT:
      # will activate when the player is moved by a conveyor belt
      pass
   
   elif move_type == VALUES.move_type.PLAYER_INPUT:
      # will activate when the player moves using any game input (keyboard, mouse, controller, etc)
      pass
```
  
### event_on_player_interact(interact_type=enum_utils.interact_type, interacted_with=null, interacted_pos=null)

This function is called when the player interacts with anything.

example:
```gdscript

func event_on_player_interact(interact_type, interaction_data, interacted_pos):
   if interact_type==VALUES.interact_type.TILE:
      # will activate when the player interacts with a tile
      var tile_pos=interaction_data.tile_pos
      var tile_id=interaction_data.tile_id
      
      debug.log('interacted with tile_id: "%s" at %s' % [tile_id, tile_pos])
   
   elif interact_type==VALUES.tile_type.ITEM:
      # will activate when the player interacts with an item
      var item_id=interaction_data.item_id
      var item_amount=interaction_data.item_amount
      var item_metadata=interaction_data.item_metadata
      var item_pos=interaction_data.item_pos
      
      debug.log('interacted with item_id: "%s - %s" at %s' % [item_id, MODDER.get_item_name(item_id, item_amount, item_metadata), interacted_pos])
   
   elif interact_type==VALUES.tile_type.ENTITY:
      # will activate when the player interacts with an entity
      var entity_id=interaction_data.entity_id
      var entity_pos=interaction_data.entity_pos
      
      debug.log('interacted with entity_id: "%s" at %s' % [entity_id, interacted_pos])
   
   elif interact_type==VALUES.tile_type.PLAYER:
      # will activate when the player interacts with another player
      var player_id=interaction_data.player_id
      var player_pos=interaction_data.player_pos
      
      debug.log('interacted with player_id: "%s" at %s' % [player_id, interacted_pos])
   
   elif interact_type==VALUES.tile_type.NPC:
      # will activate when the player interacts with an npc
      var npc_id=interaction_data.npc_id
      var npc_pos=interaction_data.npc_pos
      
      debug.log('interacted with npc_id: "%s" at %s' % [npc_id, interacted_pos])
```


## interaction_data
| Key               | Type       | Description                                    |
|-------------------|------------|------------------------------------------------|
| tile_pos          | Vector2    | The position of the tile the player interacted with |
| tile_id           | int        | The id of the tile the player interacted with  |
| item_id           | int        | The id of the item the player interacted with  |
| item_amount       | int        | The amount of the item the player interacted with |
| item_metadata     | Dictionary | The metadata of the item the player interacted with |
| item_pos          | Vector2    | The position of the item the player interacted with |
| entity_id         | int        | The id of the entity the player interacted with |
| entity_pos        | Vector2    | The position of the entity the player interacted with |
| player_id         | int        | The id of the player the player interacted with |
| player_pos        | Vector2    | The position of the player the player interacted with |
| npc_id            | int        | The id of the npc the player interacted with     |



### VALUES enums

## VALUES.move_type

| Name | Value |
| --- | --- |
| NOTHING | 0 |
| CONVEYOR_BELT | 1 |
| PLAYER_INPUT | 2 |

## VALUES.interact_type

| Name | Value |
| --- | --- |
| NOTHING | 0 |
| TILE | 1 |
| ITEM | 2 |
| ENTITY | 3 |
| PLAYER | 4 |
| NPC | 5 |

## VALUES.damage_type

| Name | Value |
| --- | --- |
| NORMAL | 0 |
| FIRE | 1 |
| ELECTRIC | 2 |
| POISON | 3 |
| RADIATION | 4 |
| EXPLOSION | 5 |
| ACID | 6 |

## VALUES.UP

This is just `Vector2(0, -1)`

## VALUES.DOWN

This is just `Vector2(0, 1)`

## VALUES.LEFT

This is just `Vector2(-1, 0)`

## VALUES.RIGHT

This is just `Vector2(1, 0)`



## How to translate your mod

To translate your mod  
you will need to create a new folder in your mod folder called `lang`.  
This folder will contain all of your translations.  
Each translation will be in a separate file, named after the language code.  

example:
```
mod.json
lang/
   en.lang  # english
   fr.lang  # french
   de.lang  # german
   es.lang  # spanish
   bg.lang  # bulgarian
   ch.lang  # chinese
   es.lang  # spanish
   jp.lang  # japanese
   kr.lang  # korean
   lt.lang  # lithuanian
```

```text
## en.lang example
## comments need to have 2 #'s
## > needs to be on the first line

## Tiles
>my.tile.name=My Tile
>my.tile.description=This is my tile

```

```text
## 日本語の例
## コメントは2つの#が必要です
## >は最初の行に必要です

## タイル
>my.tile.name=私のタイル
>my.tile.description=これは私のタイルです

```


## FAQ (not really frequently asked questions, but questions I think people might ask) so QITPMA

### Is Undergrown open source?

Short answer: No.

### Can I mod Undergrown?

Short answer: Yes.

### Is there a discord server?

Yes feel free to join the discord server: [https://discord.gg/3Mmw3GmzUz](https://discord.gg/3Mmw3GmzUz).

### Am I allowed to make videos of Undergrown?

Yes, you are allowed to make videos of Undergrown.

### Am I allowed to monetize videos of Undergrown?

Yes, you are allowed to monetize videos of Undergrown.

### Am I allowed to monetize mods of Undergrown?

Yes, you are allowed to monetize mods of Undergrown.

But please be considerate to the modding community
for example, if you make a massively popular mod
maybe go the donation route instead of pay-walling
obviously I cannot stop you, but pay-walling community content outright
seems to have some weird moral related issues with it

so here are some model ideas
donation-based:
 the worst, cause it's hard to get people to donate (probably)

paywall content - a few versions behind:
 likely much easier to make money with, and you can give a "until its free" timeline
 to people that are less fortunate

also I think technically at the moment, I can't really create a way on Steam Workshop that
would make it possible for people to outright have to buy mods

so the other solution is obviously limited features, and demo mods
but, I feel like if anyone did that route, getting reported for improper tagging
 like naming it "demo content / paid content", whatever it might be in the future
would be granted

not that I can prevent it completely
but having the top 10 most popular mods, a 10 minute demo mod experience,
would kinda ruin the modding idea

new idea (I will just remove popularity, cool, nice, no incentives anymore, hehe)

### Am I allowed to stream Undergrown?

Yes, you are allowed to stream Undergrown.

### Can I share mods of Undergrown?

Yes, you are allowed to share mods of Undergrown.

### Can I share mods of Undergrown on other websites?

Yes, you are allowed to share mods of Undergrown on other websites.

### Can I share mods of Undergrown on steam workshop?

Yes, you are allowed to share mods of Undergrown on steam workshop.

### Can I share mods of Undergrown on github?

Yes, you are allowed to share mods of Undergrown on github.

### Can I create a modpack of Undergrown?

Yes, you are allowed to create a modpack of Undergrown.
see [How to create a modpack](#how-to-create-a-modpack)

### Can I create a modpack of Undergrown and monetize it?

Probably? That sounds hard, go ahead.

### Can I create a modpack of Undergrown and share it?

Yes, you are allowed to create a modpack of Undergrown and share it.

### Can I create a modpack of Undergrown and share it on other websites?

YES

### Can I use the Undergrown logo in my mod?

Yes, you are allowed to use the Undergrown logo in your mod.

### Why is there no item stack limit?

Because I don't want there to be one.

### Can I add another world / dimension?

YES

### Can we goto the surface?

Spoilerrrrrssss (maybe)

### Are there any plans to add multiplayer?

It's already in the game.


### How do I create a new item?

* [how to create a new item](#how-to-create-a-new-item)

### How do I create a new buff?

* [how to create a new buff](#how-to-create-a-new-buff)

### How do I create a new npc?

* [how to create a new npc](#how-to-create-a-new-npc)

### How do I create a new tile?

* [how to create a new tile](#how-to-create-a-new-tile)

### How do I create a new entity?

* [how to create a new entity](#how-to-create-a-new-entity)

### How do I create a new skill?

* [how to create a new skill](#how-to-create-a-new-skill)

### How do I create a new recipe?

* [how to create a new recipe](#how-to-create-a-new-recipe)

### How do I create a new quest?

* [how to create a new quest](#how-to-create-a-new-quest)


