Image: BR6278AC_Edimax_1.02_GPL_upg.bin

## Missing filesystem

```
MT7620 # bootm
## Booting image at 82000000 ...
Magic number at 0x82000000 
   Image Name:   Linux Kernel Image
   Image Type:   MIPS Linux Kernel Image (lzma compressed)
   Data Size:    6668204 Bytes =  6.4 MB
   Load Address: 80000000
   Entry Point:  8000c2f0
   Uncompressing Kernel Image ... OK
No initrd
## Transferring control to Linux (at address 8000c2f0) ...
## Giving linux memsize in MB, 64

Starting kernel ...


LINUX started...

 THIS IS ASIC
Linux version 2.6.36 (root@) (gcc version 3.4.2) #1 Wed Feb 1 16:49:23 UTC 2023

 The CPU feqenuce set to 580 MHz

 MIPS CPU sleep mode enabled.
 PCIE: bypass PCIe DLL.
 PCIE: Elastic buffer control: Addr:0x68 -> 0xB4
 disable all power about PCIe
CPU revision is: 00019650 (MIPS 24Kc)
Software DMA cache coherency
Determined physical RAM map:
 memory: 04000000 @ 00000000 (usable)
Zone PFN ranges:
  Normal   0x00000000 -> 0x00004000
Movable zone start PFN for each node
early_node_map[1] active PFN ranges
    0: 0x00000000 -> 0x00004000
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 16256
Kernel command line: console=ttyS1,57600n8 root=/dev/mtdblock5 console=ttyS0
PID hash table entries: 256 (order: -2, 1024 bytes)
Dentry cache hash table entries: 8192 (order: 3, 32768 bytes)
Inode-cache hash table entries: 4096 (order: 2, 16384 bytes)
Primary instruction cache 64kB, VIPT, , 4-waylinesize 32 bytes.
Primary data cache 32kB, 4-way, PIPT, no aliases, linesize 32 bytes
Writing ErrCtl register=0002d7f0
Readback ErrCtl register=0002d7f0
Memory: 61984k/65536k available (2171k kernel code, 3552k reserved, 368k data, 164k init, 0k highmem)
NR_IRQS:128
console [ttyS1] enabled
Calibrating delay loop... 386.04 BogoMIPS (lpj=772096)
pid_max: default: 32768 minimum: 301
Mount-cache hash table entries: 512
NET: Registered protocol family 16
RALINK_GPIOMODE = 1ab11d
RALINK_GPIOMODE = 18b11d
PPLL_CFG1=0xe4c000
MT7620 PPLL lock
PPLL_DRV =0x80080504
start PCIe register access
RALINK_RSTCTRL = 2400000
RALINK_CLKCFG1 = 75afffc0

*************** MT7620 PCIe RC mode *************
PCIE0 enabled
init_rt2880pci done
bio: create slab <bio-0> at 0
vgaarb: loaded
pci 0000:00:00.0: BAR 0: can't assign mem (size 0x80000000)
pci 0000:00:00.0: BAR 8: assigned [mem 0x20000000-0x201fffff]
pci 0000:00:00.0: BAR 1: assigned [mem 0x20200000-0x2020ffff]
pci 0000:00:00.0: BAR 1: set to [mem 0x20200000-0x2020ffff] (PCI address [0x20200000-0x2020ffff]
pci 0000:01:00.0: BAR 0: assigned [mem 0x20000000-0x200fffff]
pci 0000:01:00.0: BAR 0: set to [mem 0x20000000-0x200fffff] (PCI address [0x20000000-0x200fffff]
pci 0000:01:00.1: BAR 0: assigned [mem 0x20100000-0x201fffff]
pci 0000:01:00.1: BAR 0: set to [mem 0x20100000-0x201fffff] (PCI address [0x20100000-0x201fffff]
pci 0000:00:00.0: PCI bridge to [bus 01-01]
pci 0000:00:00.0:   bridge window [io  disabled]
pci 0000:00:00.0:   bridge window [mem 0x20000000-0x201fffff]
pci 0000:00:00.0:   bridge window [mem pref disabled]
BAR0 at slot 0 = 0
bus=0x0, slot = 0x0
res[0]->start = 0
res[0]->end = 0
res[1]->start = 20200000
res[1]->end = 2020ffff
res[2]->start = 0
res[2]->end = 0
res[3]->start = 0
res[3]->end = 0
res[4]->start = 0
res[4]->end = 0
res[5]->start = 0
res[5]->end = 0
bus=0x1, slot = 0x0
res[0]->start = 20000000
res[0]->end = 200fffff
res[1]->start = 0
res[1]->end = 0
res[2]->start = 0
res[2]->end = 0
res[3]->start = 0
res[3]->end = 0
res[4]->start = 0
res[4]->end = 0
res[5]->start = 0
res[5]->end = 0
bus=0x1, slot = 0x0
res[0]->start = 20100000
res[0]->end = 201fffff
res[1]->start = 0
res[1]->end = 0
res[2]->start = 0
res[2]->end = 0
res[3]->start = 0
res[3]->end = 0
res[4]->start = 0
res[4]->end = 0
res[5]->start = 0
res[5]->end = 0
Switching to clocksource Ralink Systick timer
NET: Registered protocol family 2
IP route cache hash table entries: 1024 (order: 0, 4096 bytes)
TCP established hash table entries: 2048 (order: 2, 16384 bytes)
TCP bind hash table entries: 2048 (order: 1, 8192 bytes)
TCP: Hash tables configured (established 2048 bind 2048)
TCP reno registered
UDP hash table entries: 256 (order: 0, 4096 bytes)
UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
NET: Registered protocol family 1
Load Ralink Timer0 Module
Load Ralink Timer1 Module
squashfs: version 4.0 (2009/01/31) Phillip Lougher
msgmni has been set to 121
io scheduler noop registered (default)
Init GPIO Interrupt
***********Init LED Driver Finishing*****************
Ralink_gpio_init_irq 
LED & GPIO & LAN Status Driver LED_VERSION 
Serial: 8250/16550 driver, 2 ports, IRQ sharing disabled
serial8250: ttyS0 at MMIO 0x10000500 (irq = 37) is a 16550A
serial8250: ttyS1 at MMIO 0x10000c00 (irq = 12) is a 16550A
brd: module loaded
deice id : ef 40 18 0 0 (40180000)
W25Q128BV(ef 40180000) (16384 Kbytes)
mtd .name = raspi, .size = 0x01000000 (0M) .erasesize = 0x00000010 (0K) .numeraseregions = 65536
Creating 8 MTD partitions on "raspi":
0x000000000000-0x000000030000 : "Bootloader"
0x000000030000-0x000000040000 : "Config"
0x000000040000-0x000000050000 : "Factory"
0x000000050000-0x000000070000 : "Cimage"
0x000000070000-0x000000190000 : "Kernel"
0x000000190000-0x000000fe0000 : "RootFS"
0x000000070000-0x000000fe0000 : "Uimage"
0x000000fe0000-0x000001000000 : "FreeSpace"
rdm_major = 240
SMACCR1 -- : 0x000074da
SMACCR0 -- : 0x38c6922c
Ralink APSoC Ethernet Driver Initilization. v3.0  256 rx/tx descriptors allocated, mtu = 1500!
SMACCR1 -- : 0x000074da
SMACCR0 -- : 0x38c6922c
PROC INIT OK!
PPP generic driver version 2.4.2
NET: Registered protocol family 24
PPTP driver version 0.8.5
tun: Universal TUN/TAP device driver, 1.6
tun: (C) 1999-2004 Max Krasnyansky <maxk@qualcomm.com>
Ralink APSoC Hardware Watchdog Timer
u32 classifier
    Performance counters on
Netfilter messages via NETLINK v0.30.
nf_conntrack version 0.5.0 (968 buckets, 3872 max)
ctnetlink v0.93: registering with nfnetlink.
matchsize=264
xt_time: kernel timezone is -0000
GRE over IPv4 demultiplexor driver
gre: can't add protocol
ip_tables: (C) 2000-2006 Netfilter Core Team, Type=Linux
TCP cubic registered
NET: Registered protocol family 17
L2TP core driver, V2.0
PPPoL2TP kernel driver, V2.0
L2TP IP encapsulation support (L2TPv3)
L2TP netlink interface
L2TP ethernet pseudowire support (L2TPv3)
802.1Q VLAN Support v1.8 Ben Greear <greearb@candelatech.com>
All bugs added by David S. Miller <davem@redhat.com>
List of all partitions:
1f00             192 mtdblock0 (driver?)
1f01              64 mtdblock1 (driver?)
1f02              64 mtdblock2 (driver?)
1f03             128 mtdblock3 (driver?)
1f04            1152 mtdblock4 (driver?)
1f05           14656 mtdblock5 (driver?)
1f06           15808 mtdblock6 (driver?)
1f07             128 mtdblock7 (driver?)
No filesystem could mount root, tried:  squashfs
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(31,5)
```

