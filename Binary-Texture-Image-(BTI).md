(This article is under construction.)

Binary Texture Image, or BTI, is an image format used in many Nintendo games. It can be found alone (as a single .bti file) or in groups (as in the TEX1 chunk of BMD/BDL models).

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