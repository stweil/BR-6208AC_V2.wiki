Image: openwrt-ramips-mt7620-edimax_br-6208ac-v2-squashfs-sysupgrade.bin

```
U-Boot 1.1.3 (Aug  2 2016 - 13:38:35)

Board: Ralink APSoC DRAM:  64 MB
relocate_code Pointer at: 83fb4000
enable ephy clock...done. rf reg 29 = 5
SSC disabled.
************** Init GPIO Pin Start **************
RALINK_GPIOMODE_UARTF=0x00009801
************** Init GPIO Pin Done **************
******************************
Software System Reset Occurred
******************************
spi_wait_nsec: 29 
spi device id: ef 40 18 0 0 (40180000)
find flash: W25Q128BV
raspi_read: from:30000 len:1000 
raspi_read: from:30000 len:1000 
============================================ 
Ralink UBoot Version: 4.1.2.0
-------------------------------------------- 
ASIC 7620_MP (Port5<->None)
DRAM component: 512 Mbits DDR, width 16
DRAM bus: 16 bit
Total memory: 64 MBytes
Flash component: SPI Flash
Date:Aug  2 2016  Time:13:38:35
============================================ 
icache: sets:512, ways:4, linesz:32 ,total:65536
dcache: sets:256, ways:4, linesz:32 ,total:32768 

 ##### The CPU freq = 580 MHZ #### 
 estimate memory size =64 Mbytes

Please choose the operation: 
   1: Load system code to SDRAM via TFTP. 
   2: Load system code then write to Flash via TFTP. 
   3: Boot system code via Flash (default).
   4: Entr boot command line interface.
   5: Load ucos code to SDRAM via TFTP Client. 
   7: Load Boot Loader code then write to Flash via Serial. 
   9: Load Boot Loader code then write to Flash via TFTP. 
 2  1  0 
   
3: System Boot system code via Flash.
## Booting image at bc070000 ...
raspi_read: from:70000 len:40 
Magic number at 0xBC070000 
raspi_read: from:70014 len:40 
   Image Name:   MIPS OpenWrt Linux-5.10.167
   Image Type:   MIPS Linux Kernel Image (lzma compressed)
   Data Size:    2188298 Bytes =  2.1 MB
   Load Address: 80000000
   Entry Point:  80000000
raspi_read: from:70054 len:21640a 
   Uncompressing Kernel Image ... OK
No initrd
## Transferring control to Linux (at address 80000000) ...
## Giving linux memsize in MB, 64

Starting kernel ...

[    0.000000] Linux version 5.10.167 (stweil@noname) (mipsel-openwrt-linux-musl-gcc (OpenWrt GCC 12.2.0 r22049+1-cfe733aa09) 12.2.0, GNU ld (GNU Binutils) 2.39) #0 Sat Feb 11 12:13:59 2023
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
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 16240
[    0.000000] Kernel command line: console=ttyS0,57600 rootfstype=squashfs,jffs2
[    0.000000] Dentry cache hash table entries: 8192 (order: 3, 32768 bytes, linear)
[    0.000000] Inode-cache hash table entries: 4096 (order: 2, 16384 bytes, linear)
[    0.000000] Writing ErrCtl register=0007f7f0
[    0.000000] Readback ErrCtl register=0007f7f0
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] Memory: 56408K/65536K available (5266K kernel code, 621K rwdata, 1120K rodata, 1176K init, 209K bss, 9128K reserved, 0K cma-reserved)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] NR_IRQS: 256
[    0.000000] CPU Clock: 580MHz
[    0.000000] clocksource: systick: mask: 0xffff max_cycles: 0xffff, max_idle_ns: 583261500 ns
[    0.000000] systick: enable autosleep mode
[    0.000000] systick: running - mult: 214748, shift: 32
[    0.000000] clocksource: MIPS: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 6590553264 ns
[    0.000011] sched_clock: 32 bits at 290MHz, resolution 3ns, wraps every 7405115902ns
[    0.015573] Calibrating delay loop... 385.84 BogoMIPS (lpj=1929216)
[    0.087815] pid_max: default: 32768 minimum: 301
[    0.097196] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.111597] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.129694] dyndbg: Ignore empty _ddebug table in a CONFIG_DYNAMIC_DEBUG_CORE build
[    0.150030] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.169518] futex hash table entries: 256 (order: -1, 3072 bytes, linear)
[    0.183114] pinctrl core: initialized pinctrl subsystem
[    0.194631] NET: Registered protocol family 16
[    0.481868] PCI host bridge /pcie@10140000 ranges:
[    0.491283]  MEM 0x0000000020000000..0x000000002fffffff
[    0.501646]   IO 0x0000000010160000..0x000000001016ffff
[    0.566699] rt2880_gpio 10000600.gpio: registering 24 gpios
[    0.577754] rt2880_gpio 10000600.gpio: registering 24 irq handlers
[    0.590340] rt2880_gpio 10000638.gpio: registering 16 gpios
[    0.601341] rt2880_gpio 10000638.gpio: registering 16 irq handlers
[    0.613968] rt2880_gpio 10000660.gpio: registering 32 gpios
[    0.624971] rt2880_gpio 10000660.gpio: registering 32 irq handlers
[    0.639075] PCI host bridge to bus 0000:00
[    0.647085] pci_bus 0000:00: root bus resource [mem 0x20000000-0x2fffffff]
[    0.660803] pci_bus 0000:00: root bus resource [io  0x10160000-0x1016ffff]
[    0.674425] pci_bus 0000:00: root bus resource [??? 0x00000000 flags 0x0]
[    0.687923] pci_bus 0000:00: No busn resource found for root bus, will use [bus 00-ff]
[    0.703731] pci 0000:00:00.0: [1814:0801] type 01 class 0x060400
[    0.715632] pci 0000:00:00.0: reg 0x10: [mem 0x00000000-0x7fffffff]
[    0.728077] pci 0000:00:00.0: reg 0x14: [mem 0x20200000-0x2020ffff]
[    0.740613] pci 0000:00:00.0: supports D1
[    0.748491] pci 0000:00:00.0: PME# supported from D0 D1 D3hot
[    0.762688] pci 0000:01:00.0: [14c3:7650] type 00 class 0x028000
[    0.774560] pci 0000:01:00.0: reg 0x10: [mem 0x00000000-0x000fffff]
[    0.787106] pci 0000:01:00.0: PME# supported from D0 D3hot D3cold
[    0.799520] pci 0000:01:00.1: [14c3:8650] type 00 class 0x0d1100
[    0.811382] pci 0000:01:00.1: reg 0x10: [mem 0x00000000-0x000fffff]
[    0.823926] pci 0000:01:00.1: supports D1
[    0.831740] pci 0000:01:00.1: PME# supported from D0 D1 D3hot D3cold
[    0.846772] pci_bus 0000:01: busn_res: [bus 01-ff] end is updated to 01
[    0.859821] pci_bus 0000:00: busn_res: [bus 00-ff] end is updated to 01
[    0.872983] pci 0000:00:00.0: BAR 0: no space for [mem size 0x80000000]
[    0.886098] pci 0000:00:00.0: BAR 0: failed to assign [mem size 0x80000000]
[    0.899943] pci 0000:00:00.0: BAR 8: assigned [mem 0x20000000-0x201fffff]
[    0.913445] pci 0000:00:00.0: BAR 1: assigned [mem 0x20200000-0x2020ffff]
[    0.926955] pci 0000:01:00.0: BAR 0: assigned [mem 0x20000000-0x200fffff]
[    0.940452] pci 0000:01:00.1: BAR 0: assigned [mem 0x20100000-0x201fffff]
[    0.953948] pci 0000:00:00.0: PCI bridge to [bus 01]
[    0.963802] pci 0000:00:00.0:   bridge window [mem 0x20000000-0x201fffff]
[    0.987934] clocksource: Switched to clocksource systick
[    0.999855] NET: Registered protocol family 2
[    1.008763] IP idents hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    1.023837] tcp_listen_portaddr_hash hash table entries: 512 (order: 0, 4096 bytes, linear)
[    1.040458] TCP established hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    1.055577] TCP bind hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    1.069590] TCP: Hash tables configured (established 1024 bind 1024)
[    1.082381] UDP hash table entries: 256 (order: 0, 4096 bytes, linear)
[    1.095294] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes, linear)
[    1.109449] NET: Registered protocol family 1
[    1.118095] PCI: CLS 0 bytes, default 32
[    1.131267] rt-timer 10000100.timer: maximum frequency is 1220Hz
[    1.146611] workingset: timestamp_bits=14 max_order=14 bucket_order=0
[    1.164672] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    1.176180] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    1.199170] gpio-export gpio_export: 1 gpio(s) exported
[    1.209817] Serial: 8250/16550 driver, 2 ports, IRQ sharing disabled
[    1.223510] printk: console [ttyS0] disabled
[    1.232024] 10000c00.uartlite: ttyS0 at MMIO 0x10000c00 (irq = 20, base_baud = 2500000) is a Palmchip BK-3103
[    1.251668] printk: console [ttyS0] enabled
[    1.251668] printk: console [ttyS0] enabled
[    1.268228] printk: bootconsole [early0] disabled
[    1.268228] printk: bootconsole [early0] disabled
[    1.298819] spi spi0.0: force spi mode3
[    1.307871] spi-nor spi0.0: w25q128 (16384 Kbytes)
[    1.317591] 6 fixed-partitions partitions found on MTD device spi0.0
[    1.330325] OF: Bad cell count for /palmbus@10000000/spi@b00/flash@0/partitions
[    1.344926] OF: Bad cell count for /palmbus@10000000/spi@b00/flash@0/partitions
[    1.360094] OF: Bad cell count for /palmbus@10000000/spi@b00/flash@0/partitions
[    1.374736] OF: Bad cell count for /palmbus@10000000/spi@b00/flash@0/partitions
[    1.389581] Creating 6 MTD partitions on "spi0.0":
[    1.399168] 0x000000000000-0x000000030000 : "u-boot"
[    1.412481] 0x000000030000-0x000000040000 : "u-boot-env"
[    1.424446] 0x000000040000-0x000000050000 : "factory"
[    1.437695] 0x000000050000-0x000000070000 : "cimage"
[    1.449049] 0x000000070000-0x000000fe0000 : "firmware"
[    1.462615] 2 uimage-fw partitions found on MTD device firmware
[    1.474505] Creating 2 MTD partitions on "firmware":
[    1.484418] 0x000000000000-0x00000021645e : "kernel"
[    1.494311] mtd: partition "kernel" doesn't end on an erase/write block -- force read-only
[    1.513043] 0x00000021645e-0x000000f70000 : "rootfs"
[    1.523017] mtd: partition "rootfs" doesn't start on an erase/write block boundary -- force read-only
[    1.542602] mtd: setting mtd6 (rootfs) as root device
[    1.553881] 1 squashfs-split partitions found on MTD device rootfs
[    1.566301] 0x00000074b000-0x000000f70000 : "rootfs_data"
[    1.578521] 0x000000fe0000-0x000001000000 : "freespace"
[    1.617769] gsw: ephy base address: 12
[    1.626633] gsw: setting port4 to ephy mode
[    1.635357] mtk_soc_eth 10100000.ethernet: mdio-bus disabled
[    1.646919] mtk_soc_eth 10100000.ethernet: loaded mt7620 driver
[    1.659466] mtk_soc_eth 10100000.ethernet eth0: mediatek frame engine at 0xb0100000, irq 5
[    1.676684] rt2880_wdt 10000120.watchdog: Initialized
[    1.688183] NET: Registered protocol family 10
[    1.703083] Segment Routing with IPv6
[    1.710609] NET: Registered protocol family 17
[    1.719586] 8021q: 802.1Q VLAN Support v1.8
[    1.757514] VFS: Mounted root (squashfs filesystem) readonly on device 31:6.
[    1.778234] Freeing unused kernel memory: 1176K
[    1.787254] This architecture does not have kernel memory protection.
[    1.800142] Run /sbin/init as init process
[    3.212610] init: Console is alive
[    3.220096] init: - watchdog -
[    3.595336] mtk_soc_eth 10100000.ethernet eth0: port 4 link up (100Mbps/Full duplex)
[    3.679168] mtk_soc_eth 10100000.ethernet eth0: port 1 link up (100Mbps/Full duplex)
[    6.642900] kmodloader: loading kernel modules from /etc/modules-boot.d/*
[    6.800430] usbcore: registered new interface driver usbfs
[    6.811531] usbcore: registered new interface driver hub
[    6.822234] usbcore: registered new device driver usb
[    6.836588] gpio-keys keys: Button node 'gpio10' without keycode
[    6.848683] gpio-keys: probe of keys failed with error -22
[    6.864530] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    6.879800] fsl-ehci: Freescale EHCI Host controller driver
[    6.893927] ehci-platform: EHCI generic platform driver
[    6.914937] phy phy-usbphy.0: remote usb device wakeup disabled
[    6.926747] phy phy-usbphy.0: UTMI 16bit 30MHz
[    6.935602] ehci-platform 101c0000.ehci: EHCI Host Controller
[    6.947086] ehci-platform 101c0000.ehci: new USB bus registered, assigned bus number 1
[    6.963029] ehci-platform 101c0000.ehci: irq 26, io mem 0x101c0000
[    6.983463] ehci-platform 101c0000.ehci: USB 2.0 started, EHCI 1.00
[    6.997157] hub 1-0:1.0: USB hub found
[    7.005641] hub 1-0:1.0: 1 port detected
[    7.020251] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    7.036790] ohci-platform: OHCI generic platform driver
[    7.047768] ohci-platform 101c1000.ohci: Generic Platform OHCI controller
[    7.061367] ohci-platform 101c1000.ohci: new USB bus registered, assigned bus number 2
[    7.077298] ohci-platform 101c1000.ohci: irq 26, io mem 0x101c1000
[    7.116767] hub 2-0:1.0: USB hub found
[    7.125299] hub 2-0:1.0: 1 port detected
[    7.143461] kmodloader: done loading kernel modules from /etc/modules-boot.d/*
[    7.162524] init: - preinit -
[   10.004766] random: jshn: uninitialized urandom read (4 bytes read)
[   10.259810] random: jshn: uninitialized urandom read (4 bytes read)
[   10.296717] random: jshn: uninitialized urandom read (4 bytes read)
[   10.598898] 8021q: adding VLAN 0 to HW filter on device eth0
Press the [f] key and hit [enter] to enter failsafe mode
Press the [1], [2], [3] or [4] key and hit [enter] to select the debug level
[   12.708058] jffs2: notice: (448) jffs2_build_xattr_subsystem: complete building xattr subsystem, 39 of xdatum (13 unchecked, 26 orphan) and 46 of xref (4 dead, 27 orphan) found.
[   12.742744] mount_root: switching to jffs2 overlay
[   12.767239] overlayfs: upper fs does not support tmpfile.
[   12.791608] urandom-seed: Seeding with /etc/urandom.seed
[   13.120802] procd: - early -
[   13.128461] procd: - watchdog -
[   13.866476] procd: - watchdog -
[   13.875582] procd: - ubus -
[   14.192211] random: ubusd: uninitialized urandom read (4 bytes read)
[   14.208464] random: ubusd: uninitialized urandom read (4 bytes read)
[   14.221925] random: ubusd: uninitialized urandom read (4 bytes read)
[   14.265019] procd: - init -
Please press Enter to activate this console.
[   15.239979] random: jshn: uninitialized urandom read (4 bytes read)
[   15.431149] random: ubusd: uninitialized urandom read (4 bytes read)
[   15.445886] random: ubus: uninitialized urandom read (4 bytes read)
[   16.407778] kmodloader: loading kernel modules from /etc/modules.d/*
[   16.913109] urngd: jent-rng init failed, err: 2
[   16.963074] hid: raw HID events driver (C) Jiri Kosina
[   17.007922] Bluetooth: Core ver 2.22
[   17.015281] NET: Registered protocol family 31
[   17.024154] Bluetooth: HCI device and connection manager initialized
[   17.036833] Bluetooth: HCI socket layer initialized
[   17.046559] Bluetooth: L2CAP socket layer initialized
[   17.056659] Bluetooth: SCO socket layer initialized
[   17.070207] Bluetooth: BNEP (Ethernet Emulation) ver 1.3
[   17.080872] Bluetooth: BNEP filters: protocol multicast
[   17.091316] Bluetooth: BNEP socket layer initialized
[   17.112258] usbcore: registered new interface driver btusb
[   17.126513] Loading modules backported from Linux version v6.1-rc8-0-g76dcd734eca2
[   17.141681] Backport generated by backports.git v5.15.81-1-41-g02e352527db5
[   17.160278] Bluetooth: HCI UART driver ver 2.3
[   17.169216] Bluetooth: HCI UART protocol H4 registered
[   17.179464] Bluetooth: HCI UART protocol BCSP registered
[   17.194076] Bluetooth: HIDP (Human Interface Emulation) ver 1.2
[   17.205964] Bluetooth: HIDP socket layer initialized
[   17.248883] Bluetooth: RFCOMM TTY layer initialized
[   17.258716] Bluetooth: RFCOMM socket layer initialized
[   17.269020] Bluetooth: RFCOMM ver 1.11
[   17.303860] xt_time: kernel timezone is -0000
[   18.103504] PPP generic driver version 2.4.2
[   18.115871] NET: Registered protocol family 24
[   18.159795] mt76x0e 0000:01:00.0: card - bus=0x1, slot = 0x0 irq=4
[   18.172562] mt76x0e 0000:01:00.0: ASIC revision: 76100002
[   18.185964] mt76x0e 0000:01:00.0: Firmware Version: 0.1.00
[   18.281514] mt76x0e 0000:01:00.0: EEPROM ver:01 fae:00
[   18.374795] rt2800_wmac 10180000.wmac: loaded eeprom from mtd device "factory"
[   18.389276] ieee80211 phy1: rt2x00_set_rt: Info - RT chipset 6352, rev 0500 detected
[   18.404768] ieee80211 phy1: rt2x00_set_rf: Info - RF chipset 7620 detected
[   18.500698] kmodloader: done loading kernel modules from /etc/modules.d/*
[   19.105692] random: jshn: uninitialized urandom read (4 bytes read)
[   32.730037] random: crng init done
[   32.736830] random: 91 urandom warning(s) missed due to ratelimiting
[   48.892293] 8021q: adding VLAN 0 to HW filter on device eth0
[   48.920679] br-lan: port 1(eth0) entered blocking state
[   48.931189] br-lan: port 1(eth0) entered disabled state
[   48.942073] device eth0 entered promiscuous mode
[   49.006950] br-lan: port 1(eth0) entered blocking state
[   49.017440] br-lan: port 1(eth0) entered forwarding state
[   49.910139] IPv6: ADDRCONF(NETDEV_CHANGE): br-lan: link becomes ready
[   56.885931] mtk_soc_eth 10100000.ethernet eth0: port 1 link down
[   58.986538] mtk_soc_eth 10100000.ethernet eth0: port 1 link up (100Mbps/Full duplex)
[   59.743393] br-lan: port 2(phy1-ap0) entered blocking state
[   59.754683] br-lan: port 2(phy1-ap0) entered disabled state
[   59.766235] device phy1-ap0 entered promiscuous mode
[   60.504899] br-lan: port 3(phy0-ap0) entered blocking state
[   60.516090] br-lan: port 3(phy0-ap0) entered disabled state
[   60.527613] device phy0-ap0 entered promiscuous mode
[   60.537695] br-lan: port 3(phy0-ap0) entered blocking state
[   60.548830] br-lan: port 3(phy0-ap0) entered forwarding state
[   60.683691] br-lan: port 3(phy0-ap0) entered disabled state
[   60.920693] IPv6: ADDRCONF(NETDEV_CHANGE): phy0-ap0: link becomes ready
[   60.934170] br-lan: port 3(phy0-ap0) entered blocking state
[   60.945317] br-lan: port 3(phy0-ap0) entered forwarding state
[   62.116950] phy1-sta0: authenticate with c0:25:06:e0:cb:fb
[   62.128079] phy1-sta0: 80 MHz not supported, disabling VHT
[   62.147933] phy1-sta0: send auth to c0:25:06:e0:cb:fb (try 1/3)
[   62.162242] phy1-sta0: authenticated
[   62.173564] phy1-sta0: associate with c0:25:06:e0:cb:fb (try 1/3)
[   62.187686] phy1-sta0: RX AssocResp from c0:25:06:e0:cb:fb (capab=0x1431 status=0 aid=2)
[   62.204744] phy1-sta0: associated
[   62.211599] phy1-sta0: Limiting TX power to 20 (20 - 0) dBm as advertised by c0:25:06:e0:cb:fb
[   62.270920] IPv6: ADDRCONF(NETDEV_CHANGE): phy1-sta0: link becomes ready
[   62.678260] IPv6: ADDRCONF(NETDEV_CHANGE): phy1-ap0: link becomes ready
[   62.691759] br-lan: port 2(phy1-ap0) entered blocking state
[   62.702910] br-lan: port 2(phy1-ap0) entered forwarding state



BusyBox v1.36.0 (2023-02-10 21:45:07 UTC) built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 OpenWrt SNAPSHOT, r22049+3-cfe733aa09
 -----------------------------------------------------
root@OpenWrt:/# 
```
