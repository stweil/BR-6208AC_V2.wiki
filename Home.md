Welcome to the BR-6208AC V2 wiki!

## Links

* https://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/de/wireless_routers_ac750/br-6208ac_v2/
* https://www.edimax.com/edimax/download/download/data/edimax/global/download/undefined/for_home/wireless_routers_ac750/br-6208ac_v2

* http://en.techinfodepot.shoutwiki.com/wiki/Edimax_BR-6208AC_v2

* https://openwrt.org/toh/hwdata/edimax/start
* https://forum.openwrt.org/t/ethernet-issue-on-mt7620-board-after-installing-custom-firmware/129014/11
* https://github.com/openwrt/openwrt

* https://u-boot.readthedocs.io/

* https://wireless.wiki.kernel.org/en/users/documentation/iw

## Build manufacturer firmware

### Get source code

```
cd $HOME/Downloads/
wget https://www.edimax.com/edimax/mw/cufiles/files/download/OpenSourceCode/BR-6208AC_V2_1.02_GPL.zip
unzip BR-6208AC_V2_1.02_GPL.zip 
cd /home/
tar xzf /data/stweil/src/github/stweil/BR-6208AC_V2_1.02_GPL/20170417_BR6477AC_Edimax_GPL.tar.gz 
```

### Docker build

```
docker run --name fedora --volume $HOME:$HOME -it docker.io/fedora:25 /bin/bash
```

### Podman build

```
podman run --arch x86_64 --name fedora --volume $HOME:$HOME -it docker.io/fedora:25 /bin/bash
```

### Build commands in Docker / Podman

```
# Update package sources and packages which were already installed.
dnf update -y
dnf groupinstall -y "Development tools"
# Install packages required for build.
dnf install -y gcc-c++ ncurses-devel flex zlib-devel byacc bison cmake sharutils lzma lzma-devel xz-devel rcs gperf
# Install additional packages required for build.
dnf install -y automake bzip2 hostname net-tools perl-Pod-Html procps time which
# Install package required for execution of 32-bit code.
dnf install -y glibc.i686
# Downgrade make package. TODO: Is this really needed?
dnf --nogpgcheck --releasever=13 -y downgrade make

## Go to build path and start build.
cd /home/BR6477AC_Edimax/
nohup time ./BUILD.sh BR-6208ACv2 | tee -a build.log
```

#### Build protocol

```
[...]
********************************************************************************
*                                 Build Image                                  *
********************************************************************************


LZMA 4.65 : Igor Pavlov : Public domain : 2009-02-03
Image Name:   Linux Kernel Image
Created:      Wed Feb  1 16:49:24 2023
Image Type:   MIPS Linux Kernel Image (lzma compressed)
Data Size:    6668204 Bytes = 6511.92 kB = 6.36 MB
Load Address: 0x80000000
Entry Point:  0x8000C2F0
Kernel Size:  0x00000000
Generate kernel image successfully, length=6668270 (0x0065bfee), checksum=0x5d5d
uboot-MT7620-SPI-64M-16BIT-Edimax-BR6278AC.bin
-rwxrwxrwx 1 root root 16777216 Feb  1 16:49 ./BR6278AC/Edimax/Factory/BR6278AC_Edimax_1.02_GPL_mp.bin
-rwxr-xr-x 1 root root  6668290 Feb  1 16:49 ./BR6278AC/Edimax/Tester/BR6278AC_Edimax_1.02_GPL_upg.bin
Start Time -->Wed Feb 1 16:42:19 UTC 2023
End Time   -->Wed Feb 1 16:49:24 UTC 2023
365.87user 67.41system 7:06.92elapsed 101%CPU (0avgtext+0avgdata 331152maxresident)k
1104inputs+810920outputs (23major+21635967minor)pagefaults 0swaps
```

### Notes

The firmware allows telnet connections to the router IP 192.168.2.1 with username `root` and password `edimax`.

