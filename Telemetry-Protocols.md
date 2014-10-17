# Motec

The first section is a header `0x808182` with a total number of data or channel bytes at the end
The second section of words (16 bits/2 bytes) contains either channel data or channel numbers.
Following this, there are 32 bits (4 bytes) dedicated to a number that continuously increments by 100 (`0x64`).

Then there is a word (16 bits/2 bytes) that is used to signify what the first section contains.
Values and what is in the first section: `0x0001` - real time channel data; `0x0002` - real time channel numbers; `0x0003` - end of lap channel data; `0x0004` - end of lap channel numbers
Second to last, there are 32 bits used for a CRC32.

# Ours
```
Header:
0x80 0x81 0x82
Number of Data/Address Bytes:
0xXX
Data/Address Bytes:
0xXX ...
Message Counter:
0xXX 0xXX 0xXX 0xXX (increments by one each message)
Message Type:
0x01 (Data) 0x02 (Address)
CRC32:
0xXX 0xXX 0xXX 0xXX
```