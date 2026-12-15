# 3 A process from the inside: one directory per process

Every process has a directory in `/proc` named after its number, and that directory is not real files. It is an interface showing the process state at that moment.  

Inside you find everything about it: its state, its memory, its thread count and the files it has open.  

## The lab

### Step 1: read a process's state

```
grep -E 'Name|State|VmRSS|Threads|FDSize' /proc/1/status
```

`grep` filters the lines carrying those names.  

Real output:  

```
Name:	runch-agent
State:	S (sleeping)
FDSize:	64
VmRSS:	    2532 kB
Threads:	5
```

`FDSize` is the number of entries reserved in the file table, and `Threads` is the number of threads inside the one process.  

What this proves: a process is not one thing, it is a set of threads working inside the same memory.  

What will differ on your machine: the numbers, and `State` may be `R` or `D` depending on what it is doing.  

### Step 2: try reading the files of a process that is not yours

```
ls /proc/1/fd | wc -l
```

Real output:  

```
ls: cannot open directory '/proc/1/fd': Permission denied
0
```

The refusal is deliberate. The `fd` directory holds links to every file the process has open, and reading it means you can see everything the process touches, so the system closes it to anyone but the owner.  

What this proves: `/proc` is a very powerful interface, which is exactly why it is protected rather than open.  

As root you would see the open file count, and that number exposes file leaks in programs that open and never close.  

### Step 3: find the limits of a process

```
ulimit -n
ulimit -a | head -5
```

`ulimit -n` prints the maximum open files for the current session.  

Real output:  

```
1024
```

```
real-time non-blocking time  (microseconds, -R) unlimited
core file size              (blocks, -c) 0
data seg size               (kbytes, -d) unlimited
scheduling priority                 (-e) 0
file size                   (blocks, -f) unlimited
```

What this proves: 1024 open files is the ceiling for this session, and a program needing more fails with `Too many open files` while you wonder why. That is one of the most common failures on servers handling many connections.  

What will differ on your machine: the number. Many servers set it to 65535.  

### Step 4: see which group the process belongs to

```
cat /proc/self/cgroup
```

Real output:  

```
0::/
```

What this proves: this process is not inside any limited group. Inside a container you would see a path carrying the group name.  

Now try the limit:  

```
cat /sys/fs/cgroup/memory.max
```

Real output:  

```
cat: /sys/fs/cgroup/memory.max: No such file or directory
```

What this proves: my cgroup version is not the full v2, and the file is missing so no memory limit is imposed.  

What you do on a system with cgroup v2: that file gives the maximum memory for the group, and a program exceeding it gets killed by the kernel, which is the **OOM kill**.  

## Wrong ideas

`/proc` is an ordinary directory holding files. It is an interface, and copying a file out of it gives you a snapshot of one moment.  

The open file count is the number of files on disk. It is the number of open entries, which includes sockets, pipes and devices, not only files.  

## What will differ on your machine

The numbers and process names. The rule stays: every process has a directory named after its number.  

## Something that makes a difference

When a program fails with `Too many open files`, check `ulimit -n` first and then the actual open count. The gap between the two tells you whether the ceiling is low or the program is leaking files.  
