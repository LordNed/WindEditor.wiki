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
/*0x0E*/ short floatBank1EntryCount;
/*0x10*/ short unknownSectionEntryCount;
/*0x12*/ short floatBank2EntryCount;
/*0x14*/ int keyframeEntriesOffset;
/*0x18*/ int floatBank1Offset;
/*0x1C*/ int unknownSectionOffset;
/*0x20*/ int floatBank2Offset;
````