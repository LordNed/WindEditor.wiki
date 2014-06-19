###Cut from main article for inaccuracy but may actually be something like MAT3 so we're keeping it around for a while.
####MDL3Header
```csharp
//Total Size 0x40/64 Bytes
0x0 0x4 Type //'MDL3'
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x2 MaterialCount; //??
0xA 0x2 Padding
0xC 0x4 PacketHeaderOffset //All relative to MDL3Header start
0x10 0x4 SS1HeaderOffset
0x14 0x4 MatrixIndexHeaderOffset
0x18 0x4 UnknownOffset4
0x1C 0x4 IndexHeaderOffset
0x20 0x4 MaterialNameHeaderOffset
0x28 0x1C Padding //Padding text to align to 32 byte boundary
```
####MDL3PacketHeader
```csharp
//Total Size 0x8 / 8 Bytes
0x0 0x4 PacketOffset 
0x4 0x4 PacketSize
```

####SS1Header
```csharp
//Total Size 0x10/16 Bytes
0x0 0x2 ChannelColorOffset
0x2 0x2 ChannelControlOffset
0x4 0x2 TextureGenOffset
0x6 0x2 TextureOffset
0x8 0x2 TEVOffset
0xA 0x2 Pixeloffset
0xC 0x4 Padding
```
One for every material(?)

####MatrixIndexHeader
```csharp
//Total Size 0x8 / 8 Bytes
0x0 0x4 Unknown (Float?)
0x4 0x4 Unknown (Float?)
```

One for every material(?)

####UnknownHeader
```csharp
//Total Size Variable
0x0 * Data; //Appears to be the value 0x01 for `MDL3Header.MaterialCount` times.
* * Padding //Aligns to the next 0x4/4 Bytes
```

####IndexHeader
```csharp
//Total Size : Variable
0x0 0x2 Index
for(i = 0; i < `MDL3Header.MaterialCount`; i++)
* * Aligns to the next 0x4/4 Bytes
```

####MaterialNameHeader
```csharp
//Total Size bleh
0x0 0x2 MaterialCount //Number of strings in String Table
0x2 0x2 Padding
```

```csharp
//Total Size 0x4 / 4 Bytes
0x0 0x2 Unknown //Mucking with them in the JNT1 string table didn't break anything, dunno about here.
0x2 0x2 StringOffset //Offset from start of String table to string
```

Following this is an array of null-terminated ASCII strings plus padding to bring it up to a 32 byte alignment boundary.

//ToDo: Finish (see MAT3 chunk)