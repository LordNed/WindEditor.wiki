Tags are used for a variety of things, from weather effects to event triggers. They are mostly found in the SCOB chunk of the DZS/DZR files, as they typically require a trigger radius; however, there is at least one known tag that does not rely on a radius, and thus is found in the ACTR chunk.

Known Tags:
> * [TagEv](https://github.com/LordNed/WindEditor/wiki/Tags#tagev) - Event trigger

###TagEv
***
This kind of tag is used to trigger events from a worldspace's DZS file, which is found in the space's Stage.arc.
As of right now they can only be used to trigger events wholly controlled through Event_List.dat, but they
do have the capability of calling STB cutscenes. If you attempt to call an STB cutscene, the engine will
return a "demo data could not be read" exception due to the archive for the cutscene not being loaded.
A way to load a demo archive manually will have to be found.
 
Parameters: xx yy zz aa
 
Where:
 
x = Index of event from the DZS to play
y = Switch to check (if = FF, there is no switch to check; if < FF, event will not play until that switch is set)
z = Flag/switch to set
a = Flag to check (if = FF, will play automatically given y = FF; if < FF, event will not play until flag is set)
 
Note: A "switch" can be considered local, while a "flag" can be considered global. It appears that switches are only used
to activate an event within the same worldspace. For example, take events A and B, defined, repsectively, below:
 
02 FF 11 0A
 
03 11 12 0A
 
Event B cannot be activated until event A has been triggered. It needs switch 11 to be set in order to play, and
that switch is only set once A plays.