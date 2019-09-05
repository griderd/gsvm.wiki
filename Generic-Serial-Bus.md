The Generic Serial Bus (GSB) is a virtual device interface format that allows the transmission of 4 bytes of data, plus one control byte and one read/write bit between a virtual device and a virtual machine. Except for special circumstances, most virtual devices should be able to use the device without problems, and, except for a few exceptions, all virtual devices **MUST** implement the GSB standard below, even if the number of parallel bytes is higher.

## Specification

### Generic Serial Request Specification
The GSB request specification must be implemented in the software driver, and must be respected on the virtual hardware side for all requests, even if other data is to be sent. Any additional fields should be placed after the data field.

|Name|Offset|Size (bytes)|Description|
|----|------|----|-----------|
|control|0|1|When receiving a signal from the host, the control byte determines what the device should do. In response, the device may send an error number or other value on this byte.|
|data|1|4|The raw data to send back and forth.|

### Reserved Control Numbers
The following control numbers are reserved by the GSB system. Some are already implemented, and others are left to the device creator to implement but are required for correct device operation.

