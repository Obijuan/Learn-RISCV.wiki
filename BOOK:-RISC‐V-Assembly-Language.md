![](https://github.com/Obijuan/Learn-RISCV/blob/main/Book-Dos-Reis/img/cover-image.png)  

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Capítulo 1: Numbering Systems](#cap%C3%ADtulo-1-numbering-systems)  

# Introducción

Experimentos, pruebas y ejercicios realizados del libro **RISC-V Assembly Language** de Anthony J. Dos Reis  
Las herramientas que proporciona están en esta carpeta: [rv](https://github.com/Obijuan/Learn-RISCV/tree/main/Book-Dos-Reis/rv)

# Capítulo 1: Numbering Systems

## Problema 1

Convertir los siguientes números binarios a **decimal**

* **010111110110111** = 8192 + 2048 + 1024 + 512 + 256 + 128 + 32 + 16 + 4 + 2 + 1 = **12215**

| Nº| 14  |  13| 12 | 11 | 10 | 9  | 8 | 7 | 6| 5| 4| 3| 2| 1| 0|
|---|-----|----|----|----|----|----|---|---|--|--|--|--|--|--|--|
| W |16384|8192|4096|2048|1024| 512|256|128|64|32|16| 8| 4| 2| 1|
|Bit| 0   | 1  | 0  | 1  | 1  |  1 | 1 |  1|0 |1 | 1| 0| 1| 1| 1|

* **011111111** = 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = **255**

| Nº| 8 | 7 | 6| 5| 4| 3| 2| 1| 0|
|---|---|---|--|--|--|--|--|--|--|
| W |256|128|64|32|16| 8| 4| 2| 1|
|Bit| 0 |  1|1 |1 | 1| 1| 1| 1| 1|

* **01000000000** = **512**

| Nº| 10 | 9  | 8 | 7 | 6| 5| 4| 3| 2| 1| 0|
|---|----|----|---|---|--|--|--|--|--|--|--|
| W |1024| 512|256|128|64|32|16| 8| 4| 2| 1|
|Bit| 0  |  1 | 0 | 0 |0 |0 | 0| 0| 0| 0| 0|

## Problema 2

Convertir los números anteriores de binario a **hexadecimal**

* **010111110110111** = **0x2FB7**

|010 | 1111 | 1011 | 0111 |
|----|------|------|------|
| 2  |   F  |  B   |  7   |

* **011111111** = **0x0FF**

| 0 | 1111 | 1111 |
|---|------|------|
| 0 |  F   |   F  |

* **01000000000** = **0x200**

| 010 | 0000 | 0000 |
|-----|------|------|
|  2  |  0   |   0  |

## Problema 3

Sumar 0x8000 (-32768) y 0xFFFF (-1). Representar el resultado en 16 bits. ¿Qué signo tiene? ¿Cual es el signo del resultado real? ¿Por qué hay discrepancia entre los resultados calculados y el verdadero?

* **Resultado calculado**: Hacemos una suma hexadecimal normal:

```
 8000
 FFFF
 ----
17FFF
```
El resultado tiene 17 bits. Como nos piden que se quede a 16 bits, el resultado calculado es **0x7FFF**

* **Resultado en binario**: 0111_1111_1111_1111
 
| 7   | F   | F    | F    |
|-----|-----|------|------|
|0111 |1111 | 1111 | 1111 |

* El resultado tiene  **signo positivo**

* El resultado real, si lo calculamos en decimal, sería: -32768 - 1 = -32769. Es decir, es un resultado negativo
* La discrepacia es debido a que hay un overflow. El número obtenido NO se puede representar en 16 bits, y por tanto el resultado es incorrecto

## Problema 4

¿Cuál es el rango de los números sin signo de 12 bits, y cuál es el rango de los números con signo de 12 bits?

* **Unsigned 12 bits**: Rango: 0 -> 4095
* **Signed 12 bits**: Rango: -2048 -> 2047 (1000_0000_0000 -> 0111_1111_1111)  

## Problema 5

Calcular el rango de los números en complemento a dos de **5 bits**, **9 bits** y **11 bits**

* **Signed 5 bits**: (1_0000 -> 0_1111): [-16, 15]  
* **Signed 9 bits**: (1_0000_0000 -> 0_1111_1111): [-256,255] 
* **Signed 11 bits**: (1_00_0000_0000 -> 0_11_1111_1111): [1024,1023]

## Problema 6

Convertir los siguientes números decimales a **binario** y **hexadecimal**: 1023, 1024, 1025, 255, 16

* **1023**. Lo calculamos manualmente: **11_1111_1111**. Hex: **0x3FF**

```
1023 | 2
 02  ----
  03  511 | 2
  [1] 11  -----
       11   255 | 2
       [1]  05  -----
             15   127 | 2
             [1]   07 -----
                   [1] 63 | 2
                       03  -----
                       [1] 31 | 2
                           11  ----
                           [1]   15 | 2
                                [1] -----
                                    7 | 2
                                   [1] -----
                                        3 | 2
                                       [1] -----
                                           1 | 2
                                          [1]  -----
                                               0
```   

* **1024**. Binario: **100_0000_0000**. Hexa: **0x400**

```
1024 | 2
 02  -----
  04   512 | 2
  [0]  11  ------
        12   256 | 2
        [0]  05  -----
              16  128 | 2
              [0]  08 ------
                   [0]  64 | 2
                        04 ------
                        [0]  32 | 2
                             12 ------
                             [0]  16 | 2
                                  [0]  -----
                                       8 | 2
                                     [0]  ----
                                          4  | 2
                                         [0] -----
                                              2 | 2
                                             [0] -----
                                                  1  | 2
                                                  [1] ------
                                                       0
```

* **1025**. Binario: **100_0000_0001**. Hex: **0x401**

```
1025 | 2
 02  ----
  05   512 | 2
  [1]  11  ----
        12   256 | 2
        [0]  05  -----
              16   128 | 2
              [0]   08 ------
                    [0]   64 | 2
                          [0] ------
                              32 | 2
                              12 -----
                              [0]  16 | 2
                                  [0]  -----
                                        8 | 2
                                       [0] -----
                                            4 | 2
                                           [0] ----
                                                2  |  2
                                                0  -----
                                                     1  |  2
                                                    [1]   -----
                                                          0
                                  
```

* **255**. Binario: **11111111**. Hex: **0xFF**

```
255 | 2
05  ------
 15   127 | 2
 [1]   07  ----
       [1]   63 | 2
             03  ----
             [1]   31 | 2
                   11 ----
                   [1]  15 | 2
                        [1] ----
                             7 | 2
                            [1] ----
                                 3 | 2
                                [1] -----
                                     1  | 2
                                    [1]    ----
                                          0
```

* **16**. Binario: **1_0000**. Hex: **0x10**

```
16 | 2
[0] -----
     8 | 2
    [0] ----
         4 | 2
        [0] -----
            2  | 2
           [0]  ----
                 1 | 2
                [1] ----
                     0
```

## Problema 7

Convertir los siguientes números en hexadecimal a **binario**: 5567, ABABAB, F03, 3579BDF, 2468ACE, FCC

* **0x5567**: 0101_0101_10110_0111

| 5    |   5   |    6   |    7   |
|------|-------|--------|--------|
| 0101 |  0101 |  0110  |  0111  |

* **0xABABAB**: 1010_1011_1010_1011_1010_1011

| A    |   B   |   A    |    B   |   A    |    B     |
|------|-------|--------|--------|--------|----------|
| 1010 | 1011  | 1010   |  1011  | 1010   |  1011    |

* **0xF03**: 1111_0000_0011

|  F   |   0   |   3    |
|------|-------|--------|
| 1111 | 0000  | 0011   |

* **0x3579BDF**: 0011_0101_0111_1001_1011_1101_111

| 3    |   5   |   7    |   9   |   B   |   D   |   F    |
|------|-------|--------|-------|-------|-------|--------|
| 0011 |  0101 |  0111  |  1001 |  1011 |  1101 | 1111   |

* **0x2468ACE**: 0010_0100_0110_1000_1010_1100_1110

| 2    |   4   |   6    |   8   |   A   |   C   |   E    |
|------|-------|--------|-------|-------|-------|--------|
| 0010 |  0100 | 0110   | 1000  | 1010  |  1100 | 1110   | 


* **0xFCC**: 1111_1100_1100

| F   |   C   |   C  |
|-----|-------|------|
| 1111| 1100  | 1100 | 

## Problema 8

Convierte los siguientes números en hexacedimal a **decimal**: A0, B0, C0, D0, E0, F0, 400, 10000

* **0xA0**: 16 * 10 + 0 = 160
* **0xB0**: 16 * 11 + 0 = 176
* **0xC0**: 16 * 12 + 0 = 192
* **0xD0**: 16 * 13 + 0 = 208
* **0xE0**: 16 * 14 + 0 = 224
* **0xF0**: 16 * 15 + 0 = 240
* **0x400**: 16*16*4 + 0 + 0 = 1024
* **0x10000**: 16*16*16*16*1 + 0 + 0 + 0 + 0 = 65536

## Problema 9

Sumar los siguientes números en binario. Dar la respuesta en binario y en hexadecimal

```
111111111111111
0111111111111111
0000101010101011
----------------
1000101010101010
```
* 1000_1010_1010_1010: 0x8AAA

```
11   111   111
0111000111000111
0010101010101010
----------------
1001110001110001
```

* 1001_1100_0111_0001: 0x9C71

```
 11111111111111
0011111111111111
0000000000000001
----------------
0100000000000000
```
* 0100_0000_0000_0000: 0x4000

## Problema 10

Restar los números anteriores

```
0111111111111111
0000101010101011
----------------
0111010101010100
```
* 0111_0101_0101_0100: 0x7554

```
         
0111000111000111
0010101010101010
   111  111    
----------------
0100011100011101
```

* 0100_0111_0001_1101: 0x471D

```
0011111111111111
0000000000000001
----------------
0011111111111110
```
* 0011_1111_1111_1110: 0x3FFE

## Problema 11

Sumar el siguiente par de números hexadecimales

```
11111111
0FFFFFFFF
000000001
---------
100000000
```

```
 996
 959
---
12EF
```

## Problema 12

Restar los números hexadecimales anteriores. Dar el resultado en hexadecimal y decimal

```
0FFFFFFFF
000000001
---------
0FFFFFFFE
```

| 8  |  7 | 6 | 5 | 4 | 3* | 2 | 1 | 0 |
|----|----|---|---|---|---|---|---|---|
| 0  | F  | F | F | F | F | F | F | E |

* **0FFFFFFFE**: (0 * 16**8) + (15 * 16**7) + (15 * 16**6) + (15 * 16**5) + (15 * 16**4) + (15 * 16**3) + (15 * 16**2) + (15 * 16**1) + (14) =  
4294967294

```
 996
 959
  1
 ---
 03D
```


| 2 | 1 | 0 |
|---|---|---|
| 0 | 3 | D |

* **03D**: (0 * 16**2) + (3 * 16**1) + (13) = 61

## Problema 13

Escribir el número decimal -73 en complemento a 2 de 16 bits

* Pasamos primero el número 73 a binario

```
73 | 2
13  ----
[1]   36  | 2
      16  ----
      [0]  18 | 2
           [0] ----
                9  | 2
               [1]  -----
                     4 | 2
                    [0]  -----
                         2 | 2
                        [0] ----
                             1 | 2
                            [1] ----
                                 0
```

* 73 = 100_1001
* Extendemos a 16 bits. 73 = 0000_0000_0100_1001
* Ahora complementamos todos los bits: 1111_1111_1011_0110
* Y sumamos 1:

```
1111_1111_1011_0110
0000_0000_0000_0001
-------------------
1111_1111_1011_0111
```

* -73 = 1111_1111_1011_0111

## Problema 14

Añadir el siguiente término de esta secuencia: 1000, 22, 20, 13, 12, 11, 10... ?

Este es un problema difícil. El primero problema que encontramos es..  ¿En qué base están expresados los números?. Normalmente suponemos que los números siempre están en la misma base. Según ese razonamiento, no pueden estar en binario. Podrían ser números decimales o hexadecimales...  Con este razonamiento no he llegado a ninguna conclusión

Sin embargo luego me he dado cuenta de que tal vez estén en bases diferentes. He supuesto que el primero estaba en base 2 (binario). Es el número 8. El siguiente número no puede estar en base 3... ¿Tal vez en base 3?. 

* 22 (en base 3) = 2 * 3**1 + 2 = 8. Obtenemos también el número 8... tal vez sea casualidad. Probamos con el siguiente
* 20 (en base 4) = 2 * 4**1 + 0 = 8. Otra vez el 8... 
* 13 (en base 5) = 1 * 5**1 + 3 = 8.  Esto no puede ser una casualidad...
* 12 (en base 6) = 1 * 6**1 + 2 = 8
* 10 (en base 7) = 1 * 7**1 + 0 = 8

Por tanto el siguiente número debería ser el 8 en base 8, que es el propio 8. Así que la respuesta es 8

La secuencia es:

* 8 (base 10) = 1000 (base 2), 22 (base 3), 20 (base 4), 13 (base 5), 12 (base 6), 11 (base 7), 10 (base 8), 8 (base 9) 

## Problema 15

Convertir 0.111 de binario a decimal

| Pos | 0 | -1 | -2  | -3    |
|-----|---|----|-----|-------|
| Peso| 1 | 0.5| 0.25| 0.125 |

* 0.111 = (0 * 2**0) + (1 * 2**-1) + (1 * 2**-2) + (1 * 2**-3) = 0.875

## Problema 16

Convertir 0.5 (decimal) a binario

Lo podemos hacer directamente descomponiendo 0.5 en potencias de 2: 0.5 = (0 * 2**0) + (1 * 2**-1) = 0.1 (binario)

## Problema 17 

Convertir 0.75 (decimal) a binario

Lo descomponemos en potencias de 2:

* 0.75 = 0.5 + 0.25 = (0 * 2**0) + (1 * 2 ** -1) + (1 * 2 ** -2) = 0.11 (binario)

## Problema 18

Convertir 0.1 (decimal) a binario

| Pos | 0 | -1 | -2  | -3    | -4     |
|-----|---|----|-----|-------|--------|
| Peso| 1 | 0.5| 0.25| 0.125 | 0.0625 |

Lo hago aplicando la cuenta de la vieja... Los 3 primeros dígitos tras el punto deben ser 0, para no superar la cantidad de 0.1:

* 0.0001 (bin) = 0.0625 (dec) < 0.1

Hay que sumar más términos para acercarnos a 0.1

* 0.00011 (bin) = (2 ** -4) + (2 ** -5) = 0.09375 < 0.1

Añadimos otro término más:

* 0.000111 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -6) = 0.109375 > 0.1. ¡Nos pasamos! Por tanto ese dígito es 0

* 0.000110 (bin) = (2 ** -4) + (2 ** -5) = 0.09375 < 0.1

Añadimos otro término más:

* 0.0001101 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -7) = 0.1015625 > 0.1. ¡Nos pasamos! Por tanto ese bit es 0