## Full boot

```
# dmesg 
Linux version 2.6.36 (root@) (gcc version 3.4.2) #3 Fri Feb 3 17:20:15 UTC 2023

 The CPU feqenuce set to 580 MHz

 MIPS CPU sleep mode enabled.
 PCIE: bypass PCIe DLL.
 PCIE: Elastic buffer control: Addr:0x68 -> 0xB4
 disable all power about PCIe
CPU revision is: 00019650 (MIPS 24Kc)
Software DMA cache coherency
Determined physical RAM map:
 memory: 04000000 @ 00000000 (usable)
Zone PFN ranges:
  Normal   0x00000000 -> 0x00004000
Movable zone start PFN for each node
early_node_map[1] active PFN ranges
    0: 0x00000000 -> 0x00004000
On node 0 totalpages: 16384
free_area_init_node: node 0, pgdat 8027a2f0, node_mem_map 81000000
  Normal zone: 128 pages used for memmap
  Normal zone: 0 pages reserved
  Normal zone: 16256 pages, LIFO batch:3
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 16256
Kernel command line: console=ttyS1,57600n8 root=/dev/mtdblock5 console=ttyS0
PID hash table entries: 256 (order: -2, 1024 bytes)
Dentry cache hash table entries: 8192 (order: 3, 32768 bytes)
Inode-cache hash table entries: 4096 (order: 2, 16384 bytes)
Primary instruction cache 64kB, VIPT, , 4-waylinesize 32 bytes.
Primary data cache 32kB, 4-way, PIPT, no aliases, linesize 32 bytes
Writing ErrCtl register=0002d7f1
Readback ErrCtl register=0002d7f1
Memory: 61984k/65536k available (2171k kernel code, 3552k reserved, 368k data, 164k init, 0k highmem)
NR_IRQS:128
console [ttyS1] enabled
Calibrating delay loop... 386.04 BogoMIPS (lpj=772096)
pid_max: default: 32768 minimum: 301
Mount-cache hash table entries: 512
NET: Registered protocol family 16
RALINK_GPIOMODE = 1ab11d
RALINK_GPIOMODE = 18b11d
PPLL_CFG1=0xe4c000
MT7620 PPLL lock
PPLL_DRV =0x80080504
start PCIe register access
RALINK_RSTCTRL = 2400000
RALINK_CLKCFG1 = 75afffc0

*************** MT7620 PCIe RC mode *************
PCIE0 enabled
init_rt2880pci done
bio: create slab <bio-0> at 0
vgaarb: loaded
pci 0000:00:00.0: reg 10: [mem 0x00000000-0x7fffffff]
pci 0000:00:00.0: reg 14: [mem 0x20200000-0x2020ffff]
pci 0000:00:00.0: supports D1
pci 0000:00:00.0: PME# supported from D0 D1 D3hot
pci 0000:00:00.0: PME# disabled
pci 0000:01:00.0: reg 10: [mem 0x00000000-0x000fffff]
pci 0000:01:00.0: PME# supported from D0 D3hot D3cold
pci 0000:01:00.0: PME# disabled
pci 0000:01:00.1: reg 10: [mem 0x00000000-0x000fffff]
pci 0000:01:00.1: supports D1
pci 0000:01:00.1: PME# supported from D0 D1 D3hot D3cold
pci 0000:01:00.1: PME# disabled
pci 0000:00:00.0: BAR 0: can't assign mem (size 0x80000000)
pci 0000:00:00.0: BAR 8: assigned [mem 0x20000000-0x201fffff]
pci 0000:00:00.0: BAR 1: assigned [mem 0x20200000-0x2020ffff]
pci 0000:00:00.0: BAR 1: set to [mem 0x20200000-0x2020ffff] (PCI address [0x20200000-0x2020ffff]
pci 0000:01:00.0: BAR 0: assigned [mem 0x20000000-0x200fffff]
pci 0000:01:00.0: BAR 0: set to [mem 0x20000000-0x200fffff] (PCI address [0x20000000-0x200fffff]
pci 0000:01:00.1: BAR 0: assigned [mem 0x20100000-0x201fffff]
pci 0000:01:00.1: BAR 0: set to [mem 0x20100000-0x201fffff] (PCI address [0x20100000-0x201fffff]
pci 0000:00:00.0: PCI bridge to [bus 01-01]
pci 0000:00:00.0:   bridge window [io  disabled]
pci 0000:00:00.0:   bridge window [mem 0x20000000-0x201fffff]
pci 0000:00:00.0:   bridge window [mem pref disabled]
PCI: Setting latency timer of device 0000:00:00.0 to 64
BAR0 at slot 0 = 0
bus=0x0, slot = 0x0
res[0]->start = 0
res[0]->end = 0
res[1]->start = 20200000
res[1]->end = 2020ffff
res[2]->start = 0
res[2]->end = 0
res[3]->start = 0
res[3]->end = 0
res[4]->start = 0
res[4]->end = 0
res[5]->start = 0
res[5]->end = 0
bus=0x1, slot = 0x0
res[0]->start = 20000000
res[0]->end = 200fffff
res[1]->start = 0
res[1]->end = 0
res[2]->start = 0
res[2]->end = 0
res[3]->start = 0
res[3]->end = 0
res[4]->start = 0
res[4]->end = 0
res[5]->start = 0
res[5]->end = 0
bus=0x1, slot = 0x0
res[0]->start = 20100000
res[0]->end = 201fffff
res[1]->start = 0
res[1]->end = 0
res[2]->start = 0
res[2]->end = 0
res[3]->start = 0
res[3]->end = 0
res[4]->start = 0
res[4]->end = 0
res[5]->start = 0
res[5]->end = 0
Switching to clocksource Ralink Systick timer
NET: Registered protocol family 2
IP route cache hash table entries: 1024 (order: 0, 4096 bytes)
TCP established hash table entries: 2048 (order: 2, 16384 bytes)
TCP bind hash table entries: 2048 (order: 1, 8192 bytes)
TCP: Hash tables configured (established 2048 bind 2048)
TCP reno registered
UDP hash table entries: 256 (order: 0, 4096 bytes)
UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
NET: Registered protocol family 1
PCI: CLS 80 bytes, default 32
Load Ralink Timer0 Module
Load Ralink Timer1 Module
squashfs: version 4.0 (2009/01/31) Phillip Lougher
msgmni has been set to 121
io scheduler noop registered (default)
Init GPIO Interrupt
***********Init LED Driver Finishing*****************
Ralink_gpio_init_irq 
LED & GPIO & LAN Status Driver LED_VERSION 
Serial: 8250/16550 driver, 2 ports, IRQ sharing disabled
serial8250: ttyS0 at MMIO 0x10000500 (irq = 37) is a 16550A
serial8250: ttyS1 at MMIO 0x10000c00 (irq = 12) is a 16550A
brd: module loaded
deice id : ef 40 18 0 0 (40180000)
W25Q128BV(ef 40180000) (16384 Kbytes)
mtd .name = raspi, .size = 0x01000000 (0M) .erasesize = 0x00000010 (0K) .numeraseregions = 65536
Creating 8 MTD partitions on "raspi":
0x000000000000-0x000000030000 : "Bootloader"
0x000000030000-0x000000040000 : "Config"
0x000000040000-0x000000050000 : "Factory"
0x000000050000-0x000000070000 : "Cimage"
0x000000070000-0x000000190000 : "Kernel"
0x000000190000-0x000000fe0000 : "RootFS"
0x000000070000-0x000000fe0000 : "Uimage"
0x000000fe0000-0x000001000000 : "FreeSpace"
rdm_major = 240
SMACCR1 -- : 0x000074da
SMACCR0 -- : 0x38c6922c
Ralink APSoC Ethernet Driver Initilization. v3.0  256 rx/tx descriptors allocated, mtu = 1500!
SMACCR1 -- : 0x000074da
SMACCR0 -- : 0x38c6922c
PROC INIT OK!
PPP generic driver version 2.4.2
NET: Registered protocol family 24
PPTP driver version 0.8.5
tun: Universal TUN/TAP device driver, 1.6
tun: (C) 1999-2004 Max Krasnyansky <maxk@qualcomm.com>
Ralink APSoC Hardware Watchdog Timer
u32 classifier
    Performance counters on
Netfilter messages via NETLINK v0.30.
nf_conntrack version 0.5.0 (968 buckets, 3872 max)
ctnetlink v0.93: registering with nfnetlink.
matchsize=264
xt_time: kernel timezone is -0000
GRE over IPv4 demultiplexor driver
gre: can't add protocol
ip_tables: (C) 2000-2006 Netfilter Core Team, Type=Linux
TCP cubic registered
NET: Registered protocol family 17
L2TP core driver, V2.0
PPPoL2TP kernel driver, V2.0
L2TP IP encapsulation support (L2TPv3)
L2TP netlink interface
L2TP ethernet pseudowire support (L2TPv3)
802.1Q VLAN Support v1.8 Ben Greear <greearb@candelatech.com>
All bugs added by David S. Miller <davem@redhat.com>
VFS: Mounted root (squashfs filesystem) readonly on device 31:5.
Freeing unused kernel memory: 164k freed
Algorithmics/MIPS FPU Emulator v1.5
rt2860v2_ap: module license 'unspecified' taints kernel.
Disabling lock debugging due to kernel taint


=== pAd = c06af000, size = 924136 ===

 RTMPAllocTxRxRingMemory, Status=0
 RTMPAllocAdapterBlock, Status=0
AP Driver version-2.7.2.0
RX DESC a3698000  size = 2048
RTMP_TimerListAdd: add timer obj c0751528!
RTMP_TimerListAdd: add timer obj c0713494!
RTMP_TimerListAdd: add timer obj c0713468!
RTMP_TimerListAdd: add timer obj c07134c0!
RTMP_TimerListAdd: add timer obj c071343c!
RTMP_TimerListAdd: add timer obj c06b73f4!
RTMP_TimerListAdd: add timer obj c06b6c3c!
RTMP_TimerListAdd: add timer obj c06b73c4!
RTMP_TimerListAdd: add timer obj c06b7700!
RTMP_TimerListAdd: add timer obj c06b7640!
RTMP_TimerListAdd: add timer obj c06b7670!
RTMP_TimerListAdd: add timer obj c06ba978!
RTMP_TimerListAdd: add timer obj c06ba1c0!
RTMP_TimerListAdd: add timer obj c06ba948!
RTMP_TimerListAdd: add timer obj c06bac84!
RTMP_TimerListAdd: add timer obj c06babc4!
RTMP_TimerListAdd: add timer obj c06babf4!
RTMP_TimerListAdd: add timer obj c06bdefc!
RTMP_TimerListAdd: add timer obj c06bd744!
RTMP_TimerListAdd: add timer obj c06bdecc!
RTMP_TimerListAdd: add timer obj c06be208!
RTMP_TimerListAdd: add timer obj c06be148!
RTMP_TimerListAdd: add timer obj c06be178!
RTMP_TimerListAdd: add timer obj c06c1480!
RTMP_TimerListAdd: add timer obj c06c0cc8!
RTMP_TimerListAdd: add timer obj c06c1450!
RTMP_TimerListAdd: add timer obj c06c178c!
RTMP_TimerListAdd: add timer obj c06c16cc!
RTMP_TimerListAdd: add timer obj c06c16fc!
RTMP_TimerListAdd: add timer obj c06c4a04!
RTMP_TimerListAdd: add timer obj c06c424c!
RTMP_TimerListAdd: add timer obj c06c49d4!
RTMP_TimerListAdd: add timer obj c06c4d10!
RTMP_TimerListAdd: add timer obj c06c4c50!
RTMP_TimerListAdd: add timer obj c06c4c80!
RTMP_TimerListAdd: add timer obj c06c7f88!
RTMP_TimerListAdd: add timer obj c06c77d0!
RTMP_TimerListAdd: add timer obj c06c7f58!
RTMP_TimerListAdd: add timer obj c06c8294!
RTMP_TimerListAdd: add timer obj c06c81d4!
RTMP_TimerListAdd: add timer obj c06c8204!
RTMP_TimerListAdd: add timer obj c06cb50c!
RTMP_TimerListAdd: add timer obj c06cad54!
RTMP_TimerListAdd: add timer obj c06cb4dc!
RTMP_TimerListAdd: add timer obj c06cb818!
RTMP_TimerListAdd: add timer obj c06cb758!
RTMP_TimerListAdd: add timer obj c06cb788!
RTMP_TimerListAdd: add timer obj c06cea90!
RTMP_TimerListAdd: add timer obj c06ce2d8!
RTMP_TimerListAdd: add timer obj c06cea60!
RTMP_TimerListAdd: add timer obj c06ced9c!
RTMP_TimerListAdd: add timer obj c06cecdc!
RTMP_TimerListAdd: add timer obj c06ced0c!
RTMP_TimerListAdd: add timer obj c0715cbc!
RTMP_TimerListAdd: add timer obj c0715504!
RTMP_TimerListAdd: add timer obj c0715c8c!
RTMP_TimerListAdd: add timer obj c0715fc8!
RTMP_TimerListAdd: add timer obj c0715cec!
RTMP_TimerListAdd: add timer obj c0715d1c!
RTMP_TimerListAdd: add timer obj c0715d4c!
RTMP_TimerListAdd: add timer obj c0727e94!
RTMP_TimerListAdd: add timer obj c0727fb0!
RTMP_TimerListAdd: add timer obj c0727ec0!
RTMP_TimerListAdd: add timer obj c07163bc!
RTMP_TimerListAdd: add timer obj c06b4508!
RTMP_TimerListAdd: add timer obj c06b7a8c!
RTMP_TimerListAdd: add timer obj c06bb010!
RTMP_TimerListAdd: add timer obj c06be594!
RTMP_TimerListAdd: add timer obj c06c1b18!
RTMP_TimerListAdd: add timer obj c06c509c!
RTMP_TimerListAdd: add timer obj c06c8620!
RTMP_TimerListAdd: add timer obj c06cbba4!
RTMP_TimerListAdd: add timer obj c07160c4!
default ApCliAPSDCapable[0]=1
RTMPSetDefaultChannel() : default channel to 1 
1. Phy Mode = 9
2. Phy Mode = 9
E2PROM: D0 target power=0xff20 
E2PROM: 40 MW Power Delta= 0 
3. Phy Mode = 9
AntCfgInit: primary/secondary ant 0/1
Initialize RF Central Registers for E2 !!!
Initialize RF Central Registers for E3 !!!
Initialize RF Channel Registers for E2 !!!
Initialize RF Channel Registers for E3 !!!
Initialize RF DCCal Registers for E2 !!!
Initialize RF DCCal Registers for E3 !!!
D1 = 0, D2 = 4, CalCode = 9 !!!
RT6352_Temperature_Init : BBPR49 = 0x0
RT6352_Temperature_Init : TemperatureRef25C = 0xfffffff6
Current Temperature from BBP_R49=0xfffffff9
 TX BW Filter Calibration !!!
 RX BW Filter Calibration !!!
LOFT Calibration Done!
IQCalibration Start!
IQCalibration Done! CH = 0, (gain= d, phase=3c)
IQCalibration Start!
IQCalibration Done! CH = 1, (gain= 1, phase= 1)
TX IQ Calibration Done!
internal ALC is not enabled in NVM !
MCS Set = ff ff 00 00 01
SYNC - BBP R4 to 20MHz.l
Main bssid = 74:da:38:c6:92:2c
== rt28xx_init, Status=0
0x1300 = 00064300
RtmpOSNetDevDetach(): RtmpOSNetDeviceDetach(), dev->name=ra0!
PCI: Setting latency timer of device 0000:01:00.0 to 64


=== pAd = c0c82000, size = 1360280 ===

 RTMPAllocTxRxRingMemory, Status=0
 RTMPAllocAdapterBlock, Status=0
device_id =0x7650
==>MT76x0_WLAN_ChipOnOff(): OnOff:1, pAd->WlanFunCtrl:0x0, Reg-WlanFunCtrl=0xff000002
MACVersion = 0x76502000
load fw spent 12ms
RX DESC a34dd000 size = 2048
RX1 DESC a34de000 size = 2048
@@@ 7610 AdvContral=0
cfg_mode=14
cfg_mode=14
wmode_band_equal(): Band Not Equal!
 IGMP Snooping Enable=1
1. Phy Mode = 49
2. Phy Mode = 49
ext_pa_current_setting = 1
MT76x0_TssiTableAdjust: upper_bound = 0x7F decimal: 127
MT76x0_TssiTableAdjust: lower_bound = 0xFFFFFF80 decimal: -128
*** MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -16 -10 -4 * 0 * 6 13 19 127 127 127 127, offset=-8, tuning=1
MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -24 -18 -12 * -8 * -2 5 11 119 119 119 119, offset=-8, tuning=1
mp_temperature=0xfffffff9, step = +0
MT76x0_TssiTableAdjust: upper_bound = 0x7F decimal: 127
MT76x0_TssiTableAdjust: lower_bound = 0xFFFFFF80 decimal: -128
*** MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -18 -13 -5 * -8 * 4 13 20 127 127 127 127, offset=-8, tuning=1
MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -26 -21 -13 * -8 * -4 5 12 119 119 119 119, offset=-8, tuning=1
mp_temperature=0xfffffff9, step = +0
3. Phy Mode = 49
AntCfgInit: primary/secondary ant 0/1
ChipStructAssign(): RALINK6590 hook !
bAutoTxAgcG = 1
MCS Set = ff 00 00 00 01
MT76x0_ChipBBPAdjust():rf_bw=2, ext_ch=1, PrimCh=36, HT-CentCh=38, VHT-CentCh=42
APStartUp(): AP Set CentralFreq at 42(Prim=36, HT-CentCh=38, VHT-CentCh=42, BBP_BW=2)
Main bssid = 74:da:38:c6:92:2d
== rt28xx_init, Status=0
MT76x0_Calibration - Channel = 42, bPowerOn = 1, bSaveCal = 1
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 42, param = 0x301, bSave = 1, CalibrationMode = 255
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 136, param = 0x401, bSave = 1, CalibrationMode = 255
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 155, param = 0x501, bSave = 1, CalibrationMode = 255
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 42, param = 0x701, bSave = 0, CalibrationMode = 255
MT76x0_Calibration - Channel = 36, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 36, param = 0x701, bSave = 0, CalibrationMode = 255
MT76x0_Calibration - Channel = 40, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 40, param = 0x701, bSave = 0, CalibrationMode = 255
MT76x0_Calibration - Channel = 44, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 44, param = 0x701, bSave = 0, CalibrationMode = 255
MT76x0_Calibration - Channel = 48, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 48, param = 0x701, bSave = 0, CalibrationMode = 255
MT76x0_Calibration - Channel = 149, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 149, param = 0x901, bSave = 0, CalibrationMode = 255
MT76x0_Calibration - Channel = 153, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 153, param = 0x901, bSave = 0, CalibrationMode = 255
MT76x0_Calibration - Channel = 157, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 157, param = 0x901, bSave = 0, CalibrationMode = 255
MT76x0_Calibration - Channel = 161, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 161, param = 0x901, bSave = 0, CalibrationMode = 255
MT76x0_Calibration - Channel = 165, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 165, param = 0x901, bSave = 0, CalibrationMode = 255
MT76x0_ChipBBPAdjust():rf_bw=2, ext_ch=3, PrimCh=161, HT-CentCh=159, VHT-CentCh=155
APStartUp(): AP Set CentralFreq at 155(Prim=161, HT-CentCh=159, VHT-CentCh=155, BBP_BW=2)
MT76x0_Calibration - Channel = 155, bPowerOn = 0, bSaveCal = 0
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 155, param = 0x901, bSave = 0, CalibrationMode = 255
0x1300 = 00064320
RTMPDrvOpen(1):Check if PDMA is idle!
RTMPDrvOpen(2):Check if PDMA is idle!
10>The UUID Hex string is:bc329e001dd811b2860174da38c6922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-74da38c6922d!
10>The UUID Hex string is:bc329e001dd811b2860174da38c6922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-74da38c6922d!
==>MT76x0_WLAN_ChipOnOff(): OnOff:0, pAd->WlanFunCtrl:0xff000003, Reg-WlanFunCtrl=0xff000003
RtmpOSNetDevDetach(): RtmpOSNetDeviceDetach(), dev->name=rai0!
Started WatchDog Timer.
Started WatchDog Timer.
Raeth v3.0 (Tasklet,SkbRecycle)

phy_tx_ring = 0x0377a000, tx_ring = 0xa377a000

phy_rx_ring0 = 0x0377b000, rx_ring0 = 0xa377b000
SMACCR1 -- : 0x000074da
SMACCR0 -- : 0x38c6922c
ESW: Link Status Changed - Port1 Link UP
CDMA_CSG_CFG = 81000000
GDMA1_FWD_CFG = 20010000
device eth2 entered promiscuous mode


=== pAd = c1358000, size = 924136 ===

 RTMPAllocTxRxRingMemory, Status=0
 RTMPAllocAdapterBlock, Status=0
AP Driver version-2.7.2.0
RX DESC a36fe000  size = 2048
RTMP_TimerListAdd: add timer obj c13fa528!
RTMP_TimerListAdd: add timer obj c13bc494!
RTMP_TimerListAdd: add timer obj c13bc468!
RTMP_TimerListAdd: add timer obj c13bc4c0!
RTMP_TimerListAdd: add timer obj c13bc43c!
RTMP_TimerListAdd: add timer obj c13603f4!
RTMP_TimerListAdd: add timer obj c135fc3c!
RTMP_TimerListAdd: add timer obj c13603c4!
RTMP_TimerListAdd: add timer obj c1360700!
RTMP_TimerListAdd: add timer obj c1360640!
RTMP_TimerListAdd: add timer obj c1360670!
RTMP_TimerListAdd: add timer obj c1363978!
RTMP_TimerListAdd: add timer obj c13631c0!
RTMP_TimerListAdd: add timer obj c1363948!
RTMP_TimerListAdd: add timer obj c1363c84!
RTMP_TimerListAdd: add timer obj c1363bc4!
RTMP_TimerListAdd: add timer obj c1363bf4!
RTMP_TimerListAdd: add timer obj c1366efc!
RTMP_TimerListAdd: add timer obj c1366744!
RTMP_TimerListAdd: add timer obj c1366ecc!
RTMP_TimerListAdd: add timer obj c1367208!
RTMP_TimerListAdd: add timer obj c1367148!
RTMP_TimerListAdd: add timer obj c1367178!
RTMP_TimerListAdd: add timer obj c136a480!
RTMP_TimerListAdd: add timer obj c1369cc8!
RTMP_TimerListAdd: add timer obj c136a450!
RTMP_TimerListAdd: add timer obj c136a78c!
RTMP_TimerListAdd: add timer obj c136a6cc!
RTMP_TimerListAdd: add timer obj c136a6fc!
RTMP_TimerListAdd: add timer obj c136da04!
RTMP_TimerListAdd: add timer obj c136d24c!
RTMP_TimerListAdd: add timer obj c136d9d4!
RTMP_TimerListAdd: add timer obj c136dd10!
RTMP_TimerListAdd: add timer obj c136dc50!
RTMP_TimerListAdd: add timer obj c136dc80!
RTMP_TimerListAdd: add timer obj c1370f88!
RTMP_TimerListAdd: add timer obj c13707d0!
RTMP_TimerListAdd: add timer obj c1370f58!
RTMP_TimerListAdd: add timer obj c1371294!
RTMP_TimerListAdd: add timer obj c13711d4!
RTMP_TimerListAdd: add timer obj c1371204!
RTMP_TimerListAdd: add timer obj c137450c!
RTMP_TimerListAdd: add timer obj c1373d54!
RTMP_TimerListAdd: add timer obj c13744dc!
RTMP_TimerListAdd: add timer obj c1374818!
RTMP_TimerListAdd: add timer obj c1374758!
RTMP_TimerListAdd: add timer obj c1374788!
RTMP_TimerListAdd: add timer obj c1377a90!
RTMP_TimerListAdd: add timer obj c13772d8!
RTMP_TimerListAdd: add timer obj c1377a60!
RTMP_TimerListAdd: add timer obj c1377d9c!
RTMP_TimerListAdd: add timer obj c1377cdc!
RTMP_TimerListAdd: add timer obj c1377d0c!
RTMP_TimerListAdd: add timer obj c13becbc!
RTMP_TimerListAdd: add timer obj c13be504!
RTMP_TimerListAdd: add timer obj c13bec8c!
RTMP_TimerListAdd: add timer obj c13befc8!
RTMP_TimerListAdd: add timer obj c13becec!
RTMP_TimerListAdd: add timer obj c13bed1c!
RTMP_TimerListAdd: add timer obj c13bed4c!
RTMP_TimerListAdd: add timer obj c13d0e94!
RTMP_TimerListAdd: add timer obj c13d0fb0!
RTMP_TimerListAdd: add timer obj c13d0ec0!
RTMP_TimerListAdd: add timer obj c13bf3bc!
RTMP_TimerListAdd: add timer obj c135d508!
RTMP_TimerListAdd: add timer obj c1360a8c!
RTMP_TimerListAdd: add timer obj c1364010!
RTMP_TimerListAdd: add timer obj c1367594!
RTMP_TimerListAdd: add timer obj c136ab18!
RTMP_TimerListAdd: add timer obj c136e09c!
RTMP_TimerListAdd: add timer obj c1371620!
RTMP_TimerListAdd: add timer obj c1374ba4!
RTMP_TimerListAdd: add timer obj c13bf0c4!
default ApCliAPSDCapable[0]=1
RTMPSetDefaultChannel() : default channel to 1 
1. Phy Mode = 9
2. Phy Mode = 9
E2PROM: D0 target power=0xff20 
E2PROM: 40 MW Power Delta= 0 
3. Phy Mode = 9
AntCfgInit: primary/secondary ant 0/1
Initialize RF Central Registers for E2 !!!
Initialize RF Central Registers for E3 !!!
Initialize RF Channel Registers for E2 !!!
Initialize RF Channel Registers for E3 !!!
Initialize RF DCCal Registers for E2 !!!
Initialize RF DCCal Registers for E3 !!!
D1 = 0, D2 = 4, CalCode = 9 !!!
RT6352_Temperature_Init : BBPR49 = 0x0
RT6352_Temperature_Init : TemperatureRef25C = 0xfffffff6
Current Temperature from BBP_R49=0xfffffffa
 TX BW Filter Calibration !!!
 RX BW Filter Calibration !!!
LOFT Calibration Done!
IQCalibration Start!
IQCalibration Done! CH = 0, (gain= d, phase=3d)
IQCalibration Start!
IQCalibration Done! CH = 1, (gain= 0, phase= 1)
TX IQ Calibration Done!
internal ALC is not enabled in NVM !
MCS Set = ff ff 00 00 01
SYNC - BBP R4 to 20MHz.l
The 8-BSSID mode is enabled, the BSSID byte5 MUST be the multiple of 8
@@@ ed_monitor_init : ===>
RTMP_TimerListAdd: add timer obj c14399b0!
@@@ ed_monitor_init : <===
Main bssid = 74:da:38:c6:92:2c
== rt28xx_init, Status=0
0x1300 = 00064300
@@@ ed_monitor_init : ===>
@@@ ed_monitor_init : <===
The 8-BSSID mode is enabled, the BSSID byte5 MUST be the multiple of 8
@@@ APStop: go to ed_monitor_exit()!!
@@@ ed_monitor_exit : ===>
@@@ ed_monitor_exit : <===
PCI: Setting latency timer of device 0000:01:00.0 to 64


=== pAd = c1902000, size = 1360280 ===

 RTMPAllocTxRxRingMemory, Status=0
 RTMPAllocAdapterBlock, Status=0
device_id =0x7650
==>MT76x0_WLAN_ChipOnOff(): OnOff:1, pAd->WlanFunCtrl:0x0, Reg-WlanFunCtrl=0xff000000
MACVersion = 0x76502000
load fw spent 12ms
RX DESC a3706000 size = 2048
RX1 DESC a3707000 size = 2048
@@@ 7610 AdvContral=0
cfg_mode=14
cfg_mode=14
wmode_band_equal(): Band Not Equal!
 IGMP Snooping Enable=1
1. Phy Mode = 49
2. Phy Mode = 49
ext_pa_current_setting = 1
MT76x0_TssiTableAdjust: upper_bound = 0x7F decimal: 127
MT76x0_TssiTableAdjust: lower_bound = 0xFFFFFF80 decimal: -128
*** MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -16 -10 -4 * 0 * 6 13 19 127 127 127 127, offset=-8, tuning=1
MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -24 -18 -12 * -8 * -2 5 11 119 119 119 119, offset=-8, tuning=1
mp_temperature=0xfffffff9, step = +0
MT76x0_TssiTableAdjust: upper_bound = 0x7F decimal: 127
MT76x0_TssiTableAdjust: lower_bound = 0xFFFFFF80 decimal: -128
*** MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -18 -13 -5 * -8 * 4 13 20 127 127 127 127, offset=-8, tuning=1
MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -26 -21 -13 * -8 * -4 5 12 119 119 119 119, offset=-8, tuning=1
mp_temperature=0xfffffff9, step = +0
3. Phy Mode = 49
AntCfgInit: primary/secondary ant 0/1
ChipStructAssign(): RALINK6590 hook !
bAutoTxAgcG = 1
MCS Set = ff 00 00 00 01
MT76x0_ChipBBPAdjust():rf_bw=1, ext_ch=1, PrimCh=36, HT-CentCh=38, VHT-CentCh=36
APStartUp(): AP Set CentralFreq at 38(Prim=36, HT-CentCh=38, VHT-CentCh=36, BBP_BW=1)
@@@ ed_monitor_init : ===>
@@@ ed_monitor_init : <===
Main bssid = 74:da:38:c6:92:2d
== rt28xx_init, Status=0
MT76x0_Calibration - Channel = 38, bPowerOn = 1, bSaveCal = 1
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 42, param = 0x301, bSave = 1, CalibrationMode = 255
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 136, param = 0x401, bSave = 1, CalibrationMode = 255
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 155, param = 0x501, bSave = 1, CalibrationMode = 255
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 38, param = 0x701, bSave = 0, CalibrationMode = 255
0x1300 = 00064300
RTMPDrvOpen(1):Check if PDMA is idle!
RTMPDrvOpen(2):Check if PDMA is idle!
10>The UUID Hex string is:bc329e001dd811b2860174da38c6922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-74da38c6922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c0922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c0922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c1922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c1922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c2922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c2922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c3922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c3922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c4922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c4922d!
10>The UUID Hex string is:bc329e001dd811b2860174da38c6922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-74da38c6922d!
@@@ ed_monitor_exit : ===>
@@@ ed_monitor_exit : <===
==>MT76x0_WLAN_ChipOnOff(): OnOff:0, pAd->WlanFunCtrl:0xff000003, Reg-WlanFunCtrl=0xff000003
device eth2.1 entered promiscuous mode
==>MT76x0_WLAN_ChipOnOff(): OnOff:1, pAd->WlanFunCtrl:0xff000000, Reg-WlanFunCtrl=0xff000000
MACVersion = 0x76502000
load fw spent 12ms
RX DESC a3706000 size = 2048
RX1 DESC a3707000 size = 2048
@@@ 7610 AdvContral=0
cfg_mode=14
cfg_mode=14
wmode_band_equal(): Band Not Equal!
 IGMP Snooping Enable=1
1. Phy Mode = 49
2. Phy Mode = 49
ext_pa_current_setting = 1
MT76x0_TssiTableAdjust: upper_bound = 0x7F decimal: 127
MT76x0_TssiTableAdjust: lower_bound = 0xFFFFFF80 decimal: -128
*** MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -16 -10 -4 * 0 * 6 13 19 127 127 127 127, offset=-8, tuning=1
MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -24 -18 -12 * -8 * -2 5 11 119 119 119 119, offset=-8, tuning=1
mp_temperature=0xfffffff9, step = +0
MT76x0_TssiTableAdjust: upper_bound = 0x7F decimal: 127
MT76x0_TssiTableAdjust: lower_bound = 0xFFFFFF80 decimal: -128
*** MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -18 -13 -5 * -8 * 4 13 20 127 127 127 127, offset=-8, tuning=1
MT76x0_TssiTableAdjust: A Tssi[-7 .. +7] = -128 -128 -128 -128 -26 -21 -13 * -8 * -4 5 12 119 119 119 119, offset=-8, tuning=1
mp_temperature=0xfffffff9, step = +0
3. Phy Mode = 49
AntCfgInit: primary/secondary ant 0/1
ChipStructAssign(): RALINK6590 hook !
bAutoTxAgcG = 1
MCS Set = ff 00 00 00 01
MT76x0_ChipBBPAdjust():rf_bw=1, ext_ch=1, PrimCh=36, HT-CentCh=38, VHT-CentCh=36
APStartUp(): AP Set CentralFreq at 38(Prim=36, HT-CentCh=38, VHT-CentCh=36, BBP_BW=1)
@@@ ed_monitor_init : ===>
@@@ ed_monitor_init : <===
Main bssid = 74:da:38:c6:92:2d
== rt28xx_init, Status=0
MT76x0_Calibration - Channel = 38, bPowerOn = 1, bSaveCal = 1
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 42, param = 0x301, bSave = 1, CalibrationMode = 255
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 136, param = 0x401, bSave = 1, CalibrationMode = 255
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 155, param = 0x501, bSave = 1, CalibrationMode = 255
FullCalibration():  docal = [0006] valid bit[0]
FullCalibration - Channel = 38, param = 0x701, bSave = 0, CalibrationMode = 255
0x1300 = 00064300
RTMPDrvOpen(1):Check if PDMA is idle!
RTMPDrvOpen(2):Check if PDMA is idle!
10>The UUID Hex string is:bc329e001dd811b2860174da38c6922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-74da38c6922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c0922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c0922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c1922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c1922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c2922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c2922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c3922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c3922d!
10>The UUID Hex string is:bc329e001dd811b2860176da38c4922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-76da38c4922d!
10>The UUID Hex string is:bc329e001dd811b2860174da38c6922d
10>The UUID ASCII string is:bc329e00-1dd8-11b2-8601-74da38c6922d!
device rai0 entered promiscuous mode
RX DESC a36fe000  size = 2048
RTMP_TimerListAdd: add timer obj c13fa528!
RTMP_TimerListAdd: add timer obj c13bc494!
RTMP_TimerListAdd: add timer obj c13bc468!
RTMP_TimerListAdd: add timer obj c13bc4c0!
RTMP_TimerListAdd: add timer obj c13bc43c!
RTMP_TimerListAdd: add timer obj c13603f4!
RTMP_TimerListAdd: add timer obj c135fc3c!
RTMP_TimerListAdd: add timer obj c13603c4!
RTMP_TimerListAdd: add timer obj c1360700!
RTMP_TimerListAdd: add timer obj c1360640!
RTMP_TimerListAdd: add timer obj c1360670!
RTMP_TimerListAdd: add timer obj c1363978!
RTMP_TimerListAdd: add timer obj c13631c0!
RTMP_TimerListAdd: add timer obj c1363948!
RTMP_TimerListAdd: add timer obj c1363c84!
RTMP_TimerListAdd: add timer obj c1363bc4!
RTMP_TimerListAdd: add timer obj c1363bf4!
RTMP_TimerListAdd: add timer obj c1366efc!
RTMP_TimerListAdd: add timer obj c1366744!
RTMP_TimerListAdd: add timer obj c1366ecc!
RTMP_TimerListAdd: add timer obj c1367208!
RTMP_TimerListAdd: add timer obj c1367148!
RTMP_TimerListAdd: add timer obj c1367178!
RTMP_TimerListAdd: add timer obj c136a480!
RTMP_TimerListAdd: add timer obj c1369cc8!
RTMP_TimerListAdd: add timer obj c136a450!
RTMP_TimerListAdd: add timer obj c136a78c!
RTMP_TimerListAdd: add timer obj c136a6cc!
RTMP_TimerListAdd: add timer obj c136a6fc!
RTMP_TimerListAdd: add timer obj c136da04!
RTMP_TimerListAdd: add timer obj c136d24c!
RTMP_TimerListAdd: add timer obj c136d9d4!
RTMP_TimerListAdd: add timer obj c136dd10!
RTMP_TimerListAdd: add timer obj c136dc50!
RTMP_TimerListAdd: add timer obj c136dc80!
RTMP_TimerListAdd: add timer obj c1370f88!
RTMP_TimerListAdd: add timer obj c13707d0!
RTMP_TimerListAdd: add timer obj c1370f58!
RTMP_TimerListAdd: add timer obj c1371294!
RTMP_TimerListAdd: add timer obj c13711d4!
RTMP_TimerListAdd: add timer obj c1371204!
RTMP_TimerListAdd: add timer obj c137450c!
RTMP_TimerListAdd: add timer obj c1373d54!
RTMP_TimerListAdd: add timer obj c13744dc!
RTMP_TimerListAdd: add timer obj c1374818!
RTMP_TimerListAdd: add timer obj c1374758!
RTMP_TimerListAdd: add timer obj c1374788!
RTMP_TimerListAdd: add timer obj c1377a90!
RTMP_TimerListAdd: add timer obj c13772d8!
RTMP_TimerListAdd: add timer obj c1377a60!
RTMP_TimerListAdd: add timer obj c1377d9c!
RTMP_TimerListAdd: add timer obj c1377cdc!
RTMP_TimerListAdd: add timer obj c1377d0c!
RTMP_TimerListAdd: add timer obj c13becbc!
RTMP_TimerListAdd: add timer obj c13be504!
RTMP_TimerListAdd: add timer obj c13bec8c!
RTMP_TimerListAdd: add timer obj c13befc8!
RTMP_TimerListAdd: add timer obj c13becec!
RTMP_TimerListAdd: add timer obj c13bed1c!
RTMP_TimerListAdd: add timer obj c13bed4c!
RTMP_TimerListAdd: add timer obj c13d0e94!
RTMP_TimerListAdd: add timer obj c13d0fb0!
RTMP_TimerListAdd: add timer obj c13d0ec0!
RTMP_TimerListAdd: add timer obj c13bf3bc!
RTMP_TimerListAdd: add timer obj c135d508!
RTMP_TimerListAdd: add timer obj c1360a8c!
RTMP_TimerListAdd: add timer obj c1364010!
RTMP_TimerListAdd: add timer obj c1367594!
RTMP_TimerListAdd: add timer obj c136ab18!
RTMP_TimerListAdd: add timer obj c136e09c!
RTMP_TimerListAdd: add timer obj c1371620!
RTMP_TimerListAdd: add timer obj c1374ba4!
RTMP_TimerListAdd: add timer obj c13bf0c4!
default ApCliAPSDCapable[0]=1
RTMPSetDefaultChannel() : default channel to 1 
1. Phy Mode = 9
2. Phy Mode = 9
E2PROM: D0 target power=0xff20 
E2PROM: 40 MW Power Delta= 0 
3. Phy Mode = 9
AntCfgInit: primary/secondary ant 0/1
Initialize RF Central Registers for E2 !!!
Initialize RF Central Registers for E3 !!!
Initialize RF Channel Registers for E2 !!!
Initialize RF Channel Registers for E3 !!!
Initialize RF DCCal Registers for E2 !!!
Initialize RF DCCal Registers for E3 !!!
D1 = 0, D2 = 4, CalCode = 9 !!!
RT6352_Temperature_Init : BBPR49 = 0x0
RT6352_Temperature_Init : TemperatureRef25C = 0xfffffff6
Current Temperature from BBP_R49=0xfffffffb
 TX BW Filter Calibration !!!
 RX BW Filter Calibration !!!
LOFT Calibration Done!
IQCalibration Start!
IQCalibration Done! CH = 0, (gain= d, phase=3d)
IQCalibration Start!
IQCalibration Done! CH = 1, (gain= 0, phase= 2)
TX IQ Calibration Done!
internal ALC is not enabled in NVM !
MCS Set = ff ff 00 00 01
SYNC - BBP R4 to 20MHz.l
The 8-BSSID mode is enabled, the BSSID byte5 MUST be the multiple of 8
@@@ ed_monitor_init : ===>
RTMP_TimerListAdd: add timer obj c14399b0!
@@@ ed_monitor_init : <===
Main bssid = 74:da:38:c6:92:2c
== rt28xx_init, Status=0
0x1300 = 00064300
@@@ ed_monitor_init : ===>
@@@ ed_monitor_init : <===
device ra0 entered promiscuous mode
br0: port 3(ra0) entering forwarding state
br0: port 3(ra0) entering forwarding state
br0: port 2(rai0) entering forwarding state
br0: port 2(rai0) entering forwarding state
br0: port 1(eth2.1) entering forwarding state
br0: port 1(eth2.1) entering forwarding state
br0: port 3(ra0) entering forwarding state
br0: port 2(rai0) entering forwarding state
br0: port 1(eth2.1) entering forwarding state
ESW: Link Status Changed - Port1 Link Down
br0: port 3(ra0) entering forwarding state
br0: port 3(ra0) entering forwarding state
br0: port 2(rai0) entering forwarding state
br0: port 2(rai0) entering forwarding state
br0: port 1(eth2.1) entering forwarding state
br0: port 1(eth2.1) entering forwarding state
ESW: Link Status Changed - Port1 Link UP
ralink_gpio:ioctl GPIO REG
info.irq = 1
The 8-BSSID mode is enabled, the BSSID byte5 MUST be the multiple of 8
@@@ APStop: go to ed_monitor_exit()!!
@@@ ed_monitor_exit : ===>
@@@ ed_monitor_exit : <===
br0: port 3(ra0) entering forwarding state
RX DESC a36fe000  size = 2048
RTMP_TimerListAdd: add timer obj c13fa528!
RTMP_TimerListAdd: add timer obj c13bc494!
RTMP_TimerListAdd: add timer obj c13bc468!
RTMP_TimerListAdd: add timer obj c13bc4c0!
RTMP_TimerListAdd: add timer obj c13bc43c!
RTMP_TimerListAdd: add timer obj c13603f4!
RTMP_TimerListAdd: add timer obj c135fc3c!
RTMP_TimerListAdd: add timer obj c13603c4!
RTMP_TimerListAdd: add timer obj c1360700!
RTMP_TimerListAdd: add timer obj c1360640!
RTMP_TimerListAdd: add timer obj c1360670!
RTMP_TimerListAdd: add timer obj c1363978!
RTMP_TimerListAdd: add timer obj c13631c0!
RTMP_TimerListAdd: add timer obj c1363948!
RTMP_TimerListAdd: add timer obj c1363c84!
RTMP_TimerListAdd: add timer obj c1363bc4!
RTMP_TimerListAdd: add timer obj c1363bf4!
RTMP_TimerListAdd: add timer obj c1366efc!
RTMP_TimerListAdd: add timer obj c1366744!
RTMP_TimerListAdd: add timer obj c1366ecc!
RTMP_TimerListAdd: add timer obj c1367208!
RTMP_TimerListAdd: add timer obj c1367148!
RTMP_TimerListAdd: add timer obj c1367178!
RTMP_TimerListAdd: add timer obj c136a480!
RTMP_TimerListAdd: add timer obj c1369cc8!
RTMP_TimerListAdd: add timer obj c136a450!
RTMP_TimerListAdd: add timer obj c136a78c!
RTMP_TimerListAdd: add timer obj c136a6cc!
RTMP_TimerListAdd: add timer obj c136a6fc!
RTMP_TimerListAdd: add timer obj c136da04!
RTMP_TimerListAdd: add timer obj c136d24c!
RTMP_TimerListAdd: add timer obj c136d9d4!
RTMP_TimerListAdd: add timer obj c136dd10!
RTMP_TimerListAdd: add timer obj c136dc50!
RTMP_TimerListAdd: add timer obj c136dc80!
RTMP_TimerListAdd: add timer obj c1370f88!
RTMP_TimerListAdd: add timer obj c13707d0!
RTMP_TimerListAdd: add timer obj c1370f58!
RTMP_TimerListAdd: add timer obj c1371294!
RTMP_TimerListAdd: add timer obj c13711d4!
RTMP_TimerListAdd: add timer obj c1371204!
RTMP_TimerListAdd: add timer obj c137450c!
RTMP_TimerListAdd: add timer obj c1373d54!
RTMP_TimerListAdd: add timer obj c13744dc!
RTMP_TimerListAdd: add timer obj c1374818!
RTMP_TimerListAdd: add timer obj c1374758!
RTMP_TimerListAdd: add timer obj c1374788!
RTMP_TimerListAdd: add timer obj c1377a90!
RTMP_TimerListAdd: add timer obj c13772d8!
RTMP_TimerListAdd: add timer obj c1377a60!
RTMP_TimerListAdd: add timer obj c1377d9c!
RTMP_TimerListAdd: add timer obj c1377cdc!
RTMP_TimerListAdd: add timer obj c1377d0c!
RTMP_TimerListAdd: add timer obj c13becbc!
RTMP_TimerListAdd: add timer obj c13be504!
RTMP_TimerListAdd: add timer obj c13bec8c!
RTMP_TimerListAdd: add timer obj c13befc8!
RTMP_TimerListAdd: add timer obj c13becec!
RTMP_TimerListAdd: add timer obj c13bed1c!
RTMP_TimerListAdd: add timer obj c13bed4c!
RTMP_TimerListAdd: add timer obj c13d0e94!
RTMP_TimerListAdd: add timer obj c13d0fb0!
RTMP_TimerListAdd: add timer obj c13d0ec0!
RTMP_TimerListAdd: add timer obj c13bf3bc!
RTMP_TimerListAdd: add timer obj c135d508!
RTMP_TimerListAdd: add timer obj c1360a8c!
RTMP_TimerListAdd: add timer obj c1364010!
RTMP_TimerListAdd: add timer obj c1367594!
RTMP_TimerListAdd: add timer obj c136ab18!
RTMP_TimerListAdd: add timer obj c136e09c!
RTMP_TimerListAdd: add timer obj c1371620!
RTMP_TimerListAdd: add timer obj c1374ba4!
RTMP_TimerListAdd: add timer obj c13bf0c4!
default ApCliAPSDCapable[0]=1
RTMPSetDefaultChannel() : default channel to 1 
1. Phy Mode = 9
2. Phy Mode = 9
E2PROM: D0 target power=0xff20 
E2PROM: 40 MW Power Delta= 0 
3. Phy Mode = 9
AntCfgInit: primary/secondary ant 0/1
Initialize RF Central Registers for E2 !!!
Initialize RF Central Registers for E3 !!!
Initialize RF Channel Registers for E2 !!!
Initialize RF Channel Registers for E3 !!!
Initialize RF DCCal Registers for E2 !!!
Initialize RF DCCal Registers for E3 !!!
D1 = 0, D2 = 3, CalCode = 7 !!!
RT6352_Temperature_Init : BBPR49 = 0x0
RT6352_Temperature_Init : TemperatureRef25C = 0xfffffff6
Current Temperature from BBP_R49=0xfffffffd
 TX BW Filter Calibration !!!
 RX BW Filter Calibration !!!
LOFT Calibration Done!
IQCalibration Start!
IQCalibration Done! CH = 0, (gain= d, phase=3c)
IQCalibration Start!
IQCalibration Done! CH = 1, (gain= 1, phase= 2)
TX IQ Calibration Done!
internal ALC is not enabled in NVM !
MCS Set = ff ff 00 00 01
SYNC - BBP R4 to 20MHz.l
ralink_gpio:ioctl GPIO REG
info.irq = 1
The 8-BSSID mode is enabled, the BSSID byte5 MUST be the multiple of 8
@@@ ed_monitor_init : ===>
RTMP_TimerListAdd: add timer obj c14399b0!
@@@ ed_monitor_init : <===
Main bssid = 74:da:38:c6:92:2c
== rt28xx_init, Status=0
0x1300 = 00064300
@@@ ed_monitor_init : ===>
@@@ ed_monitor_init : <===
br0: port 3(ra0) entering forwarding state
br0: port 3(ra0) entering forwarding state
ralink_gpio:ioctl GPIO REG
info.irq = 1
```
