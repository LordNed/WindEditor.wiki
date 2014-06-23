The actor list is a region of the executable that matches the names of objects found in DZR and DZS files with the address of a string in the rel list, in addition to other properties. The actor list begins at ```0x36F818/3602456``` dec in ```Start.dol```, and the rel list begins at ```0x3368D8/3369176``` dec.

###List Entry Formats
***
####Actor List
````csharp
//0xC/12 bytes long
/*0x00*/ string actorName;
/*0x08*/ short actorID;
/*0x0A*/ byte unkn1; //Typically 0xFF/255, but changes sometimes. Changing it caused the game to crash
/*0x0B*/ byte unkn2; //Typically 0, but changes sometimes. Caused a crash when it was changed
````

####Rel List
````csharp
//0x08/8 bytes long
/*0x00*/ short actorID;
/*0x02*/ short padding1;
/*0x04*/ int relStringAddress;
````

###Object-Rel Conversion
***
When the engine needs to create an actor, it takes the string from the DZR or DZS file and looks it up in the actor list. From there, it gets the actor ID number. Then the engine looks up the actor ID in the rel list, ending up with the address in RAM of the name of the object's .rel. The engine then loads the specified .rel file, and that .rel handles the rest of the object's loading.