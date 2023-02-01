Welcome to the BR-6208AC V2 wiki!

## Build manufacturer firmware

### Get source code

```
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
dnf update -y
dnf groupinstall -y "Development tools"
dnf install -y gcc-c++ ncurses-devel flex zlib-devel byacc bison cmake sharutils lzma lzma-devel xz-devel rcs gperf automake procps glibc.i686 time bzip2 net-tools
dnf --nogpgcheck --releasever=13 -y downgrade make
cd /home/BR6477AC_Edimax/
nohup time ./BUILD.sh BR-6208ACv2 | tee -a build.log
```