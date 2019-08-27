CPU1 can handle a variety of primitive types. The following table shows each type's assembly mnemonic(s), the corresponding C99 fixed-width type, and its range, as well as its purpose (if any).

## Integer Types
|Mnemonic|Signed|Width|Fixed-width type|Range|Notes|
|--------|------|-----|----------------|-----|-----|
|byte<br>uint8|No|8 bits<br>1 byte|uint8_t|0..255|Fits in registers AL, AH, BL, BH, CL, CH, DL and DH|
|sbyte<br>int8|Yes|8 bits<br>1 byte|int8_t|-128..127|Fits in registers AL, AH, BL, BH, CL, CH, DL and DH|
|ushort<br>uint16|No|16 bits<br>2 bytes|uint16_t|0..65,535|Fits in registers AX, BX, CX, DX|
|short<br>int16|Yes|16 bits<br>2 bytes|int16_t|-32,768..32,767|Fits in registers AX, BX, CX, DX|
|ptr|No|16 bits<br>8 bytes|uint16_t|0..65,535|Acts specifically as a pointer to a location in memory. Limited to memory sizes of 64K. Expects an integer literal or an `@` reference.|
|uint<br>uint32|No|32 bits<br>4 bytes|uint32_t|0..4,294,967,295|Fits in registers EAX, EBX, ECX, EDX|
|int<br>int32|Yes|32 bits<br>4 bytes|int32_t|-2,147,483,648..2,147,483,647|Fits in registers EAX, EBX, ECX, EDX|
|lptr|No|32 bits<br>4 bytes|uint32_t|0..4,294,967,295|Acts specifically as a pointer to a location in memory. Limited to memory sizes of 4GB. Expects an integer literal or an `@` reference.|
|ulong<br>uint64|No|64 bits<br>8 bytes|uint64_t|0..18,446,744,073,709,551,615|Not currently supported by CPU1|
|long<br>int64|Yes|64 bits<br>8 bytes|int64_t|-9,223,372,036,854,775,808..9,223,372,036,854,775,807|Not currently supported by CPU1|

## Array Types
|Mnemonic|Usage Notes|Example|
|--------|-----------|-------|
|T[x]|An array can be of any other primitive type, where T is replaced with the type name and x is replaced with the array length as a fixed integer. To fill the array with all zeros, you can use `{default}` as the value.|int[5] arr {1,2,3,4,5}|
|string|A string is a special type of array that consists of a string of characters. By default, characters are ASCII encoded but this can be changed with a `%pragma` command. The length is defined by the value.|string hw "Hello World!\0"|