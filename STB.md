The data that runs major cutscenes is stored in STB files.

###File Header
***
````csharp
//Relevant data 0x0C /12 bytes long
/*0x00*/ string magic; //"STB"
/*0x04*/ int unknown1; //Always 0xFFFE0000
/*0x08*/ int fileSize;
/*0x0C*/ int numObjects;
````

###Object Header
***
````csharp
/*0x00*/ int objectSize;
/*0x04*/ string objectType;
/*0x08*/ int nameSize;
/*0x0C*/ string objectName;
````
NOTE: If nameSize is not a multiple of 4, there is padding after the null terminator of objectName to make up the extra space.

###JFVB Header
***
````csharp
//It's different from the other objects, but it's still considered an object nonetheless. To-Do
````

###Commands
***
####Control Command
***
````csharp
/*0x00*/ short cmdType; //Control commands: 0x8000, 0x0200, 0x0400
/*0x02*/ short cmdLoad;
````
There are only three control commands: paragraph declaration (0x8000), wait (0x0200), and halt (0x0400).

####Data Command
***
````csharp
/*0x00*/ short loadSize;
/*0x02*/ short cmdType;
/*0x04*/ byte[loadSize] cmdLoad; //Data types held in this array depends on cmdType
````

####Structure
***
Commands are organized into blocks called "paragraphs," with the structure

[Paragraph declaration]

[Data commands]

[Wait command]

An object may begin with either the first paragraph or a wait command. There are also rare cases in which two wait commands appear back-to-back.