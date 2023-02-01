Image: gluon-ffrn-2.0.x-20230201-edimax-br-6208ac-v2-sysupgrade.bin

```
MT7620 # bootm
## Booting image at 82000000 ...
Magic number at 0x82000000 
   Image Name:   MIPS OpenWrt Linux-5.10.161
   Image Type:   MIPS Linux Kernel Image (lzma compressed)
   Data Size:    2165950 Bytes =  2.1 MB
   Load Address: 80000000
   Entry Point:  80000000
   Uncompressing Kernel Image ... OK
No initrd
## Transferring control to Linux (at address 80000000) ...
## Giving linux memsize in MB, 64

Starting kernel ...

[    0.000000] Linux version 5.10.161 (gluon@f4f244a87ec0) (mipsel-openwrt-linux-musl-gcc (OpenWrt GCC 11.2.0 r20042+10-28e1770a3b) 11.2.0, GNU ld (GNU Binutils) 2.37) #0 Mon Jan 30 3
[    0.000000] Board has DDR2
[    0.000000] Analog PMU set to hw control
[    0.000000] Digital PMU set to hw control
[    0.000000] SoC Type: MediaTek MT7620A ver:2 eco:6
[    0.000000] printk: bootconsole [early0] enabled
[    0.000000] CPU0 revision is: 00019650 (MIPS 24KEc)
[    0.000000] MIPS: machine is Edimax BR-6208AC v2
[    0.000000] Initrd not found or empty - disabling initrd
[    0.000000] Primary instruction cache 64kB, VIPT, 4-way, linesize 32 bytes.
[    0.000000] Primary data cache 32kB, 4-way, PIPT, no aliases, linesize 32 bytes
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x0000000000000000-0x0000000003ffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000000000000-0x0000000003ffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000000000000-0x0000000003ffffff]
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 16256
[    0.000000] Kernel command line: console=ttyS0,57600 rootfstype=squashfs,jffs2
[    0.000000] Dentry cache hash table entries: 8192 (order: 3, 32768 bytes, linear)
[    0.000000] Inode-cache hash table entries: 4096 (order: 2, 16384 bytes, linear)
[    0.000000] Writing ErrCtl register=0002d7ff
[    0.000000] Readback ErrCtl register=0002d7ff
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] Memory: 56532K/65536K available (5198K kernel code, 598K rwdata, 1136K rodata, 1188K init, 212K bss, 9004K reserved, 0K cma-reserved)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] NR_IRQS: 256
[    0.000000] CPU Clock: 580MHz
[    0.000000] clocksource: systick: mask: 0xffff max_cycles: 0xffff, max_idle_ns: 583261500 ns
[    0.000000] systick: enable autosleep mode
[    0.000000] systick: running - mult: 214748, shift: 32
[    0.000000] clocksource: MIPS: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 6590553264 ns
[    0.000012] sched_clock: 32 bits at 290MHz, resolution 3ns, wraps every 7405115902ns
[    0.015586] Calibrating delay loop... 385.84 BogoMIPS (lpj=1929216)
[    0.087802] pid_max: default: 32768 minimum: 301
[    0.097163] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.111567] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.129095] dyndbg: Ignore empty _ddebug table in a CONFIG_DYNAMIC_DEBUG_CORE build
[    0.148969] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.168448] futex hash table entries: 256 (order: -1, 3072 bytes, linear)
[    0.181964] pinctrl core: initialized pinctrl subsystem
[    0.194906] NET: Registered protocol family 16
[    0.204456] thermal_sys: Registered thermal governor 'step_wise'
[    0.699643] PCI host bridge /pcie@10140000 ranges:
[    0.720989]  MEM 0x0000000020000000..0x000000002fffffff
[    0.731361]   IO 0x0000000010160000..0x000000001016ffff
[    0.786194] rt2880_gpio 10000600.gpio: registering 24 gpios
[    0.797246] rt2880_gpio 10000600.gpio: registering 24 irq handlers
[    0.809842] rt2880_gpio 10000660.gpio: registering 32 gpios
[    0.820851] rt2880_gpio 10000660.gpio: registering 32 irq handlers
[    0.835159] PCI host bridge to bus 0000:00
[    0.843227] pci_bus 0000:00: root bus resource [mem 0x20000000-0x2fffffff]
[    0.856853] pci_bus 0000:00: root bus resource [io  0x10160000-0x1016ffff]
[    0.870510] pci_bus 0000:00: root bus resource [??? 0x00000000 flags 0x0]
[    0.884008] pci_bus 0000:00: No busn resource found for root bus, will use [bus 00-ff]
[    0.899814] pci 0000:00:00.0: [1814:0801] type 01 class 0x060400
[    0.911719] pci 0000:00:00.0: reg 0x10: [mem 0x00000000-0x7fffffff]
[    0.924169] pci 0000:00:00.0: reg 0x14: [mem 0x00000000-0x0000ffff]
[    0.936708] pci 0000:00:00.0: supports D1
[    0.944577] pci 0000:00:00.0: PME# supported from D0 D1 D3hot
[    0.958539] pci 0000:00:00.0: bridge configuration invalid ([bus 00-00]), reconfiguring
[    0.974584] pci 0000:01:00.0: [14c3:7650] type 00 class 0x028000
[    0.986432] pci 0000:01:00.0: reg 0x10: [mem 0x00000000-0x000fffff]
[    0.999000] pci 0000:01:00.0: PME# supported from D0 D3hot D3cold
[    1.011552] pci 0000:01:00.1: [14c3:8650] type 00 class 0x0d1100
[    1.023413] pci 0000:01:00.1: reg 0x10: [mem 0x00000000-0x000fffff]
[    1.035972] pci 0000:01:00.1: supports D1
[    1.043780] pci 0000:01:00.1: PME# supported from D0 D1 D3hot D3cold
[    1.058649] pci_bus 0000:01: busn_res: [bus 01-ff] end is updated to 01
[    1.071693] pci_bus 0000:00: busn_res: [bus 00-ff] end is updated to 01
[    1.084873] pci 0000:00:00.0: BAR 0: no space for [mem size 0x80000000]
[    1.097977] pci 0000:00:00.0: BAR 0: failed to assign [mem size 0x80000000]
[    1.111825] pci 0000:00:00.0: BAR 8: assigned [mem 0x20000000-0x201fffff]
[    1.125324] pci 0000:00:00.0: BAR 1: assigned [mem 0x20200000-0x2020ffff]
[    1.138834] pci 0000:01:00.0: BAR 0: assigned [mem 0x20000000-0x200fffff]
[    1.152330] pci 0000:01:00.1: BAR 0: assigned [mem 0x20100000-0x201fffff]
[    1.165825] pci 0000:00:00.0: PCI bridge to [bus 01]
[    1.175677] pci 0000:00:00.0:   bridge window [mem 0x20000000-0x201fffff]
[    1.196915] clocksource: Switched to clocksource systick
[    1.208751] NET: Registered protocol family 2
[    1.217676] IP idents hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    1.232897] tcp_listen_portaddr_hash hash table entries: 512 (order: 0, 4096 bytes, linear)
[    1.249471] TCP established hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    1.264635] TCP bind hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    1.278649] TCP: Hash tables configured (established 1024 bind 1024)
[    1.291451] UDP hash table entries: 256 (order: 0, 4096 bytes, linear)
[    1.304367] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes, linear)
[    1.318406] NET: Registered protocol family 1
[    1.327045] PCI: CLS 0 bytes, default 32
[    1.339356] rt-timer 10000100.timer: maximum frequency is 1220Hz
[    1.354078] workingset: timestamp_bits=30 max_order=14 bucket_order=0
[    1.371413] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    1.382904] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    1.404402] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
[    1.420455] gpio-export gpio_export: 1 gpio(s) exported
[    1.431065] Serial: 8250/16550 driver, 16 ports, IRQ sharing enabled
[    1.446599] printk: console [ttyS0] disabled
[    1.455123] 10000c00.uartlite: ttyS0 at MMIO 0x10000c00 (irq = 20, base_baud = 2500000) is a Palmchip BK-3103
[    1.474755] printk: console [ttyS0] enabled
[    1.474755] printk: console [ttyS0] enabled
[    1.491329] printk: bootconsole [early0] disabled
[    1.491329] printk: bootconsole [early0] disabled
[    1.525561] spi spi0.0: force spi mode3
[    1.534877] spi-nor spi0.0: w25q128 (16384 Kbytes)
[    1.544556] 5 fixed-partitions partitions found on MTD device spi0.0
[    1.557308] OF: Bad cell count for /palmbus@10000000/spi@b00/flash@0/partitions
[    1.571916] OF: Bad cell count for /palmbus@10000000/spi@b00/flash@0/partitions
[    1.587231] OF: Bad cell count for /palmbus@10000000/spi@b00/flash@0/partitions
[    1.601853] OF: Bad cell count for /palmbus@10000000/spi@b00/flash@0/partitions
[    1.616703] Creating 5 MTD partitions on "spi0.0":
[    1.626291] 0x000000000000-0x000000030000 : "u-boot"
[    1.639192] 0x000000030000-0x000000040000 : "u-boot-env"
[    1.651032] 0x000000040000-0x000000050000 : "factory"
[    1.663878] 0x000000050000-0x000000070000 : "cimage"
[    1.675051] 0x000000070000-0x000000800000 : "firmware"
[    1.688420] 2 uimage-fw partitions found on MTD device firmware
[    1.700308] Creating 2 MTD partitions on "firmware":
[    1.710212] 0x000000000000-0x000000210cf1 : "kernel"
[    1.720102] mtd: partition "kernel" doesn't end on an erase/write block -- force read-only
[    1.738666] 0x000000210cf1-0x000000790000 : "rootfs"
[    1.748635] mtd: partition "rootfs" doesn't start on an erase/write block boundary -- force read-only
[    1.768132] mtd: setting mtd6 (rootfs) as root device
[    1.779278] 1 squashfs-split partitions found on MTD device rootfs
[    1.791687] 0x00000057f000-0x000000790000 : "rootfs_data"
[    1.825973] gsw: internal ephy disabled
[    1.835029] gsw: setting port4 to ephy mode
[    1.843403] mtk_soc_eth 10100000.ethernet eth0 (uninitialized): port 4 link up (100Mbps/Full duplex)
[    1.870807] mtk_soc_eth 10100000.ethernet: port 5 - using fixed link parameters
[    1.887489] mtk_soc_eth 10100000.ethernet: loaded mt7620 driver
[    1.912778] mtk_soc_eth 10100000.ethernet: fixing up MHWTRAP register - bootloader probably played with it
[    1.932110] mtk_soc_eth 10100000.ethernet: loaded mt7530 driver
[    1.944330] mt7530: mdio central align
[    1.952522] mtk_soc_eth 10100000.ethernet eth0: mediatek frame engine at 0xb0100000, irq 5
[    1.969807] rt2880_wdt 10000120.watchdog: Initialized
[    1.981392] NET: Registered protocol family 10
[    1.998407] Segment Routing with IPv6
[    2.005852] NET: Registered protocol family 17
[    2.014847] bridge: filtering via arp/ip/ip6tables is no longer available by default. Update your scripts to load br_netfilter if you need this.
[    2.040690] 8021q: 802.1Q VLAN Support v1.8
[    2.075612] VFS: Mounted root (squashfs filesystem) readonly on device 31:6.
[    2.096366] Freeing unused kernel memory: 1188K
[    2.105429] This architecture does not have kernel memory protection.
[    2.118287] Run /sbin/init as init process
[    3.858156] init: Console is alive
[    3.865512] init: - watchdog -
[    7.239485] kmodloader: loading kernel modules from /etc/modules-boot.d/*
[    7.668938] usbcore: registered new interface driver usbfs
[    7.680043] usbcore: registered new interface driver hub
[    7.690742] usbcore: registered new device driver usb
[    7.720923] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    7.736060] ehci-fsl: Freescale EHCI Host controller driver
[    7.749993] ehci-platform: EHCI generic platform driver
[    7.770970] phy phy-usbphy.0: remote usb device wakeup disabled
[    7.782786] phy phy-usbphy.0: UTMI 16bit 30MHz
[    7.791640] ehci-platform 101c0000.ehci: EHCI Host Controller
[    7.803116] ehci-platform 101c0000.ehci: new USB bus registered, assigned bus number 1
[    7.819037] ehci-platform 101c0000.ehci: irq 26, io mem 0x101c0000
[    7.840432] ehci-platform 101c0000.ehci: USB 2.0 started, EHCI 1.00
[    7.854081] hub 1-0:1.0: USB hub found
[    7.862444] hub 1-0:1.0: 1 port detected
[    7.876927] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    7.892997] ohci-platform: OHCI generic platform driver
[    7.903935] ohci-platform 101c1000.ohci: Generic Platform OHCI controller
[    7.917535] ohci-platform 101c1000.ohci: new USB bus registered, assigned bus number 2
[    7.933441] ohci-platform 101c1000.ohci: irq 26, io mem 0x101c1000
[    7.973091] hub 2-0:1.0: USB hub found
[    7.981498] hub 2-0:1.0: 1 port detected
[    7.997723] kmodloader: done loading kernel modules from /etc/modules-boot.d/*
[    8.016609] init: - preinit -
[   10.874693] random: jshn: uninitialized urandom read (4 bytes read)
[   11.002814] random: jshn: uninitialized urandom read (4 bytes read)
[   11.037605] random: jshn: uninitialized urandom read (4 bytes read)
[   11.297925] mtk_soc_eth 10100000.ethernet eth0: port 5 link up (1000Mbps/Full duplex)
[   11.314229] 8021q: adding VLAN 0 to HW filter on device eth0
[   11.325830] IPv6: ADDRCONF(NETDEV_CHANGE): eth0: link becomes ready
Press the [f] key and hit [enter] to enter failsafe mode
Press the [1], [2], [3] or [4] key and hit [enter] to select the debug level
[   13.601780] jffs2: notice: (465) jffs2_build_xattr_subsystem: complete building xattr subsystem, 48 of xdatum (16 unchecked, 32 orphan) and 55 of xref (32 dead, 0 orphan) found.
[   13.638740] mount_root: switching to jffs2 overlay
[   13.658313] overlayfs: upper fs does not support tmpfile.
[   13.698753] urandom-seed: Seed file not found (/etc/urandom.seed)
[   14.352009] mtk_soc_eth 10100000.ethernet eth0: port 5 link down
[   14.379587] procd: - early -
[   14.385866] procd: - watchdog -
[   15.544912] procd: - watchdog -
[   15.554197] procd: - ubus -
[   16.011833] random: ubusd: uninitialized urandom read (4 bytes read)
[   16.041877] random: ubusd: uninitialized urandom read (4 bytes read)
[   16.055369] random: ubusd: uninitialized urandom read (4 bytes read)
[   16.073479] procd: - init -
Please press Enter to activate this console.
[   17.825781] kmodloader: loading kernel modules from /etc/modules.d/*
[   18.513307] tun: Universal TUN/TAP device driver, 1.6
[   18.537597] l2tp_core: L2TP core driver, V2.0
[   18.549032] l2tp_netlink: L2TP netlink interface
[   18.562477] l2tp_eth: L2TP ethernet pseudowire support (L2TPv3)
[   18.624610] GACT probability on
[   18.642727] Mirror/redirect action on
[   18.716201] u32 classifier
[   18.721690]     input device check on
[   18.728985]     Actions configured
[   18.821547] Simple TC action Loaded
[   18.908827] Loading modules backported from Linux version v5.15.81-0-ge4a7232c917c
[   18.924006] Backport generated by backports.git v5.15.81-1-0-ge1867d55
[   19.177016] xt_time: kernel timezone is -0000
[   19.378223] batman_adv: B.A.T.M.A.N. advanced 2022.0-openwrt-7 (compatibility version 15) loaded
[   19.407391] mt76x0e 0000:01:00.0: card - bus=0x1, slot = 0x0 irq=4
[   19.420082] mt76x0e 0000:01:00.0: ASIC revision: 76100002
[   19.442897] mt76x0e 0000:01:00.0: Firmware Version: 0.1.00
[   19.540546] mt76x0e 0000:01:00.0: EEPROM ver:01 fae:00
[   19.608960] rt2800_wmac 10180000.wmac: loaded eeprom from mtd device "factory"
[   19.623454] ieee80211 phy1: rt2x00_set_rt: Info - RT chipset 6352, rev 0500 detected
[   19.638924] ieee80211 phy1: rt2x00_set_rf: Info - RF chipset 7620 detected
[   19.709788] kmodloader: done loading kernel modules from /etc/modules.d/*
[   23.926532] random: jshn: uninitialized urandom read (4 bytes read)
[   24.231295] random: ubusd: uninitialized urandom read (4 bytes read)
[   24.244441] random: ubus: uninitialized urandom read (4 bytes read)
[   25.015805] random: jshn: uninitialized urandom read (4 bytes read)
[   28.516468] urngd: jent-rng init failed, err: 2
[   36.179177] random: crng init done
[   36.185969] random: 65 urandom warning(s) missed due to ratelimiting
[   40.912970] mtk_soc_eth 10100000.ethernet eth0: port 5 link up (1000Mbps/Full duplex)
[   40.928829] 8021q: adding VLAN 0 to HW filter on device eth0
[   40.965715] br-setup: port 1(eth0) entered blocking state
[   40.976554] br-setup: port 1(eth0) entered disabled state
[   40.987728] device eth0 entered promiscuous mode
[   41.089240] br-setup: port 1(eth0) entered blocking state
[   41.100034] br-setup: port 1(eth0) entered forwarding state
[   41.959438] IPv6: ADDRCONF(NETDEV_CHANGE): br-setup: link becomes ready



BusyBox v1.35.0 (2022-11-11 12:37:07 UTC) built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 OpenWrt 22.03-SNAPSHOT, r20032+10-4b7f9e42e2
 -----------------------------------------------------
root@ffrn-74da38c6922d:/#
```