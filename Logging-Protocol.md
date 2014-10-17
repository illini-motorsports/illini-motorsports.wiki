SD output data format:

Data is recorded roughly in form that it is sent out on and received from on the CAN bus.

```
The first two bytes correspond to the msg. ID
The following bytes (0 - 8 bytes depending on DLC) contain the data bytes
The last four bytes hold the timestamp whose format is described in the electronics google doc
The google doc also contains info about what sensors are in what type of msg (denoted by the msg ID) including scalers to make sense of everything
```