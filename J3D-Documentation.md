I'll clean this up later... documentation applies to at least J3D2 (BDL4) models, but similar/based on BMD so probably still a good starting point.

This documentation is a combination of personal research/clarifications, [amnoid.de](http://www.amnoid.de/gc/bmd.txt) and [lowline's documentation](http://llref.emutalk.net/docs/?file=xml/j3d_bmd3.xml).

### File Overview
---
The BDL/BMD file format is used in several Nintendo games (Wind Waker, Double Dash, Sunshine, etc.) to store model data. The file itself consists of a header and then various "Chunks", each of which start with a 4 byte string ('Tag') and the size of the chunk itself. The end of a chunk is padded to 32 byte alignment and filled with the following text: "This is padding data to align [...]". This padding is accounted for in the ChunkHeader's `ChunkSize` variable.

The known chunk types are as follows:
* [INF1](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#inf1-chunk) - "Info" - Overall vertex count, defines joint hierarchy
* [VTX1](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#vtx1-chunk) - "Vertex" - Stores vertex arrays for positions, normals, colors, tex coords, etc. Also stores how these data types are stored ("Vertex Formats")
* [EVP1](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#evp1-chunk) - "Envelopes" - Vertex weights for skinning
* [DRW1](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#drw1-chunk) - "Draw" - Stores which matrices are weighted, and which are used directory. (Skeletal Animation data)
* [JNT1](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#jnt1-chunk) - "Joints" - Stores the models joints (position, scale, rotation, etc.)
* [SHP1](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#shp1-chunk) - "Shape" - Stores face information for the model.
* [MAT3](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#mat3-chunk) - "Material" - Stores materials (Render settings)
* [TEX1](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#tex1-chunk) - "Texture" - Stores texture images.
* [MDL3](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#mdl3-chunk) - "Model" - Bypass commands and other to-be-identified data.

## Header
---
####FileHeader
```csharp
//Total Size: 0x20 / 32 Bytes 
0x0 0x4 Magic //'J3D1', 'J3D2', etc.
0x4 0x4 Type //'BMD3' (models), 'BDL4' (models), 'jpa1' (particles), 'bck1' (animations), etc.
0x8 0x4 FileSize //Total size of file in bytes
0xC 0x4 ChunkCount //Number of Chunks that follow
0x10 0x10 Padding //Unused tag + FF
```
The `FileHeader` specifies the total file size of the BMD/J3D file as well as how many chunks follow the header.

##INF1 Chunk
---
####INF1Header
```csharp
//Total Size: 0x18/24 Bytes
0x00 0x4 Type //'INF1'
0x04 0x4 ChunkSize //Total bytes of chunk
0x06 0x2 Unknown1 //0 for BDL, 01 for BMD
0x08 0x2 Padding
0x0C 0x4 Unknown2 //Values between 0-30 seen. Not always unique
0x10 0x4 VertexCount //Number of vertexes in VTX1 section
0x14 0x4 HierarchyDataOffset //Offset from start of INF1 Chunk
```

The INF1 Chunk starts out with a `INF1Header` that defines general information about the model and the offset (`DataOffset`) to the `HierarchyData` array (which immediately proceeds the file header in practice).

Immediately following this is an array of `HierarchyData`'s. The specific number of `HierarchyData` is not specified in the format. To load the correct number of them you will have to load four bytes at a time until you hit a `HierarchyData` who's Type value is equal to Finish (0x0). An accurate approximation cannot be made based on the ChunkSize due to the padding that may or may not exist at the end of a struct.

####HierarchyData
```csharp
//Total Size: 0x4 / 4 Bytes
0x0 0x2 Type //See HierarchyDataTypes below
0x2 0x2 Index //Index into Joint, Material, or Shape table.
```
Possible values for Type have been outlined below.

```csharp
public enum HierarchyDataTypes : ushort
{
    Finish = 0x0, //Terminator
    NewNode = 0x01, //Hierarchy down (insert node), new child
    EndNode = 0x02, //Hierarchy up, close child
    Joint = 0x10, //
    Material = 0x11,
    Shape = 0x12, //ie Batch
}
```
##VTX1 Chunk
---
####VTX1Header
```csharp
//Total Size: 0x40/64 Bytes
0x0 0x4 Type //'VTX1'
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x4 VertexFormatOffset //Offset to VertexFormats from VTX1 chunk start.
0xC-0x34 * VertexDataOffsets //13 offsets to Vertex data. 0 if no data. Relative to VTX1Header start.
```
Positioned at the VertexFormatOffset is an array of `VertexFormatOffset`s. The count of these is not specified in the file (and determination via ChunkSize is not possible). Instead, load `VertexFormat`s until one with an ArrayType of NullAttr (0xFF) is found.

####VertexFormat
```csharp
//Total Size: 0x10/16 Bytes
0x0 0x4 ArrayType //Defines what type of VertexFormat this is (See below)
0x4 0x4 ComponentCount //Meaning depends on DataType (see gx.h: "CompCount")
0x8 0x4 DataType //What type of data is stored (See below)
0xC 0x1 DecimalPoint //Number of mantissa bits for fixed point numbers (position of decimal point)
0xD 0x3 Padding
```

Below are possible values for the `ArrayType` variable.

```csharp
public enum ArrayTypes
{
    PositionMatrixIndex, Tex0MatrixIndex, Tex1MatrixIndex, Tex2MatrixIndex, Tex3MatrixIndex,
    Tex4MatrixIndex, Tex5MatrixIndex, Tex6MatrixIndex, Tex7MatrixIndex,
    Position, Normal, Color0, Color1, Tex0, Tex1, Tex2, Tex3, Tex4, Tex5, Tex6,Tex7,
    PositionMatrixArray, NormalMatrixArray, TextureMatrixArray, LitMatrixArray, NormalBinormalTangent,
    MaxAttr, NullAttr = 0xFF,
}
```
Below are possible values for the `DataType` variable. Depending on the `ArrayType` value it can mean either a datatype from one or the other enums below. Example: Color types use 0x5 from DataTypesAlt (RGBA8) while Position can use Float32 from DataTypes.
```csharp
public enum DataTypes
{
    Unsigned8 = 0x0,
    Signed8 = 0x1, 
    Unsigned16 = 0x2,
    Signed16 = 0x3,
    Float32 = 0x4,
}
public enum DataTypesAlt
{
    RGB565 = 0x0,
    RGB8 = 0x1,
    RGBX8 = 0x2
    RGBA4 = 0x3
    RGBA6 = 0x4
    RGBA8 = 0x5
}
```

For each ArrayFormat, the data is stored at corresponding `VTX1Header.VertexDataOffsets` offset. You don't need to know how many coords/normals/colors/texCoords are stored because these arrays are indexed by tristrips in the `SHP1Header` section.

##EVP1 Chunk
---
####EVP1Header
````csharp
//0x1C/28 bytes long
/*0x00*/ string "EVP1";
/*0x04*/ int chunkSize;
/*0x08*/ short numIndexes;
/*0x0A*/ short padding1;
/*0x0C*/ int indexCountOffset;
/*0x10*/ int indexDataOffset;
/*0x14*/ int weightOffset;
/*0x18*/ int boneMatrixOffset;
````


####Index Count Array
```csharp
//0x01/1 bytes long
/*0x00*/ byte numBones;
```
This gives the number of bones that influence the desired vertex. The index of this count is the index of the vertex's data in the index data array. Therefore, to get the offset into the index data array of the indexes for the desired vertex, you must add up all of the previous counts and multiply the result by 2.

####Index Data Array
```csharp
//Variable size. Lowest is 2.
```
This holds the indexes of the bone matrices that the desired vertex belongs to.

####Weights
````csharp
//0x4/4 bytes long
/*0x00*/ float weight;
````
The entries in this section are the scale values for a bone's influence on the vertex. It appears that each index in the vertex's index array takes a weight based on the index's **own** index. For instance, if a vertex has two bone matrix indexes with indexes into the index data array at 3 and 4, those bone matrices will be scaled by weights 3 and 4.

####Bone Matrices
```csharp
//0x30/48 bytes long
```
These are the bone matrices, and as such, there is always one entry per bone. They define how each vertex is transformed from its original position in relation to the bone. They are 3x4 matrices.

##DRW1 Chunk
---
####DRW1Header
```csharp
//0x14/20 bytes long
/*0x00*/ string "DRW1";
/*0x04*/ int chunkSize;
/*0x08*/ short numElements;
/*0x0A*/ short padding1;
/*0x0C*/ int weightBoolsOffset;
/*0x10*/ int indexArrayOffset;
```

A vertex references a bool in this chunk. Depending on the value of the bool, something happens.

####Weight Bools
```csharp
//0x1/1 byte long
/*0x00*/ bool isWeighted; //one byte
```
If isWeighted == false, the element in the index array that shares its index with the index of this bool is the index of a bone, and the vertex that referenced this bool moves 1:1 with the bone.

If isWeighted == true, the element in the index array that shares its index with the index of this bool is the index of an EVP1 index array element. See the EVP1 chunk documentation for more information.

####Index Array
```csharp
//0x2/2 bytes long
/*0x00*/ short index;
```
For every bool in the weight bools section above that is false, there is an index to a bone in this section. For every bool in the weight bools section above that is true, there is an index to an EVP1 element. It appears that the isWeighted == true bools and indexes are stored twice. The reason for this is unknown.

##JNT1 Chunk
---
####JNT1Header
```csharp
//Total Size 0x18/24 Bytes
0x0 0x4 Type //'JNT1'
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x2 SectionCount //How many joints there are
0xA 0x2 Padding
0xC 0x4 JointEntryOffset //Relative to JNT1Header start
0x10 0x4 StringIdTable //There are SectionCount ushorts at this point.
0x14 0x4 StringTableOffset //Names of Joints
```

The JointEntryOffset points to a `SectionCount` number of `JointEntry` structs. This is followed by an the UnknownOffset data which is always the numbers 0 to (count -1) (in that order). It may be a index-to-stringtable-index map, or it may be something [similar to DZB's strange section](https://github.com/LordNed/WindEditor/wiki/DZB#spatial-list).

####JointEntry
```csharp
//Total Size 0x40/64 Bytes
0x0 0x2 Unknown1 //Always 0, 1 or 2
0x2 0x2 Padding //0x00FF in Mario, not always in Zelda
0x4 0x4 ScaleX
0x8 0x4 ScaleY
0xC 0x4 ScaleZ
0x10 0x2 RotationX //-32768 = -180 deg, 32767 = 180 deg. float degrees = ((float)rotShort * 180.0f) / 32767.0f;
0x12 0x2 RotationY
0x14 0x2 RotationZ
0x16 0x2 Padding
0x18 0x4 TranslationX
0x1C 0x4 TranslationY
0x20 0x4 TranslationZ
0x24 0x4 Unknown2 // Bounding Sphere Radius
0x28 0x4 BBoxMinX // Bounding Box Min
0x2C 0x4 BBoxMinY
0x30 0x4 BBoxMinZ
0x34 0x4 BBoxMaxX // Bounding Box Max
0x38 0x4 BBoxMaxY
0x3C 0x4 BBoxMaxZ
```

####StringIdTable
```csharp
//Total Size 0x2/2 Bytes
0x0 0x2 StringIndex //Index into a string
```

This one is rather curious too. There's as many entries in the table as there are number of strings in the string table (which also matches the `SectionCount` of how many joints there are). They seem to increment from 0 to SectionCount-1 in order, without fail.

####String Table Header
```csharp
//Total Size 0x4/4 Bytes
0x0 0x2 NumEntries //Number of strings in table
0x2 0x2 Padding
```

Immediately following the `StringTableHeader` is `NumEntries` count of `StringTableData`'s.

####StringTableData
```csharp
//Total Size 0x4/4 Bytes
0x0 0x2 Hash // Hash of the string at StringOffset, see code below
0x2 0x2 StringOffset //Offset from StringTableHeader to string.
```
Finally, following the StringTableData is `NumEntries` number of null-terminated strings.

###String hash generation
Nintendo generates the hash referenced above in the following manner: First start with a hash value of zero, then multiply the original value by 3, and add the current character, increment into the string.
Repeat until all of the characters in the string are consumed.
```csharp
ushort calculateHash(string target)
{
	ushort hash = 0;
	foreach (char c in target)
	{
		hash *= 3;
		hash += (ushort)c;
	}

	return hash;
}
```
##SHP1 Chunk
---
####SHP1Header
```csharp
//Total Size 0x2C/44 Bytes
0x0 0x4 Type //'SHP1'
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x2 SectionCount //How many batches there are
0xA 0x2 Padding
0xC 0x4 BatchDataOffset //Offset to Batch's  (Relative to SHP1Header start)
0x10 0x4 IndexTableOffset //Offset into IndexTable... seen in other things here too.
0x14 0x4 //Seems to usually be zero
0x18 0x4 BatchAttribsOffset //Offset to BatchAttribs
0x1C 0x4 MatrixTableOffset //Offset to MatrixTable
0x20 0x4 PrimitiveDataOffset //Offset to the actual primitive data
0x24 0x4 MatrixDataOffset //Offset to MatrixData
0x28 0x4 PacketLocationOffset
```

The SHP1 Chunk stores shapes in batches, and these batches store one or more packets. Each packet then stores a collection of primitives. Because primitives can have different attributes for rendering (ie: pos coordinate, normals, texcoords, etc.) they are broken into multiple batches by vertex attributes. Each batch can then have several "Packets" which are used for animation.

The MatrixTableOffset stores **ToDo: SectionCount amount?** an array of ushorts which map from the MatrixData indexes to the DRW1Data array indexes. If a batch contains multiple packets, the 2nd/3rd/etc. may contain 0xFFFF values which means that the corresponding index from the previous packet should be used.

####Batch
```csharp
//Total Size 0x28/40 Bytes
0x0 0x2 Unknown //Seems to always be 0x00FF
0x2 0x2 PacketCount //How many packets to this Batch
0x4 0x2 AttribsOffset //Relative to SHP1Header.BatchAttribsOffset
0x6 0x2 MatrixDataOffset //Index to 'PacketCount' consecutive indexes
0x8 0x2 PacketDataOffset //Index to first packet ('PacketCount' consecutive Indexes)
0xA 0x2 Padding
0xC 0x4 BoundingSphereRadius //Float, purpose unknown
0x10 0x4 BBoxMinX //Bounding Box Min
0x14 0x4 BBoxMinY
0x18 0x4 BBoxMinZ
0x1C 0x4 BBoxMaxX //Bounding Box Max (?)
0x20 0x4 BBoxMaxY
0x24 0x4 BBoxMaxZ
```

There are `SHP1Header.SectionCount` Batch entries stored at `SHP1Header.BatchDataOffset`.

####IndexTable
```csharp
//Total Size 0x2 / 2 Bytes
0x0 ushort Index;
```

There are `SHP1Header.SectionCount` entries stored at `SHPHeader.IndexTableOffset`. They are a ushort long and count from 0 to `SHP1Header.SectionCount-1`.

####BatchAttrib
```csharp
//Total Size 0x8/8 Bytes
0x0 0x4 AttribType //See [ArrayTypes](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#vertexformat)
0x4 0x4 DataType //See [DataTypes](https://github.com/LordNed/WindEditor/wiki/J3D-Documentation#vertexformat)
```

####PacketLocation
```csharp
//Total Size 0x4/4 Bytes
0x0 0x4 Size //Size in bytes of the packet 
0x4 0x4 Offset //Offset relative to `SHP1Header.PacketDataOffset`
```

The Size refers to the total size of all Primitives in the packet + their data. Offset refers to the offset relative to SHP1Header.PacketDataOffset (ie: The start of the packet data). Packets seem to end with an empty Primitive + Primitive Data, or are padded to the nearest 32 byte alignment(?).

####Primitive
```csharp
//Total Size 0x3 / 3 Bytes
0x0 0x1 PrimitiveType //See below
0x0 0x2 VertexCount //There are VertexCount amount of vertexes in this primitive.
```

Below are the possible values for PrimitiveType. In most cases, primitives are stored as TriangleStrips which eliminates the need for a traditional "Face" that specifies vertex indexes. On rare occasion the primitives are stored as trifans, but traditional triangles and quads have not been seen in BMD/BDL formats. (These primitive types come from ogc/gx.h so they're what the GX is capable of which doesn't necessarily imply usage.)

```csharp
public enum PrimitiveTypes
{
    Points = 0xB8,
    Lines = 0xA8,
    LineStrip = 0xB0,
    Triangles = 0x80,
    TriangleStrip = 0x98,
    TriangleFan = 0xA0,
    Quads = 0x80,
}
```

####MatrixData
//Total Size 0x8/8 Bytes
```csharp
0x0 0x2 Unknown
0x2 0x2 Count //`Count` many consecutive indexes into MatrixTable
0x4 0x4 Indexoffset //Relative to ??
```

##MAT3 Chunk
---

####Header
````csharp
//0x84/132 bytes long
/*0x00*/ string "MAT3";
/*0x04*/ int sectionSize;
/*0x08*/ short numMaterials;
/*0x0A*/ short padding1;
/*0x0C*/ int materialsOffset; //MaterialInitData
/*0x10*/ int materialIndexOffset;
/*0x14*/ int stringTableOffset; //No name
/*0x18*/ int indirectTexturingOffset; //IndIntData
/*0x1C*/ int gxCullModeOffset;
/*0x20*/ int gxColorOffset;
/*0x24*/ int colorChanNum; //Presumed (UC)
/*0x28*/ int colorChanInfoOffset;
/*0x2C*/ int gxColor2Offset;
/*0x30*/ int lightInfoOffset;
/*0x34*/ int texGenNumber; //Presumed (UC)
/*0x38*/ int texCoordInfoOffset;
/*0x3C*/ int texCoordInfo2Offset; //Not always set?
/*0x40*/ int texMatrixInfoOffset;
/*0x44*/ int texMatrix2InfoOffset; //Not always set?
/*0x48*/ int texTableOffset;
/*0x4C*/ int tevOrderInfoOffset;
/*0x50*/ int gxColorS10Offset;
/*0x54*/ int gxColor3Offset; 
/*0x58*/ int tevStageNumInfoOffset; //Presumed (UC)
/*0x5C*/ int tevStageInfoOffset;
/*0x60*/ int tevSwapModeInfoOffset; 
/*0x64*/ int tevSwapModeTableInfoOffset;
/*0x68*/ int fogInfoOffset;
/*0x6C*/ int alphaCompInfoOffset;
/*0x70*/ int blendInfoOffset;
/*0x74*/ int zModeInfoOffset;
/*0x78*/ int zCompareInfoOffset; //Presumed (UC)
/*0x7C*/ int ditherInfoOffset; //Presumed (UC)
/*0x80*/ int nbtScaleInfoOffset;
````

####Material Entry
````csharp
// 0x14C/332 bytes long
// These offsets are wrong. They will be fixed at a later date.
/*0x000*/ byte Flag; //Read by patched material, always 1?
/*0x001*/ byte CullModeIndex;
/*0x002*/ byte NumColorChannelControlsIndex;
/*0x003*/ byte NumTexGensIndex;
/*0x004*/ byte NumTevStagesIndex;
/*0x005*/ byte ZCompLocIndex;
/*0x006*/ byte ZModeIndex;
/*0x007*/ byte DitherIndex;
/*0x008*/ short[2] MaterialColorIndexes;
/*0x00C*/ short[4] ColorChannelControlIndexes;
/*0x014*/ short[2] AmbientColorIndexes;
/*0x024*/ short[8] LightColorIndexes;
/*0x034*/ short[8] TexGenInfoIndexes;
/*0x044*/ short[8] PostTexGenInfoIndexes;
/*0x058*/ short[10] TexMatrixIndexes;
/*0x09C*/ short[20] PostTexMatrixIndexes;
/*0x0AC*/ short[8] TextureIndexes;
/*0x0BC*/ short[4] TevKonstColorIndexes;
/*0x0DC*/ byte[16] TevKonstColorSels;
/*0x0E4*/ byte[16] TevKonstAlphaSels;
/*0x104*/ short[16] TevOrderInfoIndexes;
/*0x124*/ short[4] TevColorIndexes;
/*0x000*/ short[16] TevStageInfoIndexes;
/*0x000*/ short[16] TevSwapModesInfoIndexes;
/*0x000*/ short[4] TevSwapModeTablesIndexes;
/*0x000*/ short[12] UnknownIndexes;
/*0x000*/ short FogInfoIndex;
/*0x000*/ short AlphaCompareIndex;
/*0x000*/ short BlendModeIndex;
/*0x000*/ short Unknown1;
````

**Resource Dump:**
https://dl.dropboxusercontent.com/u/813382/WindEditor/bmd2bdl.py
https://dl.dropboxusercontent.com/u/813382/WindEditor/gx.py
https://dl.dropboxusercontent.com/u/813382/WindEditor/mat3.py
https://dl.dropboxusercontent.com/u/813382/WindEditor/mdl3.py
http://www.amnoid.de/gc/bmd.txt
http://kuribo64.net/?page=thread&id=532
http://kuribo64.net/?page=post&id=19231
http://kuribo64.net/?page=post&id=19907 
https://github.com/lesterwm/WindWaker/blob/master/BMDRead/mat3.cpp 

/* Game Cube Rendering Info */
http://hitmen.c02.at/files/yagcd/yagcd/chap5.html#sec5.11
https://github.com/dolphin-emu/dolphin/blob/master/Source/Core/VideoCommon/BPMemory.h
https://github.com/dolphin-emu/dolphin/blob/master/Source/Core/VideoCommon/BPStructs.cpp

##MDL3 Chunk
---
MDL3 is found only in BDL files. Among the data stored here are Bypass commands that directly edit the TEV registers.
####MDL3 Header
````csharp
//0x24/36 bytes long
/*0x00*/ string "MDL3";
/*0x04*/ int chunkSize;
/*0x08*/ short numEntries;
/*0x0A*/ short padding1;
/*0x0C*/ int packetOffset; //Packet Location Data
/*0x10*/ int subPacketOffset; //Sub-packet Location Offset
/*0x14*/ int matrixIndexOffset; //Matrix Index Offset
/*0x18*/ int unknown0Offset; //Unknown0 Offset
/*0x1C*/ int indicesOffset; 
/*0x20*/ int stringTableOffset; //See JNT1
````

####Packet Location
````csharp
//One set is 0x08/8 bytes long
/*0x00*/ int entryOffset;
/*0x04*/ int entrySize;
````
In the header of the entries subsection, there is an offset to an entry followed by its size for each entry. NOTE: Each offset starts from the beginning of the offset itself, NOT the start of the header.

####Entries
Entries are made up of two components: BP commands and XF commands.

#####BP Commands
````csharp
//0x05/5 bytes long
/*0x00*/ byte 0x61; // From Dolphin: GX_LOAD_BP_REG
/*0x01*/ byte tevRegisterID;
/*0x02*/ byte value1;
/*0x03*/ byte value2;
/*0x04*/ byte value3;
````

Each command begins with the identifier 0x61. This is followed by the TEV register ID. The data stored in value1, value2, and value3 is put into the specified TEV register. Depending on the nature of the register, the values will cause different things to happen.

#####XF Commands
````csharp
//Headers are 0x05/5 bytes long, data length is variable
/*0x00*/ byte 0x10; // From Dolphin: GX_LOAD_XF_REG
/*0x01*/ short dataLengthMultiplier - 1;
/*0x03*/ short xfRegisterID; //Not always valid?
/*0x05*/ byte[] data; //dataLength = 4 * dataLengthMultiplier
````
XF commands are denoted by a starting byte of 0x10. This is followed by multiplier for data size - 1, the XF register ID, and the data to store there. Multiplying 4 by dataLengthMultiplier will give the size of the actual data.

####Sub-Packet Location
````csharp
//0x10/16 bytes long
/*0x00*/ short channelColorOffset;
/*0x02*/ short channelControlOffset;
/*0x04*/ short textureGenOffset;
/*0x06*/ short textureOffset;
/*0x08*/ short tevOffset;
/*0x0A*/ short pixelOffset;
/*0x0C*/ int padding1;
````

There is one of these for each entry. They appear to affect color and alpha, but how is not understood as of yet.

####matrixIndexOffset
````csharp
//0x08/8 bytes long
/*0x00*/ float f1;
/*0x04*/ short unknwn1;
/*0x06*/ short unknwn2;
````

There is one of these for each entry. The first four bytes appear to be a float, but it is so small that it may not be. The shorts may also be other data types.

####Unknown0
````csharp
//0x01/1 byte long
/*0x00*/ byte unknwn1;
````

There is a byte per entry here. The byte is typically 01 or 04.

##TEX1 Chunk
---
####TEX1Header
```csharp
//Total Size 0x14/20 Bytes
0x0 0x4 Type //'TEX1'
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x2 TextureCount; //Number of textures
0xA 0x2 Padding? (Usually 0xFFFF)
0xC 0x4 TextureHeaderOffset //TextureCount bti image headers are stored here. Relative to TEX1Header start.
0x10 0x4 StringTableOffset //Stores one filename for each texture. Relative to TEX1Header start.
```
**ToDo: Put the BTI Image format into its own Wiki article.**
Best documentation of this can be found in the source code for "BinaryTextureImage.cs" right now. 
####BTITextureHeader
```csharp
//Total Size 
0x0 0x1 Format //Data Format, seems to match tpl's format (see yagcd)?
0x1 0x1 Unknown1
0x2 0x2 Width //Width of texture
0x4 0x2 Height //Height of texture
0x6 0x1 WrapS //0 = clamp to edge, 1 = repeat, 2 = mirror
0x7 0x1 WrapT //Above
0x8 0x1 Unknown2
0x9 0x1 PaletteFormat //Matches TPL palette format (see yagcd)?
0xA 0x2 PaletteEntryCount //Number of Palettes
0xC 0x2 PaletteOffset //Offsets relative to start of BTITextureHeader
0xE 0x4 Unknown3
0x12 0x2 Unknown4 //Probably two U8s, first is 5 or 1, second 1 most of the time
0x14 0x2 Unknown5 //0 most of the time, sometimes 0x10, 0x18, 0x20, 0x28
0x16 0x1 MipmapCount //How many mipmaps
0x17 0x1 Unknown6
0x18 0x2 Unknown7
0x1A 0x4 DataOffset //Relative to BTITextureHeader. Image Data
//Some of the unknown data may be related to render state (lod bias, min/mag filter, etc.?)
```
Some .bti files are Yaz0-compressed, they will need to be uncompressed before usage. A BTI file stores a single image and zero or more mipmaps. The file starts with a BTITextureHeader (used in the TEX1 section of BMD/BDL/JPA)

**ToDo:** These BTI images look like the same thing as every other nintendo game (yay!). There's a btidump.exe written by thakis which can dump bti, but looks like creation of BTI may be possible through [CTools](https://code.google.com/p/ctoolswii/source/browse/#svn%2Ftrunk%2FImageTool). BTIs are parsed in ImageTool/Bti/BtiImage.cs, and they're spawned from a copy of ImageTool/Resources/FormatNewBti.bti

This should probably get scraped for Wiki knowledge + tool inclusion in WE.

**ToDo:** Palette data can come from here: http://wiki.tockdom.com/wiki/BTI_%28File_Format%29
**ToDo:** Image format data (layout of ImageData) can come from here: http://wiki.tockdom.com/wiki/Image_Formats