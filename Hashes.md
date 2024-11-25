# BundleHashID.bin
`BundleHashID.bin` is a file that can be found in LM2HD's `art` directory.<br>
It contains a list of hashes and their corresponding strings.

|Name        |Size          |Info|
|---         |---           |---
|Hash Count  |4             |The amount of hashes in this file.
|Hash Header |8 * Hash Count|The hash value and offset.
|Hash Strings|Varies        |The hash strings, null terminated and in ASCII encoding. 

## Hash Header
|Name       |Size|Info|
|---        |--- |---
|Value      |4   |The hash value.
|Offset     |4   |The hash string offset.

To get the string of a hash, you can use this formula:<br>
```
4 + Hash Count * 8 + Offset
```
4 is the size of the `Hash Count` value, and 8 is the size of the `Hash Header`.

# Converting
Because of the way hashes work, it is impossible to convert a hash to a string without bruteforcing (or looking up the hash in `BundleHashID.bin`), however, we can convert a string into a hash using this function with this C# code:
```cs
public static uint StringToHash(string name, bool caseSensative, Encoding? encoding = null) {
    encoding ??= Encoding.Default;

    var data = encoding.GetBytes(name);
    int hash = -1;

    for (int i = 0; i < data.Length; i++) {
        int c = data[i];

        if (caseSensative && ((c - 65) & 0xFFFFFFFF) <= 0x19)
            c |= 0x20;

        hash = (int)((hash * 33 + c) & 0xFFFFFFFF);
    }

    return (uint)hash;
}
```
Function by KillzXGaming.