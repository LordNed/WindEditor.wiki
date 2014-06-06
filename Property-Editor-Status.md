This is a table of which Entity table chunks WindViewer has an editor for, and which have been tested for complete-ness.

| Chunk | Has Editor | Plain Save/Load Tested | Editor Save/Load Tested |
| :--- | :---: | :---: | :---: |
| 2DMA | **Yes** | **Yes** | No |
| ACTR | **Yes** | **Yes** | No |
| AROB | N/A (See RARO) | -- | -- |
| CAMR | **Yes** | **Yes** | No |
| COLO | **Yes** | **Yes** | No |
| DMAP | **Yes** | **Yes** | No |
| ENVR | **Yes** | **Yes** | No |
| EVNT | **Yes** | **Yes** | No |
| FILI | **Yes** | **Yes** | No |
| FLOR| **Yes** | **Yes** | No |
| LGHT | **Yes** | **Yes** | No |
| LGTV | **N/A (See LGHT)** | -- | -- |
| LBNK | **Yes** | **Yes** | No |
| MECO | **Yes** | **Yes** | No |
| MEMA | **Yes** | **Yes** | No |
| MULT | **Yes** | **Yes** | No |
| PATH | **Yes** | **Yes** | No |
| PALE | No | **Yes** | No |
| PLYR | **Yes** | **Yes** | Mostly (no rotation) |
| PPNT | **Yes** | **Yes** | No |
| RARO | **Yes** | **Yes** | No |
| RCAM | **N/A (See CAMR)** | -- | -- |
| RPAT | **N/A (See PATH)** | -- | -- |
| RPPN | **N/A (See PPNT)** | -- | -- |
| RTBL | No* | **Yes** | No |
| SCLS | **Yes** | **Yes** | **Yes** |
| SCOB | **Yes** | **Yes** | **Yes** |
| SHIP | **Yes** | **Yes** | No |
| SOND | **Yes** | **Yes** | No |
| STAG | **Yes** | **Yes** | No |
| TGDR | **Yes** | **Yes** | No |
| TRES | **Yes** | **Yes** | No |
| VIRT | **Yes** | **Yes** | No |

*Since none of the chunks point to the RTBL chunk and it only deals with which rooms in the stage are co-loaded at the same time as the current room. There is no support in the editor for adding/removing rooms at this point, there's no point in an RTBL editor.