# Protocol v3 for handling long messages

Bluetooth LE can transfer limited number of bytes in a single message. The exact number of bytes depends on both devices capabilities. To handle messages of any length automatically it is necessary to define a protocol that handles splitting the data into blocks on the sender side and concatenating them on the receiver side.

## Header block
The data exchange begins with a header message:

```
[protocol version][total data length][data][order byte]
```

- `protocol version`: byte 0
	- specifies protocol version
- `data_type`: byte 1
- `total data length`: byte 2...5
    - specifies total data length
- `unique key`: bytes 6...9
	- constant value
	- String representation: `FjEX`
	- protocol unique key at fixed index indicating that this really is a header of a long data
- `data`: beginning of the data filling the block till it reaches MTU bytes length.
- `[order byte]`: always last 1 byte
	- value is a modulo 256 of the data block number

Where `data_type`:
| Type                | Value           |
| ------------------- |:---------------:|
| data                | 0               |
| json_string         | 1               |
| Opus encoded sound  | 2               |
| string              | 3               |

## Data block

Data block max size should be agreed between sender and receiver beforehand. Last block of data can be shorter. The structure of the block is as follows:

```
[data bytes][order byte]
```

- `[data bytes]`: bytes from 1 up to MTU
	- data bytes
- `[order byte]`: always last 1 byte
	- value is a modulo 256 of the data block number

## Sender

Sender performs the following actions after receiving the byte data array longer than MTU bytes: 

- slices the byte data array into data blocks
- transmits a header to the receiver
- transmits all data blocks in the proper order

## Receiver

After receiving data matching the unique header scheme all data blocks that follows it are considered to be part of the same data. The reception of the data is finished after total received data length is equal to the data length read from the header. The output data is the concatenation of all received data blocks sorted in the ascending order of the penultimate byte of each data block.