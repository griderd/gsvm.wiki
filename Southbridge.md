The Southbridge controller is the central hub for all devices not directly attached to the CPU. These include most I/O devices, including the keyboard, mouse, disks, cameras, etc.

The Southbridge controller has several jobs, the most important of which is to provide I/O support for attached devices.

The stock Southbridge class can support a total of 32 devices, but at least two of those are likely to be occupied at all times; the CMOS and Southbridge both count as attached devices.

## Device-Southbridge-CPU Interoperability
In order to function correctly, each device is expected to implement the `IGenericDeviceBus` interface, and, as stated in the [GSB specification](https://github.com/griderd/gsvm/wiki/Generic-Serial-Bus), the request structure is expected to implement GenericSerialRequest. This allows for basic 4-byte communication for handshakes and other communication. Any virtual device that does not implement the minimal GSB standard may not function correctly with stock software.

A platform-specific driver is also expected to be provided with the virtual device.

### Plug-and-Play
GSB uses a control byte and a 4-byte data value for communication. Most of the handshake protocol is already implemented by GSB. Only device-specific information needs to be implemented on the device side for the handshake to be functional. Once the handshake is done, the BIOS or OS should know where a device is located and what its function is. The device's port, interrupt channel, identification number, type, and driver location are all recorded in a table.

### IN/OUT Instructions
To avoid speaking in a platform-specific way, each CPU implementation should have an instruction for input and an instruction for output.

For output, the CPU will send the appropriate request to the appropriate port for the device using the following method:
1. The port, data address, and data length are collected and given to the [Northbridge](https://github.com/griderd/gsvm/wiki/Northbridge) via the `Northbridge.WriteToPort()` method.
2. The Northbridge reads the data from memory, and passes the raw data and the port number to the southbridge via the `Southbridge.WriteToPort()` method. The Southbridge is attached to the Northbridge.
3. The Southbridge sends the data to the device indicated by the port number and sets the ReadyToWrite flag to indicate that the device has been written to.
4. The device now operates on the data.

For input:
1. The CPU sends a request to read via `Northbridge.ReadFromPort()`, providing the port to read from and the memory address to write to.
2. The Northbridge then requests to read via `Soutbridge.ReadFromPort()`, which passes only the port number.
3. The Southbridge determines whether the device is ready to read from by checking the device's ReadyToRead flag. If the flag is set, the ReadData will be read in its entirety in binary form and passed back to the Northbridge. The `Acknowledge` flag is also sent to the device automatically to reset the device.
4. The Northbridge writes the data to the provided memory address.
5. The CPU now has access to the data.