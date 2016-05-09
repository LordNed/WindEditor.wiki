The DZS and DZR files contain the definitions for various data types within a Worldspace. DZR files are room-specific, while DZS files are global.

They both begin with an simple file header, which represents the number of chunks within the file. 

File Header
````csharp
//0x04/4 bytes long
/*0x00*/ int chunkCount
````

Immediately following this are `chunkCount` Chunk headers, specified below.

Chunk headers

````csharp
//0x0C/12 bytes long
/*0x00*/ string chunkType;
/*0x04*/ int numEntries;
/*0x08*/ int chunkOffset;
````

Thereafter are the chunks themselves. The data within them depends on the chunk type, so the information below is organized in that way, as well.

Chunk List:
* [2DMA](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#2dma) - Onscreen Mini-Map Properties
* [ACTR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#actr) - Actor Info
* [AROB](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#arob) - Camera waypoint, like RARO
* [CAMR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#camr) - Sets a camera behavior for certain events; points to a RARO or AROB entry
* [Colo](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#colo) - Part of Environment Lighting
* [DMAP](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#dmap) - Dungeon Map Properties
* [DOOR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#door) - Doors
* [EnvR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#envr) - Part of Environment Lighting
* [EVNT](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#evnt) - Worldspace Events
* [FILI](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#fili) - Room Properties
* [FLOR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#flor) - Floor definitions for multi-floor worldspaces
* [LGHT](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#lght) - Interior Light source
* [LBNK](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#lbnk) - Padding?
* [MECO](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#meco) - Assigns rooms to an entry in MEMA
* [MEMA](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#mema) - Memory allocation size
* [MULT](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#mult) - Room model X/Z translation
* [PATH](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#path) - Waypoint series definition
* [PLYR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#plyr) - Player Spawn Points
* [Pale](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#pale) - Part of Environment Lighting
* [PPNT](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#ppnt) - Path Waypoint Coordinates
* [RARO](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#raro) - Camera Reference Point for Event_List.dat - Identical in structure to AROB
* [RCAM](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#rcam) - Sets camera behavior
* [RPAT](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#rpat) - Waypoint Series Definition
* [RPPN](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#rppn) - Path Waypoint Coordinates
* [RTBL](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#rtbl) - Defines what rooms are loaded from the room the player is currently in
* [SCLS] (https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#scls) - Exit List 
* [SCOB](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#scob) - Environmental Actors (ie: Light)
* [SHIP](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#ship) - King of Red Lions spawn points.
* [SOND](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#sond) - Ambient Sound Settings
* [STAG](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#stag) - Worldspace Properties
* [TGDR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#tgdr) - Doors
* [TRES](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#tres) - Treasure Chests
* [Virt](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#virt) - Part of Environment Lighting
* [LGTV](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#lgtv) - Light source for shadow behavior

###2DMA
***
````csharp
//0x38/56 bytes long
/*0x00*/ float fullMapImageScaleX;
/*0x04*/ float fullMapImageScaleY;
/*0x08*/ float fullMapSpaceScaleX;
/*0x0C*/ float fullMapSpaceScaleY;
/*0x10*/ float fullMapXCoord;
/*0x14*/ float fullMapYCoord;
/*0x18*/ float zoomedMapXScrolling1; //Something with scrolling, but that's also defined below?
/*0x1C*/ float zoomedMapYScrolling1; //Does something like scrolling on y-axis
/*0x20*/ float zoomedMapXScrolling2;
/*0x24*/ float zoomedMapYScrolling2;
/*0x28*/ float zoomedMapXCoord;
/*0x2C*/ float zoomedMapYCoord;
/*0x30*/ float zoomedMapScale; //That's what it appeared to affect, anyway
/*0x34*/ byte unknown1; //Always 0x80?
/*0x35*/ byte mapIndex; //number of the map image to use. For instance, using the first image would be 80, the second 81, and so on.
/*0x36*/ byte unknown2; //variable, but changing it has no immediate result
/*0x37*/ byte padding;
````
Settings for the minimap.

###ACTR
***
````csharp
//0x20/32 bytes long
/*0x00*/string name; //0x8/8 bytes total space 
/*0x08*/ byte param1;
/*0x09*/ byte param2;
/*0x0A*/ byte param3;
/*0x0B*/ byte param4;
/*0x0C*/ float xPos;
/*0x10*/ float yPos;
/*0x14*/ float zPos;
/*0x18*/ short xRot;
/*0x1A*/ short yRot;
/*0x1C*/ short setFlag; //A flag to set, probably when the object gets despawned. Only for enemies?
/*0x1E*/ short enemyNumber; //Enemies are given a number here based on their position in the actor list
````

Defines the actors that appear within the scene.


###AROB
***
````csharp
//0x14/20 bytes long
/*0x00*/ float xCoord;
/*0x04*/ float yCoord;
/*0x08*/ float zCoord;
/*0x0C*/ short xRot;
/*0x0E*/ short yRot;
/*0x10*/ short zRot;
/*0x12*/ short padding;
````
Camera waypoints for the RCAM and CAMR chunks.


###CAMR
***
````csharp
//0x14/20 bytes long
/*0x00*/ string cameraType; //String, from a list in the .dol, giving the camera type
/*0x10*/ byte raroIndex; //index of the RARO chunk this entry uses
/*0x11*/ byte padding;
/*0x12*/ byte padding;
/*0x13*/ byte padding;
````
Camera behavior during events. The raroIndex variable is the "Arrow" in the map that the Camera will be positioned at (a point and rotation in space). cameraType defines the behavior of the camera once at this point. A probably fairly complete list of possible cameraType strings are as follows:

* "????"
* "Field"
* "Dungeon"
* "Plain"
* "DungeonDown"
* "DungeonUp"
* "DungeonCorner"
* "Jump"
* "DungeonWide"
* "Room"
* "FieldCushion"
* "OverLook"
* "Corridor"
* "Subject"
* "DungeonPassage"
* "Cliff"
* "Cliff2"

Other types that may or may not be valid (seem to be specific-case use ones)

* "MajTower"
* "Boss01"
* "Boss02"
* "Gamoss"
* "MiniIsland"
* "Amoss"
* "Cafe"
* "P_Ganon1"
* "P_Ganon2"
* "WindBoss"
* "P_Ganon3"
* "G_BedRoom"
* "G_Roof"
* "G_BedRoom2"
* "Boss04"
* "WindHall"
* "BigBird"
* "DStairs"

###colo
***
````csharp
//0x06/6 bytes long
/*0x00*/ byte dawnPaleIndex; //Index of Pale entry to use for dawn
/*0x01*/ byte morningPaleIndex; //Index of Pale entry to use for morning
/*0x02*/ byte noonPaleIndex; //Index of Pale entry to use for noon
/*0x03*/ byte afternoonPaleIndex; //Index of Pale entry to use for the evening
/*0x04*/ byte duskPaleIndex; //Index of Pale entry to use for dusk
/*0x05*/ byte nightPaleIndex; //Index of Pale entry to use for night
//INCORRECT, this one is actually 12 bytes long.
````
Second/time branch for environmental lighting.


###DMAP
***
````csharp
//0x10/16 bytes long
/*0x00*/ float mapSpaceX;
/*0x04*/ float mapSpaceY;
/*0x08*/ float mapSpaceScale; //Larger values make the scale smaller. Fractional scale?
/*0x0C*/ float unknown1; //always 00 00 00 00? Could be filler or a terminator
````
Settings for the dungeon maps accessed by pressing up on the D-pad.

###DOOR
***
See [TGDR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#tgdr).

###EnvR
***
````csharp
//0x8/8 bytes long
/*0x00*/ short firstClearColoIndex; //Colo entry to use for clear weather
/*0x01*/ short firstRainingColoIndex; //Colo entry to use for rainy weather
/*0x02*/ short firstSnowingColoIndex; //Colo entry to use for snowy weather
/*0x03*/ short firstUnknown2ColoIndex; //Colo entry to use for an unknown condition
/*0x04*/ short secondClearColoIndex;
/*0x05*/ short secondRainingColoIndex;
/*0x06*/ short secondSnowingColoIndex;
/*0x07*/ short secondUnknown2ColoIndex;
````
First/weather branch for environmental lighting.


###EVNT
***
````csharp
//0x18/24 bytes long
/*0x00*/ byte unknown1; //0xFF/255 in the majority of the time
/*0x01*/ string name; //see /stage/dat/event_list.dat
/*0x10*/ byte unknown2; //Only set when name == "MapToolCamera"
/*0x11*/ byte unknown3; //Only set when name == "MaptoolCamera"
/*0x12*/ byte unknown4;
/*0x13*/ byte unknown5;
/*0x14*/ byte roomNum; //Not always set
/*0x15*/ byte padding1;
/*0x16*/ byte padding2;
/*0x17*/ byte padding3;
````
Definitions for the events within a scene.


###FILI
***
````csharp
//0x08/8 bytes long
/*0x00*/ int32 Parameters; // See Below
/*0x04*/ float skyboxYOrigin; //Transformation of the skybox on the Y-axis compared to the worldspace's origin
````
Room environment settings. Game has this marked as "File List Info" for some reason, even though none of the contained things seem to have anything to do with File Lists. Only found in room.dzr, only 1 entry per .dzr seen so far.

Masks for the parameters section were pulled from the Dolphin Debugger. Unknown why some bits are skipped. 

* 0100 0000 0000 0000 0000 0000 0000 0000 - Mask for Can Play Song of Passing
* 0001 1111 1110 0000 0000 0000 0000 0000 - Mask for Unknown 1
* 0000 0000 0001 0000 0000 0000 0000 0000 - Mask for IsWeather
* 0000 0000 0000 1100 0000 0000 0000 0000 - Mask for Wind Use Check
* 0000 0000 0000 0000 0111 1111 1000 0000 - Mask for Draw Depth
* 0000 0000 0000 0000 0000 0000 0111 1111 - Mask for Unknown 2

* Can play song of passing: AND by 0x40000000 and shift right 30 bits.
* Unknown: AND by 0x1FE00000 and shift right by 21 bits
* IsWeather: AND by 0x100000 and shift right by 20 bits
* Wind use check: AND by 0xC0000 and shift right by 18 bits
* Draw depth: AND by 0x7F80 and shift right by 7 bits

###FLOR
***
````csharp
//0x14/20 bytes long
/*0x0*/ float lowerBoundaryYCoord;
/*0x4*/ byte floorNum; //0x8a, with a starting at 0
/*0x5*/ byte[15] includedRooms; //Each byte is a room number, and rooms in sequence are stored together
````
Defines different floors for dungeon map purposes.

###LGHT
***
````csharp
//0x1C/28 bytes long
/*0x00*/ float xCoord;
/*0x04*/ float yCoord;
/*0x08*/ float zCoord;
/*0x0C*/ float xRadius;
/*0x10*/ float yRadius;
/*0x14*/ float zRadius;
/*0x18*/ byte r;
/*0x19*/ byte g;
/*0x1A*/ byte b;
/*0x1B*/ byte padding;
````
Defines a dynamic light source in the map. Does not cast shadows, only adds color to nearby objects within the radius.


###LGTV
***
See [LGHT](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#lght)

Uses the same structure as LGHT, but has a Radius of 1,1,1 and a color that is transparent white. Used to define where shadows should cast from in the scene.

###LBNK
***
````csharp
//0x01/1 bytes long
/*0x00*/ byte Unknown;
````
Only one byte in length, usually 0xFF but some maps have different amounts. May be related to which layer to load, ie: some form of layer remap table to load a different layer (of the 12) than the original layer index.


###MECO
***
````csharp
//0x02/2 bytes long
/*0x00*/ byte roomNum;
/*0x01*/ byte memaIndex;
````
Assigns rooms to a MEMA entry.


###MEMA
***
````csharp
//0x04/4 bytes long
0x00 int memSize;
````
Defines the amount of memory to allocate for a room.


###MULT
***
````csharp
//0x0C/12 bytes long
/*0x0*/ float xTrans;
/*0x4*/ float yTrans;
/*0x8*/ short yRot;
/*0xA*/ byte roomNum;
/*0xB*/ byte unknown1;
````
Translates a room model to fit the collision mesh. Unknown1 may be a scalar multiplier for Water Height, as the calling function for dStage_stageDt_c::getMulti(const(void)) calls SetInf__25daSea_WaterHeightInfo, right after accessing it. It seems reasonable, I do think some areas of the sea have naturally higher wave heights all the time than others.

###PATH
***
````csharp
//0x0C/12 bytes long
/*0x00*/ short NumPoints; //Number of entries in this group
/*0x02*/ short AssociatedPathIndex; // Index of the next RPAT in the series, appears paths can be made of severall, nonconsecuitive chunks
/*0x04*/ byte unknown2; //Not sure what it does. Seems to be either 0xFF, 0, or 1
/*0x05*/ byte IsLoop; //Determines if the path is closed
/*0x06*/ short padding;
/*0x08*/ int firstEntryOffset; //Offset to the first entry of this group
````
Groups PPNT entries.


###PLYR
***
````csharp
//0x20/32 bytes long
/*0x00*/ string Link; //Always "Link"
/*0x08*/ byte evntIndex; //Specifies an event from the DZS file to play upon spawning. FF means no event
/*0x09*/ byte unknown1; //Padding?
/*0x0A*/ byte spawnType; //How Link enters the room
/*0x0B*/ byte roomNum; //room number of the room the spawn is in
/*0x0C*/ float spawnXCoord;
/*0x10*/ float spawnYCoord;
/*0x14*/ float spawnZCoord;
/*0x18*/ short unknown2; //Always 0
/*0x1A*/ short yRotation;
/*0x1C*/ byte unknown3; //Always 0xFF
/*0x1D*/ byte spawnID; //ID used by SCLS entries to enter the map
/*0x1E*/ short unknown4; //Always 0xFFFF
````
Defines spawn points for Link.


###Pale
***
````csharp
//0x2C/44 bytes long
/*0x00*/ byte actAmbientRValue;
/*0x01*/ byte actAmbientGValue;
/*0x02*/ byte actAmbientBValue;

/*0x03*/ byte shadowRValue;
/*0x04*/ byte shadowGValue;
/*0x05*/ byte shadowBValue;

/*0x06*/ byte fillLightRValue;
/*0x07*/ byte fillLightGValue;
/*0x08*/ byte fillLightBValue;

/*0x09*/ byte roomAmbientRValue;
/*0x0A*/ byte roomAmbientGValue;
/*0x0B*/ byte roomAmbientBValue;

/*0x0C*/ byte waveRValue;
/*0x0D*/ byte waveGValue;
/*0x0E*/ byte waveBValue;

/*0x0F*/ byte oceanRValue;
/*0x10*/ byte oceanGValue;
/*0x11*/ byte oceanBvalue;

/*0x12*/ byte unknownWhite1RValue;
/*0x13*/ byte unknownWhite1GValue; //Typically this is pure white or just off of it
/*0x14*/ byte unknownWhite1BValue;

/*0x15*/ byte unknownWhite2RValue;
/*0x16*/ byte unknownWhite2GValue; //Ditto here
/*0x17*/ byte unknownWhite2BValue;

/*0x18*/ byte doorwayColorRValue;
/*0x19*/ byte doorwayColorGValue;
/*0x1A*/ byte doorwayColorBValue;

/*0x1B*/ byte unknownColor3R;
/*0x1C*/ byte unknownColor3G;
/*0x1D*/ byte unknownColor3B;

/*0x1E*/ byte fogRValue;
/*0x1F*/ byte fogGValue;
/*0x20*/ byte fogBValue;

/*0x21*/ byte virtIndex; //Index of Virt entry to use for skybox colors

/*0x22*/ byte padding;
/*0x23*/ byte padding;

/*0x24*/ byte oceanFadeIntoRValue;
/*0x25*/ byte oceanFadeIntoGValue;
/*0x26*/ byte oceanFadeIntoBValue;
/*0x27*/ byte oceanFadeIntoUnknown; //Alpha?

/*0x28*/ byte shoreFadeIntoRValue;
/*0x29*/ byte shoreFadeIntoGValue;
/*0x2A*/ byte shoreFadeIntoBValue;
/*0x2B*/ byte shoreFadeIntoUnknown; //Alpha?
````
Main body of environmental lighting.


###PPNT
***
````csharp
//0x10/16 bytes long
/*0x00*/ int unknown1;
/*0x04*/ float xCoord;
/*0x08*/ float yCoord;
/*0x0C*/ float zCoord;
````
Defines waypoints.


###RARO
***
See [AROB](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#arob)


###RCAM
***
See [CAMR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#camr)


###RPAT
***
See [PATH](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#path)


###RPPN
***
See [PPNT](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#ppnt)


###RTBL
***
Entry Offsets
````csharp
//0x04/4 bytes long
/*0x00*/ int entryOffset;
//There are chunkHeader.numEntries entry offsets.
````

Entry
````csharp
//0x08 bytes long
/*0x00*/ byte numRooms;
/*0x01*/ short timePass; //0 means time is halted, 01 means time flows normally
/*0x03*/ byte unknown2; //Always 0
/*0x04*/ int tableOffset;
//there are chunkHeader.numEntries entries.
````

Table
````csharp
//numRooms bytes long
/*0x00*/ byte currentRoom;
/*0x01*/ byte firstLoadedRoom;
//Copy firstLoadedRoom's structure for numRooms - 1 bytes
````
Defines what other rooms are loaded while in any given room, and whether time flows in them.

The RTBL section is composed of `chunkHeader.numEntries` RTBL offsets. Each of these lists the offset (from the start of the DZS file itself) to an associated RTBL Entry. The RTBL Entry `numRooms` specifies the number of rooms that are to be co-loaded (currently active room included), while `tableOffset` points to an RTBL Table element (from the start of the DZS file). The RTBL Table elements are set up where they are of `numRooms` length. The roomId of the current room is the first byte followed by a byte for the ID of each concurrently loaded room.

###SCLS
***
````csharp
//0xC/12 bytes long
/*0x0*/ string DestName; //Name of destination worldspace
/*0x8*/ byte SpawnNum; //Number of destination room 
/*0x9*/ byte DestRoomNum; //Spawn index to use to enter the destination map
/*0xA*/ byte FadeType; //How the camera fades from the old room to the new room. Initialized to 0 and filled at runtime?
/*0xB*/ byte padding;
````
Defines the exits in a scene. byte at 0x8 might be two 4 bit values, overworld has lots of values in the 100-105 range which seems awfully high. If split into two chunks, gives you two indexes in more sane ranges (0-10)


###SCOB
****
````csharp
//0x24/36 bytes long
/*0x00*/ string objectName; //8 bytes long
/*0x08*/ byte param0;
/*0x09*/ byte param1;
/*0x0A*/ byte param2;
/*0x0B*/ byte param3; //These four fields are context-sensitive. They differ between objects
/*0x0C*/ float xCoord;
/*0x10*/ float yCoord;
/*0x14*/ float zCoord;
/*0x18*/ short auxiliaryParam1; //only objects that call up text use this, and it's for the text ID
/*0x1A*/ short yRotation;
/*0x1C*/ short unknown1;
/*0x1E*/ short unknown2; //Could be padding, seems to always be FF FF
/*0x20*/ byte scaleX;
/*0x21*/ byte scaleY;
/*0x22*/ byte scaleZ;
/*0x23*/ byte padding;
````
Short for SCalable OBject. Deals with objects that require trigger radii or scaling.


###SHIP
***
````csharp
//0x10/16 bytes long
/*0x00*/ float xCoord;
/*0x04*/ float yCoord;
/*0x08*/ float zCoord;
/*0x0C*/ short yRot;
/*0x0E*/ byte ShipID;
/*0x0F*/ byte Unknown;
````
Defines spawn points for the King of Red Lions.

###SOND
***
````csharp
//0x1C/28 bytes long
/*0x00*/ string "sndpath";
/*0x08*/ float xCoord;
/*0x0C*/ float yCoord;
/*0x10*/ float zCoord;
/*0x14*/ byte unknown1; //typically 00, but one example had 08
/*0x15*/ byte padding;
/*0x16*/ byte unknown2; //typically FF, but Outset's entries have the room number, 0x2C, here
/*0x17*/ byte soundID;
/*0x18*/ byte soundRadius; // Appears to be an index into the RPAT array of path to follow.
/*0x19*/ byte padding;
/*0x1A*/ byte padding;
/*0x1B*/ byte padding;
````
Defines ambient noises in a scene. SoundID might be relative to the room in some way - code references:
execute__8dEnvSe_cF, dPath_GetRoomPath__Fii, dEnvSe_getNearPathPos__FP4cXyzP4CxyzP5dPath, dPath_GetNextRoomPath__FP5dPathi. Seems to find the nearest Path.


###STAG
***
````csharp
//0x14/20 bytes long
/*0x00*/ float depthMin;
/*0x04*/ float depthMax;
/*0x08*/ short stageID; //Determines if the worldspace is a dungeon, and if so, which one. 0x7 is Dragon Roost Cavern, 0x9 is the Forbidden Woods, 0xB is the Tower of the Gods, 0xD is the Earth Temple, and 0xF is the Wind Temple. The only differences that could be seen between them is that these IDs display the key counter in the UI and write the correct names into the space on the dungeon map screen.
/*0x0A*/ short loadedParticleBank; //particle bank to load for the worldspace. Method of IDing a certain particle bank is currently unknown.
/*0x0C*/ short propertyIndex; //Determines, from what can be seen, the fill color of the mini-map, whether Link can use his items or not, and whether the sun draws in the sky. 0x1F is the overworld, 0x29 is for dungeons. There are other IDs that need to be documented
/*0x0E*/ byte unknown;
/*0x0F*/ byte unknown1;
/*0x10*/ byte unknown2; //RGB data? I don't know for what though, nothing changed when I changed this. These three unknowns are usually set to 00 00 FF. That can be the default value to use for file creation, since it works
/*0x11*/ byte unknown3;
/*0x12*/ short drawRange;
````
Defines settings for stages. Found in stage.dzs, only seen one per file. The various parameters listed above get more complicated (of course), below is a confusing outline of what masks were seen when using Dolphin Debugger, mostly incomplete.

Bit masks for the short at 0xA:
0000 0111 1111 1000

Bit masks for the field at 0xC:
0000 0000 0000 0111 1111 1111 0000 0000
0000 0000 0000 0111 0000 0000 0000 0000 -
0000 0000 0000 0000 1111 1111 0000 0000 - envcolor_init
0000 0000 0000 0000 0000 0000 1111 1111 - SetSchBit

Bit masks for the field at 0x10:
0000 0000 1111 1111 0000 0000 0000 0000 - SetSchBit
0000 0000 0000 0000 1111 1111 1111 1111 - View_Setup

###TGDR
***

This chunk defines the doors in a scene.

````csharp
/*0x00*/ string Name; //door10, door20, keyshut, or Zenshut
/*0x08*/ int UnlockSwitchEventNoDoorTypeSwitchIDBitField; //A bit field. See below for info and masks.
/*0x0C*/ Vector3 Position;
/*0x18*/ short RoomLoadingParams;
/*0x1A*/ short YRotation;
/*0x1C*/ byte Arg1; //This is the name that the game gives it
/*0x1D*/ byte ShipID; //0x3F is null
/*0x1E*/ byte unknown7;
/*0x1F*/ byte Unknown8;
/*0x20*/ byte ScaleX; //Not functional?
/*0x21*/ byte ScaleY; //Not functional?
/*0x22*/ byte ScaleZ; //Not functional?
/*0x23*/ byte Unknown9;
````

####Notes

#####UnlockSwitch:

This holds the ID for a switch. When that switch is activated, the door will be unlocked.

The mask for this field is:

````csharp
0000 1111 1111 0000 0000 0000 0000 0000	(0x0FF00000)
````

#####EventNo:

Seems to be the index of an event from the EVNT chunk to play, but it doesn't seem to be used.

The mask for this field is:

````csharp
0000 0000 0000 1111 1111 0000 0000 0000	(0x000FF000)
````

#####DoorType:

This value is the door type. The types are defined below.

````csharp
0	-	Normal door
1	-	Boss door (Locked by default)
2	-	Barred door
3	-	Unknown
4	-	Locked door
````

The mask for this field is:

````csharp
0000 0000 0000 0000 0000 1111 0000 0000	(0x00000F00)
````

#####SwitchID:

The exact purpose of this field is unknown, but it appears to specify a region of memory that indicates whether the door should be locked or unlocked.
Hypothetically, this region of memory would be initialized to zero, which indicates a locked door, and is then set to one when the door is unlocked.

The mask for this field is:

````csharp
0000 0000 0000 0000 0000 0000 1111 1111	(0x000000FF)
````

#####RoomLoadingParams:

This short is a bit field that indicates what room the door leads to and what room Link is leaving. The masks for these values are as follows:

````csharp
0000 1111 1100 0000	(0x0FC0)	-	Room to be loaded

0000 0000 0011 1111	(0x003F)	-	Room that Link is leaving
````

#####Arg1:

This appears to specify what model to use for doors in the Earth and Wind Temples, since they don't keep their door models in their Stage.arcs. It's most heavily used in the Wind Temple (kaze) where most have 0x0A/10, while the miniboss door uses 0x0B/11 and the boss door has 0x0C/12. The Earth Temple mostly uses 0xFF/255, but the miniboss door uses 8 and the boss door uses 9.

#####ShipID:

The assumption is that this value indicates the ID of a SHIP entry to load the King of Red Lions at.

#####ScaleX, ScaleY, ScaleZ:

SCOB uses these fields to indicate scaling values for objects, but they don't appear to affect the size of the door.

###TRES
***
````csharp
//0x20/32 bytes long
/*0x00*/ string name;
/*0x08*/ byte param1; //Always null?
/*0x09*/ byte chestTypeAndFlagNyb1;
/*0x0A*/ byte flagNyb2AndUnknown;
/*0x0B*/ byte appearCondition;
/*0x0C*/ float xCoord;
/*0x10*/ float yCoord;
/*0x14*/ float zCoord;
/*0x18*/ short roomNum;
/*0x1A*/ short yRot;
/*0x1C*/ byte chestItem;
/*0x1D*/ byte setFlag; //Set this flag when chest is opened
/*0x1E*/ short padding;
````

Defines treasure chests on land.

####chestTypeAndFlagNyb1

The high nybble controls the chest type:

> * 0x - Normal wooden
> * 1x - Dark wooden
> * 2x - Dungeon metal
> * 3x - Boss key

The low nybble is actually the high nybble of the flag to check for before the chest either spawns or is able to be opened.

####flagNyb2AndUnknown

The high nybble of this parameter is actually the low nybble of the flag that is checked before the chest will be accessible.

If there is a chestTypeAndFlagNyb1 of 0x2E, and a flagNyb2AndUnknown of 0x30, making for a sequence of 0x2E30, the flag to check is actually 0xE3.

####appearCondition

It seems that only the low nybble of the byte means anything, since the high nybble has been observed to be both 0 and 8, with no unique behavior.

> * 00 - None
> * 01 - Trigger switch 1 (Chest appears when flag is set)
> * 02 - Defeat all enemies
> * 03 - Trigger switch 2 (Chest is visible but can't be opened until flag is set)
> * 04 - Hit chest with light beam
> * 05 - Trigger switch 3 (Chest appears with swirling wind particles when flag is set)


###Virt
***
````csharp
//0x24/36 bytes long
/*0x00*/ int unknown1;
/*0x04*/ int unknown2;
/*0x08*/ int unknown3;
/*0x0C*/ int unknown4;

/*0x10*/ byte horizonCloudRValue;
/*0x11*/ byte horizonCloudGValue;
/*0x12*/ byte horizonCloudBValue;
/*0x13*/ byte horizonCloudUnknown; //Alpha?

/*0x14*/ byte centerCloudRValue;
/*0x15*/ byte centerCloudGValue;
/*0x16*/ byte centerCloudBValue;
/*0x17*/ byte centerCloudUnknown; //Alpha?

/*0x18*/ byte centerSkyRValue;
/*0x19*/ byte centerSkyGValue;
/*0x1A*/ byte centerSkyBValue;

/*0x1B*/ byte horizonRValue;
/*0x1C*/ byte horizonGValue;
/*0x1D*/ byte horizonBValue;

/*0x1E*/ byte skyFadeToRValue;
/*0x1F*/ byte skyFadeToGValue; //Color to fade to from centerSky
/*0x20*/ byte skyFadeToBValue;

/*0x21*/ byte padding;
/*0x22*/ byte padding; //Entries would be 0x21 bytes long without these. Ick.
/*0x23*/ byte padding;
````
Skybox level of environmental lighting.