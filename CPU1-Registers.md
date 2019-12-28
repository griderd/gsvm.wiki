CPU1 has the following registers:

| Name| Size (bytes)| Description| Remarks |
|-|-|-|-|
| PC| 2| Program Counter|  |
| MAR| 2| Memory address register|  |
| MLR| 2| Memory length register|  |
| MDR| 8| Memory data register (64-bit)| Contains the 8-byte (64-bit) value stored in memory at MAR |
| MDR32| 4| Memory data register (32-bit)| Contains the 4-byte (32-bit) value stored in memory at MAR |
| MDR16| 2| Memory data register (16-bit)| Contains the 2-byte (16-bit) value stored in memory at MAR |
| MDR8| 1| Memory data register (8-bit)| Contains the 1-byte (8-bit) value stored in memory at MAR |
| CIR| 2| Current instruction register|  |
| IDT| 2| Interrupt descriptor table| Contains a pointer to the current interrupt descriptor table |
| FLAGS| 8| FLAGS register| Contains CPU/ALU state flags |
| SVM| 2| Shared video memory| Contains a pointer to the 2000-byte shared video memory segment |
| EAX| 4| 32-bit general purpose register| The lower 16-bits of this register can be accessed via AX |
| AX| 2| 16-bit general purpose register| The upper 8 bits of this register can be accessed via AH, and the lower 8 bits can be accessed via AL |
| AH| 1| 8-bit general purpose register|  |
| AL| 1| 8-bit general purpose register|  |
| EBX| 4| 32-bit general purpose register| The lower 16-bits of this register can be accessed via BX |
| BX| 2| 16-bit general purpose register| The upper 8 bits of this register can be accessed via BH, and the lower 8 bits can be accessed via BL |
| BH| 1| 8-bit general purpose register|  |
| BL| 1| 8-bit general purpose register|  |
| ECX| 4| 32-bit general purpose register| The lower 16-bits of this register can be accessed via CX |
| CX| 2| 16-bit general purpose register| The upper 8 bits of this register can be accessed via CH, and the lower 8 bits can be accessed via CL |
| CH| 1| 8-bit general purpose register|  |
| CL| 1| 8-bit general purpose register|  |
| EDX| 4| 32-bit general purpose register| The lower 16-bits of this register can be accessed via DX |
| DX| 2| 16-bit general purpose register| The upper 8 bits of this register can be accessed via DH, and the lower 8 bits can be accessed via DL |
| DH| 1| 8-bit general purpose register|  |
| DL| 1| 8-bit general purpose register|  |
| ABP| 2| Array base pointer|The address of the array |
| AEI| 2| Array element index|The index of the array element in question |
| AEL| 2| Array element length|The length in bytes of each element |
|AEP|2|Array element pointer|The address of the element in question | 