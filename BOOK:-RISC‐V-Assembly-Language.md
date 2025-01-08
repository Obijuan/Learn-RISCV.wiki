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


