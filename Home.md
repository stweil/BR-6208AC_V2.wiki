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
dnf install -y automake procps time bzip2 net-tools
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
# 
```