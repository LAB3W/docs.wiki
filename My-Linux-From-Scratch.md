After configuring my USB drives - [My-2026-Personnal-Security](https://github.com/LAB3W/docs/wiki/My-2026-Personnal-Security) ;

I thought installing an OS would be a good idea; I chose to create a LFS [🇫🇷 Linux From Scratch - Version 13.0-systemd](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/index.html) (Published on March 5, 2026) on one of my keys (a [mini 32G USB](https://www.amazon.fr/dp/B07FCBCT4C)) or something more suitable like [ICY BOX IB-1817MC-C31](https://www.ldlc.com/fiche/PB00475601.html) for a 2TB max M.2 NVMe SSD.

This will allow me to have a ~~bootable~~ USB key (encrypted by LUKS) and to have a partitioned environment after chrooting it from a host.

---

The disks on the host : 

```
⛔🔜 root@srv-fr:~ # blkid
/dev/sdc2: UUID="5f6a2163-fb54-4332-a0e5-c978af578209" TYPE="swap" PARTUUID="924ff0d3-02"
/dev/sdc5: UUID="11fb01e9-98ed-4607-bd44-67d29ba14bb9" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="924ff0d3-05"
/dev/sdc3: UUID="0987ec53-536d-4fd0-baac-5fb5a18e315e" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="924ff0d3-03"
/dev/sdc1: UUID="f41d883b-24b4-410d-977e-841fa6596a55" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="924ff0d3-01"
/dev/sda5: UUID="f66d48ab-0d7f-413a-b491-13fbdf27c64a" TYPE="swap" PARTUUID="dd8b1a04-05"
/dev/sda1: UUID="53ce022d-147f-4929-ab33-37d87a4aa251" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="dd8b1a04-01"
/dev/sda6: UUID="7a96efeb-3049-4a4c-a321-a9a930e90075" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="dd8b1a04-06"
/dev/mapper/webcrypt: UUID="9d99e696-eba7-42fe-a3ef-748201749f92" BLOCK_SIZE="4096" TYPE="ext4"
/dev/sdd5: UUID="5be8bdac-0134-4720-9a20-ac363859f090" TYPE="crypto_LUKS" PARTUUID="0a3170bc-05"
/dev/sdd1: UUID="C7ED-E92F" BLOCK_SIZE="512" TYPE="vfat" PARTUUID="0a3170bc-01"
/dev/loop2: TYPE="squashfs"
/dev/loop0: TYPE="squashfs"
/dev/mapper/usbcrypt: UUID="74f34b34-9f60-4f15-94f6-ba4d4aa8a07d" BLOCK_SIZE="4096" TYPE="ext4"
/dev/sde1: UUID="963db33a-3861-460f-ae66-a8ff27ba93c8" LABEL="mini_usb" TYPE="crypto_LUKS" PARTUUID="1ee51893-01"
```
```
⛔🔜 root@srv-fr:~ # lsblk -f /dev/sde
NAME         FSTYPE      FSVER LABEL    UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sde          crypto_LUKS 2     mini_usb 963db33a-3861-460f-ae66-a8ff27ba93c8
└─sde1       crypto_LUKS 2     mini_usb 963db33a-3861-460f-ae66-a8ff27ba93c8
  └─usbcrypt ext4        1.0            74f34b34-9f60-4f15-94f6-ba4d4aa8a07d   11,1G    56% /mnt/usbcrypt
```
```
⛔🔜 root@srv-fr:~ # lsblk -f /dev/sdd
NAME         FSTYPE      FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sdd
├─sdd1       vfat        FAT32       C7ED-E92F                                 5G     0% /mnt/usb
├─sdd2
└─sdd5       crypto_LUKS 2           5be8bdac-0134-4720-9a20-ac363859f090
  └─webcrypt ext4        1.0         9d99e696-eba7-42fe-a3ef-748201749f92    7,1G    88% /mnt/webcrypt
```
```
⛔🔜 root@srv-fr:~ # df -h
Sys. de fichiers     Taille Utilisé Dispo Uti% Monté sur
udev                    32G       0   32G   0% /dev
tmpfs                  6,3G    3,1M  6,3G   1% /run
/dev/sda1               83G     24G   55G  30% /
tmpfs                   32G     37M   32G   1% /dev/shm
tmpfs                  5,0M     16K  5,0M   1% /run/lock
/dev/sda6              366G    309G   39G  90% /var
/dev/loop0             105M    105M     0 100% /snap/core/17272
/dev/fuse              128M     20K  128M   1% /etc/pve
tmpfs                  6,3G    4,0K  6,3G   1% /run/user/0
/dev/mapper/usbcrypt    29G     15G   13G  54% /mnt/usbcrypt
/dev/mapper/webcrypt   111G     98G  7,1G  94% /mnt/webcrypt
/dev/loop2             106M    106M     0 100% /snap/core/17284
/dev/sdd1              5,0G    4,0K  5,0G   1% /mnt/usb
```

Example for mounting the encrypted partition and protecting it with FiDO [Command "systemd-cryptenroll"](https://github.com/LAB3W/docs/wiki/My-2026-Personal-Security#command-systemd-cryptenroll)

Then I add my "sk" (secure key) for USB disk authentication.

```
⛔🔜 root@srv-fr:~ # systemd-cryptenroll /dev/sde1 --fido2-device=auto --fido2-with-client-pin=no --fido2-with-user-presence=yes --fido2-with-user-verification=no
🔐 Please enter current passphrase for disk /dev/sde1:
Initializing FIDO2 credential on security token.
👆 (Hint: This might require confirmation of user presence on security token.)
Generating secret key on FIDO2 security token.
👆 In order to allow secret key generation, please confirm presence on security token.
New FIDO2 token enrolled as key slot 1.
```

#MFA #2FA

We launch the command to "open" the encrypted partition protected by Biometrics.

```
⛔🔜 root@srv-fr:~ # cryptsetup luksOpen /dev/sde1 usbcrypt
Asking FIDO2 token for authentication.
👆 Please confirm presence on security token to unlock.
```

We mount the encrypted partition and open it in a folder :

```
⛔🔜 root@srv-fr:~ # mount /dev/mapper/usbcrypt /mnt/usbcrypt/

⛔🔜 root@srv-fr:~ # cd /mnt/usbcrypt
```

## [🇫🇷 Linux From Scratch](http://fr.linuxfromscratch.org) 

[Linux From Scratch](http://linuxfromscratch.org) (LFS) is a project that provides you with step-by-step instructions for building your own custom Linux system, entirely from source code.

### Linux From Scratch - [🇫🇷 Version 13.0-systemd](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/)

#### Linux From Scratch - Version 13.0-systemd / Chapter 1. Introduction / [🇫🇷 1.1. How to build an LFS system](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter01/how.html) 

See [PARTITIONING FOR LFS](https://www.linuxfromscratch.org/hints/downloads/files/partitioning-for-lfs.txt) for configuration suggestions.

The LFS system will be built using an existing Linux distribution (such as Debian, OpenMandriva, Fedora, or openSUSE). This existing Linux system (the host) will be used as a starting point to provide the necessary programs, including a compiler, linker, and shell, to build the new system.

---

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # uname -a
Linux srv-fr 6.8.12-18-pve #1 SMP PREEMPT_DYNAMIC PMX 6.8.12-18 (2025-12-15T18:07Z) x86_64 GNU/Linux
```

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"
NAME="Debian GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

#### Linux From Scratch - Version 13.0-systemd / [🇫🇷 Chapter 2. Host System Preparation](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter02/chapter02.html)

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # lshw -C cpu
  *-cpu
       description: CPU
       produit: Intel(R) Core(TM) i9-9900K CPU @ 3.60GHz
       fabriquant: Intel Corp.
       identifiant matériel: 47
       information bus: cpu@0
       version: 6.158.12
       numéro de série: To Be Filled By O.E.M.
       emplacement: U3E1
       taille: 4800MHz
       capacité: 5GHz
       bits: 64 bits
       horloge: 100MHz
       fonctionnalités: lm fpu fpu_exception wp vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp x86-64 constant_tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault ssbd ibrs ibpb stibp tpr_shadow flexpriority ept vpid ept_ad fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid mpx rdseed adx smap clflushopt intel_pt xsaveopt xsavec xgetbv1 xsaves dtherm ida arat pln pts hwp hwp_notify hwp_act_window hwp_epp vnmi md_clear flush_l1d arch_capabilities ibpb_exit_to_user cpufreq
       configuration: cores=8 enabledcores=8 microcode=248 threads=16
```

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # lshw -C memory
  *-firmware
       description: BIOS
       fabriquant: American Megatrends Inc.
       identifiant matériel: 0
       version: F7
       date: 10/15/2019
       taille: 64KiB
       capacité: 16MiB
       fonctionnalités: pci upgrade shadowing cdboot bootselect socketedrom edd int13floppy1200 int13floppy720 int13floppy2880 int5printscreen int14serial int17printer acpi usb biosbootspecification uefi
  *-memory
       description: Mémoire Système
       identifiant matériel: 3a
       emplacement: Carte mère
       taille: 64GiB
     *-bank:0
          description: DIMM DDR4 Synchrone 2400 MHz (0,4 ns)
          produit: KF3600C18D4/32GX
          fabriquant: Kingston
          identifiant matériel: 0
          numéro de série: 22251709
          emplacement: ChannelA-DIMM0
          taille: 32GiB
          bits: 64 bits
          horloge: 2400MHz (0.4ns)

[...]
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 2. Host System Preparation / [🇫🇷 2.2. Host system prerequisites](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter02/hostreqs.html)

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # bash /home/lfs/version-check.sh
OK :     Coreutils 9.1    >= 8.1
OK :     Bash      5.2.15 >= 3.2
OK :     Binutils  2.40   >= 2.13.1
OK :     Bison     3.8.2  >= 2.7
OK :     Diffutils 3.8    >= 2.8.1
OK :     Findutils 4.9.0  >= 4.2.31
OK :     Gawk      5.2.1  >= 4.0.1
OK :     GCC       12.2.0 >= 5.4
OK :     GCC (C++) 12.2.0 >= 5.4
OK :     Grep      3.8    >= 2.5.1a
OK :     Gzip      1.12   >= 1.3.12
OK :     M4        1.4.19 >= 1.4.10
OK :     Make      4.3    >= 4.0
OK :     Patch     2.7.6  >= 2.5.4
OK :     Perl      5.36.0 >= 5.8.8
OK :     Python    3.11.2 >= 3.4
OK :     Sed       4.9    >= 4.1.5
OK :     Tar       1.34   >= 1.22
OK :     Texinfo          >= 5.0
OK :     Xz        5.4.1  >= 5.0.0
OK :     noyau Linux 6.8.12 >= 5.4
OK :     le noyau Linux prend en charge les PTY UNIX 98
Alias :
OK :     awk  est GNU
OK :     yacc est Bison
OK :     sh   est Bash
Vérification du compilateur :
OK :     g++ fonctionne
OK : nproc rapporte 16 cœurs logiques disponibles
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 3. Packages and Patches / [🇫🇷 3.1. Introduction](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter03/introduction.html)

```
⛔🔜 root@srv-fr:~ # cd /mnt/usbcrypt
⛔🔜 root@srv-fr:/mnt/usbcrypt # mkdir -v $LFS/sources
⛔🔜 root@srv-fr:/mnt/usbcrypt # chmod -v a+wt $LFS/sources
le mode de '/mnt/usbcrypt/sources' a été conservé à 1777 (rwxrwxrwt)
```

To download all packages and patches using [wget-list](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/wget-list-systemd) as input for the wget command, use :

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # wget --input-file=wget-list-systemd --continue --directory-prefix=$LFS/sources
```
~~`wget -4 --input-file=http://fr.linuxfromscratch.org/view/lfs-systemd-stable/md5sums --continue --directory-prefix=$LFS/sources`~~
```
⛔🔜 root@srv-fr:/mnt/usbcrypt # pushd $LFS/sources
/mnt/usbcrypt/sources /mnt/usbcrypt

⛔🔜 root@srv-fr:/mnt/usbcrypt # md5sum -c /home/lfs/md5sums
acl-2.3.2.tar.xz: OK
attr-2.5.2.tar.gz: OK
autoconf-2.72.tar.xz: OK
automake-1.18.1.tar.xz: OK
bash-5.3.tar.gz: OK
md5sum: bc-7.0.3.tar.xz: No such file or directory
bc-7.0.3.tar.xz: FAILED open or read
binutils-2.46.0.tar.xz: OK
bison-3.8.2.tar.xz: OK
bzip2-1.0.8.tar.gz: OK
coreutils-9.10.tar.xz: OK
dbus-1.16.2.tar.xz: OK
dejagnu-1.6.3.tar.gz: OK
diffutils-3.12.tar.xz: OK
e2fsprogs-1.47.3.tar.gz: OK
elfutils-0.194.tar.bz2: OK
expat-2.7.4.tar.xz: OK
expect5.45.4.tar.gz: OK
file-5.46.tar.gz: OK
findutils-4.10.0.tar.xz: OK
flex-2.6.4.tar.gz: OK
flit_core-3.12.0.tar.gz: OK
gawk-5.3.2.tar.xz: OK
gcc-15.2.0.tar.xz: OK
gdbm-1.26.tar.gz: OK
gettext-1.0.tar.xz: OK
glibc-2.43.tar.xz: OK
gmp-6.3.0.tar.xz: OK
gperf-3.3.tar.gz: OK
grep-3.12.tar.xz: OK
groff-1.23.0.tar.gz: OK
grub-2.14.tar.xz: OK
gzip-1.14.tar.xz: OK
iana-etc-20260202.tar.gz: OK
inetutils-2.7.tar.gz: OK
intltool-0.51.0.tar.gz: OK
iproute2-6.18.0.tar.xz: OK
jinja2-3.1.6.tar.gz: OK
kbd-2.9.0.tar.xz: OK
kmod-34.2.tar.xz: OK
less-692.tar.gz: OK
libcap-2.77.tar.xz: OK
libffi-3.5.2.tar.gz: OK
libpipeline-1.5.8.tar.gz: OK
libtool-2.5.4.tar.xz: OK
libxcrypt-4.5.2.tar.xz: OK
linux-6.18.10.tar.xz: OK
lz4-1.10.0.tar.gz: OK
m4-1.4.21.tar.xz: OK
make-4.4.1.tar.gz: OK
man-db-2.13.1.tar.xz: OK
man-pages-6.17.tar.xz: OK
markupsafe-3.0.3.tar.gz: OK
meson-1.10.1.tar.gz: OK
mpc-1.3.1.tar.gz: OK
mpfr-4.2.2.tar.xz: OK
ncurses-6.6.tar.gz: OK
ninja-1.13.2.tar.gz: OK
openssl-3.6.1.tar.gz: OK
packaging-26.0.tar.gz: OK
patch-2.8.tar.xz: OK
pcre2-10.47.tar.bz2: OK
perl-5.42.0.tar.xz: OK
pkgconf-2.5.1.tar.xz: OK
procps-ng-4.0.6.tar.xz: OK
psmisc-23.7.tar.xz: OK
Python-3.14.3.tar.xz: OK
python-3.14.3-docs-html.tar.bz2: OK
readline-8.3.tar.gz: OK
sed-4.9.tar.xz: OK
setuptools-82.0.0.tar.gz: OK
shadow-4.19.3.tar.xz: OK
sqlite-autoconf-3510200.tar.gz: OK
sqlite-doc-3510200.tar.xz: OK
systemd-259.1.tar.gz: OK
systemd-man-pages-259.1.tar.xz: OK
tar-1.35.tar.xz: OK
tcl8.6.17-src.tar.gz: OK
tcl8.6.17-html.tar.gz: OK
texinfo-7.2.tar.xz: OK
tzdata2025c.tar.gz: OK
util-linux-2.41.3.tar.xz: OK
vim-9.2.0078.tar.gz: OK
wheel-0.46.3.tar.gz: OK
XML-Parser-2.47.tar.gz: OK
xz-5.8.2.tar.xz: OK
zlib-1.3.2.tar.gz: OK
zstd-1.5.7.tar.gz: OK
bzip2-1.0.8-install_docs-1.patch: OK
coreutils-9.10-i18n-1.patch: OK
expect-5.45.4-gcc15-1.patch: OK
glibc-fhs-1.patch: OK
kbd-2.9.0-backspace-1.patch: OK
md5sum: WARNING: 1 line is improperly formatted
md5sum: WARNING: 1 listed file could not be read

⛔🔜 root@srv-fr:/mnt/usbcrypt/sources # popd
/mnt/usbcrypt

⛔🔜 root@srv-fr:/mnt/usbcrypt #
```

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # chown root:root $LFS/sources/*
```

##### Linux From Scratch - Version 13.0-systemd / Chapitre 4. Dernières préparations / [🇫🇷 4.3. Add the LFS user](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter04/addinguser.html) 

...

Example : 
```
⛔🔜 root@srv-fr:/mnt/usbcrypt # su - lfs
⛔🔜 lfs@srv-fr:~ # tree -a -ug --si ~/
[lfs      lfs      4.1k]  /home/lfs/
|-- [lfs      lfs      2.9k]  .bash_aliases
|-- [lfs      lfs      5.0k]  .bash_history
|-- [lfs      lfs        59]  .bash_profile
|-- [lfs      lfs       334]  .bashrc
|-- [lfs      lfs       972]  .profile
|-- [lfs      lfs      8.6k]  .viminfo
|-- [lfs      lfs       169]  .wget-hsts
|-- [root     root     5.1k]  md5sums
|-- [lfs      lfs      3.0k]  version-check.sh
`-- [root     root     6.0k]  wget-list-systemd

1 directory, 10 files
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 4. Final Preparations / [🇫🇷 4.4. Configure the environment](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter04/settingenvironment.html) 

Set up a good working environment by creating two new startup files for the bash shell. As the lfs user, run the following command to create a new `.bash_profile` :

```
⛔🔜 lfs@srv-fr:~ # cat > ~/.bash_profile << "EOF"
exec env -i HOME=$HOME TERM=$TERM PS1='\u:\w\$ ' /bin/bash
EOF
```

The new shell instance is a connectionless shell, which therefore does not read or execute the `/etc/profile` or `.bash_profile` files, but rather the  `.bashrc ` file. Now create the `.bashrc` file :

```
⛔🔜 lfs@srv-fr:~ # cat > ~/.bashrc << "EOF"
set +h
umask 022
LFS=/mnt/usbcrypt
LC_ALL=POSIX
LFS_TGT=$(uname -m)-lfs-linux-gnu
PATH=/usr/bin
if [ ! -L /bin ]; then PATH=/bin:$PATH; fi
PATH=$LFS/tools/bin:$PATH
CONFIG_SITE=$LFS/usr/share/config.site
export LFS LC_ALL LFS_TGT PATH CONFIG_SITE
EOF
```

For many modern systems with multiple processors (or cores), the compilation time for a package can be reduced by performing a "parallel make" by telling the make program how many processors are available via a command-line option or an environment variable.

```
⛔🔜 lfs@srv-fr:~ # cat >> ~/.bashrc << "EOF"
export MAKEFLAGS=-j$(nproc)
EOF
```

Finally, to have an environment fully prepared for building temporary tools, force the bash shell to read the profile of the newly created user :
```
⛔🔜 lfs@srv-fr:~ #source ~/.bash_profile
```
...

##### Linux From Scratch - Version 13.0-systemd / Important preliminary information / [🇫🇷 iii. General compilation instructions](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/partintro/generalinstructions.html)

```
⛔🔜 lfs@srv-fr:~ #  echo $LFS
/mnt/usbcrypt

⛔🔜 root@srv-fr:~ # cd $LFS
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt # cd sources/
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # 
```
...

##### Linux From Scratch - Version 13.0-systemd / Chapter 5. Compiling a Cross Toolchain / [🇫🇷 5.2. Binutils-2.46.0 — Passe 1](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter05/binutils-pass1.html)

The Binutils package contains a linker, assembler, and other tools for managing object files.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf binutils-2.46.0.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd binutils-2.46.0
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0 #
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0 # mkdir -v build
mkdir: created directory 'build'
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0 # cd build/
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0/build # time { ../configure --prefix=$LFS/tools --with-sysroot=$LFS --target=$LFS_TGT --disable-nls --enable-gprofng=no --disable-werror --enable-new-dtags --enable-default-hash-style=gnu  && make && make install; }

[...]

make[5]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build/ld'
make[4]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build/ld'
make[3]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build/ld'
make[2]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build/ld'
make[5]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build/binutils'
make[4]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build/binutils'
make[3]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build/binutils'
make[2]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build/binutils'
make[1]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build'

real    10m51.739s
user    2m9.431s
sys     0m21.558s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0/build #
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 5. Compiling a Cross Toolchain / [🇫🇷 5.3. GCC-15.2.0 — Passe 1](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter05/gcc-pass1.html) 

The GCC package contains the GNU compiler collection, which includes the C and C++ compilers.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0/build # time { ../configure --target=$LFS_TGT --prefix=$LFS/tools --with-glibc-version=2.43 --with-sysroot=$LFS --with-newlib --without-headers --enable-default-pie --enable-default-ssp --disable-nls --disable-shared --disable-multilib --disable-threads --disable-libatomic --disable-libgomp --disable-libquadmath --disable-libssp --disable-libvtv --disable-libstdcxx --enable-languages=c,c++ && make && make install; }

[...]

make[2]: Leaving directory '/mnt/usbcrypt/sources/gcc-15.2.0/build/gcc'
make[1]: Leaving directory '/mnt/usbcrypt/sources/gcc-15.2.0/build'

real    27m2.494s
user    44m51.924s
sys     2m57.214s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0/build #
``` 


```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0/build/ # time { ../configure --target=$LFS_TGT --prefix=$LFS/tools --with-glibc-version=2.43 --with-sysroot=$LFS --with-newlib --without-headers --enable-default-pie --enable-default-ssp --disable-nls --disable-shared --disable-multilib --disable-threads --disable-libatomic --disable-libgomp --disable-libquadmath --disable-libssp --disable-libvtv --disable-libstdcxx --enable-languages=c,c++ && make && make install; }
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 5. Compiling a Cross Toolchain / [🇫🇷 5.4. Linux-6.18.10 API Headers](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter05/linux-headers.html)

The Linux kernel API headers (in linux-6.18.10.tar.xz) expose the kernel APIs to Glibc.

You could try other kernels.

* [The Linux Kernel Archives](https://kernel.org/)

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.18.20.tar.xz
--2026-04-01 20:35:51--  https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.18.20.tar.xz
Resolving cdn.kernel.org (cdn.kernel.org)... 2a04:4e42:54::432, 199.232.81.176
Connecting to cdn.kernel.org (cdn.kernel.org)|2a04:4e42:54::432|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 154422472 (147M) [application/x-xz]
Saving to: 'linux-6.18.20.tar.xz'

linux-6.18.20.tar.xz                                                             100%[========================================================================================================================================================================================================>] 147.27M  53.8MB/s    in 2.7s

2026-04-01 20:35:57 (53.8 MB/s) - 'linux-6.18.20.tar.xz' saved [154422472/154422472]

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf linux-6.18.20.tar.xz

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd linux-6.18.20

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/linux-6.18.20 # make mrproper
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/linux-6.18.20 # make headers

  HOSTCC  scripts/basic/fixdep
  UPD     include/generated/uapi/linux/version.h

[...]

HDRINST usr/include/asm/fcntl.h

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/linux-6.18.20 #
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 5. Compiling a Cross Toolchain / [🇫🇷 5.5. Glibc-2.43](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter05/glibc.html)

The Glibc package contains the core library of C. This library provides all the basic routines for allocating memory, searching for directories, opening and closing files, reading and writing them, managing strings, matching patterns, performing calculations, and so on.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/glibc-2.43 # case $(uname -m) in i?86) ln -snfv ld-linux.so.2 $LFS/lib/ld-lsb.so.3; ;; x86_64) ln -snfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64 ; ln -snfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64/ld-lsb-x86-64.so.3 ; ;; esac
'/mnt/usbcrypt/lib64/ld-linux-x86-64.so.2' -> '../lib/ld-linux-x86-64.so.2'ase $(uname -m) in i?86) ln -snfv ld-linux.so.2 $LFS/lib/ld-lsb.so.3; ;; x86_64) ln -snfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64 ; ln -snfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64/ld-lsb-x86-64.
'/mnt/usbcrypt/lib64/ld-lsb-x86-64.so.3' -> '../lib/ld-linux-x86-64.so.2'
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/glibc-2.43 # patch -Np1 -i ../glibc-fhs-1.patch
patching file Makeconfig
Hunk #1 succeeded at 262 (offset 12 lines).
patching file nscd/nscd.h
Hunk #1 succeeded at 160 (offset 48 lines).
patching file nss/db-Makefile
Hunk #1 succeeded at 21 (offset -1 lines).
patching file sysdeps/generic/paths.h
patching file sysdeps/unix/sysv/linux/paths.h
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/glibc-2.43 # mkdir -v build
mkdir: created directory 'build'
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/glibc-2.43 # cd build/
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/glibc-2.43/build # echo "rootsbindir=/usr/sbin" > configparms
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/glibc-2.43/build #
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/glibc-2.43/build # time { ../configure  --prefix=/usr --host=$LFS_TGT --build=$(../scripts/config.guess) --disable-nscd libc_cv_slibdir=/usr/lib --enable-kernel=5.4 && make && make DESTDIR=$LFS install ;}

[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/glibc-2.43'

real    10m37.889s
user    12m20.147s
sys     2m53.057s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/glibc-2.43/build #

```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/glibc-2.43/build # cd ~
⛔🔜 lfs@srv-fr:~ # env
PWD=/home/lfs
LS_OPTIONS=--color=auto
HOME=/home/lfs
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=30;41:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.webp=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:*.html=38;5;171:*.js=38;5;153:*.php=38;1;153:*.pl=38;1;153:*.pm=00;36:*.rrd=38;5;172:*.txt=38;5;153:*.conf=38;5;71:*.sh=32;2;81:*.private=33;2;81:*.key=33;1;81:*.pem=33;1;81:*.crt=33;1;81
MAKEFLAGS=-j16
TERM=xterm
SHLVL=1
PS1=\e[38;5;153m\d \t \033[38;0;32m⛔\033[00m🔜 \[\e[32;1m\]\u\e[0m@\[\e[31;1m\]\h\e[38;5;153m:\[\e[34;1m\]\w\[\e[37;1m\] \e[38;5;172m# \[\e[0m\]
LFS_TGT=x86_64-lfs-linux-gnu
LC_ALL=POSIX
LFS=/mnt/usbcrypt
CONFIG_SITE=/mnt/usbcrypt/usr/share/config.site
PATH=/mnt/usbcrypt/tools/bin:/usr/bin
OLDPWD=/mnt/usbcrypt/sources/glibc-2.43/build
_=/usr/bin/env
```

```
⛔🔜 lfs@srv-fr:~ # sed '/RTLDLIST=/s@/usr@@g' -i $LFS/usr/bin/ldd
```

```
⛔🔜 lfs@srv-fr:~ # echo 'int main(){}' | $LFS_TGT-gcc -x c - -v -Wl,--verbose &> dummy.log
```

```
⛔🔜 lfs@srv-fr:~ # cat dummy.log
Using built-in specs.
COLLECT_GCC=x86_64-lfs-linux-gnu-gcc
COLLECT_LTO_WRAPPER=/mnt/usbcrypt/tools/libexec/gcc/x86_64-lfs-linux-gnu/15.2.0/lto-wrapper
Target: x86_64-lfs-linux-gnu
Configured with: ../configure --target=x86_64-lfs-linux-gnu --prefix=/mnt/usbcrypt/tools --with-glibc-version=2.43 --with-sysroot=/mnt/usbcrypt --with-newlib --without-headers --enable-default-pie --enable-default-ssp --disable-nls --disable-shared --disable-multilib --disable-threads --disable-libatomic --disable-libgomp --disable-libquadmath --disable-libssp --disable-libvtv --disable-libstdcxx --enable-languages=c,c++
Thread model: single
Supported LTO compression algorithms: zlib zstd
gcc version 15.2.0 (GCC)

[...]

==================================================
/mnt/usbcrypt/tools/x86_64-lfs-linux-gnu/bin/ld: mode elf_x86_64
attempt to open /mnt/usbcrypt/lib/../lib/Scrt1.o succeeded
/mnt/usbcrypt/lib/../lib/Scrt1.o
attempt to open /mnt/usbcrypt/lib/../lib/crti.o succeeded
/mnt/usbcrypt/lib/../lib/crti.o
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/crtbeginS.o succeeded
/mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/crtbeginS.o
attempt to open /tmp/ccsudj7s.o succeeded
/tmp/ccsudj7s.o
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/libgcc.so failed
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/libgcc.a succeeded
/mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/libgcc.a
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/libc.so failed
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/libc.a failed
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/../../../../x86_64-lfs-linux-gnu/lib/../lib/libc.so failed
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/../../../../x86_64-lfs-linux-gnu/lib/../lib/libc.a failed
attempt to open /mnt/usbcrypt/lib/../lib/libc.so succeeded
opened script file /mnt/usbcrypt/lib/../lib/libc.so
/mnt/usbcrypt/lib/../lib/libc.so
opened script file /mnt/usbcrypt/lib/../lib/libc.so
attempt to open /mnt/usbcrypt/usr/lib/libc.so.6 succeeded
/mnt/usbcrypt/usr/lib/libc.so.6
attempt to open /mnt/usbcrypt/usr/lib/libc_nonshared.a succeeded
/mnt/usbcrypt/usr/lib/libc_nonshared.a
attempt to open /mnt/usbcrypt/usr/lib/ld-linux-x86-64.so.2 succeeded
/mnt/usbcrypt/usr/lib/ld-linux-x86-64.so.2
/mnt/usbcrypt/usr/lib/libc_nonshared.a
/mnt/usbcrypt/usr/lib/ld-linux-x86-64.so.2
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/libgcc.so failed
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/libgcc.a succeeded
/mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/libgcc.a
attempt to open /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/crtendS.o succeeded
/mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/crtendS.o
attempt to open /mnt/usbcrypt/lib/../lib/crtn.o succeeded
/mnt/usbcrypt/lib/../lib/crtn.o
ld-linux-x86-64.so.2 needed by /mnt/usbcrypt/usr/lib/libc.so.6
found ld-linux-x86-64.so.2 at /mnt/usbcrypt/usr/lib/ld-linux-x86-64.so.2
COLLECT_GCC_OPTIONS='-v' '-mtune=generic' '-march=x86-64' '-dumpdir' 'a.'
```

```
⛔🔜 lfs@srv-fr:~ # readelf -l a.out | grep ': /lib'
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
```

```
⛔🔜 lfs@srv-fr:~ # grep -E -o "$LFS/lib.*/S?crt[1in].*succeeded" dummy.log
/mnt/usbcrypt/lib/../lib/Scrt1.o succeeded
/mnt/usbcrypt/lib/../lib/crti.o succeeded
/mnt/usbcrypt/lib/../lib/crtn.o succeeded
```

```
⛔🔜 lfs@srv-fr:~ # grep -B3 "^ $LFS/usr/include" dummy.log
#include <...> search starts here:
 /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/include
 /mnt/usbcrypt/tools/lib/gcc/x86_64-lfs-linux-gnu/15.2.0/include-fixed
 /mnt/usbcrypt/usr/include
```

```
⛔🔜 lfs@srv-fr:~ # grep 'SEARCH.*/usr/lib' dummy.log |sed 's|; |\n|g'
SEARCH_DIR("=/mnt/usbcrypt/tools/x86_64-lfs-linux-gnu/lib64")
SEARCH_DIR("=/usr/local/lib64")
SEARCH_DIR("=/lib64")
SEARCH_DIR("=/usr/lib64")
SEARCH_DIR("=/mnt/usbcrypt/tools/x86_64-lfs-linux-gnu/lib")
SEARCH_DIR("=/usr/local/lib")
SEARCH_DIR("=/lib")
SEARCH_DIR("=/usr/lib");
```

```
⛔🔜 lfs@srv-fr:~ # grep "/lib.*/libc.so.6 " dummy.log
attempt to open /mnt/usbcrypt/usr/lib/libc.so.6 succeeded
```

```
⛔🔜 lfs@srv-fr:~ # grep found dummy.log
found ld-linux-x86-64.so.2 at /mnt/usbcrypt/usr/lib/ld-linux-x86-64.so.2
```

```
⛔🔜 lfs@srv-fr:~ # rm a.out dummy.log
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 5. Compiling a Cross Toolchain / [🇫🇷 5.6. Libstdc++ de GCC-15.2.0](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter05/gcc-libstdc++.html)

Libstdc++ is the standard library of C++. It is required to compile C++ code (part of GCC is written in C++) but we had to delay its installation when building gcc-pass1, because it depends on Glibc, which was not yet available in the target directory.

##### Linux From Scratch - Version 13.0-systemd / Chapter 5. Compiling a Cross Toolchain / 5.6. Libstdc++ de GCC-15.2.0  / [🇫🇷 5.6.1. Installing Libstdc++ Target](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter05/gcc-libstdc++.html)

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0/build # time { ../libstdc++-v3/configure --host=$LFS_TGT --build=$(../config.guess) --prefix=/usr --disable-multilib --disable-nls --disable-libstdcxx-pch --with-gxx-include-dir=/tools/$LFS_TGT/include/c++/15.2.0 && make && make DESTDIR=$LFS install ; }

[...]
make[2]: Leaving directory '/mnt/usbcrypt/sources/gcc-15.2.0/build'
make[1]: Leaving directory '/mnt/usbcrypt/sources/gcc-15.2.0/build'

real    4m55.786s
user    1m8.259s
sys     0m11.887s
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0/build # rm -v $LFS/usr/lib/lib{stdc++{,exp,fs},supc++}.la
removed '/mnt/usbcrypt/usr/lib/libstdc++.la'
removed '/mnt/usbcrypt/usr/lib/libstdc++exp.la'
removed '/mnt/usbcrypt/usr/lib/libstdc++fs.la'
removed '/mnt/usbcrypt/usr/lib/libsupc++.la'
```

#### Linux From Scratch - Version 13.0-systemd / [🇫🇷 Partie III. Construction of LFS cross-tools and temporary tools](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/chapter06.html)

##### Linux From Scratch - Version 13.0-systemd / Partie III. Construction of LFS cross-tools and temporary tools / [🇫🇷 6. Cross-compilation of temporary tools](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/introduction.html)

##### Linux From Scratch - Version 13.0-systemd / Partie III. Construction of LFS cross-tools and temporary tools / 6. Cross-compilation of temporary tools / [🇫🇷 6.2. M4-1.4.21](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/m4.html)

The M4 package contains a macro processor.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/m4-1.4.21 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess) && make && make DESTDIR=$LFS install ; }
make[1]: Leaving directory '/mnt/usbcrypt/sources/m4-1.4.21'

real    5m14.521s
user    0m29.202s
sys     0m8.246s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/m4-1.4.21 #
```


##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.3. Ncurses-6.6](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/ncurses.html)

The Ncurses package contains libraries to handle character-type screens independently of terminals.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # mkdir build
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # pushd build
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # ../configure --prefix=$LFS/tools AWK=gawk
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # make -C include
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # make -C progs tic
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # install progs/tic $LFS/tools/bin
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # popd
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(./config.guess) --mandir=/usr/share/man --with-manpage-format=normal --with-shared --without-normal --with-cxx-shared --without-debug --without-ada --disable-stripping AWK=gawk && make && make DESTDIR=$LFS install ; }
[...]
make[1]: Leaving directory '/mnt/usbcrypt/sources/ncurses-6.6/misc'

real    0m50.344s
user    1m0.256s
sys     0m11.666s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 #
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # ln -sv lib/libncursesw.so $LFS/usr/lib/libncurses.so
'/mnt/usbcrypt/usr/lib/libncurses.so' -> 'lib/libncursesw.so'
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/ncurses-6.6 # sed -e 's/^#if.*XOPEN.*$/#if 1/' -i $LFS/usr/include/curses.h
```


##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.4. Bash-5.3](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/bash.html)

The Bash package contains the Bourne-Again Shell.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar xf bash-5.3.tar.gz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd bash-5.3
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/bash-5.3 # time { ./configure --prefix=/usr  --build=$(sh support/config.guess) --host=$LFS_TGT -without-bash-malloc && make && make DESTDIR=$LFS install ; }
[...]
make[1]: Leaving directory '/mnt/usbcrypt/sources/bash-5.3/examples/loadables'

real    1m40.034s
user    1m2.030s
sys     0m9.552s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/bash-5.3 #
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/bash-5.3 # ln -sv bash $LFS/bin/sh
'/mnt/usbcrypt/bin/sh' -> 'bash'

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/bash-5.3 # cd ..
```


##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.5. Coreutils-9.10](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/coreutils.html)

The Coreutils package contains the basic utilities required in all operating systems.

Prepare the Coreutils compilation: (`./configure ...`) ; Compile the package (`make`) ; Install the package (`make DESTDIR=$LFS install`)

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/coreutils-9.10 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess) --enable-install-program=hostname --enable-no-install-program=kill,uptime && make && make DESTDIR=$LFS install ; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/coreutils-9.10'

real    6m9.170s
user    1m41.246s
sys     0m20.809s

```

Move the programs to their final locations. Although not strictly necessary in this temporary environment, we must do so because some programs hardcode the position of their executables :

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/coreutils-9.10 # mv -v $LFS/usr/bin/chroot $LFS/usr/sbin
renamed '/mnt/usbcrypt/usr/bin/chroot' -> '/mnt/usbcrypt/usr/sbin/chroot'

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/coreutils-9.10 # mkdir -pv $LFS/usr/share/man/man8
mkdir: created directory '/mnt/usbcrypt/usr/share/man/man8'

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/coreutils-9.10 # mv -v $LFS/usr/share/man/man1/chroot.1 $LFS/usr/share/man/man8/chroot.8
renamed '/mnt/usbcrypt/usr/share/man/man1/chroot.1' -> '/mnt/usbcrypt/usr/share/man/man8/chroot.8'

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/coreutils-9.10 # sed -i 's/"1"/"8"/' $LFS/usr/share/man/man8/chroot.8
```


##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.6. Diffutils-3.12](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/diffutils.html) 

The Diffutils package contains programs that display the differences between files or directories.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar xf diffutils-3.12.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd diffutils-3.12
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/diffutils-3.12 # time { ./configure --prefix=/usr --host=$LFS_TGT gl_cv_func_strcasecmp_works=y --build=$(./build-aux/config.guess) && make && make DESTDIR=$LFS install ; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/diffutils-3.12'

real    1m47.101s
user    0m26.474s
sys     0m7.197s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/diffutils-3.12 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.7. File-5.46](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/file.html) 

The File package contains a tool to determine the type of one or more given files.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar xf file-5.46.tar.gz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd file-5.46
```

6.7.1. File Installation

The `file` command on the build host must be the same version as the one we are building to create the signature file. Run the following commands to create a temporary copy of the `file` command :

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/file-5.46 # mkdir build
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/file-5.46 # pushd build
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/file-5.46/build # ../configure --disable-bzlib --disable-libseccomp --disable-xzlib  --disable-zlib
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/file-5.46/build # make
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/file-5.46/build # popd
```

Prepare the File compilation : (`./configure ...`) ; Compile the package (`make FILE_COMPILE=$(pwd)/build/src/file`) ; Install the package (`make DESTDIR=$LFS install`)

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/file-5.46 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(./config.guess) && make FILE_COMPILE=$(pwd)/build/src/file && make DESTDIR=$LFS install ; }
[...]

real    0m30.400s
user    0m9.402s
sys     0m2.406s

```

Delete the libtool archive file as it is dangerous for cross-compilation :

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/file-5.46 # rm -v $LFS/usr/lib/libmagic.la
removed '/mnt/usbcrypt/usr/lib/libmagic.la'
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/file-5.46 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.8. Findutils-4.10.0](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/findutils.html)

The Findutils package contains file search programs. These programs are provided for traversing all files in a directory hierarchy and for creating, maintaining, and browsing a database (often faster than recursive searching but less reliable if the database has not been recently updated). Findutils also provides the `xargs` program, which can be used to execute a specific command on each file selected by the search.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf findutils-4.10.0.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd findutils-4.10.0
```

Prepare the Findutils compilation (`./configure`) ; Compile the package (`make`) ; Install the package (`make DESTDIR=$LFS install`)

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/findutils-4.10.0 # time { ./configure --prefix=/usr --localstatedir=/var/lib/locate --host=$LFS_TGT  --build=$(build-aux/config.guess) && make && make DESTDIR=$LFS install ; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/findutils-4.10.0'

real    2m46.657s
user    0m31.230s
sys     0m9.019s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/findutils-4.10.0 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.9. Gawk-5.3.2](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/gawk.html)

The Gawk package contains programs for manipulating text files.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf gawk-5.3.2.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd gawk-5.3.2
```

First, make sure that no unnecessary files are installed:

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gawk-5.3.2 # sed -i 's/extras//' Makefile.in
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gawk-5.3.2 # time { ./configure --prefix=/usr --host=$LFS_TGT -build=$(build-aux/config.guess) && make && make DESTDIR=$LFS install; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/gawk-5.3.2'

real    0m46.977s
user    0m30.187s
sys     0m5.204s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gawk-5.3.2 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.10. Grep-3.12](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/grep.html)

The Grep package contains programs for searching the contents of files.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf grep-3.12.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd grep-3.12
```
```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/grep-3.12 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(./build-aux/config.guess) && make && make DESTDIR=$LFS install ; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/grep-3.12'

real    2m12.545s
user    0m23.213s
sys     0m6.542s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/grep-3.12 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.11. Gzip-1.14](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/gzip.html)

The Gzip package contains programs for compressing and decompressing files.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf gzip-1.14.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd gzip-1.14
```
```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gzip-1.14 # time { ./configure --prefix=/usr --host=$LFS_TGT && make && make DESTDIR=$LFS install; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/gzip-1.14'

real    1m44.803s
user    0m12.777s
sys     0m4.407s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gzip-1.14 # cd ..
```


##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.12. Make-4.4.1](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/make.html)

The Make package contains a program to control the generation of executables and other non-source files of a package from the source files.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf make-4.4.1.tar.gz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd make-4.4.1
```
```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/make-4.4.1 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess) && make && make DESTDIR=$LFS install; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/make-4.4.1'

real    0m14.145s
user    0m9.391s
sys     0m2.203s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/make-4.4.1 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.13. Patch-2.8](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/patch.html) 

The Patch package contains a program that allows you to modify and create files by applying a patch file (usually called a "patch") generally created by the `diff` program.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf patch-2.8.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd patch-2.8
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/patch-2.8 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess) && make && make DESTDIR=$LFS install; 
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/patch-2.8'

real    2m0.810s
user    0m12.339s
sys     0m3.964s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/patch-2.8 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.14. Sed-4.9](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/sed.html) 

The Sed package contains a stream editor.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf sed-4.9.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd sed-4.9
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/sed-4.9 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess) && make && make DESTDIR=$LFS install; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/sed-4.9'

real    1m32.470s
user    0m15.206s
sys     0m4.628s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/sed-4.9 # cd ..
```


##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.15. Tar-1.35](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/tar.html)

The Tar package provides the ability to create tar archives and perform various archive manipulations. Tar can be used on previously created archives to extract files, add additional files, update, or list the files that were already stored.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf tar-1.35.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd tar-1.35
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/tar-1.35 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess) && make && make DESTDIR=$LFS install; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/tar-1.35'

real    3m41.716s
user    0m32.862s
sys     0m7.693s

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/tar-1.35 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.16. Xz-5.8.2](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/xz.html)

The Xz package contains file compression and decompression programs. It offers support for LZMA and other recent compression formats. Compressing text files with `xz` provides a better compression ratio than with traditional `gzip` or `bzip2` commands.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # tar -xf xz-5.8.2.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd xz-5.8.2
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/xz-5.8.2 # time { ./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess) --disable-static --docdir=/usr/share/doc/xz-5.8.2 && make && make DESTDIR=$LFS install ; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/xz-5.8.2'

real    0m9.646s
user    0m26.917s
sys     0m6.090s

```

Delete the libtool archive file as it is dangerous for cross-compilation:

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/xz-5.8.2 # rm -v $LFS/usr/lib/liblzma.la
removed '/mnt/usbcrypt/usr/lib/liblzma.la'
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/xz-5.8.2 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.17. Binutils-2.46.0 — Passe 2](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/binutils-pass2.html)

The Binutils package contains a linker, assembler, and other tools for managing object files.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources # cd binutils-2.46.0
```

Binutils' build system relies on a copy of libtool to link to internal static libraries, but the copies of libiberty and zlib provided in the package do not use libtool. This inconsistency can cause the generated binaries to be linked to the host's libraries by mistake. Work around this issue :

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0 # sed '6031s/$add_dir//' -i ltmain.sh
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0 # mkdir -v build
mkdir: created directory 'build'
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0 # cd build/
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0/build # time { ../configure --prefix=/usr --build=$(../config.guess) --host=$LFS_TGT --disable-nls --enable-shared --enable-gprofng=no --disable-werror --enable-64-bit-bfd --enable-new-dtags --enable-default-hash-style=gnu && make && make DESTDIR=$LFS install; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/binutils-2.46.0/build'

real    12m31.798s
user    3m24.314s
sys     0m27.902s

```

Remove the libtool archive files as they are dangerous for cross-compilation and remove unnecessary static libraries:

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0/build # rm -v $LFS/usr/lib/lib{bfd,ctf,ctf-nobfd,opcodes,sframe}.{a,la}
removed '/mnt/usbcrypt/usr/lib/libbfd.a'
removed '/mnt/usbcrypt/usr/lib/libbfd.la'
removed '/mnt/usbcrypt/usr/lib/libctf.a'
removed '/mnt/usbcrypt/usr/lib/libctf.la'
removed '/mnt/usbcrypt/usr/lib/libctf-nobfd.a'
removed '/mnt/usbcrypt/usr/lib/libctf-nobfd.la'
removed '/mnt/usbcrypt/usr/lib/libopcodes.a'
removed '/mnt/usbcrypt/usr/lib/libopcodes.la'
removed '/mnt/usbcrypt/usr/lib/libsframe.a'
removed '/mnt/usbcrypt/usr/lib/libsframe.la'
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0/build # cd ..
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 6. Cross-compilation of temporary tools / [🇫🇷 6.18. GCC-15.2.0 — Passe 2](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter06/gcc-pass2.html)

The GCC package contains the GNU compiler collection, which includes the C and C++ compilers.

###### 6.18.1. Installing GCC

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 #
```
As with the initial GCC build, the GMP, MPFR, and MPC packages are required. Unpack the archives and move them to the directories with the required names:

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # tar -xf ../mpfr-4.2.2.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # mv -v mpfr-4.2.2 mpfr

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # tar -xf ../gmp-6.3.0.tar.xz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # mv -v gmp-6.3.0 gmp

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # tar -xf ../mpc-1.3.1.tar.gz
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # mv -v mpc-1.3.1 mpc
```

If you are building on x86_64, change the name of the default 64-bit library directory to "lib" :

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # case $(uname -m) in x86_64) sed -e '/m64=/s/lib64/lib/' -i.orig gcc/config/i386/t-linux64; ;; esac
```

Replace the build rules for the libgcc and libstdc++ headers to allow these libraries to be built with POSIX thread support:

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # sed '/thread_header =/s/@.*@/gthr-posix.h/' -i libgcc/Makefile.in libstdc++-v3/include/Makefile.in
```

Create a separate build directory again :

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # mkdir -v build
mkdir: cannot create directory 'build': File exists
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # rm -rf build
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # mkdir -v build
mkdir: created directory 'build'
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # cd build/
```

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0/build # time { ../configure --build=$(../config.guess) --host=$LFS_TGT --target=$LFS_TGT --prefix=/usr --with-build-sysroot=$LFS --enable-default-pie --enable-default-ssp --disable-nls --disable-multilib --disable-libatomic --disable-libgomp --disable-libquadmath --disable-libsanitizer --disable-libssp --disable-libvtv --enable-languages=c,c++ LDFLAGS_FOR_TARGET=-L$PWD/$LFS_TGT/libgcc && make && make DESTDIR=$LFS install ; }
[...]

make[1]: Leaving directory '/mnt/usbcrypt/sources/gcc-15.2.0/build'

real    47m36.900s
user    54m30.761s
sys     3m42.621s
```

As a finishing touch, create a utility symbolic link. Many programs and scripts launch `cc` instead of `gcc`, so that the programs remain generic and therefore usable on any type of UNIX system where the GNU C compiler is not always installed. Launching `cc` leaves the system administrator free to decide which C compiler to install.

```
⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0/build # ln -sv gcc $LFS/usr/bin/cc
'/mnt/usbcrypt/usr/bin/cc' -> 'gcc'

⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0 # cd ..
```

#### Linux From Scratch - Version 13.0-systemd / [🇫🇷 Part III. Construction of LFS cross-tools and temporary tools](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/chapter07.html)

#####  Linux From Scratch - Version 13.0-systemd / Part III. Construction of LFS cross-tools and temporary tools / [🇫🇷 7. Entering the chroot and building additional temporary tools](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/introduction.html)

#####  Linux From Scratch - Version 13.0-systemd / Part III. Construction of LFS cross-tools and temporary tools / [🇫🇷 7.2. Change of ownership](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/changingowner.html)

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # env
SHELL=/bin/bash
SSH_AUTH_SOCK=/tmp/ssh-04ZtVNzBv3pb/agent.3282
SSH_AGENT_PID=3284
PWD=/mnt/usbcrypt
LOGNAME=root
XDG_SESSION_TYPE=tty
LS_OPTIONS=--color=auto
MOTD_SHOWN=pam
HOME=/root
LANG=fr_FR.UTF-8
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=30;41:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.webp=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:*.html=38;5;171:*.js=38;5;153:*.php=38;1;153:*.pl=38;1;153:*.pm=00;36:*.rrd=38;5;172:*.txt=38;5;153:*.conf=38;5;71:*.sh=32;2;81:*.private=33;2;81:*.key=33;1;81:*.pem=33;1;81:*.crt=33;1;81
SSH_CONNECTION=fc01::172:16:0:142 53463 fc01::10:106:0:252 22
XDG_SESSION_CLASS=user
TERM=xterm
USER=root
SHLVL=1
XDG_SESSION_ID=22999
XDG_RUNTIME_DIR=/run/user/0
PS1=\[\e]0;\u@\h: \w\a\]\e[38;5;153m\d \t \033[38;0;32m⛔\033[00m🔜 \[\e[32;1m\]\u\e[0m@\[\e[31;1m\]\h\e[38;5;153m:\[\e[34;1m\]\w\[\e[37;1m\] \e[38;5;172m# \[\e[0m\]
SSH_CLIENT=fc01::172:16:0:142 53463 22
LFS=/mnt/usbcrypt/
XDG_DATA_DIRS=/usr/local/share:/usr/share:/var/lib/snapd/desktop
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/bin/X11:/usr/local/openldap/bin
DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/0/bus
SSH_TTY=/dev/pts/1
OLDPWD=/bin
_=/usr/bin/env
```


```
⛔🔜 root@srv-fr:/mnt/usbcrypt # chown --from lfs -R root:root $LFS/{usr,var,etc,tools}
```

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # case $(uname -m) in x86_64) chown --from lfs -R root:root $LFS/lib64 ;; esac
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.3. Prepare the kernel virtual file systems](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/kernfs.html)

Applications running in user space use various filesystems created by the kernel to communicate with the kernel itself. These filesystems are virtual because they don't use any disk space. Their contents reside in memory. These filesystems must be mounted in the $LFS directory tree so that applications can find them in the chroot environment.

Start by creating the directories where the filesystems will be mounted :
```
⛔🔜 root@srv-fr:/mnt/usbcrypt # mkdir -pv $LFS/{dev,proc,sys,run}
mkdir: création du répertoire '/mnt/usbcrypt//dev'
mkdir: création du répertoire '/mnt/usbcrypt//proc'
mkdir: création du répertoire '/mnt/usbcrypt//sys'
mkdir: création du répertoire '/mnt/usbcrypt//run'
```

###### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / 7.3.1. Mount and power `/dev`

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # mount -v --bind /dev $LFS/dev
mount : /dev lié sur /mnt/usbcrypt/dev.
```

###### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / 7.3.2. Mounting the kernel virtual file systems

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # mount -vt devpts devpts -o gid=5,mode=0620 $LFS/dev/pts
mount : devpts monté sur /mnt/usbcrypt/dev/pts.

⛔🔜 root@srv-fr:/mnt/usbcrypt # mount -vt proc proc $LFS/proc
mount : proc monté sur /mnt/usbcrypt/proc.

⛔🔜 root@srv-fr:/mnt/usbcrypt # mount -vt sysfs sysfs $LFS/sys
mount : sysfs monté sur /mnt/usbcrypt/sys.

⛔🔜 root@srv-fr:/mnt/usbcrypt # mount -vt tmpfs tmpfs $LFS/run
mount : tmpfs monté sur /mnt/usbcrypt/run.
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.4. Enter the chroot environment](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/chroot.html)

Now that all the packages required to build the remaining tools are on the system, it's time to enter the chroot environment to finish installing the temporary tools. We will also use this environment for the final system installation.

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # df -h
Sys. de fichiers     Taille Utilisé Dispo Uti% Monté sur
udev                    32G       0   32G   0% /dev
tmpfs                  6,3G    3,1M  6,3G   1% /run
/dev/sda1               83G     24G   55G  30% /
tmpfs                   32G     37M   32G   1% /dev/shm
tmpfs                  5,0M     16K  5,0M   1% /run/lock
/dev/sda6              366G    309G   39G  90% /var
/dev/loop0             105M    105M     0 100% /snap/core/17272
/dev/fuse              128M     20K  128M   1% /etc/pve
tmpfs                  6,3G    4,0K  6,3G   1% /run/user/0
/dev/mapper/usbcrypt    29G     22G  6,0G  78% /mnt/usbcrypt
/dev/mapper/webcrypt   111G     98G  7,1G  94% /mnt/webcrypt
/dev/loop2             106M    106M     0 100% /snap/core/17284
/dev/sdd1              5,0G    4,0K  5,0G   1% /mnt/usb
```

<details>


```
# Before install
/dev/mapper/usbcrypt    29G     15G   13G  54% /mnt/usbcrypt
# Now
/dev/mapper/usbcrypt    29G     22G  6,0G  78% /mnt/usbcrypt
```

</details>

```
⛔🔜 root@srv-fr:/mnt/usbcrypt # chroot "$LFS" /usr/bin/env -i HOME=/root TERM="$TERM" PS1='(lfs chroot) \u:\w\$ ' PATH=/usr/bin:/usr/sbin MAKEFLAGS="-j$(nproc)" TESTSUITEFLAGS="-j$(nproc)" /bin/bash --login
Initialising new SSH agent...
bash: /usr/bin/ssh-agent: No such file or directory
bash: /root/.ssh/environement: No such file or directory
succeeded
chmod: cannot access '/root/.ssh/environement': No such file or directory
bash: /dev/null: No such file or directory
bash: /usr/bin/ssh-add: No such file or directory
bash: /dev/null: No such file or directory
```

```
⛔🔜 I have no name!@srv-fr:/ # pwd
/
```

```
⛔🔜 I have no name!@srv-fr:/ # ls -l
total 56
-rw-r--r--  1 0 0  1846 Mar  5 21:03 README.md
lrwxrwxrwx  1 0 0     7 Apr  1 14:32 bin -> usr/bin
drwxr-xr-x  3 0 0  4096 Apr  1 16:38 boot
drwxr-xr-x  2 0 0  4096 Apr  1 19:36 etc
drwxr-xr-x  3 0 0  4096 Mar 31 14:11 home
lrwxrwxrwx  1 0 0     7 Apr  1 14:32 lib -> usr/lib
drwxr-xr-x  2 0 0  4096 Apr  1 18:45 lib64
drwx------  2 0 0 16384 Feb 17 15:05 lost+found
drwxr-xr-x  2 0 0  4096 Mar 31 15:40 root
lrwxrwxrwx  1 0 0     8 Apr  1 14:32 sbin -> usr/sbin
drwxrwxrwt 21 0 0  4096 Apr  2 01:18 sources
drwxr-xr-x  8 0 0  4096 Apr  1 17:54 tools
drwxr-xr-x  9 0 0  4096 Apr  2 01:48 usr
drwxr-xr-x  4 0 0  4096 Apr  1 19:36 var
```

```
⛔🔜 I have no name!@srv-fr:/ # ls -la ~/
total 28
drwxr-xr-x  2 0 0 4096 Apr  2 03:34 .
drwxr-xr-x 12 0 0 4096 Apr  1 16:38 ..
-rw-r--r--  1 0 0 5380 Mar 31 15:40 .bash_aliases
-rw-------  1 0 0   56 Apr  2 03:34 .bash_history
-rw-r--r--  1 0 0 3042 Apr  2 03:34 .bashrc
-rw-r--r--  1 0 0  972 Mar 31 15:40 .profile
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.5. Creation of directories](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/creatingdirs.html)

It is time to create the complete structure of the LFS file system.

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /{boot,home,mnt,opt,srv}
mkdir: created directory '/mnt'
mkdir: created directory '/opt'
mkdir: created directory '/srv'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /etc/{opt,sysconfig}
mkdir: created directory '/etc/opt'
mkdir: created directory '/etc/sysconfig'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /lib/firmware
mkdir: created directory '/lib/firmware'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /media/{floppy,cdrom}
mkdir: created directory '/media'
mkdir: created directory '/media/floppy'
mkdir: created directory '/media/cdrom'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /usr/{,local/}{include,src}
mkdir: created directory '/usr/src'
mkdir: created directory '/usr/local'
mkdir: created directory '/usr/local/include'
mkdir: created directory '/usr/local/src'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /usr/lib/locale
mkdir: created directory '/usr/lib/locale'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /usr/local/{bin,lib,sbin}
mkdir: created directory '/usr/local/bin'
mkdir: created directory '/usr/local/lib'
mkdir: created directory '/usr/local/sbin'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /usr/{,local/}share/{color,dict,doc,info,locale,man}
mkdir: created directory '/usr/share/color'
mkdir: created directory '/usr/share/dict'
mkdir: created directory '/usr/local/share'
mkdir: created directory '/usr/local/share/color'
mkdir: created directory '/usr/local/share/dict'
mkdir: created directory '/usr/local/share/doc'
mkdir: created directory '/usr/local/share/info'
mkdir: created directory '/usr/local/share/locale'
mkdir: created directory '/usr/local/share/man'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /usr/{,local/}share/{misc,terminfo,zoneinfo}
mkdir: created directory '/usr/share/zoneinfo'
mkdir: created directory '/usr/local/share/misc'
mkdir: created directory '/usr/local/share/terminfo'
mkdir: created directory '/usr/local/share/zoneinfo'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /usr/{,local/}share/man/man{1..8}
mkdir: created directory '/usr/share/man/man2'
mkdir: created directory '/usr/share/man/man6'
mkdir: created directory '/usr/local/share/man/man1'
mkdir: created directory '/usr/local/share/man/man2'
mkdir: created directory '/usr/local/share/man/man3'
mkdir: created directory '/usr/local/share/man/man4'
mkdir: created directory '/usr/local/share/man/man5'
mkdir: created directory '/usr/local/share/man/man6'
mkdir: created directory '/usr/local/share/man/man7'
mkdir: created directory '/usr/local/share/man/man8'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /var/{cache,local,log,mail,opt,spool}
mkdir: created directory '/var/cache'
mkdir: created directory '/var/local'
mkdir: created directory '/var/log'
mkdir: created directory '/var/mail'
mkdir: created directory '/var/opt'
mkdir: created directory '/var/spool'
```

```
⛔🔜 I have no name!@srv-fr:/ # mkdir -pv /var/lib/{color,misc,locate}
mkdir: created directory '/var/lib/color'
mkdir: created directory '/var/lib/misc'
```
```
⛔🔜 I have no name!@srv-fr:/ # ln -sfv /run /var/run
'/var/run' -> '/run'
```
```
⛔🔜 I have no name!@srv-fr:/ # ln -sfv /run/lock /var/lock
'/var/lock' -> '/run/lock'
```
```
⛔🔜 I have no name!@srv-fr:/ # install -dv -m 0750 /root
```

```
⛔🔜 I have no name!@srv-fr:/ # install -dv -m 1777 /tmp /var/tmp
install: creating directory '/tmp'
install: creating directory '/var/tmp'
```


##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.6. Creating essential files and symbolic links](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/createfiles.html)

Historically, Linux maintained a list of mounted filesystems in the /etc/mtab file. Modern kernels manage this list internally and present it to the user via the `/proc` filesystem. To satisfy tools that expect the presence of /etc/mtab, create the following symbolic link:

```
⛔🔜 I have no name!@srv-fr:/ # ln -sv /proc/self/mounts /etc/mtab
'/etc/mtab' -> '/proc/self/mounts'
```

Create a basic `/etc/hosts` file that will be referenced in some test suites, and by one of Perl's configuration files :

```
⛔🔜 I have no name!@srv-fr:/ # cat > /etc/hosts << EOF
127.0.0.1  localhost $(hostname)
::1        localhost
EOF
```

For the root user to be able to authenticate and for the name "root" to be recognized, there must be consistent entries in the `/etc/passwd` and `/etc/group` files.

Create the `/etc/passwd` file by running the following command :
```
⛔🔜 I have no name!@srv-fr:/ # cat > /etc/passwd << "EOF"
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/dev/null:/usr/bin/false
daemon:x:6:6:Daemon User:/dev/null:/usr/bin/false
messagebus:x:18:18:D-Bus Message Daemon User:/run/dbus:/usr/bin/false
systemd-journal-gateway:x:73:73:systemd Journal Gateway:/:/usr/bin/false
systemd-journal-remote:x:74:74:systemd Journal Remote:/:/usr/bin/false
systemd-journal-upload:x:75:75:systemd Journal Upload:/:/usr/bin/false
systemd-network:x:76:76:systemd Network Management:/:/usr/bin/false
systemd-resolve:x:77:77:systemd Resolver:/:/usr/bin/false
systemd-timesync:x:78:78:systemd Time Synchronization:/:/usr/bin/false
systemd-coredump:x:79:79:systemd Core Dumper:/:/usr/bin/false
uuidd:x:80:80:UUID Generation Daemon User:/dev/null:/usr/bin/false
systemd-oom:x:81:81:systemd Out Of Memory Daemon:/:/usr/bin/false
nobody:x:65534:65534:Unprivileged User:/dev/null:/usr/bin/false
EOF
```

The actual root password will be set later.

Create the `/etc/group` file by running the following command :

```
⛔🔜 I have no name!@srv-fr:/ # cat > /etc/group << "EOF"
root:x:0:
bin:x:1:daemon
sys:x:2:
kmem:x:3:
tape:x:4:
tty:x:5:
daemon:x:6:
floppy:x:7:
disk:x:8:
lp:x:9:
dialout:x:10:
audio:x:11:
video:x:12:
utmp:x:13:
clock:x:14:
cdrom:x:15:
adm:x:16:
messagebus:x:18:
systemd-journal:x:23:
input:x:24:
mail:x:34:
kvm:x:61:
systemd-journal-gateway:x:73:
systemd-journal-remote:x:74:
systemd-journal-upload:x:75:
systemd-network:x:76:
systemd-resolve:x:77:
systemd-timesync:x:78:
systemd-coredump:x:79:
uuidd:x:80:
systemd-oom:x:81:
wheel:x:97:
users:x:999:
nogroup:x:65534:
EOF
```

Some tests in [Chapter 8](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter08/chapter08.html) require a regular user account. We add this user account here and delete it at the end of this chapter.
```
⛔🔜 I have no name!@srv-fr:/ # echo "tester:x:101:101::/home/tester:/bin/bash" >> /etc/passwd
⛔🔜 I have no name!@srv-fr:/ # echo "tester:x:101:" >> /etc/group
⛔🔜 I have no name!@srv-fr:/ # install -o tester -d /home/tester
```

To remove the "I have no name!" prompt, start a new command prompt. Since the `/etc/passwd` and `/etc/group` files have been created, username and groupname resolution will now work :

```
⛔🔜 I have no name!@srv-fr:/ # exec /usr/bin/bash --login
Initialising new SSH agent...
bash: /usr/bin/ssh-agent: No such file or directory
bash: /root/.ssh/environement: No such file or directory
succeeded
chmod: cannot access '/root/.ssh/environement': No such file or directory
bash: /dev/null: No such file or directory
bash: /usr/bin/ssh-add: No such file or directory
bash: /dev/null: No such file or directory
⛔🔜 root@srv-fr:/ #
```

The chroot name should be changed from "srv-fr" to "lfs_srv-fr".

```
⛔🔜 root@srv-fr:/ # export PS1="\e[38;5;153m\d \t \033[38;0;32m⛔\033[00m🔜 \[\e[32;1m\]\u\e[0m@\[\e[33;1m\]lfs_\[\e[31;1m\]\h\e[38;5;153m:\[\e[34;1m\]\w\[\e[37;1m\] \e[38;5;172m# \[\e[0m\]"
⛔🔜 root@lfs_srv-fr:/ #
```

```
⛔🔜 root@lfs_srv-fr:/ # touch /var/log/{btmp,lastlog,faillog,wtmp}
```

```
⛔🔜 root@lfs_srv-fr:/ # chgrp -v utmp /var/log/lastlog
changed group of '/var/log/lastlog' from root to utmp
```

```
⛔🔜 root@lfs_srv-fr:/ # chmod -v 664  /var/log/lastlog
mode of '/var/log/lastlog' changed from 0644 (rw-r--r--) to 0664 (rw-rw-r--)
```

```
⛔🔜 root@lfs_srv-fr:/ # chmod -v 600  /var/log/btmp
mode of '/var/log/btmp' changed from 0644 (rw-r--r--) to 0600 (rw-------)
```

>[!NOTE]
> I had "already prepared" a "personal user" directory with data.
> 
> ```
> ⛔🔜 root@lfs_srv-fr:/ # cd /home/
> ⛔🔜 root@lfs_srv-fr:/home #
> ⛔🔜 root@lfs_srv-fr:/home # du -sh orj/
> 9.1G    orj/
> ```
> 
> ```
> ⛔🔜 root@lfs_srv-fr:/home # ls -la orj/
> total 24
> drwxrwxr-x  6   33 1000 4096 Mar 31 14:17 .
> drwxr-xr-x  3 root root 4096 Mar 31 14:11 ..
> drwx------ 10 1000 1000 4096 Mar 31 14:11 .prv
> drwx------  2 1000 1000 4096 Mar 31 14:28 .ssh
> drwxr-x---  3 1000 1000 4096 Jul  2  2016 backup_db
> drwxr-x---  2  997  998 4096 Mar 31 15:26 backup_mails
> [...]
>
> ⛔🔜 root@lfs_srv-fr:/home # cd ..
> ```

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.7. Gettext-1.0](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/gettext.html)

Configure and Compile the package :

```
⛔🔜 root@lfs_srv-fr:/ # cd sources/gettext-1.0
⛔🔜 root@lfs_srv-fr:/sources/gettext-1.0 # time { ./configure --disable-shared && make ; }
[...]
make[1]: Leaving directory '/sources/gettext-1.0'

real    138m8.180s ---
user    3m1.862s
sys     0m26.743s
```

Here's what the configuration option `--disable-shared` means :
> We don't need to install the GetText shared libraries right now, so there's no need to build them.

- Youtube / [LEIIA live at Bibliotheque | Minimal Deep House Music Set ‪@OMADARECORDS](https://www.youtube.com/watch?v=n5edSOONGFg)
  - Be a part of the the OMADA community @OMADARECORDS Meet LEIIA, a Lebanese DJ and producer based in Toronto.
  - My ZW3BTV : https://zw3b.tv/music/deep-house/UC2FAkNXcaUW9UoOxYmjNl0A#n5edSOONGFg

- Youtube / [MOJIE - Live DJ Set, At Home | Deep Tech, Funky, Minimal, , Upbeat, Groovy | Maybe Next Time](https://www.youtube.com/watch?v=z8OOHxVNHoU)
  - Mojie is a Toronto-based DJ and producer, blending house, indie dance, minimal grooves, and funky rhythms.
  - My ZW3BTV : https://zw3b.tv/music/deep-house/UCBWKZdLY1Eu2jPcbOKXlkgg#z8OOHxVNHoU

Install the programs `msgfmt`, `msgmerge` and `xgettext` :
```
⛔🔜 root@lfs_srv-fr:/sources/gettext-1.0 # cp -v gettext-tools/src/{msgfmt,msgmerge,xgettext} /usr/bin
'gettext-tools/src/msgfmt' -> '/usr/bin/msgfmt'
'gettext-tools/src/msgmerge' -> '/usr/bin/msgmerge'
'gettext-tools/src/xgettext' -> '/usr/bin/xgettext'

⛔🔜 root@lfs_srv-fr:/sources/gettext-1.0 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.8. Bison-3.8.2](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/bison.html)

The Bison package contains an analyzer generator.

```
⛔🔜 root@lfs_srv-fr:/sources # cd bison-3.8.2
⛔🔜 root@lfs_srv-fr:/sources/bison-3.8.2 # time { ./configure --prefix=/usr --docdir=/usr/share/doc/bison-3.8.2 && make && make install ; }
[...]
make[1]: Leaving directory '/sources/bison-3.8.2'

real    14m55.614s
user    0m31.016s
sys     0m6.686s

⛔🔜 root@lfs_srv-fr:/sources/bison-3.8.2 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.9. Perl-5.42.0](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/perl.html)

The Perl package contains the Practical Extraction and Report Language.

Prepare the Perl compilation :

```
⛔🔜 root@lfs_srv-fr:/sources # tar -xf perl-5.42.0.tar.xz
⛔🔜 root@lfs_srv-fr:/sources # cd perl-5.42.0
⛔🔜 root@lfs_srv-fr:/sources/perl-5.42.0 # time { sh Configure -des -D prefix=/usr -D vendorprefix=/usr -D useshrplib -D privlib=/usr/lib/perl5/5.42/core_perl -D archlib=/usr/lib/perl5/5.42/core_perl -D sitelib=/usr/lib/perl5/5.42/site_perl -D sitearch=/usr/lib/perl5/5.42/site_perl -D vendorlib=/usr/lib/perl5/5.42/vendor_perl -D vendorarch=/usr/lib/perl5/5.42/vendor_perl && make && make install ; }
[...]

LD_LIBRARY_PATH=/sources/perl-5.42.0  ./perl -Ilib -I. installman --destdir=
Manual page installation was disabled by Configure

real    11m47.544s
user    4m6.827s
sys     0m22.205s

⛔🔜 root@lfs_srv-fr:/sources/perl-5.42.0 # cd ..     
```
---
```
⛔🔜 root@lfs_srv-fr:/sources # env
PWD=/sources
LS_OPTIONS=--color=auto
HOME=/root
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=30;41:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.webp=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:*.html=38;5;171:*.js=38;5;153:*.php=38;1;153:*.pl=38;1;153:*.pm=00;36:*.rrd=38;5;172:*.txt=38;5;153:*.conf=38;5;71:*.sh=32;2;81:*.private=33;2;81:*.key=33;1;81:*.pem=33;1;81:*.crt=33;1;81
MAKEFLAGS=-j16
TERM=xterm
SHLVL=1
PS1=\[\e]0;\u@\h: \w\a\]\e[38;5;153m\d \t \033[38;0;32m⛔\033[00m🔜 \[\e[32;1m\]\u\e[0m@\[\e[33;1m\]lfs_\[\e[31;1m\]\h\e[38;5;153m:\[\e[34;1m\]\w\[\e[37;1m\] \e[38;5;172m# \[\e[0m\]
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/bin/X11:/usr/local/openldap/bin
TESTSUITEFLAGS=-j16
_=/usr/bin/env
```

```
⛔🔜 root@lfs_srv-fr:/sources # df -h
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/usbcrypt   29G   23G  5.0G  82% /
udev                   32G     0   32G   0% /dev
tmpfs                  32G     0   32G   0% /run

⛔🔜 root@lfs_srv-fr:/sources # cd ..
```

```
⛔🔜 root@lfs_srv-fr:/ # ls -la
total 84
drwxr-xr-x  21 root root  4096 Apr  2 08:11 .
drwxr-xr-x  21 root root  4096 Apr  2 08:11 ..
-rw-r--r--   1 root root  1846 Mar  5 21:03 README.md
lrwxrwxrwx   1 root root     7 Apr  1 14:32 bin -> usr/bin
drwxr-xr-x   3 root root  4096 Apr  1 16:38 boot
drwxr-xr-x  20 root root  4880 Apr  1 21:06 dev
drwxr-xr-x   4 root root  4096 Apr  2 03:58 etc
drwxr-xr-x   3 root root  4096 Mar 31 14:11 home
lrwxrwxrwx   1 root root     7 Apr  1 14:32 lib -> usr/lib
drwxr-xr-x   2 root root  4096 Apr  1 18:45 lib64
drwx------   2 root root 16384 Feb 17 15:05 lost+found
drwxr-xr-x   4 root root  4096 Apr  2 03:39 media
drwxr-xr-x   2 root root  4096 Apr  2 03:39 mnt
drwxr-xr-x   2 root root  4096 Apr  2 03:39 opt
dr-xr-xr-x 419 root root     0 Apr  2 05:05 proc
drwxr-x---   2 root root  4096 Apr  2 04:28 root
drwxrwxrwt   2 root root    40 Apr  2 05:05 run
lrwxrwxrwx   1 root root     8 Apr  1 14:32 sbin -> usr/sbin
drwxrwxrwt  25 root root  4096 Apr  2 07:11 sources
drwxr-xr-x   2 root root  4096 Apr  2 03:39 srv
dr-xr-xr-x  13 root root     0 Apr  2 08:04 sys
drwxrwxrwt   3 root root  4096 Apr  2 08:09 tmp
drwxr-xr-x   8 root root  4096 Apr  1 17:54 tools
drwxr-xr-x  11 root root  4096 Apr  2 03:39 usr
drwxr-xr-x  11 root root  4096 Apr  2 03:40 var

⛔🔜 root@lfs_srv-fr:/ # gawk '{print $0}' README.md
```

---

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.10. Python-3.14.3](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/Python.html)

The Python 3 package contains the Python development environment. It is useful for object-oriented programming, writing scripts, prototyping larger programs, or developing complete applications.

```
⛔🔜 root@srv-fr:/mnt/usbcrypt/sources # tar -xf Python-3.14.3.tar.xz
⛔🔜 root@srv-fr:/mnt/usbcrypt/sources # cd Python-3.14.3/
```

```
⛔🔜 root@lfs_srv-fr:/sources/Python-3.14.3 # time { ./configure --prefix=/usr --enable-shared --without-ensurepip --without-static-libpython && make && make install ; }
[...]

real    27m36.778s
user    3m43.683s
sys     0m18.413s

⛔🔜 root@lfs_srv-fr:/sources/Python-3.14.3 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.11. Texinfo-7.2](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/texinfo.html)

The Texinfo package contains programs for reading, writing and converting Info pages.

```
⛔🔜 root@lfs_srv-fr:/sources # tar -xf texinfo-7.2.tar.xz
⛔🔜 root@lfs_srv-fr:/sources # cd texinfo-7.2
⛔🔜 root@lfs_srv-fr:/sources/texinfo-7.2 # time { ./configure --prefix=/usr && make && make install ; }
[...]

make[1]: Leaving directory '/sources/texinfo-7.2'

real    31m3.270s
user    0m33.226s
sys     0m9.525s

⛔🔜 root@lfs_srv-fr:/sources/texinfo-7.2 # cd ..
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.12. Util-linux-2.41.3](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/util-linux.html)

The Util-linux package contains various utility programs.

```
⛔🔜 root@lfs_srv-fr:/sources # tar -xf util-linux-2.41.3.tar.xz
⛔🔜 root@lfs_srv-fr:/sources # cd util-linux-2.41.3
```

The FHS recommends using the `/var/lib/hwclock` directory instead of the usual `/etc` directory as the location for the `adjtime` file. Create this directory with :

```
⛔🔜 root@lfs_srv-fr:/sources/util-linux-2.41.3 # mkdir -pv /var/lib/hwclock
mkdir: created directory '/var/lib/hwclock'
```

```
⛔🔜 root@lfs_srv-fr:/sources/util-linux-2.41.3 # time { ./configure --libdir=/usr/lib --runstatedir=/run --disable-chfn-chsh --disable-login --disable-nologin --disable-su --disable-setpriv --disable-runuser --disable-pylibmount --disable-static --disable-liblastlog2 --without-python ADJTIME_PATH=/var/lib/hwclock/adjtime --docdir=/usr/share/doc/util-linux-2.41.3 && make && make install ; }
[...]

make[1]: Leaving directory '/sources/util-linux-2.41.3'

real    12m18.788s
user    1m38.470s
sys     0m16.945s

⛔🔜 root@lfs_srv-fr:/sources/util-linux-2.41.3 # cd /
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 7. Entering the chroot and building additional temporary tools / [🇫🇷 7.13. Temporary System Cleanup and Backup](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter07/cleanup.html)

```
⛔🔜 root@lfs_srv-fr:/ # df -h
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/usbcrypt   29G   23G  4.3G  85% /
udev                   32G     0   32G   0% /dev
tmpfs                  32G     0   32G   0% /run
```

###### 7.13.1. Cleaning

```
⛔🔜 root@lfs_srv-fr:/ # rm -rf /usr/share/{info,man,doc}/*
⛔🔜 root@lfs_srv-fr:/ # find /usr/{lib,libexec} -name \*.la -delete
⛔🔜 root@lfs_srv-fr:/ # rm -rf /tools/
bin/                  include/              lib/                  libexec/              share/                x86_64-lfs-linux-gnu/
⛔🔜 root@lfs_srv-fr:/ # rm -rf /tools
```

```
⛔🔜 root@lfs_srv-fr:/ # df -h
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/usbcrypt   29G   22G  5.9G  79% /
udev                   32G     0   32G   0% /dev
tmpfs                  32G     0   32G   0% /run
```
```
⛔🔜 root@lfs_srv-fr:/ # du -sh *
4.0K    README.md
0       bin
8.0K    boot
0       dev
28K     etc
9.1G    home
0       lib
4.0K    lib64
16K     lost+found
12K     media
4.0K    mnt
4.0K    opt
0       proc
28K     root
0       run
0       sbin
11G     sources
4.0K    srv
0       sys
4.0K    tmp
2.3G    usr
68K     var
```

###### 7.13.2. Backup 

> Now, the essential programs and libraries have been created, and your current LFS system is in good condition. Your system can now be backed up for later use. If you encounter a fatal error in the following chapters, deleting everything and starting over (more carefully) is often the best option. Unfortunately, all temporary files will also be deleted. To avoid spending extra time redoing something you've already successfully completed, preparing a backup can be very helpful.
> 
> ```
> ⛔🔜 root@lfs_srv-fr:/ # exit
> ```

> ```
> ⛔🔜 root@srv-fr:~ # export LFS=/mnt/usbcrypt/
> ```

> ```
> ⛔🔜 root@srv-fr:~ # mountpoint -q $LFS/dev/shm && umount $LFS/dev/shm
> ⛔🔜 root@srv-fr:~ # umount $LFS/dev/pts
> ⛔🔜 root@srv-fr:~ # umount $LFS/{sys,proc,run,dev}
> ```

> ```
> ⛔🔜 root@srv-fr:~ # cd $LFS
> ⛔🔜 root@srv-fr:/mnt/usbcrypt # tar --exclude=$LFS/home/orj/ -cJpf $HOME/lfs-temp-tools-13.0-systemd.tar.xz .
>
>  [...]
>
> ```

###### 7.13.3. System restoration

> In case you made mistakes and need to start over, you can use this backup to reset the system and save time. Since the source code is located in $LFS, it's included in the backup archive, so you won't need to download it again. After verifying that $LFS is set correctly, you can restore the backup by running the following commands : 
 
> 
> ```
> ⛔🔜 root@srv-fr:~ # cd $LFS
> ⛔🔜 root@srv-fr:/mnt/usbcrypt # rm --exclude-dir=$LFS/home/orj/ -rf ./*
> ⛔🔜 root@srv-fr:/mnt/usbcrypt # tar -xpf $HOME/lfs-temp-tools-13.0-systemd.tar.xz
> ```

#### Linux From Scratch - Version 13.0-systemd / [🇫🇷 IV. Construction of the LFS system](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/part4.html) 

#### Linux From Scratch - Version 13.0-systemd / IV. Construction of the LFS system / [🇫🇷 Chapter 8. Installing the basic system software](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter08/introduction.html) 

Verify that the virtual file systems are still mounted : 

```
⛔🔜 root@srv-fr:~ # findmnt | grep $LFS
│ ├─/mnt/usbcrypt/dev                                   udev                 devtmpfs    rw,nosuid,relatime,size=32815412k,nr_inodes=8203853,mode=755,inode64
│ │ └─/mnt/usbcrypt/dev/pts                             devpts               devpts      rw,relatime,gid=5,mode=620,ptmxmode=000
│ │   └─/mnt/usbcrypt/dev/pts                           devpts               devpts      rw,relatime,gid=5,mode=620,ptmxmode=000
│ ├─/mnt/usbcrypt/proc                                  proc                 proc        rw,relatime
│ ├─/mnt/usbcrypt/sys                                   sysfs                sysfs       rw,relatime
│ └─/mnt/usbcrypt/run                                   tmpfs                tmpfs       rw,relatime,inode64
```


If you exit the chroot environment to create a backup or if you restart building from a backup ; 

Remount them now as described in Section 7.3, “Preparing the Kernel Virtual File Systems,” and re-enter the chroot environment (see Section 7.4, “Entering the Chroot Environment”) before continuing.

```
⛔🔜 root@srv-fr:~ # mount -v --bind /dev $LFS/dev
mount : /dev lié sur /mnt/usbcrypt/dev.
⛔🔜 root@srv-fr:~ # mount -vt devpts devpts -o gid=5,mode=0620 $LFS/dev/pts
mount : devpts monté sur /mnt/usbcrypt/dev/pts.
⛔🔜 root@srv-fr:~ # mount -vt proc proc $LFS/proc
mount : proc monté sur /mnt/usbcrypt/proc.
⛔🔜 root@srv-fr:~ # mount -vt sysfs sysfs $LFS/sys
mount : sysfs monté sur /mnt/usbcrypt/sys.
⛔🔜 root@srv-fr:~ # mount -vt tmpfs tmpfs $LFS/run
mount : tmpfs monté sur /mnt/usbcrypt/run.
```

```
⛔🔜 root@srv-fr:~ # chroot "$LFS" /usr/bin/env -i HOME=/root TERM="$TERM" PS1='(lfs chroot) \u:\w\$ ' PATH=/usr/bin:/usr/sbin MAKEFLAGS="-j$(nproc)" TESTSUITEFLAGS="-j$(nproc)" /bin/bash --login
Initialising new SSH agent...
bash: /usr/bin/ssh-agent: No such file or directory
bash: /root/.ssh/environement: No such file or directory
succeeded
chmod: cannot access '/root/.ssh/environement': No such file or directory
bash: /root/.ssh/environement: No such file or directory
bash: /usr/bin/ssh-add: No such file or directory

⛔🔜 root@lfs_srv-fr:/ #
```

##### Linux From Scratch - Version 13.0-systemd / Chapter 8. Installing the basic system software / [🇫🇷 8.2. Package management](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter08/pkgmgt.html) 

...

##### Linux From Scratch - Version 13.0-systemd / Chapter 8. Installing the basic system software / [🇫🇷 8.3. Man-pages-6.17 ](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter08/man-pages.html) 

The Man-pages package contains approximately 2,400 pages of manual.

---

In [🇫🇷 Chapter 8](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter08/chapter08.html), the complete LFS system is built. Another advantage of the chroot environment is that it allows you to continue using the host system while LFS is being built. You can continue using your computer normally while waiting for a package to finish building.

To complete the installation, the basic system configuration is added in [🇫🇷 Chapter 9](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter09/chapter09.html), and the kernel and bootloader are configured in [🇫🇷 Chapter 10](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter10/chapter10.html). [🇫🇷 Chapter 11](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter11/chapter11.html) contains information about continuing your LFS experience after this book. After following the steps in this book, your computer will be ready to boot into the new LFS system.

This is a quick overview of the process. Detailed information on each step is covered in subsequent chapters. Any elements that might seem complicated will be clarified, and everything will make sense as you embark on your LFS journey.

...

The Sequel..

---

See you tomorrow !

For infos CPU Load Average : 

[<img width="469" height="329" alt="Screenshot 2026-04-02 at 13-32-45 Charge CPU Router @ST ◕‿◕ 🇫🇷 SRV" src="https://github.com/user-attachments/assets/d3b3a473-daa0-4ed0-bdd4-03ed67d9756e" />](https://srv.xn--j77hya.xn--hwgz2tba.st/infos/mrtg/cpu.html)

---
😉

Romain.

---

### Last Network's Pages 🤠 on my GitHub !

- MY ISP's BOX : [BOX.🇫🇷.◕‿◕.ST](https://github.com/LAB3W/docs/wiki/BOX.%F0%9F%87%AB%F0%9F%87%B7.%E2%97%95%E2%80%BF%E2%97%95.ST) `00FF::FFFF/56` 
- MY ROUTER : [GATE.🇫🇷.◕‿◕.ST](https://github.com/LAB3W/docs/wiki/GATE.%F0%9F%87%AB%F0%9F%87%B7.%E2%97%95%E2%80%BF%E2%97%95.ST)  `XX::1/64`
- AN SERVER : [SRV.🇫🇷.◕‿◕.ST](https://github.com/LAB3W/docs/wiki/SRV.%F0%9F%87%AB%F0%9F%87%B7.%E2%97%95%E2%80%BF%E2%97%95.ST) `XX:1AB3::1/70` 

- ![Github](https://github.githubassets.com/favicons/favicon.png)
  - [LAB3W](https://github.com/LAB3W) / [docs](https://github.com/LAB3W/docs) / Wiki / 
    - 2026-12-12 [My Host File](https://github.com/LAB3W/docs/wiki/My-Hosts-File) for traduction in TCPDUMP ; Network Map of IPv6 Addresses (GUA, ULA, SLA, LLA).
    - 2026-12-12 [🇫🇷 My RADvD File](https://github.com/LAB3W/docs/wiki/%F0%9F%87%AB%F0%9F%87%B7-My-RADvD-File) Router Advertisement Daemon (Periodic advertisements (RA), Response to solicitations (RS), Automatic configuration).
    - 2026-12-11 [My Network IPv6 Example](https://github.com/LAB3W/docs/wiki/My-Network-IPv6-Example) Using IPv6, use by the Neighbor Discovery Protocol (NDP).
    - 2026-08-21 [MTR My Traceroute IPv4 IPv6 over ICMP‐TCP‐UDP](https://github.com/LAB3W/docs/wiki/MTR-My-Traceroute-IPv4-IPv6-over-ICMP%E2%80%90TCP%E2%80%90UDP)

    - #### My 2026 Personnal Security
    - 2026-04-24 [Protection / Security Hard-Drive and Authentification Yubikey](https://github.com/LAB3W/docs/wiki/My-2026-Personnal-Security)
    - 2026-03-19 [My LFS Linux From Scratch - Version 13.0-systemd](https://github.com/LAB3W/docs/wiki/My-Linux-From-Scratch) 😉

  - [kellyjonbrazil](https://github.com/kellyjonbrazil) / [jc](https://github.com/kellyjonbrazil/jc) / Discussions / [command "jc --dig" on IDNA → KO #740](https://github.com/kellyjonbrazil/jc/discussions/740)

Github Internet Protocol securised 🦢 [strongswan](https://github.com/strongswan) / [Discussions](https://github.com/strongswan/strongswan/discussions) / [🔑 How to configure strongSwan v6 Post-Quantum Cryptography NIST compliant](https://github.com/strongswan/strongswan/discussions/2731) #2731

---

🌐 [¿How to? 'Or' ¿What to do? ](https://howto.zw3b.fr/), [OS GNU/Linux](https://howto.zw3b.fr/linux/), [Security](https://howto.zw3b.fr/linux/securite/), [🇫🇷 🔥 My Firewall ICMPv6 - IPv6 Netfilter](https://howto.zw3b.fr/linux/securite/comment-faire-un-reseau-ipv6-firewall-icmpv6) ([Translate Page](https://howto-zw3b-fr.translate.goog/linux/securite/comment-faire-un-reseau-ipv6-firewall-icmpv6?t=dark&_x_tr_sl=fr&_x_tr_tl=en&_x_tr_hl=auto)).

🌐 🔥My Firewall IPv6 ICMPv6 - ULA / MULTICAST / SWAN : [https://howto.zw3b.fr/pub/...wall-ipv6.sh.txt](https://howto.zw3b.fr/pub/vpn/firewall-ipv6.sh.txt) 

```
@LAB3W/O.Romain.Jaillet-ramey : +33 616****65
Freelance | Consultant LAMP (W3C.Master : Analyste.SSI/Dev.OpS)
ZW3B’s LAB3W : The Web’s Laboratory ; Engineering of the Internet.
```