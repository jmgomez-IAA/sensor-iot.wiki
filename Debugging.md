
Launch JLINK
==

~]$sudo /opt/JLink_Linux_V632g_x86_64/JLinkExe -device atsam4s16c -if JTAG -speed 4000 -jtagconf -1,-1 -autoconnect 1

~]$sudo /opt/JLink_Linux_V632g_x86_64/JLinkGDBServer -device atsam4s16c -if JTAG -speed 4000 -jtagconf -1,-1 -autoconnect 1

~]$/opt/gcc-arm-none-eabi-7-2018-q2-update/bin/arm-none-eabigdb
 (gdb) target remote localhost:2331
 (gdb) file base_asm_example.elf
 (gdb) break stop
 (gdb) monitor reset
 (gdb) monitor halt
 (gdb) continue
 (gdb) continue
   Continuing.

   Breakpoint 1, stop () at base_asm_example.s:20
   20		b stop
 (gdb) monitor reg R4
   Reading register (R4 = 0x00000007)


 (gdb) monitor reg R4


El procedimiento de puesta en marcha es:
https://github.com/frobino/bare_metal_projects/tree/master/sam4s
http://www.valvers.com/open-software/raspberry-pi/step01-bare-metal-programming-in-cpt1/

Flash sam4s
https://github.com/ataradov/edbg

Interesnate. Avarice sobre edbg??
avarice --edbg --debugwire --ignore-intr  :4242

Debugging
https://www.avrfreaks.net/forum/once-again-debugging-gdb?page=all
