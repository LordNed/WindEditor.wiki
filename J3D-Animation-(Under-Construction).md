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
/*0x10*/ short shortBankEntryCount;
/*0x12*/ short floatBank2EntryCount;
/*0x14*/ int keyframeEntriesOffset;
/*0x18*/ int scaleFloatBankOffset;
/*0x1C*/ int shortBankOffset; //Rotation?
/*0x20*/ int floatBank2Offset; //Transformation?
````

####Keyframe Entry
````csharp
//0x36/54 bytes long
//This needs investigated
````

The float banks and the short banks consist only of floats and shorts. The first float bank contains scaling values. The short bank is very likely for joint rotation, though that has not been noted in the struct above since that has yet to be tested. The second float bank is likely for joint transformation, but again, that isn't noted above since it hasn't been tested.

