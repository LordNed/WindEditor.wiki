###Title Screen Map Name
***
The string that the engine loads for the title screen's map name is stored at `0x34C5A1` in Start.dol. This doesn't do much good, however, since there is only space there for the default string, `"sea_T"`. Since the offset to the string in RAM is not physically stored in the executable, we must look at the function that creates it.

The function ``dComIfG_changeOpeningScene__FP11scene_classs`` begins at `0x500E8` in Start.dol. At offset `0x2C` into the function (`0x50114` in the entire file), we find these three instructions:

````powerpc
lis 	r3, 0x8035 //Load 0x80350000 to register 3
subi	r3, r3, 2768 //Subtract 0xAD0 from value in register 3 and place result back in register 3
addi	r3, r3, 113 //Add 0x71 to value in register 3
````

At the end of these instructions, the offset in RAM of the title screen name (`0x8034F5A1`) is stored in register 3. By nop-ing the last two instructions (`subi` and `addi`), we can force the engine to read from `0x80350000`, which in the executable is at `0x34D000`. The area seems to consist of blank data, so it is a good place to insert the worldspace name of a custom title screen map.

Pasting the following bytes over the three instructions at `0x50114` will move the function's read address to `0x34D000`:

```csharp
3C 60 80 35
60 00 00 00
60 00 00 00
```