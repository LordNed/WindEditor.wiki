Anything that interrupts normal gameplay is called an event. The Wind Waker is driven by them; being frozen by a Redead, opening a door, and even talking to NPCs are all examples of events. They are stored in a file called event_list.dat, located in a worldspace's Stage/dat folder.

The header of the file contains the offsets and counts of all the structs and banks within the file. It's padded to 0x40/64 bytes.

### Header
````c#
//0x40/64 bytes long
/*0x00*/ int eventStructsOffset;
/*0x04*/ int eventStructCount;
/*0x08*/ int actorStructsOffset;
/*0x0C*/ int actorStructCount;
/*0x10*/ int actionStructsOffset;
/*0x14*/ int actionStructCount;
/*0x18*/ int propertyStructsOffset;
/*0x1C*/ int propertyStructCount;
/*0x20*/ int floatBankOffset;
/*0x24*/ int floatBankCount;
/*0x28*/ int integerBankOffset;
/*0x2C*/ int integerBankCount;
/*0x30*/ int stringBankOffset;
/*0x34*/ int stringBankCount;
````

The meat of the data is stored in structs, which are detailed below. All of the event structs are stored together, followed by all of the actor structs, then all of the action structs, and then all of the property structs.

After the structs are the floating point, integer, and string banks. Floats and ints are stored in their banks with nothing between the individual values, and are are referenced in properties by their indices. Strings, however, are padded with 0 to the nearest 8, and are referenced by their offset in the bank.

Many thanks to J.H. Work, who documented the basics of the file format.

### Events

````c#
string eventName;
int eventIndex;
int unknown1; //0 or 1
int eventPriority; //Presumably, an event with a higher priority will override an event with a lower priority if one starts to play at the same time as the other.
int[] actorIndexes = new int[20]; //Actor indices are stored in an array of 0x14/20 integers. Unused slots in the array are filled with -1.
int actorCount;
int[] flags = new int[5]; //There are slots for 5 integers in this array, but typically only the first 3 are used. The last flag that is not -1  is set by the last action performed and signals the end of the event. The functions of the other flags are unknown.
public byte eventSound; //A bool value. If it's 1, the "puzzle solved!" jingle will play.

//These fields are always 0. It is assumed that they are used by the engine while the event is running to store various pieces of data. 
byte unknownByte1;
byte unknownByte2;
byte unknownByte3;
int unknown6;
int unknown7;
int unknown8;
int eventState; //Always 0-initialized. Determines if the event is playing or has ended
int unknown9;
int unknown10;
````

### Actors

````c#
//0x50/80 bytes long
/*0x00*/ public string name; //0x20/32 byte-space
/*0x20*/ public int staffIdentifer; //Don't know what this is, J.H. wasn't sure either
/*0x24*/ public int actorIndex; //Index of this actor
/*0x28*/ public int flagID; //The actor sets this flag, but whether it's when it initializes or finishes all of its actions is unknown
/*0x2C*/ public int staffType; //0 is a special case, 02 is another special case...
/*0x30*/ public int initialActionIndex; //First action the actor performs

//These fields are always 0. It is assumed that they are used by the engine while the event is running to store various pieces of data. 
/*0x34*/ public int unknown2;
/*0x38*/ public int currentActionIndex; //Probably used while the event is running
/*0x3C*/ public int actIndex; //Apparently stores the string length of the current action?
/*0x40*/ public int unknown3;
/*0x44*/ public byte unknownb1;
/*0x45*/ public byte unknownb2;
/*0x46*/ public byte isAdvance; //Engine might set this when the actor is moving onto its next action
/*0x47*/ public byte unknownb3;
/*0x48*/ public int unknown4;
/*0x4C*/ public int unknown5;
````

### Actions
````c#
//0x50/80 bytes long
/*0x00*/ public string name; //0x20/32 byte-space.
/*0x20*/ public int duplicateID; //For when two or more actions in the same actor share the same name.
/*0x24*/ public int actionIndex; //Index of this action
/*0x28*/ public int[] flagHaltArray = new int[3]; //The action will not be performed until all of the flags in this array are set. Empty slots are filled with -1.
/*0x34*/ public int flagID; //The action sets this flag when it finishes executing.
/*0x38*/ public int propertyIndex; //Index of a property; if there is no property, it's -1.
/*0x3C*/ public int nextActionIndex; //Next action to perform. If there is no next action, it's -1.

//These fields are always 0. It is assumed that they are used by the engine while the event is running to store various pieces of data. 
/*0x40*/ public int unknown6;
/*0x44*/ public int unknown7;
/*0x48*/ public int unknown8;
/*0x4C*/ public int unknown9;
````