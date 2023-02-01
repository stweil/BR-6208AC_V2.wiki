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