```
# ifconfig 
br0       Link encap:Ethernet  HWaddr 74:DA:38:C6:92:2C  
          inet addr:192.168.2.1  Bcast:192.168.2.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:2261 errors:0 dropped:0 overruns:0 frame:0
          TX packets:2520 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:120174 (117.3 KiB)  TX bytes:1308490 (1.2 MiB)

eth2      Link encap:Ethernet  HWaddr 74:DA:38:C6:92:2C  
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:2289 errors:0 dropped:0 overruns:0 frame:0
          TX packets:2522 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:162684 (158.8 KiB)  TX bytes:1318654 (1.2 MiB)
          Interrupt:3 

eth2.1    Link encap:Ethernet  HWaddr 74:DA:38:C6:92:2C  
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:2261 errors:0 dropped:0 overruns:0 frame:0
          TX packets:2520 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:129218 (126.1 KiB)  TX bytes:1318570 (1.2 MiB)

eth2.2    Link encap:Ethernet  HWaddr 74:DA:38:C6:92:2E  
          UP BROADCAST RUNNING MULTICAST  MTU:0  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.255.255.255
          UP LOOPBACK RUNNING  MTU:16436  Metric:1
          RX packets:11 errors:0 dropped:0 overruns:0 frame:0
          TX packets:11 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:2093 (2.0 KiB)  TX bytes:2093 (2.0 KiB)

ra0       Link encap:Ethernet  HWaddr 74:DA:38:C6:92:2C  
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
          Interrupt:4 

rai0      Link encap:Ethernet  HWaddr 74:DA:38:C6:92:2D  
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
          Interrupt:13 

# ps w 
  PID USER       VSZ STAT COMMAND
    1 root      1680 S    init       
    2 root         0 SW   [kthreadd]
    3 root         0 SW   [ksoftirqd/0]
    4 root         0 SW   [kworker/0:0]
    5 root         0 SW   [kworker/u:0]
    6 root         0 SW<  [khelper]
    7 root         0 SW   [sync_supers]
    8 root         0 SW   [bdi-default]
    9 root         0 SW<  [kblockd]
   10 root         0 SW   [kswapd0]
   11 root         0 SW   [mtdblock0]
   12 root         0 SW   [mtdblock1]
   13 root         0 SW   [mtdblock2]
   14 root         0 SW   [mtdblock3]
   15 root         0 SW   [mtdblock4]
   16 root         0 SW   [mtdblock5]
   17 root         0 SW   [mtdblock6]
   18 root         0 SW   [mtdblock7]
   20 root      1688 S    -/bin/sh 
   21 root         0 SW   [kworker/0:1]
   61 root      1692 S    syslogd -C 
  341 root      1684 S    /sbin/watchdog -t 3 -F /dev/watchdog 
  639 root         0 SW   [kworker/u:1]
  703 root         0 SW   [RtmpCmdQTask]
  704 root         0 SW   [RtmpWscTask]
  852 root      1680 S    udhcpd /var/udhcpd.conf 
 1032 root      2000 S    dhcpc.sh -c                                                                                               
 1042 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1047 root       956 S    /bin/lld2d br0 
 1111 root      1688 S    udhcpc -i eth2.2 -p /etc/udhcpc/udhcpc-eth2.2.pid -s /etc/udhcpc/eth2.2.sh 
 1115 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1116 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1117 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1119 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1120 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1121 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1122 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1124 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1125 root      2368 S    wscd -w /etc/xml -m 1 -a 192.168.2.1 -i ra0 
 1131 root      2008 S    /bin/cleanlog.sh -c                                                                                       
 1132 root      2088 S    /bin/led.sh -c                                                                                            
 1151 root      1692 S    crond -L /var/cron/crond.log -l 0 
 1181 root       968 S    axhttpd -w /tmp/www 
 1199 root      2064 S    webs 
 1419 root      2000 S    /bin/run_iqv2.sh -c                                                                                       
 1460 root      1360 S    dnrd -c off -s 8.8.8.8 
 1755 root         0 SW   [RtmpCmdQTask]
 1756 root         0 SW   [RtmpWscTask]
 1861 root       824 S    setup 
 1869 root      1680 S    telnetd 
 1877 root      1700 S    -sh 
21945 root      1672 S    sleep 10 
21971 root       820 S    /bin/gpio 0 1 0 
21976 root      1672 S    sleep 10 
21979 root      1672 S    sleep 5 
21980 root      1680 R    ps w 
# 
# cat /proc/driver/led 
0: 1: 2: 3: 4: 5: 6: 7: 8: 9: 10: 11: 12: 13: 14: 15: 16: 17: 18: 19: 20: 21: 22: 23: 24: 25: 26: 27: 28: 29: 30: 31: 32: 33: 34: 35: 36: 37: 38: 39: LED BLINK 500
40: 41: LED OFF
42: LED OFF
43: LED ON
44: LED ON
# cat /proc/driver/led | grep 42
42: LED OFF
# ls -l /dev|grep 42
crw-r--r--    1  166,  42 Mar 27 09:52 NewFW_LED
# ls -l /dev|grep -i led
crw-r--r--    1  166,  43 Mar 27 09:52 ABAND_LED
crw-r--r--    1  166,  44 Mar 27 09:52 GBAND_LED
crw-r--r--    1  166,  39 Mar 27 09:52 Internet_LED
crw-r--r--    1  166,  42 Mar 27 09:52 NewFW_LED
crw-r--r--    1  166,  41 Mar 27 09:52 OpenVPN_LED
# cat /dev/OpenVPN_LED 
LED OFF
# echo LED ON > /dev/OpenVPN_LED 
# cat /dev/OpenVPN_LED 
LED ON
# echo LED OFF > /dev/OpenVPN_LED 
# echo LED BLINK 250 > /dev/OpenVPN_LED 
# echo LED BLINK 500 > /dev/NewFW_LED 
# echo LED BLINK 750 > /dev/ABAND_LED 
# echo LED BLINK 1000 > /dev/GBAND_LED 
# echo LED BLINK 100 > /dev/Internet_LED  
# cat /proc/driver/led          
0: 1: 2: 3: 4: 5: 6: 7: 8: 9: 10: 11: 12: 13: 14: 15: 16: 17: 18: 19: 20: 21: 22: 23: 24: 25: 26: 27: 28: 29: 30: 31: 32: 33: 34: 35: 36: 37: 38: 39: LED BLINK 100
40: 41: LED BLINK 250
42: LED BLINK 500
43: LED BLINK 750
44: LED BLINK 1000
# ls -l /dev|grep 166   
crw-r--r--    1  166,  43 Mar 27 09:52 ABAND_LED
crw-r--r--    1  166,  44 Mar 27 09:52 GBAND_LED
crw-r--r--    1  166,  39 Mar 27 09:52 Internet_LED
crw-r--r--    1  166,  42 Mar 27 09:52 NewFW_LED
crw-r--r--    1  166,  41 Mar 27 09:52 OpenVPN_LED
# ls /dev
ABAND_LED     dk1           mtd1ro        mtd5ro        mtdblock5     ptyp0         sda           sda2          spiS0         ttyp0
GBAND_LED     flash0        mtd2          mtd6          mtdblock6     ptyp1         sda1          sda3          tty           ttyp1
Internet_LED  kmem          mtd2ro        mtd6ro        mtdblock7     ptyp2         sda10         sda4          tty0          ttyp2
NewFW_LED     log           mtd3          mtdblock0     net           ptyp3         sda11         sda5          tty1          ttyp3
OpenVPN_LED   mem           mtd3ro        mtdblock1     null          ram0          sda12         sda6          tty2          urandom
all           mtd0          mtd4          mtdblock2     ppp           random        sda13         sda7          ttyS0         watchdog
console       mtd0ro        mtd4ro        mtdblock3     ptmx          rdm0          sda14         sda8          ttyS1         zero
dk0           mtd1          mtd5          mtdblock4     pts           reset_but     sda15         sda9          ttyS2
# ls -l /dev/all 
-rw-r--r--    1        39 Mar 27 09:53 /dev/all
# cat /dev/all 
kill: you need to specify whom to kill
# cat /dev
/dev.tmp/  /dev/
# cat /dev.tmp/
/dev.tmp/ABAND_LED     /dev.tmp/mtd1          /dev.tmp/mtdblock1     /dev.tmp/ptyp3         /dev.tmp/sda2          /dev.tmp/ttyS0
/dev.tmp/GBAND_LED     /dev.tmp/mtd1ro        /dev.tmp/mtdblock2     /dev.tmp/ram0          /dev.tmp/sda3          /dev.tmp/ttyS1
/dev.tmp/Internet_LED  /dev.tmp/mtd2          /dev.tmp/mtdblock3     /dev.tmp/random        /dev.tmp/sda4          /dev.tmp/ttyS2
/dev.tmp/NewFW_LED     /dev.tmp/mtd2ro        /dev.tmp/mtdblock4     /dev.tmp/rdm0          /dev.tmp/sda5          /dev.tmp/ttyp0
/dev.tmp/OpenVPN_LED   /dev.tmp/mtd3          /dev.tmp/mtdblock5     /dev.tmp/reset_but     /dev.tmp/sda6          /dev.tmp/ttyp1
/dev.tmp/console       /dev.tmp/mtd3ro        /dev.tmp/mtdblock6     /dev.tmp/sda           /dev.tmp/sda7          /dev.tmp/ttyp2
/dev.tmp/dk0           /dev.tmp/mtd4          /dev.tmp/mtdblock7     /dev.tmp/sda1          /dev.tmp/sda8          /dev.tmp/ttyp3
/dev.tmp/dk1           /dev.tmp/mtd4ro        /dev.tmp/null          /dev.tmp/sda10         /dev.tmp/sda9          /dev.tmp/urandom
/dev.tmp/flash0        /dev.tmp/mtd5          /dev.tmp/ppp           /dev.tmp/sda11         /dev.tmp/spiS0         /dev.tmp/watchdog
/dev.tmp/kmem          /dev.tmp/mtd5ro        /dev.tmp/ptmx          /dev.tmp/sda12         /dev.tmp/tty           /dev.tmp/zero
/dev.tmp/mem           /dev.tmp/mtd6          /dev.tmp/ptyp0         /dev.tmp/sda13         /dev.tmp/tty0
/dev.tmp/mtd0          /dev.tmp/mtd6ro        /dev.tmp/ptyp1         /dev.tmp/sda14         /dev.tmp/tty1
/dev.tmp/mtd0ro        /dev.tmp/mtdblock0     /dev.tmp/ptyp2         /dev.tmp/sda15         /dev.tmp/tty2
# cat /dev/sda 
cat: can't open '/dev/sda': No such device or address
# ls -l /dev
crw-r--r--    1  166,  43 Mar 27 09:52 ABAND_LED
crw-r--r--    1  166,  44 Mar 27 09:52 GBAND_LED
crw-r--r--    1  166,  39 Mar 27 09:52 Internet_LED
crw-r--r--    1  166,  42 Mar 27 09:52 NewFW_LED
crw-r--r--    1  166,  41 Mar 27 09:52 OpenVPN_LED
-rw-r--r--    1        39 Mar 27 09:53 all
crw-r--r--    1    5,   1 Mar 27 09:52 console
crw-r--r--    1   63,   0 Mar 27 09:52 dk0
crw-r--r--    1   63,   1 Mar 27 09:52 dk1
crw-r--r--    1  200,   0 Mar 27 09:52 flash0
crw-r--r--    1    1,   2 Mar 27 09:52 kmem
srw-rw-rw-    1         0 Mar 27 09:52 log
crw-r--r--    1    1,   1 Mar 27 09:52 mem
crw-r--r--    1   90,   0 Mar 27 09:52 mtd0
crw-r--r--    1   90,   1 Mar 27 09:52 mtd0ro
crw-r--r--    1   90,   2 Mar 27 09:52 mtd1
crw-r--r--    1   90,   3 Mar 27 09:52 mtd1ro
crw-r--r--    1   90,   4 Mar 27 09:52 mtd2
crw-r--r--    1   90,   5 Mar 27 09:52 mtd2ro
crw-r--r--    1   90,   6 Mar 27 09:52 mtd3
crw-r--r--    1   90,   7 Mar 27 09:52 mtd3ro
crw-r--r--    1   90,   8 Mar 27 09:52 mtd4
crw-r--r--    1   90,   9 Mar 27 09:52 mtd4ro
crw-r--r--    1   90,  10 Mar 27 09:52 mtd5
crw-r--r--    1   90,  11 Mar 27 09:52 mtd5ro
crw-r--r--    1   90,  12 Mar 27 09:52 mtd6
crw-r--r--    1   90,  13 Mar 27 09:52 mtd6ro
brw-r--r--    1   31,   0 Mar 27 09:52 mtdblock0
brw-r--r--    1   31,   1 Mar 27 09:52 mtdblock1
brw-r--r--    1   31,   2 Mar 27 09:52 mtdblock2
brw-r--r--    1   31,   3 Mar 27 09:54 mtdblock3
brw-r--r--    1   31,   4 Mar 27 09:52 mtdblock4
brw-r--r--    1   31,   5 Mar 27 09:52 mtdblock5
brw-r--r--    1   31,   6 Mar 27 09:52 mtdblock6
brw-r--r--    1   31,   7 Mar 27 09:53 mtdblock7
drwxr-xr-x    2         0 Mar 27 09:53 net
crw-r--r--    1    1,   3 Mar 27 09:52 null
crw-r--r--    1  108,   0 Mar 27 09:52 ppp
crw-------    1    5,   2 Mar 27 09:52 ptmx
drwxr-xr-x    2         0 Mar 27 09:52 pts
crw-r--r--    1    2,   0 Mar 27 10:21 ptyp0
crw-r--r--    1    2,   1 Mar 27 09:52 ptyp1
crw-r--r--    1    2,   2 Mar 27 09:52 ptyp2
crw-r--r--    1    2,   3 Mar 27 09:52 ptyp3
crw-r--r--    1    1,   0 Mar 27 09:52 ram0
crw-r--r--    1    1,   8 Mar 27 09:52 random
crw-r--r--    1  240,   0 Mar 27 09:52 rdm0
crw-r--r--    1  167,   1 Mar 27 09:52 reset_but
brw-------    1    8,   0 Mar 27 09:52 sda
brw-------    1    8,   1 Mar 27 09:52 sda1
brw-------    1    8,  10 Mar 27 09:52 sda10
brw-------    1    8,  11 Mar 27 09:52 sda11
brw-------    1    8,  12 Mar 27 09:52 sda12
brw-------    1    8,  13 Mar 27 09:52 sda13
brw-------    1    8,  14 Mar 27 09:52 sda14
brw-------    1    8,  15 Mar 27 09:52 sda15
brw-------    1    8,   2 Mar 27 09:52 sda2
brw-------    1    8,   3 Mar 27 09:52 sda3
brw-------    1    8,   4 Mar 27 09:52 sda4
brw-------    1    8,   5 Mar 27 09:52 sda5
brw-------    1    8,   6 Mar 27 09:52 sda6
brw-------    1    8,   7 Mar 27 09:52 sda7
brw-------    1    8,   8 Mar 27 09:52 sda8
brw-------    1    8,   9 Mar 27 09:52 sda9
crw-r--r--    1  217,   0 Mar 27 09:52 spiS0
crw-r--r--    1    5,   0 Mar 27 09:52 tty
crw-r--r--    1    4,   0 Mar 27 09:52 tty0
crw-r--r--    1    4,   1 Mar 27 09:52 tty1
crw-r--r--    1    4,   2 Mar 27 09:52 tty2
crw-r--r--    1    4,  64 Mar 27 09:52 ttyS0
crw-r--r--    1    4,  65 Mar 27 09:52 ttyS1
crw-r--r--    1    4,  66 Mar 27 09:52 ttyS2
crw-------    1    3,   0 Mar 27 10:21 ttyp0
crw-r--r--    1    3,   1 Mar 27 09:52 ttyp1
crw-r--r--    1    3,   2 Mar 27 09:52 ttyp2
crw-r--r--    1    3,   3 Mar 27 09:52 ttyp3
crw-r--r--    1    1,   9 Mar 27 09:52 urandom
crw-r--r--    1   10, 130 Mar 27 09:52 watchdog
crw-r--r--    1    1,   5 Mar 27 09:52 zero
# cat /dev/reset_but 
1
# ls -R /proc/[a-z]*
/proc/br_igmpProxy  /proc/cpuinfo       /proc/interrupts    /proc/locks         /proc/mtd           /proc/stat          /proc/vmstat
/proc/br_igmpsnoop  /proc/devices       /proc/iomem         /proc/meminfo       /proc/pagetypeinfo  /proc/timer_list    /proc/zoneinfo
/proc/br_wanIfx     /proc/diskstats     /proc/ioports       /proc/misc          /proc/partitions    /proc/uptime
/proc/buddyinfo     /proc/execdomains   /proc/kmsg          /proc/modules       /proc/slabinfo      /proc/version
/proc/cmdline       /proc/filesystems   /proc/loadavg       /proc/mounts        /proc/softirqs      /proc/vmallocinfo

/proc/bus:
pci

/proc/bus/pci:
00       01       devices

/proc/bus/pci/00:
00.0

/proc/bus/pci/01:
00.0  00.1

/proc/driver:
led

/proc/fs:
nfsd

/proc/fs/nfsd:

/proc/irq:
0   10  12  14  16  18  2   21  23  25  27  29  30  32  34  36  38  4   41  43  45  47  49  50  52  54  56  58  6   61  63  7   9
1   11  13  15  17  19  20  22  24  26  28  3   31  33  35  37  39  40  42  44  46  48  5   51  53  55  57  59  60  62  64  8

/proc/irq/0:
spurious

/proc/irq/1:
spurious

/proc/irq/10:
spurious

/proc/irq/11:
spurious

/proc/irq/12:
serial    spurious

/proc/irq/12/serial:

/proc/irq/13:
rai0      spurious

/proc/irq/13/rai0:

/proc/irq/14:
spurious

/proc/irq/15:
spurious

/proc/irq/16:
spurious

/proc/irq/17:
Ralink_ESW  spurious

/proc/irq/17/Ralink_ESW:

/proc/irq/18:
spurious

/proc/irq/19:
spurious

/proc/irq/2:
spurious

/proc/irq/20:
spurious

/proc/irq/21:
spurious

/proc/irq/22:
spurious

/proc/irq/23:
spurious

/proc/irq/24:
spurious

/proc/irq/25:
spurious

/proc/irq/26:
spurious

/proc/irq/27:
spurious

/proc/irq/28:
spurious

/proc/irq/29:
spurious

/proc/irq/3:
eth2      spurious

/proc/irq/3/eth2:

/proc/irq/30:
spurious

/proc/irq/31:
spurious

/proc/irq/32:
spurious

/proc/irq/33:
rt2880_timer0  spurious

/proc/irq/33/rt2880_timer0:

/proc/irq/34:
rt2880_timer1  spurious

/proc/irq/34/rt2880_timer1:

/proc/irq/35:
spurious

/proc/irq/36:
spurious

/proc/irq/37:
spurious

/proc/irq/38:
spurious

/proc/irq/39:
spurious

/proc/irq/4:
ra0       spurious

/proc/irq/4/ra0:

/proc/irq/40:
spurious

/proc/irq/41:
spurious

/proc/irq/42:
spurious

/proc/irq/43:
spurious

/proc/irq/44:
spurious

/proc/irq/45:
spurious

/proc/irq/46:
spurious

/proc/irq/47:
spurious

/proc/irq/48:
spurious

/proc/irq/49:
spurious

/proc/irq/5:
spurious

/proc/irq/50:
spurious

/proc/irq/51:
spurious

/proc/irq/52:
spurious

/proc/irq/53:
spurious

/proc/irq/54:
spurious

/proc/irq/55:
spurious

/proc/irq/56:
spurious

/proc/irq/57:
spurious

/proc/irq/58:
spurious

/proc/irq/59:
spurious

/proc/irq/6:
ralink_gpio  spurious

/proc/irq/6/ralink_gpio:

/proc/irq/60:
spurious

/proc/irq/61:
spurious

/proc/irq/62:
spurious

/proc/irq/63:
spurious

/proc/irq/64:
spurious

/proc/irq/7:
spurious

/proc/irq/8:
spurious

/proc/irq/9:
spurious

/proc/mt7620:
cp0       esw_cnt   gmac      rx_ring   skb_free  tx_ring

/proc/net:
arp                  ip_mr_vif            netstat              psched               snmp                 unix
dev                  ip_tables_matches    nf_conntrack         ptype                sockstat             vlan
dev_mcast            ip_tables_names      nf_conntrack_expect  raw                  softnet_stat         wireless
igmp                 ip_tables_targets    packet               route                stat
ip_conntrack         mcfilter             pppoe                rt_cache             tcp
ip_conntrack_expect  netfilter            pppol2tp             skbmgr_hot_list_len  udp
ip_mr_cache          netlink              protocols            skbmgr_info          udplite

/proc/net/netfilter:
nf_log         nf_queue       nfnetlink_log

/proc/net/stat:
arp_cache     ip_conntrack  nf_conntrack  rt_cache

/proc/net/vlan:
config  eth2.1  eth2.2

/proc/self:
auxv           cwd            fd             maps           mounts         oom_adj        personality    statm
cmdline        environ        fdinfo         mem            mountstats     oom_score      root           status
comm           exe            limits         mountinfo      net            oom_score_adj  stat           task

/proc/self/fd:
0  1  2  3  4

/proc/self/fdinfo:
0  1  2  3  4

/proc/self/net:
arp                  ip_mr_vif            netstat              psched               snmp                 unix
dev                  ip_tables_matches    nf_conntrack         ptype                sockstat             vlan
dev_mcast            ip_tables_names      nf_conntrack_expect  raw                  softnet_stat         wireless
igmp                 ip_tables_targets    packet               route                stat
ip_conntrack         mcfilter             pppoe                rt_cache             tcp
ip_conntrack_expect  netfilter            pppol2tp             skbmgr_hot_list_len  udp
ip_mr_cache          netlink              protocols            skbmgr_info          udplite

/proc/self/net/netfilter:
nf_log         nf_queue       nfnetlink_log

/proc/self/net/stat:
arp_cache     ip_conntrack  nf_conntrack  rt_cache

/proc/self/net/vlan:
config  eth2.1  eth2.2

/proc/self/task:
12188

/proc/self/task/12188:
auxv           cwd            fd             maps           mounts         oom_score_adj  stat
cmdline        environ        fdinfo         mem            oom_adj        personality    statm
comm           exe            limits         mountinfo      oom_score      root           status

/proc/self/task/12188/fd:
0  1  2  3  4

/proc/self/task/12188/fdinfo:
0  1  2  3  4

/proc/sys:
debug   dev     fs      kernel  net     vm

/proc/sys/debug:

/proc/sys/dev:

/proc/sys/fs:
dentry-state      file-nr           inode-state       leases-enable     overflowgid       pipe-max-size
file-max          inode-nr          lease-break-time  nr_open           overflowuid       suid_dumpable

/proc/sys/kernel:
auto_msgmni             hostname                osrelease               print-fatal-signals     sched_child_runs_first  tainted
blk_iopoll              max_lock_depth          ostype                  printk                  sched_compat_yield      threads-max
cad_pid                 modprobe                overflowgid             printk_delay            sched_rt_period_us      version
core_pattern            modules_disabled        overflowuid             printk_ratelimit        sched_rt_runtime_us
core_pipe_limit         msgmax                  panic                   printk_ratelimit_burst  sem
core_uses_pid           msgmnb                  panic_on_oops           pty                     shmall
ctrl-alt-del            msgmni                  pid_max                 random                  shmmax
domainname              ngroups_max             poweroff_cmd            randomize_va_space      shmmni

/proc/sys/kernel/pty:
max  nr

/proc/sys/kernel/random:
boot_id                 entropy_avail           poolsize                read_wakeup_threshold   uuid                    write_wakeup_threshold

/proc/sys/net:
core              ipv4              netfilter         nf_conntrack_max  unix

/proc/sys/net/core:
dev_weight              netdev_budget           optmem_max              somaxconn               wmem_max
message_burst           netdev_max_backlog      rmem_default            warnings
message_cost            netdev_tstamp_prequeue  rmem_max                wmem_default

/proc/sys/net/ipv4:
conf                               ipfrag_high_thresh                 tcp_fin_timeout                    tcp_rmem
icmp_echo_ignore_all               ipfrag_low_thresh                  tcp_frto                           tcp_sack
icmp_echo_ignore_broadcasts        ipfrag_max_dist                    tcp_frto_response                  tcp_slow_start_after_idle
icmp_errors_use_inbound_ifaddr     ipfrag_secret_interval             tcp_keepalive_intvl                tcp_stdurg
icmp_ignore_bogus_error_responses  ipfrag_time                        tcp_keepalive_probes               tcp_syn_retries
icmp_ratelimit                     neigh                              tcp_keepalive_time                 tcp_synack_retries
icmp_ratemask                      netfilter                          tcp_low_latency                    tcp_thin_dupack
igmp_max_memberships               route                              tcp_max_orphans                    tcp_thin_linear_timeouts
igmp_max_msf                       rt_cache_rebuild_count             tcp_max_ssthresh                   tcp_timestamps
inet_peer_gc_maxtime               tcp_abc                            tcp_max_syn_backlog                tcp_tso_win_divisor
inet_peer_gc_mintime               tcp_abort_on_overflow              tcp_max_tw_buckets                 tcp_tw_recycle
inet_peer_maxttl                   tcp_adv_win_scale                  tcp_mem                            tcp_tw_reuse
inet_peer_minttl                   tcp_allowed_congestion_control     tcp_moderate_rcvbuf                tcp_window_scaling
inet_peer_threshold                tcp_app_win                        tcp_mtu_probing                    tcp_wmem
ip_default_ttl                     tcp_available_congestion_control   tcp_no_metrics_save                tcp_workaround_signed_windows
ip_dynaddr                         tcp_base_mss                       tcp_orphan_retries                 udp_mem
ip_forward                         tcp_congestion_control             tcp_reordering                     udp_rmem_min
ip_local_port_range                tcp_cookie_size                    tcp_retrans_collapse               udp_wmem_min
ip_local_reserved_ports            tcp_dsack                          tcp_retries1
ip_no_pmtu_disc                    tcp_ecn                            tcp_retries2
ip_nonlocal_bind                   tcp_fack                           tcp_rfc1337

/proc/sys/net/ipv4/conf:
all      apclii0  default  eth2.1   lo       ra1      ra3      rai0     rai2     rai4     wds0     wds2     wdsi0    wdsi2
apcli0   br0      eth2     eth2.2   ra0      ra2      ra4      rai1     rai3     rai5     wds1     wds3     wdsi1    wdsi3

/proc/sys/net/ipv4/conf/all:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/apcli0:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/apclii0:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/br0:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/default:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/eth2:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/eth2.1:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/eth2.2:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/lo:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/ra0:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/ra1:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/ra2:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/ra3:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/ra4:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/rai0:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/rai1:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/rai2:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/rai3:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/rai4:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/rai5:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/wds0:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/wds1:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/wds2:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/wds3:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/wdsi0:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/wdsi1:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/wdsi2:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/conf/wdsi3:
accept_local         arp_filter           disable_xfrm         medium_id            secure_redirects
accept_redirects     arp_ignore           force_igmp_version   promote_secondaries  send_redirects
accept_source_route  arp_notify           forwarding           proxy_arp            shared_media
arp_accept           bootp_relay          log_martians         proxy_arp_pvlan      src_valid_mark
arp_announce         disable_policy       mc_forwarding        rp_filter            tag

/proc/sys/net/ipv4/neigh:
apcli0   br0      eth2     eth2.2   ra0      ra2      ra4      rai1     rai3     rai5     wds1     wds3     wdsi1    wdsi3
apclii0  default  eth2.1   lo       ra1      ra3      rai0     rai2     rai4     wds0     wds2     wdsi0    wdsi2

/proc/sys/net/ipv4/neigh/apcli0:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/apclii0:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/br0:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/default:
anycast_delay           base_reachable_time_ms  gc_stale_time           gc_thresh3              proxy_delay             retrans_time_ms
app_solicit             delay_first_probe_time  gc_thresh1              locktime                proxy_qlen              ucast_solicit
base_reachable_time     gc_interval             gc_thresh2              mcast_solicit           retrans_time            unres_qlen

/proc/sys/net/ipv4/neigh/eth2:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/eth2.1:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/eth2.2:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/lo:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/ra0:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/ra1:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/ra2:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/ra3:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/ra4:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/rai0:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/rai1:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/rai2:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/rai3:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/rai4:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/rai5:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/wds0:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/wds1:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/wds2:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/wds3:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/wdsi0:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/wdsi1:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/wdsi2:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/neigh/wdsi3:
anycast_delay           base_reachable_time_ms  locktime                proxy_qlen              ucast_solicit
app_solicit             delay_first_probe_time  mcast_solicit           retrans_time            unres_qlen
base_reachable_time     gc_stale_time           proxy_delay             retrans_time_ms

/proc/sys/net/ipv4/netfilter:
ip_conntrack_buckets                  ip_conntrack_tcp_loose                ip_conntrack_tcp_timeout_syn_recv
ip_conntrack_checksum                 ip_conntrack_tcp_max_retrans          ip_conntrack_tcp_timeout_syn_sent
ip_conntrack_count                    ip_conntrack_tcp_timeout_close        ip_conntrack_tcp_timeout_syn_sent2
ip_conntrack_generic_timeout          ip_conntrack_tcp_timeout_close_wait   ip_conntrack_tcp_timeout_time_wait
ip_conntrack_icmp_timeout             ip_conntrack_tcp_timeout_established  ip_conntrack_udp_timeout
ip_conntrack_log_invalid              ip_conntrack_tcp_timeout_fin_wait     ip_conntrack_udp_timeout_stream
ip_conntrack_max                      ip_conntrack_tcp_timeout_last_ack
ip_conntrack_tcp_be_liberal           ip_conntrack_tcp_timeout_max_retrans

/proc/sys/net/ipv4/route:
error_burst         gc_elasticity       gc_min_interval_ms  max_size            mtu_expires         redirect_silence
error_cost          gc_interval         gc_thresh           min_adv_mss         redirect_load
flush               gc_min_interval     gc_timeout          min_pmtu            redirect_number

/proc/sys/net/netfilter:
nf_conntrack_acct                        nf_conntrack_log_invalid                 nf_conntrack_tcp_timeout_last_ack
nf_conntrack_buckets                     nf_conntrack_max                         nf_conntrack_tcp_timeout_max_retrans
nf_conntrack_checksum                    nf_conntrack_tcp_be_liberal              nf_conntrack_tcp_timeout_syn_recv
nf_conntrack_count                       nf_conntrack_tcp_loose                   nf_conntrack_tcp_timeout_syn_sent
nf_conntrack_events                      nf_conntrack_tcp_max_retrans             nf_conntrack_tcp_timeout_time_wait
nf_conntrack_events_retry_timeout        nf_conntrack_tcp_timeout_close           nf_conntrack_tcp_timeout_unacknowledged
nf_conntrack_expect_max                  nf_conntrack_tcp_timeout_close_wait      nf_conntrack_udp_timeout
nf_conntrack_generic_timeout             nf_conntrack_tcp_timeout_established     nf_conntrack_udp_timeout_stream
nf_conntrack_icmp_timeout                nf_conntrack_tcp_timeout_fin_wait        nf_log

/proc/sys/net/netfilter/nf_log:
0   1   10  11  12  2   3   4   5   6   7   8   9

/proc/sys/net/unix:
max_dgram_qlen

/proc/sys/vm:
block_dump                 dirty_ratio                lowmem_reserve_ratio       oom_dump_tasks             panic_on_oom
dirty_background_bytes     dirty_writeback_centisecs  max_map_count              oom_kill_allocating_task   percpu_pagelist_fraction
dirty_background_ratio     drop_caches                min_free_kbytes            overcommit_memory          scan_unevictable_pages
dirty_bytes                laptop_mode                mmap_min_addr              overcommit_ratio           swappiness
dirty_expire_centisecs     legacy_va_layout           nr_pdflush_threads         page-cluster               vfs_cache_pressure

/proc/sysvipc:
msg  sem  shm

/proc/tty:
driver   drivers  ldisc    ldiscs

/proc/tty/driver:
serial

/proc/tty/ldisc:
# cat /proc/iomem 
00000000-03ffffff : System RAM
  00000000-0021ec77 : Kernel code
  0021ec78-0027ae1f : Kernel data
20000000-2fffffff : PCI MEM1
  20000000-201fffff : PCI Bus 0000:01
    20000000-200fffff : 0000:01:00.0
      20000000-200fffff : 0000:01:00.0
    20100000-201fffff : 0000:01:00.1
  20200000-2020ffff : 0000:00:00.0
# cat /proc/ioports 
10160000-1016ffff : PCI I/O1
```