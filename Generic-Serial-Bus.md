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

|Name|Number|Source|Description|Data|Implemented|Required|
|-|-|-|-|-|-|-|
|read|0|Host|Indicates a value is expected to be returned.|Any|No|No|
|write|1|Host|Indicates data is expected to be written.|Data to be written.|No|No|
|ack|2|Host|Acknowledges receipt of a signal,<br>resets ReadyToRead and Interrupt signals to false.|None|Yes|Yes|
|hs|3|Host|Begins handshake request.|Interrupt channel|Yes|Yes|
|hsack|4|Device|Acknowledges handshake request.|Device type, ID|No|Yes|
|error|5|Either|Tells the host/device that the last request was invalid.|Any|No|No|

## Handshake Specification
The handshake of the GSB is required for basic plug-and-play functionality. Any non-speciality device that does not follow the provided specification will be rejected by the virtual machine without a specialty device driver.

1. The host sends an `hs` signal to the device along with an interrupt channel.
1. If the device accepts the interrupt channel, the device responds with `hsack`, and the device type and ID. Otherwise, the device responds with `bad` and the host starts over (goto 1) with a new interrupt channel.
1. Determine if the device is recognized
    1. If the device type is recognized by the host, register the device and load the driver, then the host sends `ack` to the device to indicate that the handshake is complete. 
    1. If the device is NOT recognized, the user must install the device driver. The host sends `ack` to the device, but the device will only be registered as a GSB device and may not work correctly.

### HSACK Data Structure
|Purpose|Offset|Size|
|-|-|-|
|Device type|0|2|
|Device ID|2|2|