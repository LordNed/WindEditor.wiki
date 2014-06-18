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
* SHP1 - "Shape" - Stores face information for the model.
* MAT3 - "Material" - Stores materials (Render settings)
* TEX1 - "Texture" - Stores texture images.
* MDL3 - "???" - Uninvestigated. May be related to MAT3.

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
0x0 0x4 Type //'INF1'
0x4 0x4 ChunkSize //Total bytes of chunk
0x6 0x2 Unknown1 //0 for BDL, 01 for BMD
0x8 0x2 Padding
0xC 0x4 Unknown2 //Values between 0-30 seen. Not always unique
0x10 0x4 VertexCount //Number of vertexes in VTX1 section
0x14 0x4 DataOffset //Offset from start of INF1 Chunk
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

###EVP1 Chunk
---
####EVP1Header
```csharp
//Total Size: 0x1C/28 bytes
0x0 0x4 Type //'EVP1'
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x2 SectionCount //?
0xA 0x2 Padding
0xC 0x4 CountsArrayOffset
0x10 0x4 IndicesOffset
0x14 0x4 WeightsOffset
0x18 0x4 MatrixDataOffset
```
The `EVP1Header` has four sets of offsets, each one storing `ChunkSize` entries. CountsArrayOffset points to a `CountArray` array, IndicesOffset points to an `IndicesArray` array, WeightsOffset points to an `WeightsArray` array and MatrixDataOffset points to an `MatrixArray` array.

####CountArray
```csharp
//Total Size 0x1 / 1 Byte
0x0 0x1 Data
```
Purpose: Defines how many IndicesArray entries there should be for the section you're currently working on.

####IndicesArray
```csharp
//Total Size 0x6/6 Bytes
0x0 0x2 Index //ushort
0x2 0x4 Weight //float
```

The IndiciesArray stores `CountArray.Data` amount of indexes and weights for each `SectionCount`. **ToDo:** This is not clear from any of the documentation whether all Indicies are stored first, and then all Weights or if it's pairs of them together? The file header seems to indicate that they're separate. 

####MatrixArray
```csharp
//Total Size 0x30/48 Bytes
0x0 0xC Vector1
0xC 0xC Vector2
0x18 0xC Vector3
0x24 0xC Vector4
```
Scale, Rotation, Translation? Unknown

###DRW1 Chunk
---
####DRW1Header
```csharp
//Total Size: 0x14/20 bytes
0x0 0x4 Type //'DRW1'
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x2 SectionCount //How many IsWeighted and Data entries there are
0xA 0x2 Padding
0xC 0x4 IsWeightedOffset //Offset relative to start of DRW1 chunk
0x10 0x4 DataOffset //Offset relative to start of DRW1 chunk
```
The DRW1 section is a little complicated. If a packet (see SHP1) uses more than one matrix, each vertex stores a position matrix index. This index is divided by 3 (no one knows why) and use it as an index into the packet's matrix table. This gives you an index into the DRW1 matrix table, which stores if the matrix is weighted or not, and if it is *not* weighted, the index into the global matrix table (which has to be created as specified in the scene graph). (This information is lifted from amonoid.de) If it **is** weighted, it's more complicated and you need the EVP1 section as well.


Immediately following the DRW1 Chunk Header is a `SectionCount` long array of `IsWeighted`. 

####IsWeighted
```csharp
//Total Size: 0x1/1 byte
0x0 0x1 IsWeighted //boolean
```
Following this is an array of data (unconfirmed: "indexed by the SHP1 section") that's uh... complicated. 

####DRW1Data
```csharp
//Total Size: 0x2/2 bytes
0x0 0x2 Data //ushort
```
For normal (ie: IsWeighted[i] == false) matrices, this is an index into the Global matrix table (which stores a matrix for every joint). However, for skinned matrices (ie: IsWeighted[i] == true) it may have an offset into the EVP1 array. **ToDo: This needs to be confirmed.**

###JNT1 Chunk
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
0x10 0x2 RotationX //-32768 = -180 deg, 32767 = 180 deg.
0x12 0x2 RotationY
0x14 0x2 RotationZ
0x16 0x2 Padding
0x18 0x4 TranslationX
0x1C 0x4 TranslationY
0x20 0x4 TranslationZ
0x24 0x4 Unknown2 //Float, purpose
0x28 0x4 BBoxMinX //Bounding Box Min
0x2C 0x4 BBoxMinY
0x30 0x4 BBoxMinZ
0x34 0x4 BBoxMaxX //Bounding Box Max (?)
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
0x0 0x2 Unknown //Fiddling with values doesn't seem to change anything.
0x1 0x1 StringOffset //Offset from StringTableHeader to string.
```

Finally, following the StringTableData is `NumEntries` number of null-terminated strings.