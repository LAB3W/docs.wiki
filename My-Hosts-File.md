```bash
# cat /etc/hosts
# --------------------
# ZW3B’s LAB3W : The Web’s Laboratory ; Engineering of the Internet
# Author : O.Romain.Jaillet-ramey (orj@lab3w.fr)

# Description : 
# My Hosts file for traduction in TCPDUMP
# Network Map of IPv6 Addresses (GUA, ULA, SLA, LLA)

# IDNA (Internationalized Domain Names in Applications)
# https://www.punycoder.com/

# ◕‿◕.st : xn--hwgz2tba.st (No DNSSEC)
# ip❤10.ws : xn--ip10-mw4b.ws (No DNSSEC)
# ⛔🔜.ws : xn--m9h7198m.ws (No DNSSEC)

# if you happen to see one of my servers on the network :-)

# Date Created : 2026-12-12
# Date Modified : 2026-12-12
# --------------------

127.0.0.1       localhost	ip4-localhost ip4-loopback
127.0.1.1       localhost	ip4-localhost ip4-loopback

# The following lines are desirable for IPv6 capable hosts

::1     localhost ip6-localhost ip6-loopback

ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

# --------------------
# GUA : GLOBAL-UNICAST-ADDRESS 
# SLA : Site-Local scoped address prefix (fec0::/10)

# CA OVH - FQDN (Fully Qualified Domain Name) - rDNS LAN OK - ISP OK
2607:5300:60:9389::1            	srv.ca.◕‿◕.st      	     	srv.ca
# srv.xn--e77hd.xn--hwgz2tba.st
2607:5300:60:9389::1            	srv.🇨🇦.◕‿◕.st      	     	srv.🇨🇦
# xn--yt9h.xn--e77hd.xn--ip10-mw4b.ws
fee0::1                         	🦢.🇨🇦.ip❤10.ws  		🦢.🇨🇦

# FR ORANGE - FQDN (Fully Qualified Domain Name) - rDNS LAN OK - ISP KO
fee1::1                         	🦢.🇫🇷.ip❤10.ws  		🦢.🇫🇷

# UK OVH - FQDN (Fully Qualified Domain Name) - rDNS LAN OK - ISP OK
# vps.xn--f77hja.xn--ip10-mw4b.ws
2001:41d0:801:2000::44f9        	vps.uk.ip❤10.ws 		vps.uk
2001:41d0:801:2000::44f9        	vps.gb.ip❤10.ws 		vps.gb
2001:41d0:801:2000::44f9        	vps.🇬🇧.ip❤10.ws 		vps.🇬🇧
fee2::1                         	🦢.gb.ip❤10.ws  		🦢.gb
# xn--yt9h.xn--f77hja.xn--ip10-mw4b.ws
fee2::1                         	🦢.🇬🇧.ip❤10.ws  		🦢.🇬🇧

# DE OVH - FQDN (Fully Qualified Domain Name) - rDNS LAN OK - ISP OK
# vps.xn--h77hc.xn--ip10-mw4b.ws 
2001:41d0:701:1100::6530        	vps.de.ip❤10.ws 		vps.de
2001:41d0:701:1100::6530        	vps.🇩🇪.ip❤10.ws 		vps.🇩🇪
# xn--yt9h.xn--h77hc.xn--ip10-mw4b.ws
fee3::1                         	🦢.🇩🇪.ip❤10.ws  		🦢.🇩🇪

# AU OVH - FQDN (Fully Qualified Domain Name) - rDNS LAN OK - ISP OK
# vps.xn--e77hib.xn--ip10-mw4b.ws
2402:1f00:8100:400::1435        	vps.au.ip❤10.ws 		vps.au
2402:1f00:8100:400::1435        	vps.🇦🇺.ip❤10.ws 		vps.🇦🇺
# xn--yt9h.xn--e77hib.xn--ip10-mw4b.ws
fee4::1                         	🦢.🇦🇺.ip❤10.ws  		🦢.🇦🇺

# FR HOSTINGER - FQDN (Fully Qualified Domain Name) - rDNS LAN OK - ISP OK
# hst.xn--e77hd.xn--hwgz2tba.st
2a02:4780:28:5295::1			hst.fr.◕‿◕.st                  hst.fr
2a02:4780:28:5295::1			hst.🇫🇷.◕‿◕.st                  hst.🇫🇷
# xn--zg8h.xn--j77hya.xn--ip10-mw4b.ws
fee5::1                         	🌓.🇫🇷.ip❤10.ws  		🌓.🇫🇷

# ----------------------
# ISP : OVH-CLOUD

# GUA : GLOBAL-UNICAST-ADDRESS 
# ULA : Unique-Local Unicast (Unique Local Address (ULA)) (fc00::/7)
# LLA : Link-Local Unicast (Linked-Scoped Unicast) (fe80::/10)

# CA-SRV - FQDN (Fully Qualified Domain Name) - rDNS LAN OK - ISP OK

# Routers 
2607:5300:60:93ff:ff:ff:ff:fd		d.ca.ovh.com			d.ca.ovh
fe80::3e26:e4ff:fe31:7f63		link.d.ca.ovh.com		link.d.ca.ovh

2607:5300:60:93ff:ff:ff:ff:fe		e.ca.ovh.com			e.ovh
fe80::3e26:e4ff:fe2a:b91b		link.e.ca.ovh.com		link.e.ca.ovh

# xn--53h.xn--ch9h.srv.xn--e77hd.xn--hwgz2tba.st
2607:5300:60:9389:15:1:0:1              ☕.🟨.srv.ca.◕‿◕.st			☕.🟨.srv.ca
2607:5300:60:9389:15:1:0:1              ☕.🟨.srv.🇨🇦.◕‿◕.st			☕.🟨.srv.🇨🇦
fc00:5300:60:9389:15:1:0:1              ☕.🟨.srv.🇨🇦.◕‿◕.st			☕.🟨.srv.🇨🇦

# xn--53h.xn--9g9h.srv.xn--e77hd.xn--hwgz2tba.st
2607:5300:60:9389:15:2:0:1              ☕.🟦.srv.ca.◕‿◕.st			☕.🟦.srv.ca
2607:5300:60:9389:15:2:0:1              ☕.🟦.srv.🇨🇦.◕‿◕.st			☕.🟦.srv.🇨🇦
fc00:5300:60:9389:15:2:0:1              ☕.🟦.srv.🇨🇦.◕‿◕.st			☕.🟦.srv.🇨🇦

# xn--wg8h.xn--e77hd.xn--hwgz2tba.st
2607:5300:60:9389:15:1:a:10             🌐.ca.◕‿◕.st					🌐.ca
2607:5300:60:9389:15:1:a:10             🌐.🇨🇦.◕‿◕.st					🌐.🇨🇦
fc00:5300:60:9389:15:1:a:10             🌐.🇨🇦.◕‿◕.st					🌐.🇨🇦

# xn--ug8h.xn--e77hd.xn--hwgz2tba.st
2607:5300:60:9389:15:2:a:10             🌎.ca.◕‿◕.st					🌎.ca
2607:5300:60:9389:15:2:a:10             🌎.🇨🇦.◕‿◕.st					🌎.🇨🇦
fc00:5300:60:9389:15:2:a:10             🌎.🇨🇦.◕‿◕.st					🌎.🇨🇦

# xn--68h.xn--e77hd.xn--ip10-mw4b.ws
2607:5300:60:9389:15:1:a:1000           ⛅.ca.ip❤10.ws			⛅.ca
2607:5300:60:9389:15:1:a:1000           ⛅.🇨🇦.ip❤10.ws					⛅.🇨🇦
fc00:5300:60:9389:15:1:a:1000           ⛅.🇨🇦.ip❤10.ws					⛅.🇨🇦

# xn--og8h.xn--e77hd.xn--ip10-mw4b.ws
2607:5300:60:9389:15:2:a:1000           🌈.ca.ip❤10.ws					🌈.ca
2607:5300:60:9389:15:2:a:1000           🌈.🇨🇦.ip❤10.ws					🌈.🇨🇦
fc00:5300:60:9389:15:2:a:1000           🌈.🇨🇦.ip❤10.ws					🌈.🇨🇦

# xn--hv8h.xn--e77hd.xn--m9h7198m.ws
2607:5300:60:9389:15:1:a:db1            🔎.ca.⛔🔜.ws					🔎.ca
2607:5300:60:9389:15:1:a:db1            🔎.🇨🇦.⛔🔜.ws					🔎.🇨🇦
fc00:5300:60:9389:15:1:a:db1            🔎.🇨🇦.⛔🔜.ws					🔎.🇨🇦

# xn--gv8h.xn--e77hd.xn--m9h7198m.ws
2607:5300:60:9389:15:2:a:db2            🔍.ca.⛔🔜.ws					🔍.ca
2607:5300:60:9389:15:2:a:db2            🔍.🇨🇦.⛔🔜.ws					🔍.🇨🇦
fc00:5300:60:9389:15:2:a:db2            🔍.🇨🇦.⛔🔜.ws					🔍.🇨🇦

# xn--zt8h.xn--e77hd.xn--m9h7198m.ws
2607:5300:60:9389:15:1:a:dc1            📚.ca.⛔🔜.ws					📚.ca
2607:5300:60:9389:15:1:a:dc1            📚.🇨🇦.⛔🔜.ws					📚.🇨🇦
fc00:5300:60:9389:15:1:a:dc1            📚.🇨🇦.⛔🔜.ws					📚.🇨🇦

# ----------------------
# ISP : ORANGE FRANCE TELECOM

# GUA : GLOBAL-UNICAST-ADDRESS 
# ULA : Unique-Local Unicast (Unique Local Address (ULA)) (fc00::/7)
# LLA : Link-Local Unicast (Linked-Scoped Unicast) (fe80::/10)

# FR-HOME - FQDN (Fully Qualified Domain Name) - rDNS LAN OK - ISP KO

fe80::c2d7:aaff:fec0:f839               LIVEBOX.LINK                    LIVEBOX

# gate.xn--j77hya.xn--hwgz2tba.st
2a01:cb1d:836:8700::1                   gate.fr.◕‿◕.st          	gate.fr
2a01:cb1d:836:8700::1                   gate.🇫🇷.◕‿◕.st          		gate.🇫🇷
fc01::10:106:0:254                      gate.🇫🇷.◕‿◕.st          		gate.🇫🇷
fe80::7484:78ff:fee5:41f1               GATE.LINK                       GATE

# srv.xn--j77hya.xn--hwgz2tba.st
2a01:cb1d:836:8700:1ab3::1              srv.fr.◕‿◕.st                  srv.fr
2a01:cb1d:836:8700:1ab3::1              srv.🇫🇷.◕‿◕.st                  srv.🇫🇷
fc01::10:106:0:252                      srv.🇫🇷.◕‿◕.st                  srv.🇫🇷
fe80::21b:21ff:febc:c70e                SRV.LINK			SRV

# xn--53h.xn--ch9h.srv.xn--j77hya.xn--hwgz2tba.st
2a01:cb1d:836:8700:1ab3:116:0:1         ☕.🟨.srv.🇫🇷.◕‿◕.st           ☕.🟨.srv.🇫🇷
fc01::10:116:0:1                        ☕.🟨.srv.🇫🇷.◕‿◕.st           ☕.🟨.srv.🇫🇷
fe80::908d:acff:fe2b:1e6a               H1.LINK

# xn--53h.xn--9g9h.srv.xn--j77hya.xn--hwgz2tba.st
2a01:cb1d:836:8700:1ab3:126:0:1         ☕.🟦.srv.🇫🇷.◕‿◕.st           ☕.🟦.srv.🇫🇷
fc01::10:126:0:1                        ☕.🟦.srv.🇫🇷.◕‿◕.st           ☕.🟦.srv.🇫🇷

# xn--wg8h.xn--j77hya.xn--hwgz2tba.st
2a01:cb1d:836:8700:1ab:116:42:10        🌐.fr.◕‿◕.st                   🌐.fr
2a01:cb1d:836:8700:1ab:116:42:10        🌐.🇫🇷.◕‿◕.st                   🌐.🇫🇷
fc01::10:116:42:10                      🌐.🇫🇷.◕‿◕.st                   🌐.🇫🇷

# xn--tg8h.xn--j77hya.xn--hwgz2tba.st
2a01:cb1d:836:8700:1ab:126:42:10        🌍.fr.◕‿◕.st                   🌍.fr
2a01:cb1d:836:8700:1ab:126:42:10        🌍.🇫🇷.◕‿◕.st                   🌍.🇫🇷
fc01::10:126:42:10                      🌍.🇫🇷.◕‿◕.st                   🌍.🇫🇷

# xn--68h.xn--j77hya.xn--hwgz2tba.st 
2a01:cb1d:836:8700:1ab:116:0:1000       ⛅.fr.◕‿◕.st                   ⛅.fr
2a01:cb1d:836:8700:1ab:116:0:1000       ⛅.🇫🇷.◕‿◕.st                   ⛅.🇫🇷
fc01::10:116:42:1000                    ⛅.🇫🇷.◕‿◕.st                   ⛅.🇫🇷

# xn--og8h.xn--j77hya.xn--hwgz2tba.st
2a01:cb1d:836:8700:1ab:126:0:1000       🌈.fr.◕‿◕.st                   🌈.fr
2a01:cb1d:836:8700:1ab:126:0:1000       🌈.🇫🇷.◕‿◕.st                   🌈.🇫🇷
fc01::10:126:42:1000                    🌈.🇫🇷.◕‿◕.st                   🌈.🇫🇷

# xn--hv8h.xn--j77hya.xn--m9h7198m.ws
2a01:cb1d:836:8700:1ab3:116:42:db1      🔎.fr.⛔🔜.ws                  🔎.fr
2a01:cb1d:836:8700:1ab3:116:42:db1      🔎.🇫🇷.⛔🔜.ws                  🔎.🇫🇷
fc01::10:116:42:db1                     🔎.🇫🇷.⛔🔜.ws                  🔎.🇫🇷

# xn--gv8h.xn--j77hya.xn--m9h7198m.ws
2a01:cb1d:836:8700:1ab3:126:42:db2      🔍.fr.⛔🔜.ws                  🔍.fr
2a01:cb1d:836:8700:1ab3:126:42:db2      🔍.🇫🇷.⛔🔜.ws                  🔍.🇫🇷
fc01::10:126:42:db2                     🔍.🇫🇷.⛔🔜.ws                  🔍.🇫🇷

# xn--9s8h.xn--j77hya.xn--m9h7198m.ws
2a01:cb1d:836:8700:1ab3:126:42:dc2      📁.fr.⛔🔜.ws                  📁.fr
2a01:cb1d:836:8700:1ab3:126:42:dc2      📁.🇫🇷.⛔🔜.ws                  📁.🇫🇷
fc01::10:126:42:dc2                     📁.🇫🇷.⛔🔜.ws                  📁.🇫🇷
```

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