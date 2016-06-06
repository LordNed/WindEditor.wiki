###Standard Header
***
This header is found at the beginning of all animation files.
````csharp
//0x20/32 bytes long
//Note: Strings are not null terminated
/*0x00*/ char[4] Magic; // "J3D" followed by a number, usually 1
/*0x04*/ char[4] StudioType; // File type followed by a number, usually 1
/*0x08*/ int fileSize;
/*0x0C*/ int numChunks; //If numChunks == 2, then there is an SVR3 chunk before the actual data. See below
````

####SVR3
Some animation types have a null chunk called SVR3 before the chunk containing the actual data. It consists of the string ``SVR3`` followed by 0x0C/12 null bytes.

Even if there is no SVR3 chunk, there is still a field of 0x10/16 null bytes between the end of the standard header and the data chunks.

````csharp
//0x10/16 bytes long
/*0x00*/ string "SVR3";
/*0x04*/ byte[12] nullBytes;
````

###BCK (Bone Animation)
***

####ANK1 Header
````csharp
//0x24/36 bytes long, padded out to 0x40/64 bytes
/*0x00*/ string "ANK1";
/*0x04*/ int ank1Size;
/*0x08*/ byte flag;
/*0x09*/ byte angleMultiplier;
/*0x0A*/ short animLength;
/*0x0C*/ short jointAnimationEntryCount; //One for each bone in the model
/*0x0E*/ short scaleFloatBankEntryCount;
/*0x10*/ short rotationShortBankEntryCount;
/*0x12*/ short translateFloatBankEntryCount;
/*0x14*/ int jointAnimationEntriesOffset;
/*0x18*/ int scaleFloatBankOffset;
/*0x1C*/ int rotationShortBankOffset;
/*0x20*/ int translateFloatBankOffset;
````

####Joint Animation

Each bone in the target model has one JointAnimation entry. JointAnimation entries in BCKs are divided into nine Keyframes:

````csharp
//0x36/54 bytes long
/*0x00*/ Keyframe scaleX;
/*0x06*/ Keyframe rotX;
/*0x0C*/ Keyframe transX;

/*0x12*/ Keyframe scaleY;
/*0x18*/ Keyframe rotY;
/*0x1E*/ Keyframe transY;

/*0x24*/ Keyframe scaleZ;
/*0x2A*/ Keyframe rotZ;
/*0x30*/ Keyframe transZ;
````

Each Keyframe handles the X, Y, or Z component of scaling, rotation, or translation. The Keyframes themselves are laid out like this:

####Keyframe
````csharp
//0x6/6 bytes long
/*0x00*/ short keyframeCount; //Number of keyframes in this subentry
/*0x02*/ short startingIndex; //Starting index of data in relevant bank
/*0x04*/ short unknownShort; //Either 0 or 1
````

####Data banks
The float and short banks are made up of their respective data types, but they follow a common structure.

Each bank begins with a default value - 1.0f for scale, 0 for rotation, and 0.0f for translation. This value does not have the structure outlined below - it is only the value. After this default value, the entries in the bank follow this format:

####Databank
````csharp
//DataType.Length * 3 bytes long
var Time;
var Value;
var Tangent;
````

The decision whether to read Time/Value/Tangent instead of just Value can be made by looking at the Keyframe. **If it has a frame count of 1 and an index of 0, then it will use the default value at the beginning of the bank.**

###BTK (Texture Animation)
***

####TTK Header
````csharp
//0x34/52 bytes long, with 0x2C/44 bytes of padding after it
/*0x00*/ string "TTK1";
/*0x04*/ int ttk1Size;
/*0x08*/ byte flag;
/*0x09*/ byte unknownb1;
/*0x0A*/ short animLength;
/*0x0C*/ short keyframeEntryCount;
/*0x0E*/ short scaleFloatBankEntryCount;
/*0x10*/ short rotationShortBankEntryCount;
/*0x12*/ short transformFloatBankEntryCount;
/*0x14*/ int keyframeEntriesOffset;
/*0x18*/ int materialIdsOffset; //Just shorts that count from 0 up to the number of materials - 1
/*0x1C*/ int materialStringTableOffset;
/*0x20*/ int texIndexOffset; //The texture in each material that is being animated. One short for each material
/*0x24*/ int unknownSection2Offset; //Tex matrix weights?
/*0x28*/ int scaleFloatBankOffset;
/*0x2C*/ int rotationShortBankOffset;
/*0x30*/ int transformFloatBankOffset;
````

####Keyframe Entry
BTK keyframe entries have three parts:
````csharp
//0x12/18 bytes long
/*0x00*/ short[3] scale;
/*0x06*/ short[3] rotation;
/*0x0C*/ short[3] transformation;
````

###BRK (TEV Register Animation)
***

To-Do

###BMT (Alternate Materials)
***

BMT files are simply a standard MAT3 chunk from the BMD/BDL model format with the standard header attached.
