###BCK (Bone animation)
***

####ANK1 Header
````csharp
//0x24/36 bytes long, padded out to 0x40/64 bytes
/*0x00*/ string "ANK1";
/*0x04*/ int ank1Size;
/*0x08*/ short angleMultiplier;
/*0x0A*/ short animLength;
/*0x0C*/ short keyframeEntryCount; //One for each bone in the model; also, just assuming this is keyframe info
/*0x0E*/ short scaleFloatBankEntryCount;
/*0x10*/ short rotationShortBankEntryCount;
/*0x12*/ short transformFloatBankEntryCount;
/*0x14*/ int keyframeEntriesOffset;
/*0x18*/ int scaleFloatBankOffset;
/*0x1C*/ int rotationShortBankOffset;
/*0x20*/ int transformFloatBankOffset;
````

####Keyframe Entry

Key frame entries in BCKs are made up of 9 six-byte subentries. They correlate to the X, Y, and Z components of scaling, rotation, and transformation, respectively. One subentry reads like this:

````csharp
//0x6/6 bytes long
/*0x00*/ short readCount; //How many floats or shorts, depending on the subentry's purpose, to read
/*0x02*/ short startingOffset;
/*0x04*/ short unknownShort;
````

####Data banks
The float banks and the short banks consist only of floats and shorts. The first float bank contains scaling values. The short bank stores rotation values, and the second float bank contains coordinates for transforming joints.

The floats in the transformation bank are counted individually. It is unknown if that means they are referenced in the keyframe entries alone, or as vector3s, starting with the float indexed by the entry.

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
