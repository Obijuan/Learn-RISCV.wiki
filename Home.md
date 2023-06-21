# Log

## 2023-06-21

Para migrar el proyecto del RiscvForth a un Riscv Real tengo que implementar rutinas que sustituyan las llamadas al sistema del Rars... Especialmente las llamadas al sistema de lectura de cadenas e impresión en la consola

Para ello voy a investigar y estudiar la herramienta "Keyboard and display MMIO emultaor" que viene con el RARs

Ya tengo un programa simple para imprimir caracteres (`01-transiter.s`). Las funciones de la UART están en el fichero `uart.s`

Para ponerlo en marcha hay que arrancar la herramienta del Keyboard and dipslay MMIO emulator. Ensamblar el programa, pinchar RESET en el emulador (NO EN EL RARS) y ejecutar. En la consola del emulador se mosgtrara el mensaje `HI`

Listo! Ya tengo la función de impresión implementada!  (`02-print.s`)

Funcion de lectura funcionando!! (`03-key.s`)




