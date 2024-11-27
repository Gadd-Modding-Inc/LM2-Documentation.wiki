Data files are split into blocks defined in the [dictionary file](https://github.com/Gadd-Modding-Inc/LM2-Documentation/wiki/Dictionary-Files).
These blocks have individual purposes, as in, some contain chunk headers, others chunk data, etc.

# Chunk Header
|Name      |Size|Info|
|---       |--- |---
|Chunk Type|2   |The type of chunk this is.
|Flags     |2   |Flags and properties of this chunk.
|Size      |4   |The size of this chunk.
|Offset    |4   |The offset of this chunk.

**Note:** `Size` becomes `Child Count` and `Offset` becomes `Child Start Index` if the flag `Has Children` is `true`.

## Chunk Header Flags
|Name        |Position|Size|Info|
|---         |---     |--- |---
|Has Parent  |0       |1   |If this chunk has a parent.
|Alignment   |1       |10  |The alignment of the chunk data in the file.
|Block Index |12      |3   |An index to the block indices. The block index is used to get the block where the chunk data is in.
|Has Children|15      |1   |If this chunk has children.