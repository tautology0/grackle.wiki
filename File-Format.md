# Header
All versions of the GAC engine have a header, where this is in memory depends on the platform (see platform specific pages).

The fields in the header are shown below. For convenience I have given the fields names, these are mine and not official. All pointers are to the location in RAM where the data starts:
| Offset | Type | Name | Details | 
|--------|------|------|---------|
|0|uint16|nounptr|Pointer to nouns|
|2|uint16|advptr|Pointer to adverbs|
|4|uint16|objptr|Pointer to objects|
|6|uint16|roomptr|Pointer to rooms|
|8|uint16|hpcptr|Pointer to high priority conditions|
|10|uint16|loccptr|Pointer to location conditions|
|12|uint16|lpcptr|Pointer to low priority conditions|
|14|uint16|objptr|Pointer to objects|
|16|uint16|imgptr|Pointer to image data|
|18|uint16|dictptr|Pointer to dictionary|
|20|uint16|endptr|Pointer to the end of the data|

Two other fields are calculated from previous values:
* startptr, the starting room, for all platforms except BBC is set to is set to roomdata.
* verbptr, the pointer to verbs, for all platforms except BBC and CPC is set to is set to roomdata + 2.

After objptr, some platforms have different numbers of fields.
## CPC
| Offset | Type | Name | Details | 
|--------|------|------|---------|
|16|uint16|unknown|Unknown|
|18|uint16|imgptr|Pointer to image data|
|20|uint16|dictptr|Pointer to dictionary|
|22|uint16|endptr|Pointer to the end of the data|

verbptr is set to 0x4140

## BBC
| Offset | Type | Name | Details | 
|--------|------|------|---------|
|16|uint16|dictptr|Pointer to dictionary|
|18|uint16|startptr|Pointer to the starting room|

verbptr is set to 0