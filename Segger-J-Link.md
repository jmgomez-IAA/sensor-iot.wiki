https://wiki.segger.com/J-Link_cannot_connect_to_the_CPU

https://www.silabs.com/community/mcu/32-bit/knowledge-base.entry.html/2014/10/22/using_jlink_commande-YYdy

Conectar El depurador.

Jlink.EXE
JLink> connect

In other case, we may use the command line.
JLink.exe -device ATSAM4S16C -if JTAG -speed 4000 -jtagconf -1,-1 -autoconnect 1 
Device> CORTEX-M4

Connecting to target...
J-Link found 1 JTAG device, Total IRLen = 4
JTAG ID: 0x4BA00477 (Cortex-M4)

Q&A: Why they are different?
JTAG ID SAM4S: 0x05B3203F  from datasheet 13.5.8

