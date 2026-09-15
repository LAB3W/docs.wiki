Hy,
> Bonjour,

I am setting up a mail server for my domain name "lab3w.fr" and more.
> J'installe un serveur de mail pour mon nom de domaine "lab3w.fr" et d'autres.

This is where I am at the moment - I have a problem; I'm stuck at the initial configuration stage.
> J'en suis là pour le moment - j'ai un problème ; je peut dire sur configuration initiale. 
* https://internet.nl/mail/lab3w.fr/2031736/#control-panel-15

It is Zimbra 10 ; I used..
> C'est un Zimbra 10 ; j'ai utilisé..

I have the account [LAB3W.ORJ](https://forums.zimbra.org/memberlist.php?mode=viewprofile&u=310944) on their discussion forum.
> J'ai le compte [LAB3W.ORJ](https://forums.zimbra.org/memberlist.php?mode=viewprofile&u=310944) sur leur forum de discussions.

SMTP/POP/IMAP transaction security is paramount.
> La sécurité des transactions SMTP/POP/IMAP est primordiale.

> [!NOTE]
> I have already configured DNSSEC for my domain names and TLSA records for DANE on my network for certain application services (HTTPS/SMTPS).
>> J'ai déjà configuré sur mon réseau DNSSEC sur mes noms de domaines et les champs TLSA pour DANE pour certains services de mes applications (HTTPS/SMPTPS).
>
> Infos :
🌐 [¿How to? 'Or' ¿What to do? ](https://howto.zw3b.fr/), [OS GNU/Linux](https://howto.zw3b.fr/linux/), [Servers](https://howto.zw3b.fr/linux/serveurs/), [🇫🇷 BIND9 Masters and Slaves Configuration](https://howto.zw3b.fr/linux/serveurs/configuration-bind9-master-and-slaves) ([Translate Page](https://howto-zw3b-fr.translate.goog/linux/serveurs/configuration-bind9-master-and-slaves?t=dark&_x_tr_sl=fr&_x_tr_tl=en&_x_tr_hl=auto))

## Zimbra - MTA + Webmail : mail.zw3b.eu

To build the Zimbra installation package, use "[zm-build for Zimbra Collaboration Suite, FOSS Edition](https://github.com/zimbra/zm-build)" on GitHub.
> Pour construire le paquet d'installation Zimbra ; utiliser "[zm-build for Zimbra Collaboration Suite, FOSS Edition](https://github.com/zimbra/zm-build)" sur GitHub.

I wrote a few articles about Zimbra (a few years ago) in French, listed below :
> J'ai écris sur Zimbra quelques articles (il ya quelques années) en français ci-dessous :

* Installation Zimbra : https://howto.zw3b.fr/linux/serveurs/installation-de-zimbra
* Configuration Zimbra : https://howto.zw3b.fr/linux/serveurs/configuration-de-zimbra

* How to enable DMARC, DKIM, and SPF DNS records?
DMARC: After ensuring proper DKIM and SPF compliance ; How to configure your active policy specifying : "receiving server : if you receive an email from one of my domains—for 100% of the emails you receive—I require you to verify that they are properly signed ; I want signed emails to be accepted normally, while others should be quarantined or discarded according to my policy".

> * Comment avoir DNS Records DMARC enabled - DKIM SPF ? 
DMARC : Après la bonne conformité DKIM,SPF ; Comment configurer votre politique visiblement active qui spécifie "serveur récepteur : si tu recois un mail d'un de mes domaines ; sur 100% des emails que tu recois, je te demande de vérifier leur bonne signature ; je souhaite que les mails signés soient acceptés normalement, les autres en quarantaine ou jetés selon ma politique".

🌐 [¿How to? 'Or' ¿What to do? ](https://howto.zw3b.fr/), [OS GNU/Linux](https://howto.zw3b.fr/linux/), [Servers](https://howto.zw3b.fr/linux/serveurs/), [🇫🇷 How to enable DNS Records DMARC - DKIM SPF?](https://howto.zw3b.fr/linux/serveurs/comment-avoir-dns-records-dmarc-enabled-dkim-spf) ([Translate Page](https://howto-zw3b-fr.translate.goog/linux/serveurs/linux/serveurs/comment-avoir-dns-records-dmarc-enabled-dkim-spf?t=dark&_x_tr_sl=fr&_x_tr_tl=en&_x_tr_hl=auto))

Example of how to verify the secure connection type (exchange) using Nmap / OpenSSL – Cipher suites :
> Exemple pour vérifier le type (l'échange) de connexion sécurisé avec Nmap / OpenSSL - Suites de chiffrement : 

* https://howto.zw3b.fr/linux/securite/test-de-connexion-securise-avec-nmap-openssl-suites-de-chiffrement
 
---

### Postfix - conf

Configuring TLS in the SMTP/LMTP client

* https://www.postfix.org/TLS_README.html#client_tls_levels
  * may - Opportunistic TLS : https://www.postfix.org/TLS_README.html#client_tls_may
  * dane - Opportunistic DANE TLS : https://www.postfix.org/TLS_README.html#client_tls_dane

Server-side cipher controls : https://www.postfix.org/TLS_README.html#server_cipher
 
What is Forward Secrecy : https://www.postfix.org/FORWARD_SECRECY_README.html#dfn_fs

* dnssec_probe : https://www.postfix.org/postconf.5.html

---

> Note 2026-09-11 :
> 
> This is a draft article ; I will add more information later.
> > C'est une ébauche d'article ; j'écrirais d'autres informations.
> 
> See you later.
> > À plustard.

---

#### SMTPS protocol viewed from the outside


<details>
<summary># nmap --script ssl-enum-ciphers -p 465 smtp.zw3b.eu -6</summary>

---

```bash
Starting Nmap 7.93 ( https://nmap.org ) at 2026-09-11 13:55 CEST
Nmap scan report for smtp.zw3b.eu (2607:5300:60:9389:17:4c1:0:1b)
Host is up (0.10s latency).
Other addresses for smtp.zw3b.eu (not scanned): 158.69.126.137

PORT    STATE SERVICE
465/tcp open  smtps
| ssl-enum-ciphers:
|   TLSv1.2:
|     ciphers:
|       TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CCM (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384 (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256 (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_CCM (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256 (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA (ecdh_x25519) - A
|     compressors:
|       NULL
|     cipher preference: server
|     warnings:
|       Key exchange (ecdh_x25519) of lower strength than certificate key
|_  least strength: A

Nmap done: 1 IP address (1 host up) scanned in 8.81 seconds
```
</details>


<details>
<summary># nmap --script ssl-enum-ciphers -p 465 smtp.zw3b.eu -4</summary>

---

```bash
Starting Nmap 7.93 ( https://nmap.org ) at 2026-09-11 13:57 CEST
Nmap scan report for smtp.zw3b.eu (158.69.126.137)
Host is up (0.10s latency).
Other addresses for smtp.zw3b.eu (not scanned): 2607:5300:60:9389:17:4c1:0:1b
rDNS record for 158.69.126.137: mail.ipv01.net

PORT    STATE SERVICE
465/tcp open  smtps
| ssl-enum-ciphers:
|   TLSv1.2:
|     ciphers:
|       TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CCM (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384 (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256 (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_CCM (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256 (ecdh_x25519) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA (ecdh_x25519) - A
|     compressors:
|       NULL
|     cipher preference: server
|     warnings:
|       Key exchange (ecdh_x25519) of lower strength than certificate key
|_  least strength: A

Nmap done: 1 IP address (1 host up) scanned in 8.20 seconds
```
</details>


<details>
<summary># echo | openssl s_client -showcerts -connect smtp.zw3b.eu:465 -servername smtp.zw3b.eu -tls1_2</summary>

---

```bash
CONNECTED(00000003)
depth=3 C = US, O = Internet Security Research Group, CN = ISRG Root X2
verify return:1
depth=2 C = US, O = ISRG, CN = Root YE
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = YE1
verify return:1
depth=0 CN = mail.zw3b.eu
verify return:1
---
Certificate chain
 0 s:CN = mail.zw3b.eu
   i:C = US, O = Let's Encrypt, CN = YE1
   a:PKEY: id-ecPublicKey, 384 (bit); sigalg: ecdsa-with-SHA384
   v:NotBefore: Jul 21 15:16:21 2026 GMT; NotAfter: Oct 19 15:16:20 2026 GMT

---
Server certificate
subject=CN = mail.zw3b.eu
issuer=C = US, O = Let's Encrypt, CN = YE1
---
No client certificate CA names sent
Peer signing digest: SHA256
Peer signature type: ECDSA
Server Temp Key: X25519, 253 bits
---
SSL handshake has read 7132 bytes and written 302 bytes
Verification: OK
---
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
Server public key is 384 bit
Secure Renegotiation IS supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
SSL-Session:
    Protocol  : TLSv1.2
    Cipher    : ECDHE-ECDSA-AES256-GCM-SHA384
    Session-ID: 706960BE27C769A38DB6CEDEEE41C9EA05942123AE700C186064BBCF83442CA8
    Session-ID-ctx:
    Master-Key: 8D84EDC2D95332C662B4F5673299C71B7C2700974087D152D2B8D0920354203B59DEAEC5BB5AE4D95982E0584D606908
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 7200 (seconds)
    TLS session ticket:
    0000 - 0b 7e f9 3d 9d 67 32 a6-f6 61 89 6f f4 a3 aa ca   .~.=.g2..a.o....
    0010 - dd a4 c8 55 06 91 0f 5e-fc 03 30 cb ee 46 0c c0   ...U...^..0..F..
    0020 - 40 02 67 d6 4e a7 e3 a6-ec 92 f0 dc 45 60 13 87   @.g.N.......E`..
    0030 - d4 7c b0 66 25 54 2c 04-bc 4e 02 aa 85 26 38 ba   .|.f%T,..N...&8.
    0040 - 4a b6 fb cb 87 9a 0a 89-16 1f 75 a2 98 d4 d8 23   J.........u....#
    0050 - 1d 4d 9f fd 17 73 a0 9a-65 ca 5d 92 10 0a b5 86   .M...s..e.].....
    0060 - 39 19 f2 07 e0 fd f5 8a-9b fb 7b 0d d0 46 1f e8   9.........{..F..
    0070 - 6a e0 d0 4c 91 26 85 d0-24 c0 92 80 ac 87 1e 92   j..L.&..$.......
    0080 - e1 b5 3b 95 61 42 ce d5-65 ef 0a c3 a6 8d 73 87   ..;.aB..e.....s.
    0090 - 37 e2 cd cd c0 99 b3 54-21 0b 51 9e 82 59 dd ef   7......T!.Q..Y..
    00a0 - 3c 9b 2e 81 2d 25 d7 7c-67 eb eb 02 38 2a 10 17   <...-%.|g...8*..

    Start Time: 1789130755
    Timeout   : 7200 (sec)
    Verify return code: 0 (ok)
    Extended master secret: yes
---
DONE
```
</details>


<details>
<summary># echo | openssl s_client -showcerts -connect smtp.zw3b.eu:465 -servername smtp.zw3b.eu -tls1_3</summary>

---

```bash
CONNECTED(00000003)
depth=3 C = US, O = Internet Security Research Group, CN = ISRG Root X2
verify return:1
depth=2 C = US, O = ISRG, CN = Root YE
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = YE1
verify return:1
depth=0 CN = mail.zw3b.eu
verify return:1
---
Certificate chain
 0 s:CN = mail.zw3b.eu
   i:C = US, O = Let's Encrypt, CN = YE1
   a:PKEY: id-ecPublicKey, 384 (bit); sigalg: ecdsa-with-SHA384
   v:NotBefore: Jul 21 15:16:21 2026 GMT; NotAfter: Oct 19 15:16:20 2026 GMT

---
Server certificate
subject=CN = mail.zw3b.eu
issuer=C = US, O = Let's Encrypt, CN = YE1
---
No client certificate CA names sent
Peer signing digest: SHA384
Peer signature type: ECDSA
Server Temp Key: X25519, 253 bits
---
SSL handshake has read 7057 bytes and written 326 bytes
Verification: OK
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Server public key is 384 bit
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 0 (ok)
---
DONE
```
</details>


<details>
<summary>View the certificate used for the protocol :</summary>

---

```bash
# echo | openssl s_client -showcerts -connect smtp.zw3b.eu:465 -servername smtp.zw3b.eu -tls1_3 | openssl x509 -text -noout
depth=3 C = US, O = Internet Security Research Group, CN = ISRG Root X2
verify return:1
depth=2 C = US, O = ISRG, CN = Root YE
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = YE1
verify return:1
depth=0 CN = mail.zw3b.eu
verify return:1
DONE
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            05:4a:a1:79:6e:c4:6d:14:66:e6:24:b0:c4:c4:b6:f2:9f:9c
        Signature Algorithm: ecdsa-with-SHA384
        Issuer: C = US, O = Let's Encrypt, CN = YE1
        Validity
            Not Before: Jul 21 15:16:21 2026 GMT
            Not After : Oct 19 15:16:20 2026 GMT
        Subject: CN = mail.zw3b.eu
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (384 bit)
                pub:
                    04:12:c1:14:2c:d2:45:d6:92:82:10:b5:27:58:3d:
                    d2:10:80:40:2d:a4:07:b5:6e:2f:9c:91:72:cb:cd:
                    a3:1e:09:ec:75:08:f5:41:37:0c:9e:0d:a6:fe:89:
                    e5:41:3f:77:48:54:a6:35:15:4f:95:b9:82:c9:42:
                    8e:f6:ff:cd:f4:3a:be:77:3f:af:d4:04:40:a0:33:
                    cf:65:15:52:30:e4:ea:e3:0a:72:9b:6a:41:1a:54:
                    9a:bd:52:ee:6b:d4:ec
                ASN1 OID: secp384r1
                NIST CURVE: P-384
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature
            X509v3 Extended Key Usage:
                TLS Web Server Authentication
            X509v3 Basic Constraints: critical
                CA:FALSE
            X509v3 Subject Key Identifier:
                70:5D:FB:42:21:BD:EC:AB:8E:7A:59:AE:EE:D5:39:C5:A7:D3:44:3D
            X509v3 Authority Key Identifier:
                BB:20:CA:47:0B:FE:D7:E5:9C:F9:8F:09:2A:A3:8C:37:45:B1:BC:D8
            Authority Information Access:
                CA Issuers - URI:http://ye1.i.lencr.org/
            X509v3 Subject Alternative Name:
                DNS:imap.zw3b.blog, DNS:imap.zw3b.com, DNS:imap.zw3b.eu, DNS:imap.zw3b.fr, DNS:imap.zw3b.net, DNS:imap.zw3b.tv, DNS:mail.zw3b.blog, DNS:mail.zw3b.com, DNS:mail.zw3b.eu, DNS:mail.zw3b.fr, DNS:mail.zw3b.net, DNS:mail.zw3b.tv, DNS:pop.zw3b.blog, DNS:pop.zw3b.com, DNS:pop.zw3b.eu, DNS:pop.zw3b.fr, DNS:pop.zw3b.net, DNS:pop.zw3b.tv, DNS:smtp.zw3b.blog, DNS:smtp.zw3b.com, DNS:smtp.zw3b.eu, DNS:smtp.zw3b.fr, DNS:smtp.zw3b.net, DNS:smtp.zw3b.tv, DNS:webmail.zw3b.blog, DNS:webmail.zw3b.com, DNS:webmail.zw3b.eu, DNS:webmail.zw3b.fr, DNS:webmail.zw3b.net, DNS:webmail.zw3b.tv
            X509v3 Certificate Policies:
                Policy: 2.23.140.1.2.1
            X509v3 CRL Distribution Points:
                Full Name:
                  URI:http://ye1.c.lencr.org/29.crl
            CT Precertificate SCTs:
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : D8:09:55:3B:94:4F:7A:FF:C8:16:19:6F:94:4F:85:AB:
                                B0:F8:FC:5E:87:55:26:0F:15:D1:2E:72:BB:45:4B:14
                    Timestamp : Jul 21 16:14:51.891 2026 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                30:46:02:21:00:8A:12:29:41:AD:38:F0:6E:EC:FC:3A:
                                EC:3D:52:79:22:9B:C2:C2:77:75:A1:B5:E0:07:B2:77:
                                28:2A:28:EB:6F:02:21:00:D7:99:E1:D8:10:69:A0:2F:
                                65:11:3E:22:C1:8B:1B:DF:24:A8:F0:45:CC:39:0F:B5:
                                D3:22:1A:F0:7F:B5:DA:A8
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : 46:AF:86:3D:3B:3E:E5:9F:A5:77:DE:A8:24:5D:36:B0:
                                D9:ED:22:A2:23:F4:61:77:41:22:94:52:EE:95:50:5F
                    Timestamp : Jul 21 16:14:52.044 2026 GMT
                    Extensions: 00:00:05:00:0D:EA:65:0D
                    Signature : ecdsa-with-SHA256
                                30:45:02:20:75:A5:68:59:41:44:59:A4:B0:2C:40:D4:
                                E9:C6:B4:7F:47:15:E8:26:F0:00:0B:B3:C0:C0:6A:39:
                                58:DF:09:F1:02:21:00:F7:F2:18:D3:0F:73:CB:F3:2D:
                                87:9A:A5:90:D6:4D:FD:D9:E6:B2:F8:A7:25:82:55:D9:
                                8F:10:B9:C6:46:90:F6
    Signature Algorithm: ecdsa-with-SHA384
    Signature Value:
        30:65:02:30:4e:f4:50:b2:96:4f:84:dc:50:46:ef:91:6f:c9:
        4a:eb:2e:74:8f:12:a6:61:d4:90:96:a1:c3:21:28:36:71:51:
        42:84:d5:a5:0b:e1:e1:0b:f5:cb:c8:c6:d2:31:67:e4:02:31:
        00:ed:bc:81:8b:99:1d:ff:65:08:4d:e7:41:20:e4:d9:4a:c0:
        a1:d6:21:17:6a:f9:a8:88:dd:39:65:91:25:c4:6e:88:11:f5:
        6b:ab:8e:3d:2c:d2:93:ca:b7:52:a6:ce:e7
```
</details>

---

#### MY ZIMBRA CONFIGURATION and POSTFIX

Restart services "MTA" :

```
zimbra@mail:~$ zmmtactl restart
```

Read logs : 

```bash
zimbra@mail:~$ tail -f /opt/zimbra/log/*.log /var/log/zimbra.log  | ccze -A
```

```bash
zimbra@mail:~$ zmprov gs $(zmhostname) | grep Port
zimbraAdminPort: 7071
zimbraAdminProxyPort: 9071
zimbraCBPolicydBindPort: 10031
zimbraChatXmppPort: 5222
zimbraChatXmppSslPort: 5223
zimbraChatXmppSslPortEnabled: FALSE
zimbraClamAVListenPort: 3310
zimbraDocumentEditingCallbackPort: 7074
zimbraExtensionBindPort: 7072
zimbraImapBindPort: 143
zimbraImapProxyBindPort: 7143
zimbraImapSSLBindPort: 993
zimbraImapSSLProxyBindPort: 7993
zimbraLmtpBindPort: 7025
zimbraMailPort: 80
zimbraMailProxyPort: 0
zimbraMailSSLClientCertPort: 9443
zimbraMailSSLPort: 443
zimbraMailSSLProxyClientCertPort: 3443
zimbraMailSSLProxyPort: 0
zimbraMemcachedBindPort: 11211
zimbraMessageChannelPort: 7285
zimbraMilterBindPort: 7026
zimbraMtaAuthPort: 7073
zimbraMtaSmtpdClientPortLogging: no
zimbraNotifyBindPort: 7035
zimbraNotifySSLBindPort: 7036
zimbraPop3BindPort: 110
zimbraPop3ProxyBindPort: 7110
zimbraPop3SSLBindPort: 995
zimbraPop3SSLProxyBindPort: 7995
zimbraRemoteImapBindPort: 8143
zimbraRemoteImapSSLBindPort: 8993
zimbraRemoteManagementPort: 1234
zimbraSmtpPort: 25
```

Postfix "`main.cf`" ciphers :

```bash
zimbra@mail:~$ cat /opt/zimbra/common/conf/main.cf | grep ciphers
lmtp_tls_ciphers = high
smtp_tls_ciphers = high
smtp_tls_mandatory_ciphers = high
lmtp_tls_mandatory_ciphers = high
lmtp_tls_exclude_ciphers =
smtpd_tls_mandatory_ciphers = high
smtpd_tls_ciphers = high
smtpd_tls_exclude_ciphers = aNULL, MD5, DES, RC4, 3DES, EDH
smtpd_tls_mandatory_exclude_ciphers = aNULL, MD5

```

Zimbra "`config`" ciphers : https://wiki.zimbra.com/wiki/Cipher_suites

```bash
zimbra@mail:~$ zmprov gs $(zmhostname) | grep Ciphers
zimbraMtaLmtpTlsCiphers: high
zimbraMtaLmtpTlsMandatoryCiphers: high
zimbraMtaSmtpTlsCiphers: high
zimbraMtaSmtpTlsMandatoryCiphers: high
zimbraMtaSmtpdTlsCiphers: high
zimbraMtaSmtpdTlsExcludeCiphers: aNULL, MD5, DES, RC4, 3DES, EDH
zimbraMtaSmtpdTlsMandatoryCiphers: high
zimbraReverseProxySSLCiphers: TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES256-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES256-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES128-SHA:DHE-RSA-AES128-SHA:RSA-PSK-AES256-GCM-SHA384:DHE-PSK-AES256-GCM-SHA384:AES256-GCM-SHA384:PSK-AES256-GCM-SHA384:RSA-PSK-AES128-GCM-SHA256:DHE-PSK-AES128-GCM-SHA256:AES128-GCM-SHA256:PSK-AES128-GCM-SHA256:AES256-SHA256:AES128-SHA256:ECDHE-PSK-AES256-CBC-SHA384:ECDHE-PSK-AES256-CBC-SHA:SRP-RSA-AES-256-CBC-SHA:SRP-AES-256-CBC-SHA:RSA-PSK-AES256-CBC-SHA384:DHE-PSK-AES256-CBC-SHA384:RSA-PSK-AES256-CBC-SHA:DHE-PSK-AES256-CBC-SHA:AES256-SHA:PSK-AES256-CBC-SHA384:PSK-AES256-CBC-SHA:ECDHE-PSK-AES128-CBC-SHA256:ECDHE-PSK-AES128-CBC-SHA:SRP-RSA-AES-128-CBC-SHA:SRP-AES-128-CBC-SHA:RSA-PSK-AES128-CBC-SHA256:DHE-PSK-AES128-CBC-SHA256:RSA-PSK-AES128-CBC-SHA:DHE-PSK-AES128-CBC-SHA:AES128-SHA:PSK-AES128-CBC-SHA256:PSK-AES128-CBC-SHA

```

---

The problem lies in the Zimbra configuration for OpenSSL ciphers:
> Le problème vient dans la configuration Zimbra pour les Ciphers OpenSSL :

```bash
zimbra@mail:~$ /opt/zimbra/common/bin/openssl ciphers
TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES256-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES256-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES128-SHA:DHE-RSA-AES128-SHA:RSA-PSK-AES256-GCM-SHA384:DHE-PSK-AES256-GCM-SHA384:AES256-GCM-SHA384:PSK-AES256-GCM-SHA384:RSA-PSK-AES128-GCM-SHA256:DHE-PSK-AES128-GCM-SHA256:AES128-GCM-SHA256:PSK-AES128-GCM-SHA256:AES256-SHA256:AES128-SHA256:ECDHE-PSK-AES256-CBC-SHA384:ECDHE-PSK-AES256-CBC-SHA:SRP-RSA-AES-256-CBC-SHA:SRP-AES-256-CBC-SHA:RSA-PSK-AES256-CBC-SHA384:DHE-PSK-AES256-CBC-SHA384:RSA-PSK-AES256-CBC-SHA:DHE-PSK-AES256-CBC-SHA:AES256-SHA:PSK-AES256-CBC-SHA384:PSK-AES256-CBC-SHA:ECDHE-PSK-AES128-CBC-SHA256:ECDHE-PSK-AES128-CBC-SHA:SRP-RSA-AES-128-CBC-SHA:SRP-AES-128-CBC-SHA:RSA-PSK-AES128-CBC-SHA256:DHE-PSK-AES128-CBC-SHA256:RSA-PSK-AES128-CBC-SHA:DHE-PSK-AES128-CBC-SHA:AES128-SHA:PSK-AES128-CBC-SHA256:PSK-AES128-CBC-SHA
```

I do not see the algorithms "TLS_AES_256_GCM_SHA384" and "TLS_CHACHA20_POLY1305_SHA256" — it seems to me that the OpenSSL library needs to be updated in Zimbra ; using the host's OpenSSL, I find the algorithms.
> Je ne vois pas les Algorithmes : "TLS_AES_256_GCM_SHA384", "TLS_CHACHA20_POLY1305_SHA256" - Il me semble qu'il faut mettre à jour la bibliothèques OpenSSL dans Zimbra ; en utilisant la openssl de l’hôte je trouve les algos.

---

Personnal configurations  informations : 

```
# CIPHERS LIST HIGH / STRENGTH
zimbra@mail:~$ postconf tls_high_cipherlist
tls_high_cipherlist = aNULL:-aNULL:HIGH:@STRENGTH
```

```
zimbra@mail:~$ /opt/zimbra/common/sbin/postconf | grep -E "smtpd_tls(_mandatory|)_ciphers"
smtpd_tls_ciphers = high
smtpd_tls_mandatory_ciphers = high
tlsproxy_tls_ciphers = $smtpd_tls_ciphers
tlsproxy_tls_mandatory_ciphers = $smtpd_tls_mandatory_ciphers
```

```
zimbra@mail:~$ /opt/zimbra/common/sbin/postconf | grep -E "smtpd_tls(_mandatory|)_protocols"
smtpd_tls_mandatory_protocols = !SSLv2, !SSLv3
smtpd_tls_protocols = >=TLSv1.2
tlsproxy_tls_mandatory_protocols = $smtpd_tls_mandatory_protocols
tlsproxy_tls_protocols = $smtpd_tls_protocols
```

```
zimbra@mail:~$ /opt/zimbra/common/sbin/postconf | grep -E "smtp(_|d_)tls_security_level|smtp_dns_support_level"
postscreen_tls_security_level = $smtpd_tls_security_level
smtp_dns_support_level = dnssec
smtp_tls_security_level = dane
smtpd_tls_security_level = may
tlsproxy_client_level = $smtp_tls_security_level
tlsproxy_tls_security_level = $smtpd_tls_security_level
```

---

And while we're at it, let's include "ML-KEM" too 😉

> Note 2026-09-12.
> https://blog.cloudflare.com/post-quantum-dnssec-1111/
> 
> 1.1.1.1 now validates DNSSEC signatures made with ML-DSA-44, a post-quantum signature algorithm standardized by the National Institute of Standards and Technology (NIST). This is a first step toward preparing DNSSEC for a future in which today’s signature algorithms are no longer secure.
> 
> Cloudflare plans to achieve full post-quantum security by 2029. Much of the work so far has focused on TLS, but public-key cryptography is used in many other systems, including DNSSEC.
> 
> While we began experimenting with post-quantum key agreement in TLS in 2019 and enabled support for all customers in 2022, post-quantum signatures have not yet received comparable testing in DNSSEC. There is also some urgency. Widespread client adoption of post-quantum TLS took years, partly because larger messages exposed assumptions and bugs in existing network software. That experience showed why early large-scale testing matters. We cannot wait until quantum computers become an immediate threat.
> 
> The problem is that post-quantum signatures are large. Each ML-DSA-44 signature is 2,420 bytes, exceeding common DNS-over-UDP limits before the response includes anything else. At the same time, zones will need to publish conventional signatures for older resolvers for years, creating a potential downgrade path if not validated correctly. The challenge is carrying these much larger responses reliably, without allowing compatibility with older resolvers to weaken protection for newer ones.
> 
> With ML-DSA-44 validation enabled, 1.1.1.1 lets us test both challenges at Internet scale: carrying larger DNS responses and preventing fallback to conventional signatures.


Note of 2026-09-15 :

I created this article on Debian-FR.org in November 2023 – on [DANE DNS-SEC TLSA on RR smtp.domain.tld](https://www.debian-fr.org/t/dane-dns-sec-tlsa-on-rr-smtp-domain-tld/89117).

And On Zimbra forum :

* [Let's Encrypt certicates - ca.pem (old certif) <-> commercial_3.pem](https://forums.zimbra.org/viewtopic.php?p=311698#p311698)
* [Authentication-Results: [..] (amavis); dkim=neutral reason="invalid (unsupported algorithm ed25519-sha256)"](https://forums.zimbra.org/viewtopic.php?t=72379)
* And "today" : [Installing Zimbra 10 and precautions](https://forums.zimbra.org/viewtopic.php?p=318636#p318636)

I was looking for this script again -- "`acme-certif-date_verification.bash`" -- DANE / DNSSEC signatures : valid or not valid ? [commentaire 45](https://www.debian-fr.org/t/dane-dnssec-signatures-valid-or-not-valid/86932/45) sur le forum Debian-FR.org.

The "`acme-certif-date_verification.bash`" script updates Let's Encrypt TLS certificates for Zimbra across my servers, as well as the TLSA records for the "web" (i.e., "`_443._tcp.vhost.domain.tldv`") and "mail" (i.e., "`_25._tcp.vhost.domain.tld`") certificates using "`nsupdate`".

Result on one of my domain, [LAB3W.FR - DNSSEC and SMTP DANE TLS adoption survey (updated daily, by ~21:00 UTC)](https://stats.dnssec-tools.org/explore/?lab3w.fr)
Result a other : [ZW3B.EU - DNSSEC and SMTP DANE TLS adoption survey (updated daily, by ~21:00 UTC)](https://stats.dnssec-tools.org/explore/?zw3b.eu)

If that helps 🤠

---

<details>
<summary>For informations "/var/log/zimbra.log" - Connection with key-exchange</summary>

---

TLSv1.3 with cipher TLS_AES_256_GCM_SHA384 (256/256 bits) key-exchange X25519 server-signature ECDSA (P-384)

```bash
==> /var/log/zimbra.log <==

Sep 15 14:07:17 mail postfix/postscreen[999013]: CONNECT from [10.105.0.1]:60222 to [10.104.0.2]:25
Sep 15 14:07:17 mail postfix/postscreen[999013]: ALLOWLISTED [10.105.0.1]:60222

Sep 15 14:07:17 mail postfix/smtpd[1012714]: connect from unknown[10.105.0.1]
Sep 15 14:07:17 mail postfix/smtpd[1012714]: Anonymous TLS connection established from unknown[10.105.0.1] TLSv1.3 with cipher TLS_AES_256_GCM_SHA384 (256/256 bits) key-exchange X25519 server-signature ECDSA (P-384)
Sep 15 14:07:17 mail postfix/smtpd[1012714]: NOQUEUE: filter: RCPT from unknown[10.105.0.1] <root@ww2.zw3b.eu>: Sender address triggers FILTER smtp-amavis:[::1]:10026; from=<root@ww2.zw3b.eu> to=<addr-mail@domain.tld> proto=ESMTP helo=<ww2.zw3b.eu>
Sep 15 14:07:17 mail postfix/smtpd[1012714]: DBD5DE6094: client=unknown[10.105.0.1]

# message...

```
</details>


<details>
<summary>For informations "/var/log/zimbra.log" - Connection with key-exchange</summary>

---

TLSv1.3 with cipher TLS_AES_256_GCM_SHA384 (256/256 bits) key-exchange X25519 server-signature ECDSA (P-384) server-digest SHA384

The command test of a server : 

```bash

⛔🔜 root@srv-fr.h1:~ # echo | openssl s_client -starttls smtp -showcerts -connect smtp.zw3b.eu:25 -servername smtp.zw3b.eu
```

The logs in the server "zimbra" : 

```bash
zimbra@mail:~$ tail -f /var/log/zimbra.log

==> /var/log/zimbra.log <==

Sep 15 14:35:46 mail postfix/postscreen[999013]: CONNECT from [2a01:cb1d:6aa:b400:1ab3:116:0:1]:34030 to [2607:5300:60:9389:17:4c1:0:1b]:25
Sep 15 14:35:46 mail postfix/postscreen[999013]: PASS OLD [2a01:cb1d:6aa:b400:1ab3:116:0:1]:34030

Sep 15 14:35:46 mail postfix/smtpd[1032130]: connect from unknown[2a01:cb1d:6aa:b400:1ab3:116:0:1]
Sep 15 14:35:46 mail postfix/smtpd[1032130]: Anonymous TLS connection established from unknown[2a01:cb1d:6aa:b400:1ab3:116:0:1]: TLSv1.3 with cipher TLS_AES_256_GCM_SHA384 (256/256 bits) key-exchange X25519 server-signature ECDSA (P-384) server-digest SHA384
Sep 15 14:35:46 mail postfix/smtpd[1032130]: lost connection after STARTTLS from unknown[2a01:cb1d:6aa:b400:1ab3:116:0:1]
Sep 15 14:35:46 mail postfix/smtpd[1032130]: disconnect from unknown[2a01:cb1d:6aa:b400:1ab3:116:0:1] ehlo=1 starttls=1 commands=2
```
</details>





Romain.