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
### Update - I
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

---
### Update - II
In FreeRTOS, the above problem was resolved by simply commenting out the culprit statement since it serves no purpose for the following reason:

- Vector table base address for Core-0 is default i.e. 0x0000_0000

However, **__this fix won't work in multicore__**.

---
## Issue - 2
It seems that Gem5 doesn't allow GIC to be configured in a way it is configured in FreeRTOS. FreeRTOS is important in this case since the GIC setup and handling routines in Qplus are derived from FreeRTOS port for Cortex-A9. The following warning is produced by Gem5 when GIC ISER (Interrupt Set Enable Register) is written:

```
warn: GIC N:N mode selected and not supported at this time
```

Then the following messages are repeatedly printed once the timer interrupt is enabled:

```
warn: Warning, power() function is quite slow for large exponents
warn: power() overflowed!
```

It seems that the system gets stuck at this point since gdb becomes unable to single-step. 

---
### Update - I
It seems that the source of the problem is the following statement:

```
*(portSYSTICK_CONTROL) = ( SYSTICK_PRESCALE << 8 ) | portSYSTICK_CTRL_ENABLE_PERIODIC_INTERRUPTS;

=> portSYSTICK_CONTROL = portSYSTICK_BASE + 0x08
                       = portPERIPH_BASE  + 0x600 + 0x08
                       = 0x1F00_0000      + 0x600 + 0x08
   L.H.S.              = *( (volatile unsigned long *) 0x1F00_0608)

=> SYSTICK_PRESCALE    = 99 (0x63)
=> R.H.S.              = (0x63 << 8) | 0x0000_0007
                       = 0x0000_6307

```

This statement does the following (**Reference - ARM Cortex-A9 TRM | Rev - r3p0 | Section - Timer Control Register**):

| Bits | Description |
| :--- | :--- |
| 8 - 15 | Sets the pre-scale factor for timer to : 99 |
| 2 | Enables the generation of interrupt (Vector : 29) upon timer expiry |
| 1 | Sets the timer mode to auto-reload i.e. timer is restored to the initial load value upon expiry |
| 0 | Enables the timer |

Before the execution of the statement under investigation, the load factor for the timer is set to the following value:

```
*(portSYSTICK_LOAD)   = (configCPU_CLOCK_HZ / configTICK_RATE_HZ ) - 1UL;

=> portSYSTICK_LOAD   = portSYSTICK_BASE + 0x00
                      = portPERIPH_BASE  + 0x600 + 0x00
                      = 0x1F00_0000      + 0x600 + 0x00
   L.H.S.             = *( (volatile unsigned long *) 0x1F00_0600

=> configTICK_RATE_HZ = 1000
   configCPU_CLOCK_HZ = 2000_000
   R.H.S.             = ( 2000_000 / 1000 ) - 1
                      = ( 2000 ) - 1
                      = 1999 (Timer Load Value)
```

According to Cortex-A9 TRM (**Section - 4.1.1**), the following equation governs the timer expiration:

```
Timer-Interval = ( (Prescalar-Value + 1) x (Load-Value + 1) ) / PERIPH_CLK

In our case:
=> Prescalar-Value = 99
=> Load-Value      = 1999
=> Periphal-Clock  = configCPU_CLOCK_HZ / 2 = 2000_000 / 2 = 1000_000

Timer-Interval     = ( (99 + 1) x (1999 + 1) ) / 1000_000
                   = ( 100 x 2000 ) / 1000_000
                   = 2 / 10
```

---
### Update - II
It seems that the IRQ does get fired when the timer expires. It was verified by performing the following experiment:

- Programmed the timer in single-shot mode
- Programmed the timer load factor as a multiple of Peripheral Clock (Significance?)
- Placed a break-point in the IRQ Handler
- Placed a break-point in the Timer ISR

Upon execution, both the break-points placed above get hit and the system wide OS tick count gets incremented. Gem5 still produces the warning mentioned earlier but it is produced only once.

---
### Status
Finally succeeded in running FreeRTOS on Gem5 with contex-switching and preemption (like in QEMU) after tweaking the timer parameters in such a way that the above mentioned warnings don't appear. 👍 

---
## Issue - 3
After making FreeRTOS on Gem5, the road map for making Qplus run is clear:
- Update the Qplus linker map such that vector table gets placed at the start of memory by default. This might be a little bit different from the FreeRTOS procedure since Qplus places the vector table at a random location inside the text region.
- Configure the SYSTICK timer and os tick granularity to make the kernel run inside Gem5 at a reasonable speed (Only for demonstration)

---
### Update - I
Linker map of Qplus was modified in the following [commit](https://github.com/dependableSW/SYNDICATE/commit/d3351081fd7557d8bb1e1a1828641b5b48cb538a).

**Summary of Commit**

- Declared the "start" section as containing word-length long code instructions
- Declared the global "__vector" in entry file and made it the entry-point in the linker script
- Placed the "__vector" table at the start of the "start" section
- Made the first-exception vector a jump to "_qplus_reset"; so that the kernel jumps to the reset handler upon reset exception
- Commented out the instructions to modify the vector table base-address inside the entry file
- Verified that the Qplus kernel still runs correctly inside QEMU after these changes
- Verified that Gem5 gets past the previous exception point while running Qplus after these changes

---
### Update - II
It seems that the kernel gets stuck during **qplus_partition_init ()** routine. However, upon further investigation, It was found that the kernel is busy zeroing out the memory during this period and the process is so slow that it seems stuck. Since memory zeroing is not required in simulated and emulated environment, these instructions were commented out in order to speed up the kernel execution.

---
### Update - III
Something in the routine **qplus_thread_init ()** is causing a bad-address access exception inside Gem5. This needs to be further investigated. It might be due to the reason that Qplus uses more memory (under the current setting) then it is allowed to use inside Gem5.

Upon further investigation, it was found that the problem was indeed arising because of accessing out-of-bound memory however it was because of a statement left over from "arndale" port in the function "qplus_context_create ()" routine. More precisely, the following statement was causing the exception:

> qplus_bsp_mem_pset(0x90150000); // for arndale

After commenting out the above statement, Qplus reached the point where timer interrupt is configured; a point where Gem5 starts producing the power-overflow warning.

---
### Update - IV
A number of changes had to be made in the timer configuration routine and also in the Qplus kernel configuration of major frame length, partition slot length and period and capacity of each thread in each partition; in order to make Qplus run inside Gem5 at a reasonable pace. This goal was accomplished, however the exact effect of the changes implemented in the timer configuration on the kernel scheduling has not been analyzed. 

All the changes made for this update have been [committed](https://github.com/dependableSW/SYNDICATE/commit/24c67cc5a99bf37413959f2b99c70695a6832c4d) to Qplus repository under the "devel" branch. Qplus is now fully functional on Gem5. 👍 