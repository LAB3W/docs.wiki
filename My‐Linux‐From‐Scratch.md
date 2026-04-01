Après avoir configuré mes clefs USB - [My-2026-Personnal-Security](https://github.com/LAB3W/docs/wiki/My-2026-Personnal-Security) ;

Je me dis qu'installer un OS serait une bonne idée ; je choisis de me créer un LFS un Linux de Zero : [Linux From Scratch - Version 13.0-systemd](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/index.html) (Publié le 05 mars 2026) sur une de mes clef (de 32G).

Ca me permettra d'avoir une clef USB bootable (et encrypté par LUKS).

---

Linux From Scratch - Version 13.0-systemd / Informations préliminaires importantes / [iii. Instructions générales de compilation](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/partintro/generalinstructions.html)

Linux From Scratch - Version 13.0-systemd / Chapitre 5. Compilation d'une chaîne d'outils croisée / [5.2. Binutils-2.46.0 — Passe 1](http://fr.linuxfromscratch.org/view/lfs-systemd-stable/chapter05/binutils-pass1.html)

```
Wed Apr 01 18:51:22 ⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0/build # time { ../configure --prefix=$LFS/tools --with-sysroot=$LFS --target=$LFS_TGT --disable-nls --enable-gprofng=no --disable-werror --enable-new-dtags --enable-default-hash-style=gnu  && make && make install; }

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

Wed Apr 01 19:03:22 ⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/binutils-2.46.0/build #
```

```
Wed Apr 01 19:20:37 ⛔🔜 lfs@srv-fr:/mnt/usbcrypt/sources/gcc-15.2.0/build # time { ../configure --target=$LFS_TGT --prefix=$LFS/tools --with-glibc-version=2.43 --with-sysroot=$LFS --with-newlib --without-headers --enable-default-pie --enable-default-ssp --disable-nls --disable-shared --disable-multilib --disable-threads --disable-libatomic --disable-libgomp --disable-libquadmath --disable-libssp --disable-libvtv --disable-libstdcxx --enable-languages=c,c++ && make && make install; }

[...]
``` 

😉