* 0.0001100 (bin) = (2 ** -4) + (2 ** -5) = 0.09375 < 0.1

Añadimos otro término más:

* 0.00011001 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -8) = 0.09765625 < 0.1

Añadimos otro término más:

* 0.000110011 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -8) + (2 ** -9) = 0.099609375 < 0.1

Añadimos otro término más:

* 0.0001100111 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -8) + (2 ** -9) + (2** -10) = 0.1005859375 > 0.1. ¡Nos pasamos! Por tanto ese bit es 0
* 0.0001100110 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -8) + (2 ** -9) = 0.099609375 < 0.1

Añadimos otro término más:
* 0.00011001101 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -8) + (2 ** -9) + (2 ** -11) = 0.10009765625 > 0.1. ¡Nos pasamos! Por tanto ese bit es 0
* 0.00011001100 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -8) + (2 ** -9) = 0.099609375 < 0.1  

Añadimos otro término más:
* 0.000110011001 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -8) + (2 ** -9) + (2 ** -12) = 0.099853515625 < 0.1  
* 0.0001100110011 (bin) = (2 ** -4) + (2 ** -5) + (2 ** -8) + (2 ** -9) + (2 ** -12) + (2**-13) = 0.0999755859375 < 0.1 

La respuesta es: 0.1 (dec) = 0.0001100110011.... (bin). Lo podemos aproximar todo lo que queramos... pero parece que nunca llegaremos al resultado exacto!!

## Problema 19

Convertir los siguientes números en octal (base 8) a decimal: 123, 777, 100

* 123 (octal) = (1 * 8**2) + (2 * 8**1) + (3) =  83
* 777 (octal) = (7 * 8**2) + (7 * 8**1) + (7) = 511
* 100 (octal) = (1 * 8**2) = 16

## Problema 20

Convertir los siguientes números en base 9 a octal (base 8): 123, 777, 100

La conversión la hacemos en dos partes. Primero pasamos a decimal, y luego a octal

* 123 (base 9) = (1 * 9**2) + (2 * 9**1) + (3) = 102 = 146 (base 8)

```
102 | 8
 22 |-----
 [6]   12 | 8
       [4] -----
            1  | 8
           [1] -----
                 0
```

* 777 (base 9) = (7 * 9**2) + (7 * 9**1) + (7) = 637 = 1175 (base 8)

```
637 | 8
 77 -----
 [5]   79 | 8
       [7] ----
            9  | 8
           [1] ----
                1 | 8
               [1] ---
                    0
```

* 100 (base 9) = (1 * 9**2) = 18 = 22 (Base 8)

```
18  | 8
[2]  ----
     2 | 8
    [2] ----
         0
```

