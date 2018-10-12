Minimalistic Software on ARM Sam4S
==
[Asi deberia escribirlo](https://jacobmossberg.se/posts/2017/01/10/minimalistic-assembler-program-on-stm32-h103.html)

Memory Map
--
The Address of the ROM (Flash) start at address 0x0040_0000.  refer to Figure 8.2 The Code of the program is located in these addess.
The SRAM start at address 0x20000000.

On Reset
--
1.- The Master Stack Pointer Register (R13) is loaded with the value loaded from 0x00000000.

2.- The Program Counter Register (R15) is loaded with value 0x00000004, which is the address of the Reset Vector.


Q: Why PC is not 0x00000000? 
A: There is no code to boot on RO, boot fails and move to next booting device Flash. 


Extralinks
==
https://jacobmossberg.se/posts/2017/01/10/minimalistic-assembler-program-on-stm32-h103.html
