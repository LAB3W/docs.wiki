Pour repartir sur le sujet ; l'IPv6 et les services informatique.
> 🇪🇺 To get back to the topic ; IPv6 and IT services.

J'ai une machine sur mon réseau local ; l'adresse [IPv6 GUA](https://datatracker.ietf.org/doc/html/rfc3587) (Global Unicast Address) est la suivante : 
> 🇪🇺 I have a machine on my local network ; the [IPv6 GUA](https://datatracker.ietf.org/doc/html/rfc3587) (Global Unicast Address) is as follows :

[GATE.🇫🇷.◕‿◕.ST](https://gate.xn--j77hya.xn--hwgz2tba.st/) / [infos](https://gate.xn--j77hya.xn--hwgz2tba.st/infos/) /

```
XX::1/64
```

Un serveur dédié [GNU/Linux Debian](https://www.debian.org) pour mon routeur - ou - installer un routeur matériel de type OpenSource ([MikroTik](https://mikrotik.com/software) [RouterOS](https://lafibre.info/mikrotik/) - [docs](https://help.mikrotik.com/docs/spaces/ROS/pages/328059/RouterOS)).
> 🇪🇺 A Dedicated Linux Debian for my router - or – install an open-source hardware router (such as [MikroTik](https://mikrotik.com/software) [RouterOS](https://lafibre.info/mikrotik/) – [docs](https://help.mikrotik.com/docs/spaces/ROS/pages/328059/RouterOS)).

Elle appartient au réseau "`::/56`" suivant : 
> 🇪🇺 It is belongs to the network "`::/56`":

```
IPv6 GUA Network : 2a01:cb1d:836:87XX::/56
IPv6 GUA Network range : 2a01:cb1d:836:87XX:0000:0000:0000:0000-2a01:cb1d:836:87XX:ffff:ffff:ffff:ffff
```

Elle se trouve dans le réseau "`::/64`" suivant : 
> 🇪🇺 It is located in the following network "`::/64`":
```
IPv6 GUA Network : 2a01:cb1d:836:8700::/64
IPv6 GUA Network range : 2a01:cb1d:836:8700:0000:0000:0000:0000-2a01:cb1d:836:8700:ffff:ffff:ffff:ffff
```

🌐 [Visualisez et créez la carte de votre réseau avec le calculateur de sous-réseaux IPv4/IPv6 de GestióIP](http://www.gestioip.net/cgi-bin/subnet_calculator.cgi).
> 🇪🇺 🌐 [Visualize and create your network map with GestióIP's IPv4/IPv6 subnet calculator](http://www.gestioip.net/cgi-bin/subnet_calculator.cgi).

---

Comme le ferait un FAI ; je configure mon propre réseau interne.
> 🇪🇺 Just as an ISP would, I configure my own internal network.

Pour la passerelle de mon réseau local et interne, je configure cette adresse IPv6 ULA (Unique Locales Addesses) :
> 🇪🇺 For the gateway of my local and internal network, I am configuring this ULA (Unique Locales Addesses) IPv6 address :

Pour ma passerelle internet sur mon réseau local ; l'adresse [IPv6 ULA](https://datatracker.ietf.org/doc/html/rfc4193) (Unique Local IPv6 Unicast Addresses) est la suivante : 
> 🇪🇺 An internet gateway on my local network ; the [IPv6 ULA](https://datatracker.ietf.org/doc/html/rfc4193) (Unique Local IPv6 Unicast Addresses) is as follows :

[GATE.LOC.🇫🇷.◕‿◕.ST](http://[fdbe:1:ff:ff::ff:ff]) → IPv6 : http://[fdbe:1:ff:ff::ff:ff] + IPv4 : [http://192.168.1.254](http://192.168.1.254)

```
fdbe:1:ff:ff::ff:ff/7
```

IP address (full) | fdbe:0001:00ff:00ff:0000:0000:00ff:00ff
-- | --

Cette adresse IPv6 ULA est de type "Unique-Local Unicast (ULA)".
> 🇪🇺 This ULA IPv6 address is of the "Unique-Local Unicast (ULA)".

Elle appartient au réseau suivant : 
> 🇪🇺 It belongs to the following network :

```
IPv6 ULA Network : fc00::/7
IPv6 ULA Network range : fc00:0000:0000:0000:0000:0000:0000:0000-fdff:ffff:ffff:ffff:ffff:ffff:ffff:ffff
```

Il faudrait que j'essaie cette configuration ULA, qui me semble la meilleure 🫠
> 🇪🇺 I really ought to try that ULA configuration ; it seems like the best one to me 🫠

---

J'installe un RADvD pour avoir la connectivité des liens "`fe80::/64`" de voisinage et pouvoir attraper les annonces du routeur sur mes postes ; 
> 🇪🇺 I am setting up RADVD to enable neighbor-link connectivity "`fe80::/64`" and allow my workstations to receive router advertisements ;
- soit je configure un serveur DHCPv6 (en plus de celui du FAI) pour la configuration des adresses ULA (Unique Locales Addesses) cachées derrière mon NAT ; 
> - 🇪🇺 I can either configure a DHCPv6 server (in addition to the ISP's) to assign ULA (Unique Local Address) addresses behind my NAT ;
- soit je configure les adresses IPv6 manuellement sur mes postes.
> - 🇪🇺 or I can configure the IPv6 addresses manually on my workstations.

---


##### IPv6::/56 block :
 
<img width="1269" height="1384" alt="image" src="https://github.com/user-attachments/assets/b0022ea7-27d6-4cdc-8e98-6863b492c7ee" />

##### IPv6::/104 multicasts :
<img width="1276" height="1282" alt="image" src="https://github.com/user-attachments/assets/843800a8-09f1-4291-bae0-3eb2ade2ada1" />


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