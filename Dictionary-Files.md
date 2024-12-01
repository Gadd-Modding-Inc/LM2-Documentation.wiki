Dictionary files are the core parts of LM2/LM2HD's files that contain information about the contents of the [data files](https://github.com/Gadd-Modding-Inc/LM2-Documentation/wiki/Data-Files). <br>
A pattern file can be found [here](https://github.com/Gadd-Modding-Inc/LM2-Documentation/blob/main/Assets/Dictionary.hexpat).

# File Structure
|Name                     |Size|Info|
|---                      |---|---
|Identifier               |4  |Always 0xA9F32458 (LE)
|Flags                    |2  |Unsure what these are used for.
|Is Compressed            |1  |If the file is compressed: 0 is false, 1 is true.
|Padding                  |1  |
|Block Count              |4  |The number of blocks (aka "Files").
|Max Compressed Block Size|4  |The maximum compressed size of the blocks in this file.
|File Table Info Count    |1  |The number of file table infos per file table reference.
|Padding                  |1  |
|File Table Ref Count     |1  |The number of file table references.
|File Extension Count     |1  |The number of file extensions.
|File Table References    |12 * Table Ref Count                  |The file table references.
|File Table Infos         |4 * Table Ref Count * Table Info Count|The file table infos.
|Block Headers            |16 * Block Count                      |The data blocks.
|File Extensions          |Varies|Null terminated strings of the file extensions in ASCII encoding.

## File Table References
|Name         |Size|Info|
|---          |--- |---
|Hash         |4   |An identifier hash. Either "standard" or "debug".
|Block Indices|8   |`2,3,4,5,0,0,0,0` for standard table refs.

## File Table Infos
|Name         |Size|Info|
|---          |--- |---
|Chunk Count  |2   |The amount of chunks in this table.
|Table Index  |2   |The block index where the chunk headers are.

## Data Blocks
|Name             |Size|Info|
|---              |--- |---
|Offset           |4   |The offset where this block is located.
|Decompressed Size|4   |The decompressed size of this block, 0 if file is compressed.
|Compressed Size  |4   |The compressed size of this block, 0 if file is not compressed.
|Usage Type       |1   |
|Padding          |1   |
|File Extension   |1   |The file extension index to load the block from.
|Unknown          |1   |Unknown