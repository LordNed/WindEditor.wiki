###BCK (Bone animation)
***

####ANK1 Header
````csharp
//0x24/36 bytes long, padded out to 0x40/64 bytes
/*0x00*/ string "ANK1";
/*0x04*/ int ank1Size;
/*0x08*/ short unknown1;
/*0x0A*/ short unknown2;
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
````csharp
//0x36/54 bytes long
//This needs investigated
````

####Data banks
The float banks and the short banks consist only of floats and shorts. The first float bank contains scaling values. The short bank stores rotation values, and the second float bank contains coordinates for transforming joints.

The floats in the transformation bank are counted individually. It is unknown if that means they are referenced in the keyframe entries alone, or as vector3s, starting with the float indexed by the entry.
