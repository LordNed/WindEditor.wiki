Every worldspace contains one event_list.dat file, located in ```Stage.arc```. It holds virtually all of the events that can occur in the world, including basic ones such as opening a door, using the Wind Waker, or being frozen by a Redead's scream. These are examples of standard inclusions in the file, but there are often unique events for specific worlds. Major cutscenes governed by STB files are instigated by such events. While most events are utilized by actors through their code, the unique events must be defined in the EVNT chunk of the DZS or DZR file to be used.

Hat tip to J.H. Work, who got to event_list before us and documented some important aspects.

###Header
***
````csharp
//0x40/64 bytes long
/*0x00*/ int eventOffset;
/*0x04*/ int eventCount;

/*0x08*/ int actorOffset;
/*0x0C*/ int actorCount;

/*0x10*/ int actionOffset;
/*0x14*/ int actionCount;

/*0x18*/ int propertyOffset;
/*0x1C*/ int propertyCount;

/*0x20*/ int floatBankOffset;
/*0x24*/ int floatCount;

/*0x28*/ int intBankOffset;
/*0x2C*/ int intCount;

/*0x30*/ int stringBankOffset;
/*0x34*/ int stringCount;

/*0x38*/ int padding1; //Always 0?
/*0x3C*/ int padding2; //Always 0?
````

The header of an event_list file contains the offsets and counts of every element inside the file.

Each element contains indexes into the next level, until the lowest level of either a float, integer, or string is reached. The order of this progression is reflected in the order of the elements in the header.

###Events
****
````csharp
//0xB0/176 bytes long
/*0x00*/ string eventName; //Total space of 0x20/32 bytes
/*0x20*/ int eventIndex; //Index of this event. Eg. event 1 will be 0, 2 will be 1, etc.
/*0x24*/ int unknown1; //Always 1?
/*0x28*/ int eventPriority; //Not sure what this means. Observed values: 0, 0x64/100
/*0x2C*/ int[20] actorIndices; //Only the first [actorNum] ints are used, otherwise it's 0xFFFFFFFF/4294967295
/*0x7C*/ int actorCount;
/*0x80*/ int unknown2;
/*0x84*/ int unknown3;
/*0x88*/ int eventFlag; //Value to check against set flags. If the flag is not set, event will play. If it is, event is not played.
/*0x8C*/ int unknown4; //Often 0xFFFFFFFF/4294967295, but sometimes not
/*0x90*/ int unknown5; //Always 0xFFFFFFFF/4294967295?
/*0x94*/ byte eventSound; //Sound to play when event finishes. Used for things that play the "puzzle solved" sound
/*0x95*/ byte unknownb1; //Always 0?
/*0x96*/ byte unknownb2; //Always 0? 
/*0x97*/ byte unknownb3; //Always 0? These three could be padding for eventSound

//These might be reserved for run-time settings
/*0x98*/ int unknown6; //Always 0?
/*0x9C*/ int unknown7; //Always 0?
/*0xA0*/ int unknown8; //Always 0?
/*0xA4*/ int eventState; //0 means off, 2 means running, 4 means done
/*0xA8*/ int unknown9; //Always 0?
/*0xAC*/ int unknown10; //Always 0?
````

###Actors
***
````csharp
//0x50/80 bytes long
/*0x00*/ string name; //0x20/32 byte-space
/*0x20*/ int staffIdentifer; //Don't know what this is, J.H. wasn't sure either
/*0x24*/ int curActorIndex; //Index of this actor
/*0x28*/ int unknown1; //Changes by actor, generally increasing as it goes
/*0x2C*/ int staffType; //0 is a special case, 02 is another special case...
/*0x30*/ int initialActionIndex; //First action the actor performs
/*0x34*/ int unknown2; //Always 0?
/*0x38*/ int currentActionIndex; //Probably used while the event is running
/*0x3C*/ int actIndex; //Apparently stores the string length of the current action?
/*0x40*/ int unknown3; //Always 0?
/*0x44*/ byte unknownb1; //Always 0?
/*0x45*/ byte unknownb2; //Always 0?
/*0x46*/ byte isAdvance; //Engine might set this when the actor is moving onto its next action
/*0x47*/ byte unknownb3; //Always 0?
/*0x48*/ int unknown4; //Always 0?
/*0x4C*/ int  unknown 5; //Always 0?
````

###Actions
***
````csharp
//0x50/80 bytes long
/*0x00*/ string name; //0x20/32 byte-space...
/*0x20*/ int uniqueActID; //For when there are multiple actions with the same name
/*0x24*/ int curActionIndex; //Index of this action
/*0x28*/ int unknown2; //Different in each action. Not always set
/*0x2C*/ int unknown3; //Different in each action. Not always set
/*0x30*/ int unknown4; //Different in each action. Not always set
/*0x34*/ int unknown5; //Different in each action. Not always set
/*0x38*/ int propertyIndex; //Index of a property
/*0x3C*/ int nextActionIndex; //Next action to perform. If it's 0xFFFFFFFF/4294967295 dec, then there is no next action
/*0x40*/ int unknown6; //Always 0?
/*0x44*/ int unknown7; //Always 0?
/*0x48*/ int unknown8; //Always 0?
/*0x4C*/ int unknown9; //Always 0?
````

###Properties
***
````csharp
//0x40/64 bytes long
/*0x00*/ string name; //0x20/32 byte-space!
/*0x20*/ int curPropertyIndex; //Index of this property
/*0x24*/ int dataType; //01 means single float; 02 means vector3; 03 means int; 04 means string
/*0x28*/ int dataIndex; //Index of data in respective bank
/*0x2C*/ int stringLength; //Length of data if it's a string, dataType 04
/*0x30*/ int nextPropertyIndex; //Next property? If 0xFFFFFFFF/4294967295 dec, then there is no next
/*0x34*/ int unknown1; //Always 0?
/*0x38*/ int unknown2; //Always 0?
/*0x3C*/ int unknown3; //Always 0?
````