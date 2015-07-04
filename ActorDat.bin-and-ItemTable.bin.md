res/ActorDat/ActorDat.bin and res/ItemTable/ItemTable.bin both contain tables for spawning items. ActorDat.bin is referenced by enemy actors to determine what they drop when they are killed, and ItemTable.bin is referenced by grass and possibly pots to determine what spawns when they are destroyed.

##ActorDat.bin

To do

##ItemTable.bin

    //General file layout
    /*0x00/00*/ string Magic; //"ITEM_TABLE"
    /*0x0A/10*/ short EntryCount;
    /*0x0C/12*/ int Padding; //It's 0, so I'm not sure what it could be used for
    /*0x10/16*/ ItemTableEntry[EntryCount] TableEntries;

    //ItemTableEntry
    class ItemTableEntry
    {
        byte[] ItemIDs = new byte[16];

        public byte[] Read(EndianBinaryReader reader)
        {
            for (int i = 0; i < 16; i++)
            {
                ItemIDs[i] = reader.ReadByte();
            }

            return ItemIDs;
        }
    }