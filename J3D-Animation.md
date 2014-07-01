###BCK (Bone animation)
***

####ANK1 Header
````csharp
//0x24/36 bytes long, padded out to 0x40/64 bytes
/*0x00*/ string "ANK1";
/*0x04*/ int ank1Size;
/*0x08*/ byte flag;
/*0x09*/ byte angleMultiplier;
/*0x0A*/ short animLength;
/*0x0C*/ short keyframeEntryCount; //One for each bone in the model
/*0x0E*/ short scaleFloatBankEntryCount;
/*0x10*/ short rotationShortBankEntryCount;
/*0x12*/ short transformFloatBankEntryCount;
/*0x14*/ int keyframeEntriesOffset;
/*0x18*/ int scaleFloatBankOffset;
/*0x1C*/ int rotationShortBankOffset;
/*0x20*/ int transformFloatBankOffset;
````

####Keyframe Entry

Key frame entries in BCKs are divided into nine parts:

````csharp
//0x36/54 bytes long
/*0x00*/ short[3] scaleX;
/*0x06*/ short[3] rotX;
/*0x0C*/ short[3] transX;

/*0x12*/ short[3] scaleY;
/*0x18*/ short[3] rotY;
/*0x1E*/ short[3] transY;

/*0x24*/ short[3] scaleZ;
/*0x2A*/ short[3] rotZ;
/*0x30*/ short[3] transZ;
````

Each part handles the X, Y, or Z component of scaling, rotation, or transformation. The parts themselves are layed out like this:

````csharp
//0x6/6 bytes long
/*0x00*/ short keyframeCount; //Number of keyframes in this subentry
/*0x02*/ short startingIndex; //Starting index of data in relevant bank
/*0x04*/ short unknownShort; //Either 0 or 1
````

####Data banks
The float banks and the short banks consist only of floats and shorts. The first float bank contains scaling values. The short bank stores rotation values, and the second float bank contains coordinates for transforming joints.

###BTK (Texture animation)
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
/*0x18*/ int materialIndexesOffset;
/*0x1C*/ int materialStringTableOffset;
/*0x20*/ int unknownSection1Offset; //One byte for each material in the anim. Texture active/inactive flag?
/*0x24*/ int unknownSection2Offset; //Tex matrix weights?
/*0x28*/ int scaleFloatBankOffset;
/*0x2C*/ int rotationShortBankOffset;
/*0x30*/ int transformFloatBankOffset;
````

###BMT (Alternate Materials)
***

BMT files are simply a standard MAT3 chunk from the BMD/BDL model format with the standard header attached to the beginning.
