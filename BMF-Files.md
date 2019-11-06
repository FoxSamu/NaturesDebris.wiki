The Modernity introduces a new file format which you can find in world saves under subfolders of the `md` folder. These `.bmf` files are called Binary Map Format files, and they store multiple NBT tags under 64-bits keys in one file. It's basically a region file, but with a different structure. This page gives a detailed description of BMF.

# The structure

A BMF file starts with 4-byte header indicating the amount of data in the file. This is the amount of sectors that the file stores.

The header is directly followed by all the binary data stored in the file. This data is divided into sectors of a specific size (this size may differ per context but it's not stored in the file itself). Each stored binary is spread over zero or more sectors. The sectors in the BMF file may or may not be in order of the stored binaries.

After the data follows a footer that stores the entry table. The entry table maps the long keys to an ordered list of sector indices. This specifies which sectors have to be concatenated in which order to obtain the original binary again. The entry table starts with a 32-bits integer (4 bytes) indicating the amount of entries, which is followed by that amount of entries.<br/>
Each entry starts with a 8 bytes storing the key of that entry. Those bytes are followed by the index list. An index list consists of 32-bits signed integers.<br/>
The first integer of the index list is the amount of sectors the corresponding entry uses. Then follows the list of sector indices. The index -1 refers to an empty sector. The implementation does not use empty sectors for saving, but it supports loading empty sectors. The index -2 indicates an amount of consecutive indices after the previous index. Another integer indicates the amount. For example: <code>15 -2 5</code> references sector 15 followed by 5 other consecutive sectors, and is the same as <code>15 16 17 18 19 20</code>.

# Usages
BMF files are used as a replacement of Anvil region files (`.mca` files) in Modernity-related things. They must improve the I/O-performance as we don't shift any data when a binary resizes...