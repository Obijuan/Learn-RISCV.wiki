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

