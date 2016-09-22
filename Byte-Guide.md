Address list of points of data

`0x000C` - Blueprint type

1. Unknown = 00
2. Base = 02
3. Small Vessel = 04
4. Capital Vessel = 08
5. Ground Vessel = 10

`0x8004 - 0x8005` - Reverse these and convert to decimal gives you total block count.

`0x8008 - 0x8009` = Number of types of block in blueprint

`0x800A` - Block type index begins

Each block index entry is 8 bytes.

1. Block ID
2. ?
3. ?
4. ?
5. Count
6. Count continued?
7. ?
8. ?