## Issue - 1
    
Gem5 doesn't seem to be able to handle the **mcr** instruction. This behavior has been observed both with qplus as well as FreeRTOS; albeit a little bit differently. In FreeRTOS, **mcr** is executed via inline assembly from c-source and Gem5 crashes immediately when that instruction is executed. In case of qplus, the **mcr** instruction is encountered in the **entry.S** routine. When this instruction is executed in Gem5, the code apparently jumps a couple of instructions back and then the instruction is tried again; creating an infinite loop.
    
- Figure out what **mcr** does and if it can be avoided
- Send an email on Gem5 mailing list about the issue