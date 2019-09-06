Disk drives are a virtual stored memory device. When they are created, they can be populated with any binary data of any length. Typically, a `*.bin` file is used to store the contents of a disk drive.

## Control Codes

|Name|Number|Source|Description|Data|
|-|-|-|-|-|
|read|0|Host|Indicates data should be read from the disk.|Address|
|write|1|Host|Indicates data is expected to be written.|Address|
|ack|2|Host|Acknowledges receipt of a signal,<br>resets ReadyToRead and Interrupt signals to false.|None|
|hs|3|Host|Begins handshake request.|Interrupt channel|
|hsack|4|Device|Acknowledges handshake request.|Device type, ID|
|error|5|Either|Tells the host/device that the last request was invalid.|Error number|
|len|6|Host|Requests the size of the storage device in bytes|Length|
|ping|7|Either|When sending a `ping` from A to B, B is to `reply` back.|None|
|reply|8|Either|The response to a `ping` request.|None|

Read/write is handled via the `read` and `write` commands as per the GSB standard, and the handshake command system is implemented also. Disk drive-specific commands are `len`, `ping`, and `reply`. `ping` and `reply` may be used by either device to ensure connectivity, for example before a transferring data.

## Error Codes
If the control code is 5 (`error`), the following values may be in the data field.

|Error Code|Meaning|
|----------|-------|
|0|Unknown error|
|1|Cannot write read only memory|