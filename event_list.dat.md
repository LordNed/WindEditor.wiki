Anything that interrupts normal gameplay is called an event. The Wind Waker is driven by them; being frozen by a Redead, opening a door, and even talking to NPCs are all examples of events. They are stored in a file called event_list.dat, located in a worldspace's Stage/dat folder.

The event lists store data in a cascading fashion. An **event** contains the indices of the **actors** that belong to it. The actors, in turn, contain the index of their first **actions**. Actions hold the indices of their **properties**, and depending on the data type of the property, properties hold either an index or an offset into the **floating point**, **integer**, or **string banks**.

Many thanks to J.H. Work, who documented the basics of the file format.

### Events

````c#
public string eventName;
public int eventIndex;
public int unknown1; //0 or 1
public int eventPriority; //Presumably, an event with a higher priority will override an event with a lower priority if one starts to play at the same time as the other.
public int[] actorIndexes = new int[20]; //Actor indices are stored in an array of 0x14/20 integers. Unused slots in the array are filled with -1.
public int actorCount;
public int[] flags = new int[5]; //There are slots for 5 integers in this array, but typically only the first 3 are used. The last flag that is not -1  is set by the last action performed and signals the end of the event. The functions of the other flags are unknown.
public byte eventSound; //A bool value. If it's 1, the "puzzle solved!" jingle will play.

//These fields are always 0. It is assumed that they are used by the engine while the event is running to store various pieces of data. 
public byte unknownByte1;
public byte unknownByte2;
public byte unknownByte3;
public int unknown6;
public int unknown7;
public int unknown8;
public int eventState; //Always 0-initialized. Determines if the event is playing or has ended
public int unknown9;
public int unknown10;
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