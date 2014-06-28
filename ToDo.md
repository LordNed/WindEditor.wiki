Did we ever decide what the difference between A and B lighting was in the Colo Chunk? Same goes for A and B index inside the EnvR chunk.

Fill out all of the XML summary tags for everything in the DZS/DZR code.

Could one of the 3 unknown colors in the Pale chunk be a skylight color? Are there any skylights in the game? Would they not match the back color?

Is "HorizonColor" in VIRT the color the horizon glows? How is it different than SkyFadeTo?

Is PlyrChunk's "EventIndex" an event in the DZS file or the Event List? I don't remember there being any events in DZS.

In the SondChunk, what is the SoundId - what is it an Id into? Where is the list of sounds? Etc. Is it really only one byte long? There's an unknown before it, could it be a ushort?

Same with the SoundRadius - 0-255 is a miniscule distance in the game. Are they pre-set settings? Or is a ushort again? etc.

Could the Unknowns in the TRES chunk have to do with event indexes related to them unlocking?