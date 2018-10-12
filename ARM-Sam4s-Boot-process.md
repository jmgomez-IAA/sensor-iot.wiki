ARM SAM4S Boot Procedure
==
The Address of the RAM (Flash) start at address 0x00000000. The Code of the program is located in these addess.
The SRAM start at address 0x20000000.

On Reset
--
1.- The Master Stack Pointer Register (R13) is loaded with the value loaded from 0x00000000.

2.- The Program Counter Register (R15) is loaded with value 0x00000004, which is the address of the Reset Vector.


Q&A: Why PC is not 0x00000000?


Extralinks
==
https://jacobmossberg.se/posts/2017/01/10/minimalistic-assembler-program-on-stm32-h103.html
