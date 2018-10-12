https://wiki.segger.com/J-Link_cannot_connect_to_the_CPU

https://www.silabs.com/community/mcu/32-bit/knowledge-base.entry.html/2014/10/22/using_jlink_commande-YYdy

Conectar El depurador.

Jlink.EXE
JLink> connect

In other case, we may use the command line.
JLink.exe -device ATSAM4S16C -if JTAG -speed 4000 -jtagconf -1,-1 -autoconnect 1 
Device "ATSAM4S16C" selected.


Connecting to target via JTAG
TotalIRLen = 4, IRPrint = 0x01
JTAG chain detection found 1 devices:
 #0 Id: **0x4BA00477,** IRLen: 04, CoreSight JTAG-DP
Scanning AP map to find all available APs
AP[1]: Stopped AP scan as end of AP map has been reached
AP[0]: AHB-AP (IDR: 0x24770011)
Iterating through AP map to find AHB-AP to use
AP[0]: Core found
AP[0]: AHB-AP ROM base: 0xE00FF000
CPUID register: **0x410FC241. Implementer code: 0x41 (ARM)**
Found Cortex-M4 r0p1, **Little endian**.
FPUnit: 6 code (BP) slots and 2 literal slots
CoreSight components:
ROMTbl[0] @ E00FF000
ROMTbl[0][0]: E000E000, CID: B105E00D, PID: 000BB000 SCS
ROMTbl[0][1]: E0001000, CID: B105E00D, PID: 003BB002 DWT
ROMTbl[0][2]: E0002000, CID: B105E00D, PID: 002BB003 FPB
ROMTbl[0][3]: E0000000, CID: B105E00D, PID: 003BB001 ITM
ROMTbl[0][4]: E0040000, CID: B105900D, PID: 000BB9A1 TPIU
Cortex-M4 identified.
J-Link>

J-Link> loadbin base_asm_example.bin, 0
J-Link> savebin base_asm_example.bin, 0, 60 (hex)
J-Link> verifybin base_asm_example.bin, 0

Q&A: Why they are different?
JTAG ID SAM4S: 0x05B3203F  from datasheet 13.5.8

