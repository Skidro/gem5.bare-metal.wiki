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
    
      > mcr     p15 ...
    
      From ARM documentation, it seems that p15 coprocessor generally handles the memory sub-system (MMU etc.) and system configuration and control.
- Send an email on Gem5 mailing list about the issue

---
## Update
After further debugging, I have found out that not every **mcr** instruction causes Gem5 to behave abruptly. The particular **mcr** instruction which makes Gem5 malfunction in Qplus is the following:
    
> mcr     p15, 0, r2, c12, c0, 0

From [ARM documentation] (http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0388e/CIHHCFFD.html), it appears that the above instruction performs the following operation:
    
> With **MCR** using co-processor 15, when opcode1 and opcode are **0**, CRn is **C12** and CRm is **C0**, the address stored in Rt is used as **Vector Table Base Address**.

With this information in hand, we can say that Gem5 crashes when host OS tries to modify the default **Vector Table Base Address**.

The same scenario occurs with FreeRTOS. In FreeRTOS, the instruction which causes the crash is the following:
```
	__asm volatile(
			" mcr p15, 0, %[vbar], c12, c0, 0 			\n"
			: : [vbar] "r" (pulDest) :
			);
```
which also tries to modify the **Vector Table Base Address**.