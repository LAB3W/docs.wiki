Pour repartir sur le sujet ; l'IPv6 et les services informatique.
> 🇪🇺 To get back to the topic ; IPv6 and IT services.

Exemple de configuration réseau d'une boxe Internet.
> 🇪🇺 Example of an internet gateway network configuration.

Selon moi ; la configuration IPv6 avec la gestion et distribution des adresses ULA (Unique Locales Addresses) et GUA (Global Unicast Addresses) doit être celle-ci (permettant d'avoir la même configuration pour toutes les boxes) :
> 🇪🇺 In my opinion, the IPv6 configuration—including the management and distribution of ULA (Unique Local Addresses) and GUA (Global Unicast Addresses) should be as follows (allowing for the same configuration across all gateways) :

Une boxe Internet sur mon réseau local ; l'adresse [IPv6 ULA](https://datatracker.ietf.org/doc/html/rfc4193) (Unique Local IPv6 Unicast Addresses) est la suivante : 
> 🇪🇺 An internet boxe on my local network ; the [IPv6 ULA](https://datatracker.ietf.org/doc/html/rfc4193) (Unique Local IPv6 Unicast Addresses) is as follows :

[BOX.LOC.🇫🇷.ISP.TLD](http://[fd00:ff:ff:ff:ff:ff:ff:ff]) → IPv6 : http://[fd00:ff:ff:ff:ff:ff:ff:ff] + IPv4 : [http://192.168.1.1](http://192.168.1.1)

La boxe du FAI (La boxe du Fournisseurs d'Accès Internet).
> 🇪🇺 The ISP's box (The Internet Service Provider's box).

```
fd00:ff:ff:ff:ff:ff:ff:f(d-e-f)/7
```

IP address (full) | fd00:00ff:00ff:00ff:00ff:00ff:00ff:00f(d-e-f)
-- | --

Cette adresse IPv6 ULA est de type Unique-Local Unicast (ULA).
> 🇪🇺 This ULA IPv6 address is of the Unique-Local Unicast (ULA).

Elle appartient au réseau suivant : 
> 🇪🇺 It belongs to the following network :

```
IPv6 ULA Network : fc00::/7
IPv6 ULA Network range : fc00:0000:0000:0000:0000:0000:0000:0000-fdff:ffff:ffff:ffff:ffff:ffff:ffff:ffff
```

Elle me distribue et configure un bloc d'IPv6 GUA "`XX00::/56`" suivant de type GUA-MULTICAST :
> 🇪🇺 It assigns and configures a block of IPv6 GUAs (`XX00::/56`) of the GUA-MULTICAST type for me:

```
IPv6 GUA Network : 2a01:cb1d:836:ff00::/56
IPv6 GUA Network range : 2a01:cb1d:836:ff00:0000:0000:0000:0000-2a01:cb1d:836:ffff:ffff:ffff:ffff:ffff
```

🌐 [Visualisez et créez la carte de votre réseau avec le calculateur de sous-réseaux IPv4/IPv6 de GestióIP](http://www.gestioip.net/cgi-bin/subnet_calculator.cgi).
> 🇪🇺 🌐 [Visualize and create your network map with GestióIP's IPv4/IPv6 subnet calculator](http://www.gestioip.net/cgi-bin/subnet_calculator.cgi).

---

Cette boxe est la boxe du fournisseur d'accès.
> 🇪🇺 This box is the internet service provider's box.
 
- Envoie des annonces de voisinages réseaux sur tous les liens "`fe80::/64`" (les ports ethernet de la boxe Internet) appartenant au réseau interne "fe80::/10" du FAI — avec un service RADvD pour la configuration de mon bloc `IPv6::/56` GUA (Global Unicast Addresses).
> - 🇪🇺 Sends network neighbor advertisements on all "`fe80::/64`" links (the internet gateway's Ethernet ports) belonging to the ISP's internal "fe80::/10" network — using a RADvD service to configure my `IPv6::/56` GUA block (Global Unicast Addresses).
- Configuration de réseaux IPv6::/64 ULA (Unique Local Addresses) en "`fcXX::/64`" pour l'anonymat (par NAT) grâce à un service DHCPv6.
> - 🇪🇺 Configuration of IPv6 ULA (Unique Local Address) networks (using the `fcXX::/64` prefix) for anonymity (via NAT) using a DHCPv6 service.
- Délégation de blocs "IPv6::/64" GUA (Global Unicast Addresses) sur (un) des liens "`fe80::/64`" connectés à la Boxe Internet.
> - 🇪🇺 Dlegation of GUA (Global Unicast Address) blocks (using the `IPv6::/64` prefix) over `fe80::/64` links connected to the internet gateway

Plus haut sur le réseau du FAI ; des blocs "IPv6::/48" GUA sur leur réseau entier "IPv6::/32" ; "IPv6::/20" GUA (Global Unicast Addresses) - Ils peuvent alors déléguer rDNS (reverse DNS IPv6) depuis une de ces machines Internes et authoritaires de leur parc d'adresses IPv6 GUA.
> 🇪🇺 Higher up in the ISP's network, there are IPv6 GUA /48 blocks within their overall GUA "IPv6::/32" ; "IPv6::/20" network ; they can then delegate rDNS (IPv6 reverse DNS) from one of these internal, authoritative machines within their IPv6 GUA address space.

Et cela en configurant au moins 1 serveur DNS délégué ayant pour IPv6 GUA une IPv6 interne au réseau personnel du client et donc du FAI faisant authorité.
> 🇪🇺 This is achieved by configuring at least one delegated DNS server with a GUA IPv6 address that is internal to the client's and thus the authoritative ISP's network.

#### TODO

- Configuration via la boxe du FAI.

> 🇪🇺 Configuration via the internet service provider's box.
- Configuration d'un serveur DNS délégué pour un bloc "IPv6::/56" client.
> 🇪🇺 Configuring a delegated DNS server for a client IPv6 /56 block.

- Ajout d'un nom de serveur NS délégué pour votre bloc IPv6::/56 : "**my-serverdns.mydomain.tld**" 
> - 🇪🇺 Adding a delegated NS server name for your IPv6::/56 block : "**my-serverdns.mydomain.tld**"

Qui ajouterait la ligne ci-dessous sur leur serveur DNS de FAI faisant autorité.
> 🇪🇺 Who would add the line below to their authoritative ISP DNS server.

```dns
f.f.6.3.8.0.d.1.b.c.1.0.a.2.ip6.arpa.  NS  my-serverdns.mydomain.tld.
f.f.a.a.6.0.d.1.b.c.1.0.a.2.ip6.arpa.  NS  a-neighbor-serverdns.mydomain.tld.
```

`my-serverdns.mydomain.tld` doit être dans la plage d'adresses IPv6 GUA client : `2a01:cb1d:0836:ff00:0000:0000:0000:0000-2a01:cb1d:0836:ff00:ffff:ffff:ffff:ffff:ffff`
> 🇪🇺 `my-serverdns.mydomain.tld` must be within the client IPv6 GUA address range : `2a01:cb1d:0836:ff00:0000:0000:0000:0000-2a01:cb1d:0836:ff00:ffff:ffff:ffff:ffff:ffff`

`a-neighbor-serverdns.mydomain.tld` doit être dans la plage d'adresses IPv6 GUA client : `2a01:cb1d:06aa:ff00:0000:0000:0000:0000-2a01:cb1d:06aa:ffff:ffff:ffff:ffff:ffff`
> 🇪🇺 `a-neighbor-serverdns.mydomain.tld` must be within the client IPv6 GUA address range : `2a01:cb1d:06aa:ff00:0000:0000:0000:0000-2a01:cb1d:06aa:ffff:ffff:ffff:ffff:ffff`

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