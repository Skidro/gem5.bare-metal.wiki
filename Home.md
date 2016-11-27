### Gem5: Getting Started

**Build Command**: 
```
scons CPU_MODELS="AtomicSimpleCPU,O3CPU,TimingSimpleCPU" build/ARM/gem5.opt -j13
```
___
**Debug Build Command**: 
```
scons CPU_MODELS="AtomicSimpleCPU,O3CPU,TimingSimpleCPU" build/ARM/gem5.debug -j13
```
___
**Run Command**: 
```
./build/ARM/gem5.opt ./config/example/fs.py --bare-metal --disk-image=<Path to any file - deprecated option> --kernel=<Path to kernel elf file> --machine-type=RealView_PBX --mem-size=256MB
```
___
>Issue: If Gem5 is built without the O3CPU, the execution using 'fs.py' fails. Need to figure out why that is the case