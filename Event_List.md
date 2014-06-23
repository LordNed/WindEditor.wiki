Every worldspace contains one event_list.dat file, located in ```Stage.arc```. It holds virtually all of the events that can occur in the world, including basic ones such as opening a door, using the Wind Waker, or being frozen by a Redead's scream. These are examples of standard inclusions in the file, but there are often unique events for specific worlds. Major cutscenes governed by STB files are instigated by such events. While most events are utilized by actors through their code, the unique events must be defined in the EVNT chunk of the DZS or DZR file to be used.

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