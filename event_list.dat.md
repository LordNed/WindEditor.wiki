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
public byte unknownByte1; //Always 0
public byte unknownByte2; //Always 0
public byte unknownByte3; //Always 0
public int unknown6; //Always 0
public int unknown7; //Always 0
public int unknown8; //Always 0
public int eventState; //Always 0-initialized
public int unknown9; //Always 0
public int unknown10; //Always 0
````