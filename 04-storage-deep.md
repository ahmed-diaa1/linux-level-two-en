# 4 Storage from the inside: options and moving numbers

The first level gave you `df` and `du` and the difference between them. Here we go into the options and the numbers that move.  

A disk does not write at the same speed all the time, and there are moments when it is busier than the CPU. That difference is what you feel on a slow machine.  

## The lab

### Step 1: read the mount options

```
mount | head -2
```

Real output:  

```
/dev/vda on / type ext4 (rw,noatime,discard,prjquota)
devtmpfs on /dev type devtmpfs (rw,relatime,size=493072k,nr_inodes=123268,mode=755)
```

What this proves: `noatime` stops the last read time being recorded and `discard` sends deletes to the disk immediately.  

Another option worth knowing is `ro`. On a disk it means read only, and if the system suddenly goes read only then the disk hit a problem and was remounted to protect the data.  

### Step 2: measure disk activity

```
iostat 2>&1 | head -8
```

Real output:  

```
Linux 7.3.4 (modal) 	12/15/26 	_x86_64_	(1 CPU)

avg-cpu:  %user   %nice %system %iowait  %steal   %idle
           0.26    0.01    0.27    0.31    0.08   99.07

Device             tps    kB_read/s    kB_wrtn/s    kB_dscd/s    kB_read    kB_wrtn    kB_dscd
vda              24.94       335.89        22.56       404.40     193424      12992     232880
```

`tps` is operations per second on the disk, `kB_dscd/s` is data discarded, and `%iowait` is the share of time the CPU waited for the disk.  

What this proves: the disk runs 25 operations per second with half a percent of waiting.  

If `%iowait` goes above 20 alongside a high `load average`, the problem is the disk and not the CPU, and that is the most important conclusion in diagnosing slow machines.  

What will differ on your machine: the device names and the numbers.  

### Step 3: look for deleted files still held open

```
lsof +L1 2>/dev/null | head -3
```

`+L1` lists files whose link count is below one, meaning they were removed from the tree while a process still holds them.  

Real output:  

```
```

No lines.  

What this proves: no deleted file is still open on this machine right now, and if there were one you would get a line with the process name and the file size.  

That state is the most common reason space does not come back after a delete. The delete removed the name, the process still holds the file, and the space returns when the process closes it or stops.  

### Step 4: understand how deletes meet the disk

On a spinning disk a delete only removes the name and the data stays until overwritten. On an SSD there is `TRIM`, which tells the disk those blocks are free.  

You saw `discard` in the options above, which sends that command with every delete. The other way is running `fstrim` on a schedule instead of sending continuously.  

What this proves: one mount option changes the disk's whole behaviour and performance, and knowing it is the difference between a disk that lasts years and one that dies early.  

## Wrong ideas

A slow disk means a broken disk. Sometimes the disk is fast and the program writes far too much, and `sar` and `iostat` separate the two cases.  

Free space means the disk is actually free. If `lsof +L1` has lines, space is held by files with no name.  

## What will differ on your machine

The mount options and the device names. What stays is the columns you read.  

## Something that makes a difference

Before you call a disk broken, look at `%iowait`, `tps` and `lsof +L1`. Together they say whether the disk is busy, full, or holding files that were deleted.  
