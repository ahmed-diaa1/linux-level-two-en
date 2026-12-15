# 2 Memory: the number that scares people

The question of how much memory is free has two answers: one that scares you and one that is right, and the difference between them is the most common confusion in Linux.  

Memory in Linux is not emptied when it runs out. The system uses part of it as a cache for files, and that part is released the moment a program needs it.  

Which is why the column named `free` is not the answer. The column named `available` is.  

## RSS and VSZ

Every process has memory numbers:  

| Number | Meaning |
|---|---|
| `VSZ` | the size it reserved in the address space |
| `RSS` | the size actually resident in memory right now |

`VSZ` grows fast and lies, because a process reserves a large space and sometimes never uses it. `RSS` is what takes real memory.  

## The lab

### Step 1: read memory from the original file

```
head -5 /proc/meminfo
```

Real output:  

```
MemTotal:        2041292 kB
MemFree:         1596732 kB
MemAvailable:    1717364 kB
Buffers:           90020 kB
Cached:           138752 kB
```

The gap between `MemFree` and `MemAvailable` is about 120 megabytes, and that is memory the system can release when it needs it.  

What this proves: some memory is reserved but not actually in use, and the system knows how to give it back.  

### Step 2: read it with the tool that adds it up

```
free -h
```

Real output:  

```
               total        used        free      shared  buff/cache   available
Mem:           1.9Gi        74Mi       1.5Gi       0.0Ki       362Mi       1.6Gi
Swap:             0B         0B          0B
```

Read the last column, `available`. That is what you answer the question with.  

What this proves: `free` says 1.5 gigabytes while `available` says 1.6, and the difference comes from part of the cache being counted correctly in the other column.  

What will differ on your machine: the numbers, and whether swap exists at all.  

### Step 3: watch memory change over time

```
vmstat 1 3
```

`vmstat` prints a reading every interval, `1` means every second, `3` means three readings.  

Real output, the last two lines:  

```
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 1596732  90020 268312    0    0   308    21  173  178  0  0 99  0  0
 0  0      0 1596732  90020 268320    0    0     0     0  134  134  0  0 100  0  0
```

`si` is reading from swap and `so` is writing to swap, and both are zero here.  

What this proves: if `si` and `so` stay high over time, memory is not enough and the machine is using the disk as memory, which is the worst thing that can happen to performance.  

### Step 4: see the real pressure on memory

```
cat /proc/pressure/memory
```

Real output, on my box:  

```
some avg10=0.00 avg60=0.00 avg300=0.00 total=0
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

Those numbers are **PSI**, the share of time processes were stalled for a missing resource, and here they are all zero.  

What this proves: this number is more accurate than `free` because it measures impact rather than quantity. Memory genuinely short shows `some` or `full` climbing.  

Now try the disk:  

```
cat /proc/pressure/io
```

Real output:  

```
some avg10=0.00 avg60=0.00 avg300=0.06 total=2005811
full avg10=0.00 avg60=0.00 avg300=0.06 total=1940655
```

What this proves: the disk carries a little pressure, not memory, and looking at `free` alone would never have shown that.  

### Step 5: find out what is really eating memory

```
ps -eo pid,user,rss,vsz,comm --sort=-rss | head -5
```

Real output:  

```
   PID USER       RSS    VSZ COMMAND
     1 root      2532 719084 runch-agent
    11 root         0      0 kworker/0:1-events_freezable
     2 root         0      0 kthreadd
```

`RSS` is in kilobytes, and the gap between 2532 and 719084 on the first line is the gap between RSS and VSZ.  

What this proves: the process reserved 700 megabytes of address space and uses 2.5 megabytes. Looking at VSZ you would have concluded memory was exhausted.  

## Wrong ideas

Low free memory means a problem. `free` is low because the cache holds the rest, and the cache is released when someone needs it.  

More swap is bad. Swap is not bad, running on it constantly is bad, and continuous reading and writing there is what kills performance.  

## What will differ on your machine

The numbers and whether swap exists. What stays is that `available` is the number you decide with.  

## Something that makes a difference

When someone says the machine is eating memory, take `free -h`, `cat /proc/pressure/memory` and `ps --sort=-rss`. Together they say whether memory is really the problem or the machine is complaining about something else.  
