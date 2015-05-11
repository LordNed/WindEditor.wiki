Anything that interrupts normal gameplay is called an event. The Wind Waker is driven by them; being frozen by a Redead, opening a door, and even talking to NPCs are all examples of events. They are stored in a file called event_list.dat, located in a worldspace's Stage/dat folder.

The header of the file contains the offsets and counts of all the structs and banks within the file. It's padded to 0x40/64 bytes.

### Header
````c#
//0x40/64 bytes long
/*0x00*/ int EventStructsOffset;
/*0x04*/ int EventStructCount;
/*0x08*/ int ActorStructsOffset;
/*0x0C*/ int ActorStructCount;
/*0x10*/ int ActionStructsOffset;
/*0x14*/ int ActionStructCount;
/*0x18*/ int PropertyStructsOffset;
/*0x1C*/ int PropertyStructCount;
/*0x20*/ int FloatBankOffset;
/*0x24*/ int FloatBankCount;
/*0x28*/ int IntegerBankOffset;
/*0x2C*/ int IntegerBankCount;
/*0x30*/ int StringBankOffset;
/*0x34*/ int StringBankLengthCount;
````

The meat of the data is stored in structs, which are detailed below. All of the event structs are stored together, followed by all of the actor structs, then all of the action structs, and then all of the property structs.

After the structs are the floating point, integer, and string banks. Floats and ints are stored in their banks with nothing between the individual values, and are are referenced in properties by their indices. Each string in the string bank, however, is padded to the nearest 8 bytes. Strings are therefore referenced by their offset in the bank.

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
byte eventSound; //A bool value. If it's 1, the "puzzle solved!" jingle will play.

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
/*0x00*/ string name; //0x20/32 byte-space
/*0x20*/ int staffIdentifer; //Don't know what this is, J.H. wasn't sure either
/*0x24*/ int actorIndex; //Index of this actor
/*0x28*/ int flagID; //The actor sets this flag, but whether it's when it initializes or finishes all of its actions is unknown
/*0x2C*/ int staffType; //0 is a special case, 02 is another special case...
/*0x30*/ int initialActionIndex; //First action the actor performs

//These fields are always 0. It is assumed that they are used by the engine while the event is running to store various pieces of data. 
/*0x34*/ int unknown2;
/*0x38*/ int currentActionIndex; //Probably used while the event is running
/*0x3C*/ int actIndex; //Apparently stores the string length of the current action?
/*0x40*/ int unknown3;
/*0x44*/ byte unknownb1;
/*0x45*/ byte unknownb2;
/*0x46*/ byte isAdvance; //Engine might set this when the actor is moving onto its next action
/*0x47*/ byte unknownb3;
/*0x48*/ int unknown4;
/*0x4C*/ int unknown5;
````

### Actions
````c#
//0x50/80 bytes long
/*0x00*/ string name; //0x20/32 byte-space.
/*0x20*/ int duplicateID; //For when two or more actions in the same actor share the same name.
/*0x24*/ int actionIndex; //Index of this action
/*0x28*/ int[] flagHaltArray = new int[3]; //The action will not be performed until all of the flags in this array are set. Empty slots are filled with -1.
/*0x34*/ int flagID; //The action sets this flag when it finishes executing.
/*0x38*/ int propertyIndex; //Index of a property; if there is no property, it's -1.
/*0x3C*/ int nextActionIndex; //Next action to perform. If there is no next action, it's -1.

//These fields are always 0. It is assumed that they are used by the engine while the event is running to store various pieces of data. 
/*0x40*/ int unknown6;
/*0x44*/ int unknown7;
/*0x48*/ int unknown8;
/*0x4C*/ int unknown9;
````

### Properties
````c#
//0x40/64 bytes long
/*0x00*/ string name; //0x20/32 byte-space.
/*0x20*/ int propertyIndex; //Index of this property.
/*0x24*/ int dataType; //01 means single float; 02 means vector3; 03 means int; 04 means string.
/*0x28*/ int dataIndex; //Index of data (for single floats, vector3s, and ints) or offset (for strings) of the data in the relevant bank.
/*0x2C*/ int dataLength; //Size of the data. Really only useful for strings, since floats, vector3s, and ints all have 1 in this field.
/*0x30*/ int nextPropertyIndex; //Index of next property. It's -1 if there is none.

//These fields are always 0. It is assumed that they are used by the engine while the event is running to store various pieces of data. 
/*0x34*/ int unknown1;
/*0x38*/ int unknown2;
/*0x3C*/ int unknown3;
````