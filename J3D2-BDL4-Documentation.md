I'll clean this up later... documentation applies to at least J3D2 (BDL4) models, but similar/based on BMD so probably still a good starting point.

This documentation is a combination of personal research/clarifications, [amnoid.de](http://www.amnoid.de/gc/bmd.txt) and [lowline's documentation](http://llref.emutalk.net/docs/?file=xml/j3d_bmd3.xml).

### File Overview
---
The BDL/BMD file format is used in several Nintendo games (Wind Waker, Double Dash, Sunshine, etc.) to store model data. The file itself consists of a header and then various "Chunks", each of which start with a 4 byte string ('Tag') and the size of the chunk itself. The end of a chunk is padded to 32 byte alignment and filled with the following text: "This is padding data to align [...]". This padding is accounted for in the ChunkHeader's `ChunkSize` variable.

The known chunk types are as follows:
* INF1 - "Info" - Overall vertex count, defines joint hierarchy
* VTX1 - "Vertex" - Stores vertex arrays for positions, normals, colors, tex coords, etc. Also stores how these data types are stored ("Vertex Formats")
* EVP1 - "Envelopes" - Vertex weights for skinning
* DRW1 - "Draw" - Stores which matrices are weighted, and which are used directory. (Skeletal Animation data)
* JNT1 - "Joints" - Stores the models joints (position, scale, rotation, etc.)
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

So there's an unfortunate issue with how Nintendo designed this structure. There doesn't seem to be anything that defines how many of these HierarchyData's that follow (unless it's some combination of Unknown2?), so the only way to find the last one is to read them until you find a HierarchyDataTypes.Finish (0x00). An accurate approximation cannot be made based on the ChunkSize due to the padding that may or may not exist at the end of a struct. One could potentially 'trim' the ChunkSize by seeing if it's aligned to a 32 byte boundary, and if not, search for "This  is padding..." to find out how much to trim it by. Then the following calculation would accurately get the number of data types:
int numHierarchyData = (TrimmedChunkSize - 24)/4; //24 bytes for header.

##VTX1 Chunk
---
```csharp
//Total Size: 64 Bytes
//Offset, Size, Variable Name, Comment
0x0 0x4 Type //VTX1
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x4 VertexFormatOffset //Offset to VertexFormats from VTX1 chunk start.
0xC-0x34 * VertexDataOffsets //13 offsets to Vertex data. 0 if no data.
```

The VertexFormat structure is as follows:
```csharp
//Offset, Size, Variable Name, Comment
0x0 0x4 ArrayType //Defines what type of VertexFormat this is
0x4 0x4 ArrayCount //How many?
0x8 0x4 DataType //What type of data is stored
0xC 0x1 DecimalPoint //Uhhhh?
0xD 0x3 Padding
```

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

```csharp
public enum DataTypes
{
    Unsigned8 = 0x0,
    Signed8 = 0x1, 
    Unsigned16 = 0x2,
    Signed16 = 0x3,
    Float32 = 0x4,
    RGBA8 = 0x5,
}
```
###EVP1 Chunk
---
```csharp
//Total Size: 0x1C/28 bytes
//Offset, Size, Variable Name, Comment
0x0 0x4 Type //EVP1
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x2 SectionCount //?
0xA 0x2 Padding
0xC 0x4 CountsArrayOffset
0x10 0x4 IndicesOffset
0x14 0x4 WeightsOffset
0x18 0x4 MatrixDataOffset
```

###DRW1 Chunk
---
```csharp
//Total Size: 0x14/20 bytes
//Offset, Size, Variable Name, Comment
0x0 0x4 Type //DRW1
0x4 0x4 ChunkSize //Total bytes of chunk
0x8 0x2 SectionCount //How many IsWeighted and Data entries there are
0xA 0x2 Padding
0xC 0x4 IsWeightedOffset //Offset relative to start of DRW1 chunk
0x10 0x4 DataOffset //Offset relative to start of DRW1 chunk
```

Immediately following the DRW1 Chunk Header is an array of bytes of length SectionCount.
```csharp
//Total Size: 0x1/1 byte
0x0 0x1 IsWeighted //True, False
```

Following this is an array of data (unconfirmed: "indexed by the SHP1 section") that's uh... complicated. ToDo: Get this from www.amnoid.de/gc/bmd.txt
```csharp
//Total Size: 0x2/2 bytes
0x0 0x2 Data
```

