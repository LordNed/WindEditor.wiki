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
* [2DMA](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#2dma) - Onscreen Mini-Map Properties
* [ACTR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#actr) - Actor Info
* [AROB](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#arob) - Camera waypoint, like RARO
* [CAMR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#camr) - Sets a camera behavior for certain events; points to a RARO or AROB entry
* [Colo](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#colo) - Part of Environment Lighting
* [DMAP](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#dmap) - Dungeon Map Properties
* [EnvR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#envr) - Part of Environment Lighting
* [EVNT](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#evnt) - Worldspace Events
* [FILI](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#fili) - Room Properties
* [FLOR](https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#flor) - Floor definitions for multi-floor worldspaces
* LGHT - Interior Light source
* LBNK - Padding?
* MECO - Assigns rooms to an entry in MEMA
* MEMA - Gives a room the amount of free memory specified by the entry indexed in MECO
* MULT - Room model X/Z translation
* PATH - Waypoint series definition
* PLYR - Player Spawn Points
* Pale - Part of Environment Lighting
* PPNT - Path Waypoint Coordinates
* RARO - Camera Reference Point for Event_List.dat - Identical in structure to AROB
* RCAM - Sets camera behavior
* RPAT - Waypoint Series Definition
* RPPN - Path Waypoint Coordinates
* RTBL - Defines what rooms are loaded from the room the player is currently in
* [SCLS] (https://github.com/LordNed/WindEditor/wiki/DZS-and-DZR#scls) - Exit List 
* SCOB - Environmental Actors (ie: Light)
* SHIP - King of Red Lions spawn points.
* SOND - Ambient Sound Settings
* STAG - Worldspace Properties
* TGDR - Doors
* TRES - Treasure Chests
* Virt - Part of Environment Lighting
* LGTV - Assumed to be an interior light source; shares the same structure as LGHT 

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
/*0x37*/ int8 padding;
````
Settings for the minimap.

###ACTR
***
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
Camera behavior during events.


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
/*0x00*/ byte timePassage;
/*0x01*/ byte wind;
/*0x02*/ byte unknown1; //Not the Tingle Tuner. Couldn't figure out what it could do
/*0x03*/ byte lightingType; //value of 04 is normal, value of 05 darkens the room and puts a spotlight on Link, like in some rooms of the Savage Labyrinth or Dragon Roost Cavern
/*0x04*/ float unknown2; //yet another value that changes nothing apparent...
````
Room environment settings.


###FLOR
***
````csharp
//0x14/20 bytes long
/*0x0*/ float lowerBoundaryYCoord;
/*0x4*/ byte floorNum; //0x8a, with a starting at 0
/*0x5*/ includedRooms; //This is a field 0xF/15 dec bytes long. Each byte is a room number, and rooms in sequence are stored together
````
Defines different floors for dungeon map purposes.

###SCLS
***
````csharp
//0xC/12 bytes long
/*0x0*/ string destName; //Name of destination worldspace
/*0x8*/ byte spwnNum; //Spawn index to use to enter the destination map
/*0x9*/ byte destRoomNum; //Number of destination room
/*0xA*/ byte unknown1; //The old doc says this is "exitType," but I messed with it and found no changes?
/*0xB*/ byte padding;
````
Defines the exits in a scene.