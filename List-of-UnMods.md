This is a list of tricks that require save file editing or some other form of "cheating", but are still supported by unmodded DQB2.

# General
## Manipulating the Chunk Grid
Allows you to change the shape of your island, growing or shrinking the area in which you can build.

## Manipulating the Biome Grid
Research in progress.

## Block Manipulation
Most indestructible and special blocks (including Bedrock) can be removed or placed.

Tools: [Eye of Rubiss](https://github.com/playinful/DQB2_WorldEdit), [Chunk Editor Plus](https://github.com/Sapphire645/DQB2ChunkEditorPlus), [Blocktavius](https://github.com/default-kramer/blocktavius)

# Signs and Text
## Dynamic Text
For example, `pname` can be used to print the Builder's name (also works on other Builders visiting your island). And `iicon` can be used to display the icon for a given item.

<img width="640" height="360" alt="20260808112945_1" src="https://github.com/user-attachments/assets/bf5498b8-2741-4665-8a4d-d98f0557400c" />

Tools: [DQB2IslandEditor](https://github.com/Sapphire645/DQB2IslandEditor)

## Breaking Text Length Limits
It's possible to break text length limits, but only by a small amount.

Tools: [DQB2IslandEditor](https://github.com/Sapphire645/DQB2IslandEditor)

# Items
## Unobtainable Items
Unobtainable items can be placed directly into your inventory.

<img width="640" height="360" alt="20260808113247_1" src="https://github.com/user-attachments/assets/b8d76679-5cd2-4a4a-a7a1-ecbd9d5a8721" />

Tools: [CMNDAT](https://github.com/turtle-insect/DQB2)

# Props
## Particle Effects
You can add particle effects to certain props.

<img width="640" height="360" alt="20260808120639_1" src="https://github.com/user-attachments/assets/b33863fe-eb20-4ecc-847f-8ac80e668a9a" />

Tools: [Eye of Rubiss](https://github.com/playinful/DQB2_WorldEdit)

## Phantom Props
Normally a prop occupies at least one voxel, preventing another block from being placed there.
But it is possible to remove some or all of these entries while keeping the prop, allowing another block to cohabit the same space at the same time.

## Impossible Rooms
By changing the "shell" of a prop, you can make props count as walls (and thus form rooms) which otherwise would not. And the reverse is true -- you can make (for example) Wooden Fencing not form a room.

<img width="640" height="360" alt="20260808121602_1" src="https://github.com/user-attachments/assets/cda8ed68-d4f3-4065-b39d-7dfec368e435" />

Tools: [Eye of Rubiss](https://github.com/playinful/DQB2_WorldEdit)

## Collision
You can turn collision on or off for certain props.

<img width="640" height="360" alt="20260902211120_1" src="https://github.com/user-attachments/assets/92e9e3e8-3e89-4958-8b8c-d9c4fddd35e9" />

Tools: [Eye of Rubiss](https://github.com/playinful/DQB2_WorldEdit)

# Minimap
## Unused Tiles and Overlays
For example, BaseTileID=21 and OverlayId=2 are supported.

<img width="547" height="399" alt="20260808114131_1" src="https://github.com/user-attachments/assets/5a6e7c39-640e-49da-a6fe-5793322a72d8" />

Tools: [DQB2MapEditor](https://github.com/default-kramer/DQB2MapEditor)

## Beyond Minimap Limits
You can modify the minimap beyond the normal boundaries.

Tools: [DQB2MapEditor](https://github.com/default-kramer/DQB2MapEditor)

## Minimap Effective Area
By modifying the biome grid, you can change where the minimap will or won't update in-game. Further research is needed.

# NPCs
## NPC Job Switching
You can change the jobs of certain NPCs. Here is the King of Moonbrooke as a Farmer:

<img width="640" height="360" alt="20260810180423_1" src="https://github.com/user-attachments/assets/2127075c-feab-4dd4-8922-b85ff413b28f" />

Tools: [DQB2NPCViewer](https://github.com/Sapphire645/DQB2NPCViewer)

## NPC Appearance Editing
You can modify the appearance of NPCs in ways that the game would not allow. Here is Malroth with a different hair style:

<img width="640" height="360" alt="20260810183223_1" src="https://github.com/user-attachments/assets/d51c9342-62bf-4dee-95ef-41a4bed24117" />

Tools: [DQB2NPCViewer](https://github.com/Sapphire645/DQB2NPCViewer)

## NPC Island Assignment
TODO

# TODO
* Sapphire
  * Skelkatraz travel (if Brownbeard lets you sail back from Skelkatraz, I forgot if he lets you)
* Playinful
  * i know how to manipulate the positions of warps on IoA/BT
  * you can have shrunken versions of props (using EoR)
  * there are numerous props that can't be obtained in any way but can only be placed using EoR
  * there's a hacky workaround to make signposts of arbitrary length
  * you can make instruments play songs that have no songbooks (use EoR)
  * i kind of know how to make working treasure chests
  * you can have virtually infinite picture frames (though you can still only have 10 unique pictures)
  * another thing you can do is set the Sea Level to 0 by changing the Buildertopia Type to an unused value
  * oh also you can set the weather to a usually unattainable state
  * I just remembered you can turn any prop into a signpost or chest