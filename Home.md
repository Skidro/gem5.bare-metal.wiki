### Gem5: Getting Started

**Build Command**: 
```
scons CPU_MODELS="AtomicSimpleCPU,O3CPU,TimingSimpleCPU" build/ARM/gem5.opt -j13
```
___
**Debug Build Command**: 
- To make Gem5 wait for debugger to attach before executing any simulated code, the following option should be configured:
```
file: src/sim/system.cc

int rgdb_wait = -1; (Default)
int rgdb_wait = 0;  (For Debugging)
```
- After configuring the above parameter, Gem5 can be built for deubgging using the following command:
```
scons CPU_MODELS="AtomicSimpleCPU,O3CPU,TimingSimpleCPU" build/ARM/gem5.debug -j13
```
___
**Run Command**: 
```
./build/ARM/gem5.opt ./config/example/fs.py --bare-metal --disk-image=<Path to any file - deprecated option> --kernel=<Path to kernel elf file> --machine-type=RealView_PBX --mem-size=256MB
```
___
**Debug Run Command**:
    
Run Gem5 using the following command:
```
./build/ARM/gem5.debug ./config/example/fs.py --bare-metal --disk-image=<Path to any file - deprecated option> --kernel=<Path to kernel elf file> --machine-type=RealView_PBX --mem-size=256MB
```

In order to connect gdb with Gem5, do the following:
- In a separate shell, execute the following command:
```
arm-none-eabi-gdb <kernel.elf>
```
- Inside gdb, execute the following commands (**Requires barrelfish-OS source code**):
```
set remote Z-packet on
set tdesc filename <barrel-fish-root>/tools/arm_gem5/arm-with-neon.xml
target remote localhost:7000
```
- If the above command is successful, gdb will be able to connect to the simulated code

___
>Issue: If Gem5 is built without the O3CPU, the execution using 'fs.py' fails. Need to figure out why that is the case