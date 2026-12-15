# Linux level two

Arabic version: [لينكس المستوى التاني](https://github.com/ahmed-diaa1/linux-level-two)  

The second level after [linux from zero](https://github.com/ahmed-diaa1/linux-from-zero). That one taught you to move around the system; this one goes into the kernel, memory, disk and the numbers that move.  

## Who this is for

Someone who finished the first level or has the same background: they can move in a terminal and know what a process, a permission and a mount are, and they want the mechanism underneath the commands they type.  

## Chapters

- 1 [The kernel and the hardware](01-kernel.md): read the kernel version, the boot log, the mount options and the CPU count
- 2 [Memory](02-memory.md): tell free from available, read RSS and PSI, and know when swap is a problem
- 3 [A process from the inside](03-proc.md): read a process directory in proc and find its limits and its group
- 4 [Storage from the inside](04-storage-deep.md): read the mount options, measure disk activity, and find a deleted file still open
- 5 [High load](05-load.md): read load average correctly, read r, b and wa, and see what a program calls with strace

## How to use it

Read the whole chapter before the lab. Every lab is written out in full: the command, the output, and what that output proves. Where something could not run in my environment the chapter says so, and the real failure output is there too.  

## About the output

Every output here is real, from a machine I ran the exercises on. Your numbers will differ because your hardware differs, and what matters is the shape of the output and the meaning of each column, not that the numbers match.  

## After this level

Finish the five chapters and you can read a machine from the inside, and tell a CPU problem from a disk problem from a memory problem, which is what separates someone who reboots from someone who understands.  
