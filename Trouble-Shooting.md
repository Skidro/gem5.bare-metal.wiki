## Issue - 1
    
Gem5 doesn't seem to be able to handle the **mcr** instruction. This behavior has been observed both with qplus as well as FreeRTOS; albeit a little bit differently. In FreeRTOS, **mcr** is executed via inline assembly from c-source and Gem5 crashes immediately when that instruction is executed. In case of qplus, the **mcr** instruction is encountered in the **entry.S** routine. When this instruction is executed in Gem5, the code apparently jumps a couple of instructions back and then the instruction is tried again; creating an infinite loop.
    
- Figure out what **mcr** does and if it can be avoided
```    
mcr instruction is used in ARM for moving data to co-processor. The decoding of this instruction is presented below:
MCR{cond} coproc, #opcode1, Rt, CRn, CRm{, #opcode2}
where:
cond
is an optional condition code.
coproc
is the name of the coprocessor the instruction is for. The standard name is pn, where n is an integer in the range 0 to 15.
opcode1
is a 3-bit coprocessor-specific opcode.
opcode2
is an optional 3-bit coprocessor-specific opcode.
Rt
is an ARM source register. Rt must not be PC.
CRn, CRm
are coprocessor registers.
```
- The particular instruction which is causing problem to Gem5 is the following (**From Qplus**):
    
      > mcr     p15, 4, r1, c1, c0, 0
    
      From ARM documentation, it seems that p15 coprocessor handles the memory sub-system (MMU etc.)
- Send an email on Gem5 mailing list about the issue