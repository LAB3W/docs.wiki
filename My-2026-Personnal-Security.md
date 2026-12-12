## Protection / Security Hard-Drive and Authentification Yubikey.

Following my question on Debian-FR / [🇫🇷 FiDO2: Web Authentication (WebAuthn) - NFC - Key biometric (May 2022)](https://www.debian-fr.org/t/fido2-web-authentication-webauthn-nfc-key-biometric/86564)

To test my [Yubikey Bio](https://www.yubico.com/de/product/yubikey-bio-series/yubikey-bio/) ; I thought of using a [USB key](https://www.amazon.fr/dp/B0FW4MBFMQ?ref=ppx_yo2ov_dt_b_fed_asin_title) which I encrypted using [LUKS](https://gitlab.com/cryptsetup/cryptsetup).

I followed Adrien's tutorial from LinuxTricks.

Linuxtricks.fr / [🇫🇷 Cryptsetup: Create an encrypted USB drive or disk](https://www.linuxtricks.fr/wiki/cryptsetup-creer-une-cle-ou-un-disque-usb-chiffree).

And to use my Yubico key, I followed the documentation "[🇫🇷 The basics of authentication, FIDO2 security key under Linux and Windows (November 23, 2025)](https://linuxfr.org/users/usawa/journaux/les-bases-de-l-authentification-cle-de-securite-fido2-sous-linux-et-windows
)" on [Sébastien Rohaut's](https://linuxfr.org/users/usawa) journal on LinuxFR.org.

### Tools LUKS

```bash
⛔🔜 root@srv-fr:~ # apt show cryptsetup
Package: cryptsetup
Version: 2:2.1.0-5+deb10u2
Priority: optional
Section: admin
Maintainer: Debian Cryptsetup Team <pkg-cryptsetup-devel@alioth-lists.debian.net>
Installed-Size: 69,6 kB
Depends: cryptsetup-initramfs (>= 2:2.0.3-1), cryptsetup-run (>= 2:2.0.3-1)
Homepage: https://gitlab.com/cryptsetup/cryptsetup
Tag: admin::boot, admin::filesystem, implemented-in::c,
 interface::commandline, role::program, scope::utility,
 security::cryptography, security::privacy, use::configuring
Download-Size: 51,5 kB
APT-Sources: http://archive.debian.org/debian buster/main amd64 Packages
Description: transitional dummy package for cryptsetup-{run,initramfs}
 This is a transitional dummy package to get upgrading systems to install the
 cryptsetup-run and cryptsetup-initramfs packages. It can safely be removed
 once no other package depends on it.
```

### Tools FIDO2

```bash
⛔🔜 root@srv-fr:~ # apt install fido2-tools pamu2fcfg libpam-u2f
```

---

## My Yubico Yubikey

```bash
⛔🔜 root@srv-fr:~ # lsusb -v
[..]
Bus 001 Device 012: ID 1050:0402 Yubico.com Yubikey 4/5 U2F
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0        64
  idVendor           0x1050 Yubico.com
  idProduct          0x0402 Yubikey 4/5 U2F
  bcdDevice            5.64
  iManufacturer           1 Yubico
  iProduct                2 YubiKey FIDO
  iSerial                 0
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0029
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0
    bmAttributes         0x80
      (Bus Powered)
    MaxPower               30mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass         3 Human Interface Device
      bInterfaceSubClass      0
      bInterfaceProtocol      0
      iInterface              0
        HID Device Descriptor:
          bLength                 9
          bDescriptorType        33
          bcdHID               1.10
          bCountryCode            0 Not supported
          bNumDescriptors         1
          bDescriptorType        34 Report
          wDescriptorLength      34
         Report Descriptors:
           ** UNAVAILABLE **
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x04  EP 4 OUT
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               2
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x84  EP 4 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               2
Device Status:     0x0000
  (Bus Powered)
```
## My USB key (128GB) is encrypted and protected by biometrics.

```bash
⛔🔜 root@srv-fr:~ # fdisk -l /dev/sdd
Disque /dev/sdd : 117,19 GiB, 125829120000 octets, 245760000 secteurs
Modèle de disque : ProductCode
Unités : secteur de 1 × 512 = 512 octets
Taille de secteur (logique / physique) : 512 octets / 512 octets
taille d'E/S (minimale / optimale) : 512 octets / 512 octets
Type d'étiquette de disque : dos
Identifiant de disque : 0x0a3170bc

Périphérique Amorçage    Début       Fin  Secteurs Taille Id Type
/dev/sdd1                 2048  10485760  10483713     5G  c W95 FAT32 (LBA)
/dev/sdd2             10487808 245759999 235272192 112,2G  5 Étendue
/dev/sdd5             10489856 245759999 235270144 112,2G 83 Linux
```

### Convert the partition "`/dev/sdd5`" into an encrypted partition 

```bash
⛔🔜 root@srv-fr:~ # cryptsetup --verify-passphrase luksFormat /dev/sdd5

ATTENTION !
===========
Cette action écrasera définitivement les données sur /dev/sdd5.

Êtes-vous sûr ? (Typez « yes » en majuscules) : YES
Saisissez la phrase secrète pour /dev/sdd5 :
Vérifiez la phrase secrète :
```

The end ; the return of the "`lsblk`" command to obtain the list and characteristics of the disk and its partitions.

```bash
⛔🔜 root@srv-fr:~ # lsblk -f /dev/sdd
NAME         FSTYPE      FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sdd
├─sdd1       vfat        FAT32       C7ED-E92F
├─sdd2
└─sdd5       crypto_LUKS 2           5be8bdac-0134-4720-9a20-ac363859f090
  └─webcrypt ext4        1.0         9d99e696-eba7-42fe-a3ef-748201749f92  104,1G     1% /mnt/webcrypt
```

### I'm adding my YubiKey for USB key authentication.

#### Before ; 

I created the OpenSSL keys in this way; it creates the private and public files; which are valid and associated only with the physical key (Yubikey) AND the authenticator method; for example by "fingerprint" (Bio) or "PIN" and/or "Touch" Only.

```bash
⛔🔜 root@srv-fr:~ # ssh-keygen -t ed25519-sk -O resident -O verify-required -O application=ssh:personalkey -C "orj@lab3w.fr"
```

This created the files "`.ssh/id_ed25519_sk`" (the private key) and "`.ssh/id_ed25519_sk.pub`" (the public key). The public key must be in the "`.ssh/authorized_keys`" file of the servers where I want to authenticate with the "Yubikey".

### Command "`systemd-cryptenroll`"

#### Then I add my "sk" (secure key) for USB disk authentication.

```bash
⛔🔜 root@srv-fr:~ # systemd-cryptenroll /dev/sdd5 --fido2-device=auto --fido2-with-client-pin=no --fido2-with-user-presence=yes --fido2-with-user-verification=no
🔐 Please enter current passphrase for disk /dev/sdd5:
Initializing FIDO2 credential on security token.
👆 (Hint: This might require confirmation of user presence on security token.)
Generating secret key on FIDO2 security token.
👆 In order to allow secret key generation, please confirm presence on security token.
New FIDO2 token enrolled as key slot 1.
```

#### "LUKS" information from the USB key

```bash
⛔🔜 root@srv-fr:~ # cryptsetup luksDump /dev/sdd5
LUKS header information
Version:        2
Epoch:          5
Metadata area:  16384 [bytes]
Keyslots area:  16744448 [bytes]
UUID:           5be8bdac-0134-4720-9a20-ac363859f090
Label:          (no label)
Subsystem:      (no subsystem)
Flags:          (no flags)

Data segments:
  0: crypt
        offset: 16777216 [bytes]
        length: (whole device)
        cipher: aes-xts-plain64
        sector: 512 [bytes]

Keyslots:
  0: luks2
        Key:        512 bits
        Priority:   normal
        Cipher:     aes-xts-plain64
        Cipher key: 512 bits
        PBKDF:      argon2id
        Time cost:  9
        Memory:     1048576
        Threads:    4
        Salt:       1c f0 80 06 3d d6 c5 c5 d4 86 ec 96 45 9b 72 f2
                    00 89 d7 f4 75 2d 97 f3 b5 67 5d 11 61 66 14 c4
        AF stripes: 4000
        AF hash:    sha256
        Area offset:32768 [bytes]
        Area length:258048 [bytes]
        Digest ID:  0
  1: luks2
        Key:        512 bits
        Priority:   normal
        Cipher:     aes-xts-plain64
        Cipher key: 512 bits
        PBKDF:      pbkdf2
        Hash:       sha512
        Iterations: 1000
        Salt:       98 58 30 6e 0a 66 de cf ee ad 3b 9b 6f 9b 4b 43
                    41 bf f1 f2 2e cc 25 b9 a8 7f 54 5e 53 4d 5c f2
        AF stripes: 4000
        AF hash:    sha512
        Area offset:290816 [bytes]
        Area length:258048 [bytes]
        Digest ID:  0
Tokens:
  0: systemd-fido2
        fido2-credential:
                    e9 cb 7d 89 e0 8f 6c 21 fe d8 eb 1d a4 c4 9b fb
                    da ef b5 c1 b1 ad 24 bd e4 58 74 70 53 5a f5 5b
                    0a 75 40 dd eb 96 71 37 26 5f 65 1f cb 37 1d 8e
                    5a bf ce f5 e2 f2 63 90 dd 1c 7b 64 6e a5 e1 6c
        fido2-salt: d7 1c b6 94 94 2e 50 28 ce f9 17 d6 56 8a bf 85
                    04 13 f3 a6 f0 5d d1 77 e9 d8 32 d6 7a eb 8f 64
        fido2-rp:   io.systemd.cryptsetup
        fido2-clientPin-required:
                    false
        fido2-up-required:
                    true
        fido2-uv-required:
                    false
        Keyslot:    1
Digests:
  0: pbkdf2
        Hash:       sha256
        Iterations: 139586
        Salt:       f6 46 c0 9b 4d 7a 45 21 81 20 2f 8a e1 62 57 08
                    a4 f4 0f 82 e5 ee e1 65 e4 5c 55 81 43 d6 82 d0
        Digest:     97 c0 eb 3c 45 59 27 30 f9 b4 6d dc 2e 2b bd a3
                    9d 4c 47 a1 4e 5c d5 36 f9 09 94 0c 71 32 2c 64
```

##### We open the encrypted LUKS partition - and then format it;

Now in order to work on the USB key; it must be opened (with the Yubi key; 2 authentication challenges).

> [!NOTE]
> 1. The physical key is needed;
> 2. Biometrics (or Touch) is required.

#MFA #2FA

We launch the command to "open" the encrypted partition protected by Biometrics.

```bash
⛔🔜 root@srv-fr:~ # cryptsetup luksOpen /dev/sdd5 webcrypt
Asking FIDO2 token for authentication.
👆 Please confirm presence on security token to unlock.
```

We verify that the token is open for the disk:

```bash
⛔🔜 root@srv-fr:~ # ll /dev/mapper/
total 0
crw------- 1 root root 10, 236  9 mars  15:28 control
lrwxrwxrwx 1 root root       7 10 mars  16:29 usbcrypt -> ../dm-0
lrwxrwxrwx 1 root root       7 10 mars  17:07 webcrypt -> ../dm-1
```

##### We format the partition in File System Linux (ext4)

We can now format the key ; I added the "have an ext4 journal" option; otherwise I couldn't get "`mount -t ext4 ...`"

```bash
⛔🔜 root@srv-fr:~ # mke2fs -t ext4 -O ^has_journal /dev/mapper/webcrypt
mke2fs 1.47.0 (5-Feb-2023)
Creating filesystem with 29404672 4k blocks and 7356416 inodes
Filesystem UUID: 9d99e696-eba7-42fe-a3ef-748201749f92
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208,
        4096000, 7962624, 11239424, 20480000, 23887872

Allocating group tables: done
Writing inode tables: done
Writing superblocks and filesystem accounting information: done
```

##### We mount the encrypted partition and open it in a folder:

```bash
⛔🔜 root@srv-fr:~ # mount /dev/mapper/webcrypt /mnt/webcrypt/
```

##### Output of the "`df`" command:

```bash
⛔🔜 root@srv-fr:~ # df -h
Sys. de fichiers     Taille Utilisé Dispo Uti% Monté sur
udev                    32G       0   32G   0% /dev
tmpfs                  6,3G    3,1M  6,3G   1% /run
/dev/sda1               83G     24G   55G  30% /
/dev/sda6              366G    305G   43G  88% /var
/dev/mapper/usbcrypt    29G     40K   28G   1% /mnt/usbcrypt
/dev/mapper/webcrypt   111G    622M  105G   1% /mnt/webcrypt
```

----

###### Hidden entrances?

```bash
⛔🔜 root@srv-fr:~ # ls -l /dev/hidraw{0,1,2,3,4}
crw------- 1 root root 241, 0  9 mars  15:28 /dev/hidraw0
crw------- 1 root root 241, 1  9 mars  15:28 /dev/hidraw1
crw------- 1 root root 241, 2  9 mars  15:28 /dev/hidraw2
crw------- 1 root root 241, 3  9 mars  15:28 /dev/hidraw3
crw------- 1 root root 241, 4 10 mars  16:32 /dev/hidraw4
```

#### Command "`fido2-token`"

```bash
⛔🔜 root@srv-fr:~ # fido2-token -L
/dev/hidraw4: vendor=0x1050, product=0x0402 (Yubico YubiKey FIDO)
```

```bash
⛔🔜 root@srv-fr:~ # fido2-token -V
1.12.0
```

##### Sets the PIN of device.  The user will be prompted for the PIN.

```bash
⛔🔜 root@srv-fr:~ # fido2-token -S /dev/hidraw4
Enter new PIN for /dev/hidraw4:
```

`-S -a device`
- Enables CTAP 2.1 Enterprise Attestation on device.

##### Changes the PIN of device.  The user will be prompted for the current and new PINs.

```bash
⛔🔜 root@srv-fr:~ # fido2-token -C /dev/hidraw4
Enter current PIN for /dev/hidraw4:
Enter new PIN for /dev/hidraw4:
```

##### Prints the credential id (base64-encoded) and public key (PEM encoded) of the resident credential specified by rp_id and cred_id, where rp_id is a UTF-8 relying party id, and cred_id is a base64-encoded credential id.  The user will be prompted for the PIN.

```bash
⛔🔜 root@srv-fr:~ # fido2-token -I /dev/hidraw4
proto: 0x02
major: 0x05
minor: 0x06
build: 0x04
caps: 0x05 (wink, cbor, msg)
version strings: U2F_V2, FIDO_2_0, FIDO_2_1_PRE, FIDO_2_1
extension strings: credProtect, hmac-secret, largeBlobKey, credBlob, minPinLength
transport strings: usb
algorithms: es256 (public-key), eddsa (public-key), es384 (public-key)
aaguid: d8522d9f575b486688a9ba99fa02f35b
options: rk, up, uv, noplat, alwaysUv, credMgmt, authnrCfg, bioEnroll, clientPin, largeBlobs, pinUvAuthToken, setMinPINLength, nomakeCredUvNotRqd, credentialMgmtPreview, userVerificationMgmtPreview
fwversion: 0x50604
maxmsgsiz: 1280
maxcredcntlst: 8
maxcredlen: 128
maxlargeblob: 1024
maxrpids in minpinlen: 1
remaining rk(s): 22
minpinlen: 4
pin protocols: 2, 1
pin retries: 8
pin change required: false
uv retries: 3
platform uv attempt(s): 3
uv modality: 0x2 (fingerprint check)
sensor type: 1 (touch)
max samples: 16
```

`-I -k rp_id -i cred_id device`

##### To list discoverable credentials stored on a device :

Produce a list of relying parties with discoverable credentials on the devce :

```bash
⛔🔜 root@srv-fr:~ # fido2-token -L -r /dev/hidraw4
00: NWye1K..................................CIE= login.microsoft.com
01: 4wYQ6KFiEVlg/h7CI+ZSnJ9LboAgDcteXDIcivHisb8= ssh:
02: ew6Fwn..................................eBA= ssh:personalkey
```

##### To delete a discoverable credential, use the `-D` option and specify its base64-encoded credential ID with `-i` :

Produce a list of discoverable credentials for a particular RP :

```bash
⛔🔜 root@srv-fr:~ # fido2-token -L -k ssh: /dev/hidraw4
00: O5szde2wz2JNksva9+CPOxatLw5tOziBa3pYiUU35RT4ZB7KzZyuA55xcZ+JUc3p openssh AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA= eddsa uvopt+id
```

Delete a credential with a particular credential ID :

```bash
⛔🔜 root@srv-fr:~ # fido2-token -D -i "O5szde2wz2JNksva9+CPOxatLw5tOziBa3pYiUU35RT4ZB7KzZyuA55xcZ+JUc3p" /dev/hidraw4
```

Infos on this page : developers.yubico / [CTAP 2.1 Feature Reference: Enterprise Authentication and Credential Management](https://developers.yubico.com/CTAP/CTAP2.1.html) and on [Yubico / libfido2 / discussions / 801](https://github.com/Yubico/libfido2/discussions/801#discussioncomment-9067415) answered by [@LDVG](https://github.com/LDVG).

<details>
<summary>For infos (« uvopt+id » - « uvopt » - « uvreq »)</summary>

`uvopt+id` - `uvopt` - `uvreq`

```bash
⛔🔜 root@srv-fr:~ # fido2-token -L -k login.microsoft.com /dev/hidraw4
00: zBe9X..........Sok4Qv O Romain Jaillet-ramey TUY6..........ALW2iM= es256 uvopt
```

```bash
⛔🔜 root@srv-fr:~ # fido2-token -L -k ssh: /dev/hidraw4
00: O5szde2wz......cZ+JUc3p openssh AAAAA......AAAAAAAAAA= eddsa uvopt+id
```

```bash
⛔🔜 root@srv-fr:~ # fido2-token -L -k ssh:personalkey /dev/hidraw4
00: ZdfN9.........tgQvQae openssh AAAAA......AAAAAAAAAA= eddsa uvreq
```
</details>

##### To create a PIN (maximum 63 alphanumeric characters) for your YubiKey.

PassAndSecure / [🇫🇷 Generate secure passwords on your Linux servers](https://passandsecure.fr/quelques_outils_pour_generer_des_mots_de_passe_securises)

---

More infos for use GnuPG with [YubiKey-Guide](https://github.com/drduh/YubiKey-Guide?tab=readme-ov-file) on GitHub's [drduh](https://github.com/drduh).

##### Links : 

- https://packages.debian.org/sid/admin/yubikey-luks
- https://doc.ycharbi.fr/index.php/Cryptsetup
- https://wiki.archlinux.org/title/Systemd-cryptenroll
  - systemd-cryptenroll silently ignores fido2-with-client-pin=no https://github.com/systemd/systemd/issues/27971
- https://www.yubico.com/start
- https://debian-facile.org/doc:systeme:lsblk


###### [Kranzes](https://gist.github.com/Kranzes) 
- [SSH Resident Key Guide](https://gist.github.com/Kranzes/be4fffba5da3799ee93134dc68a4c67b)

###### [Piotr Nowicki's Blog](https://piotrnowicki.com/)
- [Configuring LUKS to work with YubiKey (June 17, 2024)](https://piotrnowicki.com/posts/2024-06-17/configuring-luks-to-work-with-yubikey/)

##### More ...

developers.yubico : 
- [SSH authentication](https://developers.yubico.com/PGP/SSH_authentication/)
- [Securing SSH with OpenPGP or PIV](https://developers.yubico.com/PIV/Guides/Securing_SSH_with_OpenPGP_or_PIV.html)

## SSH connection from Windows to a Linux server.

For those who aren't Windows experts—and don't use PowerShell :

It will be simpler for me to install "Git Bash in Windows," a UNIX-style command emulator (with slashes like in Linux) that includes several Bash utilities in a Windows environment. 

Installation : [https://git-scm.com/install/windows](https://git-scm.com/install/windows)

Add public keys ; test your SSH connection on GitHub [https://docs.github.com/.../testing-your-ssh-connection](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

"`ssh-agent`" "`ssh-add`" work 😉

My "`.profile`" file with the ssh agent for its console: [🇫🇷 https://howto.zw3b.fr/linux/reseaux/ssh-scp-par-certificats](https://howto.zw3b.fr/linux/reseaux/ssh-scp-par-certificats)

```MINGW64
SSH_ENV="$HOME/.ssh/environement"
function start_agent {
     echo "Initialising new SSH agent..."
     /usr/bin/ssh-agent | sed 's/^echo/#echo/' > "${SSH_ENV}"
     echo succeeded
     chmod 600 "${SSH_ENV}"
     . "${SSH_ENV}" > /dev/null
     /usr/bin/ssh-add;
}

# Source SSH settings, if applicable
if [ -f "${SSH_ENV}" ]; then
     . "${SSH_ENV}" > /dev/null
    #ps ${SSH_AGENT_PID} doesn't work under cywgin
     ps -ef | grep ${SSH_AGENT_PID} | grep ssh-agent$ > /dev/null || {
         start_agent;
     }
else
     start_agent;
fi
```

An example using "Git Bash" from Windows :

```MINGW64
ORJ@win11 MINGW64 ~
$ source .profile
Initialising new SSH agent...
succeeded
Enter passphrase for /c/Users/ORJ/.ssh/id_ed25519_sk:
Identity added: /c/Users/ORJ/.ssh/id_ed25519_sk (orj@lab3w.fr)
```

```MINGW64
ORJ@win11 MINGW64 ~
$ ssh root@fc00:5300:60:9389:15:2:0:1
Linux lb2 6.1.0-31-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.128-1 (2025-02-07) x86_64
The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.
Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Tue Feb 24 12:37:40 2026 from fc01::172:16:0:142
Tue Feb 24 12:47:15 ⛔🔜 root@srv-ca.lb2:~ #
```

## SSH connection from PuTTy to a Linux server.

TBS-Certificates.co.uk / [Convert a base64 private key (pem) `.pkey` to a `.ppk` file for Putty](https://www.tbs-certificats.com/FAQ/fr/openssl-pkey-pem-vers-ppk-putty.html)

##  WebAuthn + FIDO2

W3C Recommendation / Web Authentication: An API for accessing Public Key Credentials Level 2 (8 April 2021) https://www.w3.org/TR/webauthn-2/


### 

###### [Korben.info](https://korben.info)

- [🇫🇷 Bypassing FIDO2 protection via a simple MITM attack (May 6, 2024)](https://korben.info/contourner-protections-cookies-faille-authentification-moderne.html)

- [🇫🇷 Pocket ID - L'auth par passkey pour votre homelab (8 mars 2026)](https://korben.info/pocket-id-auth-oidc-passkey.html)

###### [Stéphane Bortzmeyer](https://bortzmeyer.org)

- [🇫🇷 Jouons et sécurisons avec une clé FIDO2/WebAuthn 5 (29 janvier 2024)](https://www.bortzmeyer.org/fido2-webauthn.html)


### PingIdentity / Token Binding Comprendre son Concept et son Fonctionnement (25 févr. 2019)

https://www.pingidentity.com/fr/resources/blog/post/understanding-token-binding.html

---


### The Developer’s Practical Guide to Passwordless Authentication in 2026 (March 7, 2026)

https://securityboulevard.com/2026/03/the-developers-practical-guide-to-passwordless-authentication-in-2026/

---

#### Packagist : The PHP Package Repository

https://packagist.org/?query=webauthn



#### Symfony 7 Goes Passwordless: Your Step-by-Step Guide to WebAuthn (Nov 21, 2025)

https://medium.com/@laurentmn/symfony-7-goes-passwordless-your-step-by-step-guide-to-webauthn-a74783f9c667

#### GitHub / WebAuthn usage with JWT instead of cookies #39962 (Apr 9, 2024)

https://github.com/quarkusio/quarkus/issues/39962

Looking how we can use JWT instead of cookies for WebAuthn support.

#### Developers.yubico / java-webauthn-server

https://developers.yubico.com/java-webauthn-server/

#### Securing Web Applications with WebAuthn and Passkeys

https://phpconference.com/blog/webauthn-passkeys-secure-authentication/

Modern Web Authentication with PHP and JavaScript 



---

LUKS : Linux Unified Key Setup

FIDO2 : Fast IDentity Online.

FIDO supports a full range of authentication technologies, including biometrics – fingerprint and iris scanning, voice and facial recognition – as well as existing communication solutions and standards, such as Trusted Platform Modules (TPMs), USB security tokens, Embedded Secure Elements (eSEs), smart cards, and Near Field Communication (NFC). 

– WikipediA: https://en.wikipedia.org/wiki/Alliance_FIDO

CTAP : Client to Authenticator Protocol 

- WikipediA : https://en.wikipedia.org/wiki/Client_to_Authenticator_Protocol

MITM : Man-In-The-Middle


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