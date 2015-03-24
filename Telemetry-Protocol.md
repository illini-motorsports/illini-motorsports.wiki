This is a concise description of the data protocol that we implement on our XBee powered telemetry board.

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

####Header
A hardcoded set of bytes that signify the beginning of a message

####Number of Data/Address Bytes
The number of bytes to follow that makes up the body of the message

####Data/Address Bytes
The body of the message

####Message Counter
A counter used to keep track of how many message have been sent

####Message Type
A identifier for whether we're sending sensor data or addresses that indicate what each byte means

####CRC32
Error checking since wireless communication can be unreliable