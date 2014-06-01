The DZS and DZR files contain the definitions for various data types within a Worldspace. DZR files are room-specific, while DZS files are global.

They both begin with an integer, which represents the number of chunks within the file. Starting at offset 0x04 are the chunk headers.

Chunk headers

````csharp
//0x0C/12 bytes long
/*0x00*/ string chunkType;
/*0x04*/ int numEntries;
/*0x08*/ int chunkOffset;
````

Thereafter are the chunks themselves. The data within them depends on the chunk type, so the information below is organized in that way, as well.