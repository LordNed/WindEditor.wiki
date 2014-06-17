I'll clean this up later... documentation applies to at least J3D2 (BDL4) models, but similar/based on BMD so probably still a good starting point.

File Overview:
The BDL format has a 32 byte header, only 16 of which are used (Layout specified below). The header is followed by chunks, each identified by a 4 byte type string (types specified below). These chunks are varying in length, but the first 8 bytes of each always have the same usage.

Example:
[Header][[Chunk Header][Data]][[Chunk Header][Data]][EOF]

Each chunk appears to be padded to 32-byte alignment with the following text: "This is padding data to align[...]" This padding is accounted for in the Chunk Header's `ChunkSize` variable.

### Header
---
```csharp
//Offset, Size, Variable Name, Comment
0x0 0x4 Magic //J3D2
0x4 0x4 Type //BDL4
0x8 0x4 FileSize //Total size of file in bytes
0xC 0x4 ChunkCount
0x10 0x10 Unchanging (SVR3 + FF's)
```
###INF1 Chunk
---
```csharp
//Offset, Size, Variable Name, Comment
0x0 0x4 Type //INF1
0x4 0x4 ChunkSize //Total bytes of chunk
0x6 0x2 Unknown1 //Often 0
0x8 0x2 Padding
0xC 0x4 Unknown2 //Values between 0-19 seen. Not always unique
0x10 0x4 VertexCount //Number of vertexes in model
0x14 0x4 DataOffset //Offset from start of INF1 Chunk
```

Immediately following this is an array of `HierarchyData`'s. 

```csharp
//Offset, Size, Variable Name, Comment
0x0 0x2 Type //See HierarchyDataTypes below
0x2 0x2 Index //Index into?
```
```csharp
public enum HierarchyDataTypes : ushort
{
    Finish = 0x0, NewNode = 0x01, EndNode = 0x02, Joint = 0x10, Material = 0x11, Shape = 0x12,
}
```

So there's an unfortunate issue with how Nintendo designed this structure. There doesn't seem to be anything that defines how many of these HierarchyData's that follow (unless it's some combination of Unknown2?), so the only way to find the last one is to read them until you find a HierarchyDataTypes.Finish (0x00). An accurate approximation cannot be made based on the ChunkSize due to the padding that may or may not exist at the end of a struct. One could potentially 'trim' the ChunkSize by seeing if it's aligned to a 32 byte boundary, and if not, search for "This  is padding..." to find out how much to trim it by. Then the following calculation would accurately get the number of data types:
int numHierarchyData = (TrimmedChunkSize - 24)/4; //24 bytes for header.

###VTX1 Chunk
---
//Offset, Size, Variable Name, Comment