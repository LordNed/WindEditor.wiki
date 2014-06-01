The DZS and DZR files contain the definitions for various data types within a Worldspace. DZR files are room-specific, while DZS files are global.

They both begin with an integer, which represents the number of chunks within the file. Starting at offset 0x04 are the chunk headers.

Chunk headers

````csharp
//0x0C/12 bytes long
/*0x00*/ string chunkType;
/*0x04*/ int numEntries;
/*0x08*/ int chunkOffset;
````

Thereafter are the chunks themselves. The data within them depends on the chunk type, so the information below is organized in that way, as well.

Chunk List:

2DMA - Onscreen Mini-Map Properties

[ACTR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#actr) - Actor Info

AROB - Camera waypoint, like RARO

CAMR - Sets a camera behavior for certain events and points to a RARO or AROB entry if needed

Colo - Part of Environment Lighting

DMAP - Dungeon Map Properties

EnvR - Part of Environment Lighting

Evnt - Worldspace Events

FILI - Room Properties

FLOR - Floor definitions for multi-floor worldspaces

LGHT - Interior Light source

LBNK - Padding?

MECO - Assigns rooms to an entry in MEMA

MEMA - Gives a room the amount of free memory specified by the entry indexed in MECO

MULT - Room model X/Z translation

PATH - Waypoint series definition

PLYR - Player Spawn Points

Pale - Part of Environment Lighting

PPNT - Path Waypoint Coordinates

RARO - Camera Reference Point for Event_List.dat - Identical in structure to AROB

RCAM - Sets camera behavior

RPAT - Waypoint Series Definition

RPPN - Path Waypoint Coordinates

RTBL - Defines what rooms are loaded from the room the player is currently in

SCLS - Exit List 

SCOB - Environmental Actors (ie: Light)

SHIP - King of Red Lions spawn points.

SOND - Ambient Sound Settings

STAG - Worldspace Properties

TGDR - Doors

TRES - Treasure Chests

Virt - Part of Environment Lighting

LGTV - Assumed to be an interior light source; shares the same structure as LGHT 
***
###ACTR
***
Defines the actors within a scene.

````csharp
//0x20/32 bytes long
/*0x00*/string name; //0x8/8 bytes total space 
/*0x08*/ byte unknown1;
/*0x09*/ byte rPatIndex;
/*0x0A*/ byte unknown2;
/*0x0B*/ byte behaviorType;
/*0x0C*/ float xPos;
/*0x10*/ float yPos;
/*0x14*/ float zPos;
/*0x18*/ short xRot;
/*0x1A*/ short yRot;
/*0x1C*/ short zRot;
/*0x1E*/ short enemyNumber; //Enemies are given a number here based on their position in the actor list
````
***