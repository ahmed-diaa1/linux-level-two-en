# 1 The kernel and the hardware: how the machine describes itself

The first level got you moving around the system. This level goes inside the things you were watching from outside.  

Start with the kernel. The kernel is the program that talks to the hardware, and you do not talk to it directly. You talk to programs and the kernel is the middleman.  

And that middleman leaves a trace, and every trace can be read.  

## Where to read about the kernel

Three sources. `uname` tells you the kernel version and architecture. `dmesg` reads the kernel log from the moment the machine booted. And `/proc` is an interface showing kernel state as if it were files.  

`/proc/cpuinfo` is not a file on disk. When you read it the kernel generates the text at that moment. Read it twice in a row and you get the same values because the CPU did not change, but the file itself does not exist on disk the way you are used to.  

## The lab

### Step 1: check the kernel version

```
uname -a
```

`-a` prints everything.  

Real output, on my box:  

```
Linux modal 7.3.4 #b3579eb2a926 SMP PREEMPT Wed Dec  2 23:41:21 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
```

Read the fields in order: the kernel name `Linux`, the machine name `modal`, the kernel version `7.3.4`, the build fingerprint, the build date, and the architecture `x86_64`.  

What this proves: that version decides which capabilities exist on your machine and which do not, so reading about a kernel feature starts with knowing your version.  

What will differ on your machine: the name, the date and the version.  

### Step 2: read the boot log

```
dmesg | head -3
```

`dmesg` reads the kernel ring buffer and `head -3` takes the first three lines.  

Real output:  

```
[    0.000000] Linux version 7.3.4 (runch@modal.com/careers) (gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0, GNU ld (GNU Binutils for Ubuntu) 2.42) #b3579eb2a926 SMP PREEMPT Wed Dec  2 23:41:21 UTC 2026
[    0.000000] Command line: console=hvc0 rootfstype=ext4 root=/dev/vda rw init=/__modal/runch-agent ip=172.20.179.58::172.20.0.1:255.255.0.0:modal:eth0:off clocksource=kvm-clock bonding.max_bonds=0 dummy.numdummies=0 ifb.numifbs=0 rootflags=prjquota memhp_default_state=online memory_hotplug.online_policy=auto-movable memory_hotplug.auto_movable_ratio=300 sysctl.vm.overcommit_memory=1 -- runch.memory_bursting
[    0.000000] BIOS-provided physical RAM map:
```

The number in brackets is seconds since boot, and the second line is the `Command line`, every setting the kernel started with.  

What this proves: that line carries things you would not learn anywhere else, like the root being on `/dev/vda` with `ext4`, and the machine being a virtual one because of `kvm-clock`.  

What will differ on your machine: the line is shorter or longer depending on your settings, and on real hardware the device names differ.  

### Step 3: see the CPU you are running on

```
grep -m1 'model name' /proc/cpuinfo
nproc
```

`-m1` prints the first match only, and `nproc` prints the number of CPUs available for use.  

Real output:  

```
model name	: Intel(R) Xeon(R) Platinum 8375C CPU @ 2.90GHz
```

```
1
```

What this proves: this machine has one CPU available, and that number matters in the last chapter on load, because `load average` is compared against the CPU count, not read as an absolute number.  

### Step 4: see how disks are mounted and with which options

```
mount | head -4
```

Real output:  

```
/dev/vda on / type ext4 (rw,noatime,discard,prjquota)
devtmpfs on /dev type devtmpfs (rw,relatime,size=493072k,nr_inodes=123268,mode=755)
proc on /proc type proc (rw,relatime)
sysfs on /sys type sysfs (rw,relatime)
```

The options sit in the brackets. `rw` is read and write, `noatime` stops the system recording the last read time and saves writes, and `discard` sends deletes to the SSD immediately.  

What this proves: those options are not details. They decide the disk's whole behaviour, and `noatime` is why the access times in `stat` are not updating on your machine.  

What will differ on your machine: the options by distribution, and `discard` is absent on spinning disks.  

### Step 5: read the hardware from inside

```
cat /proc/meminfo | head -3
cat /proc/loadavg
```

Real output:  

```
MemTotal:        2041292 kB
MemFree:         1596732 kB
MemAvailable:    1717364 kB
```

```
0.00 0.00 0.00 1/73 1253
```

The second line has three load numbers, then a fraction of runnable processes out of all processes, and the last number is the newest PID.  

What this proves: everything in `/proc` reads like an ordinary file, and most of the tools you will use later read from here in the end.  

## Wrong ideas

The kernel is not something you can read. Every tool you use reads from it, and you can read the same files it reads.  

An empty `dmesg` means there are no messages. Sometimes it is empty because reading it was closed off for security reasons, which is a setting and not a fault.  

## What will differ on your machine

The kernel version, the hardware and the mount options. What stays is the command you ask with.  

## Something that makes a difference

Before any deep diagnosis, record `uname -a`, `nproc` and `mount`. Those three say which system you are on, with how many CPUs, and with which options, and without them every number you see afterwards gets misread.  
