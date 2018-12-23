### Registers

General-purpose registers - there are 16 general-purpose registers - rax, rbx, rcx, rdx, rbp, rsp, rsi, rdi, r8, r9, r10, r11, r12, r13, r14, r15


*   `data`\- section is used for declaring initialized data or constants
*   `bss`\- section is used for declaring non initialized variables
*   `text`\- section is used for code



*   `rdi`\- first argument
*   `rsi`\- second argument
*   `rdx`\- third argument
*   `rcx`\- fourth argument
*   `r8`\- fifth argument
*   `r9`\- sixth

The first six integer or pointer arguments are passed in registers RDI, RSI, RDX, RCX, R8, R9 (R10 is used as a static chain pointer in case of nested functions.

RAX is used as the return value from a funtion.

Preserved registers 
RBX, RBP, and R12–R15

All other registers must be saved by the caller if it wishes to preserve their values

## Operations 

*   `ADD`\- integer add
*   `SUB`\- substract
*   `MUL`\- unsigned multiply
*   `IMUL`\- signed multiply
*   `DIV`\- unsigned divide
*   `IDIV`\- signed divide
*   `INC`\- increment
*   `DEC`\- decrement
*   `NEG`\- negate

The initial number must be stored in rax. rax can be multiplied by a value in any of the other registers. The result will be stored in rdx:rax.


## Data Types

The fundamental data types are bytes, words, doublewords, quadwords, and double quadwords. 
* `byte` is eight bits
* `word` is 2 bytes
* `doubleword` is 4 bytes
* `quadword` is 8 bytes
* `double quadword` is 16 bytes (128 bits).


# GDB 
 display (char *) $ecx
 undisplay 2
