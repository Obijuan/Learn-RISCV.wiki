# Log

## 2023-06-21

Para migrar el proyecto del RiscvForth a un Riscv Real tengo que implementar rutinas que sustituyan las llamadas al sistema del Rars... Especialmente las llamadas al sistema de lectura de cadenas e impresión en la consola

Para ello voy a investigar y estudiar la herramienta "Keyboard and display MMIO emultaor" que viene con el RARs

Ya tengo un programa simple para imprimir caracteres (`01-transiter.s`). Las funciones de la UART están en el fichero `uart.s`

Para ponerlo en marcha hay que arrancar la herramienta del Keyboard and dipslay MMIO emulator. Ensamblar el programa, pinchar RESET en el emulador (NO EN EL RARS) y ejecutar. En la consola del emulador se mosgtrara el mensaje `HI`

Listo! Ya tengo la función de impresión implementada!  (`02-print.s`)

Funcion de lectura funcionando!! (`03-key.s`)

## 2024-11-13

### Emulador de Risc-V

Con la idea de hacer un ensamblador en Forth, que genere directamente código máquina, necesito evaluar un emulador de RV32I que sea sencillo... Veo que hay muchas alternativas, pero tengo que encontrar una que me sirva

Esta es una opción:

* https://github.com/sysprog21/rv32emu

Pero lo veo demasiado complejo... no tengo claro si acepta fichero .bin con código máquina crudo (ni elf ni leches)...

He creado con el rars este programa: addi.s:

```asm
  addi x1,x0,0xaa
```

Y he generado el fichero con el código máquina: addi.bin

Lo intento ejecutar con rv32emu, pero no lo consigo porque espera un elf:

```
obijuan@JANEL:~/Develop/rv32emu$ ./build/rv32emu addi.bin 
rv32emu: src/riscv.c:231: rv_create: Assertion `elf && elf_open(elf, (attr->data.user)->elf_program)' failed.
Aborted (core dumped)
```

Este emulador tiene buena pinta, pero no me vale para hacer cosas básicas

Este es otro emulador, pero me temo que pasa lo mismo. Sólo admite elfs... (aunque no estoy 100% seguro)  

* https://github.com/thoughtpolice/rv32-sail

Este otro funciona en el navegador... y tiene MUY BUENA PINTA... pero no permite cargar un .bin!!! o al menos no lo he encontrado!

* https://cpulator.01xz.net/

Siiii!!! Tiene una opción para cargar un fichero .bin en la memoria... y se puede desensamblar...
Joder.. este emulador es muy muy muy bueno!! De momento es el que voy a usar!!!!

Es una putada porque NO es opensource... vaya mierda....

* https://github.com/cnlohr/mini-rv32ima

Este emulador es buenísimo, y corre linux. En su momento lo he probado...PERO me da la sensación de que hay que pasarle un ELF... Tengo que probarlo. Le he dado a compilar pero parece que se está bajando las fuentes del kernel y lo está compilando!!!

```bash
obijuan@JANEL:~/Develop/mini-rv32ima$ make testdlimage
make -C mini-rv32ima testdlimage
make[1]: Entering directory '/home/obijuan/Develop/mini-rv32ima/mini-rv32ima'
./mini-rv32ima -f DownloadedImage
[    0.000000] Linux version 6.1.14 (cnlohr@cnlohr-1520) (riscv32-buildroot-linux-uclibc-gcc.br_real (Buildroot 2023.02-145-gf6c5488ad2) 12.2.0, GNU ld (GNU Binutils) 2.38) #4 Sat Mar 25 09:20:08 EDT 2023
[    0.000000] Machine model: riscv-minimal-nommu,qemu
[    0.000000] earlycon: uart8250 at MMIO 0x10000000 (options '1000000')
[    0.000000] printk: bootconsole [uart8250] enabled
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x0000000080000000-0x0000000083ffefff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080000000-0x0000000083ffefff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080000000-0x0000000083ffefff]
[    0.000000] riscv: base ISA extensions aim
[    0.000000] riscv: ELF capabilities aim
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 16255
[    0.000000] Kernel command line: earlycon=uart8250,mmio,0x10000000,1000000 console=ttyS0
[    0.000000] Dentry cache hash table entries: 8192 (order: 3, 32768 bytes, linear)
[    0.000000] Inode-cache hash table entries: 4096 (order: 2, 16384 bytes, linear)
[...]
[    0.094783] printk: bootconsole [uart8250] disabled
[    0.094783] printk: bootconsole [uart8250] disabled
``m[    0.098349] Freeing unused kernel image (initmem) memory: 1464K
[    0.098442] This architecture does not have kernel memory protection.
[    0.098530] Run /init as init process

Welcome to Buildroot
buildroot login: root
Jan  1 00:00:03 login[28]: root login on 'console'
~ # ls
coremark     duktapetest  fizzbuzz.js  hello_linux
~ # halt
~ # ls: /etc/init.d/S??*: No such file or directory
umount: devtmpfs busy - remounted read-only
umount: can't unmount /: Invalid argument
The system is going down NOW!
Sent SIGTERM to all processes
~ # [   67.412651] reboot: System halted
POWEROFF@0x000000000b6293da
make[1]: Leaving directory '/home/obijuan/Develop/mini-rv32ima/mini-rv32ima'
obijuan@JANEL:~/Develop/mini-rv32ima$
```

