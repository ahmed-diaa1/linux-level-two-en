# 5 High load: the number and what is behind it

`load average` is the most famous number in Linux and the most misread.  

The number is the average count of processes waiting to run, not a percentage of CPU use.  

That difference matters, because ten processes waiting on the disk produce a load of 10 while using no CPU at all.  

## Three numbers

```
cat /proc/loadavg
```

Real output:  

```
0.00 0.00 0.00 1/73 1253
```

The three numbers are the average load over one minute, five minutes and fifteen minutes, and the fraction after them is runnable processes out of all processes.  

The rule for comparing: load is compared against the CPU count. A machine with one CPU at load 1 is fully busy, and the same load on four CPUs is a quarter busy.  

Real output for the CPU count on my box:  

```
1
```

What this proves: any number above 1 on this machine means a queue.  

## The lab

### Step 1: read the right columns

```
vmstat 1 3
```

Real output:  

```
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 1596732  90020 268312    0    0   308    21  173  178  0  0 99  0  0
 0  0      0 1596732  90020 268320    0    0     0     0  134  134  0  0 100  0  0
```

`r` is runnable processes, `b` is processes blocked on the disk, `wa` is the share of time the CPU waited, and `id` is idle time.  

What this proves: `r` is the load that matters to you, while `b` and `wa` say the cause is the disk.  

### Step 2: see the pressure from the system side

```
cat /proc/pressure/cpu
cat /proc/pressure/io
```

Real output:  

```
some avg10=0.00 avg60=0.00 avg300=0.00 total=739278
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

```
some avg10=0.00 avg60=0.00 avg300=0.06 total=2005811
full avg10=0.00 avg60=0.00 avg300=0.06 total=1940655
```

What this proves: the CPU is not under pressure and the disk carries a little.  

The difference between `some` and `full` is that `some` means some processes stalled while `full` means all of them stalled at once, and the second is the dangerous one.  

### Step 3: find out who is actually consuming

```
ps -eo pid,user,pcpu,pmem,stat,comm --sort=-pcpu | head -5
```

Real output:  

```
   PID USER     %CPU %MEM STAT COMMAND
    11 root      0.1  0.0 I    kworker/0:1-events_freezable
     1 root      0.0  0.1 S    runch-agent
     2 root      0.0  0.0 S    kthreadd
```

What this proves: nothing is eating the CPU, and the `I` state on the first line is a kernel thread.  

Find a process you do not recognise burning the CPU at the top and you have something worth investigating, not just slowness.  

### Step 4: read the calls the program makes

```
strace -c -f ls /tmp >/dev/null 2>/tmp/st.txt
head -5 /tmp/st.txt
```

`-c` collects a summary instead of printing every call, and `-f` follows child processes.  

Real output:  

```
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
  0.00    0.000000           0         5           read
  0.00    0.000000           0         1           write
  0.00    0.000000           0         8           close
  0.00    0.000000           0        17           mmap
```

What this proves: that simple command called `read` five times and `mmap` seventeen times. A slow program shows one call repeated with large numbers, and that is what tells you where the time goes inside the program itself.  

What will differ on your machine: the numbers and the call counts, and sometimes `strace` refuses on processes that are not yours.  

## Wrong ideas

High load means the CPU is busy. Load counts the waiting, and processes waiting on the disk go into the number.  

A slow machine needs a faster CPU. It may need a faster disk or more memory, and the numbers say which.  

## What will differ on your machine

Every number. What stays is comparing load against the CPU count and reading `r`, `b` and `wa` before any conclusion.  

## Something that makes a difference

The difference between a diagnosis in a minute and one in an hour is reading `r`, `b`, `wa` and `si` together. Each one alone misleads you, and the four together draw the whole picture.  
