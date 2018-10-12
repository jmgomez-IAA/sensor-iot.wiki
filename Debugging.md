Debugging ARM Cortex-M4 with Segger J-Link and GDB
==
There is a list of supported CPUs and devices, on the [Segger.com](https://www.segger.com/products/debug-probes/j-link/technology/cpus-and-devices/overview-of-supported-cpus-and-devices)

[The GDB manual](https://sourceware.org/gdb/current/onlinedocs/gdb/index.html#Top) or alternatively you could use OpenOCD [Tutorial de OpenOCD](https://jacobmossberg.se/posts/2017/01/17/use-gdb-on-arm-assembly-program.html)

On the first terminal we open JLinkExe:

```BASH
~]$sudo /opt/JLink_Linux_V632g_x86_64/JLinkExe -device atsam4s16c -if JTAG -speed 4000 -jtagconf -1,-1 -autoconnect 1

J-Link>loadbin base_asm_example.bin, 0x400000
```

On the second terminal we the GDB server JLinkGDBServer, which gdb will use as remote target.

```BASH
~]$sudo /opt/JLink_Linux_V632g_x86_64/JLinkGDBServer -device atsam4s16c -if JTAG -speed 4000 -jtagconf -1,-1 -autoconnect 1
```

Finally,we open gdb to debug:

```BASH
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
```








Otra Cosa
==
El procedimiento de puesta en marcha es:
https://github.com/frobino/bare_metal_projects/tree/master/sam4s
http://www.valvers.com/open-software/raspberry-pi/step01-bare-metal-programming-in-cpt1/

Flash sam4s
https://github.com/ataradov/edbg

Interesnate. Avarice sobre edbg??
avarice --edbg --debugwire --ignore-intr  :4242

Debugging
https://www.avrfreaks.net/forum/once-again-debugging-gdb?page=all
