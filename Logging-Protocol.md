This is a concise description of the data protocol that we implement on our uSD logging board.

```
Message ID:
0xXX 0xXX
Data (0 - 8 bytes depending on DLC):
0xXX 0xXX 0xXX 0xXX 0xXX 0xXX 0xXX 0xXX
Timestamp:
0xXX 0xXX 0xXX 0xXX
```

####Message ID
CAN message ID

####Data
Data directly from the CAN bus (Byte 0 is written first)

####Timestamp
This contains a seconds count and the timer0 register value when the message arrived (Byte order: timer0 LSB, timer0 MSB, seconds LSB, seconds MSB)