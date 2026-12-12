> [!NOTE]
> **strongSwan** Docs : [IPv6 and the Neighbor Discovery Protocol](https://docs.strongswan.org/docs/latest/config/IPv6Ndp.html)
>
> Overview
> 
> When using IPv6 a potential pitfall is that traffic selectors of established tunnels might also cover packets used by the Neighbor Discovery Protocol (NDP), in particular if all traffic is tunneled (traffic selector is `::/0`). Thus looking up link layer addresses of peers and routers might fail or locally assigned IP addresses might disappear.

# Network IPv6 Example


```bash
# Example - ISP Country
FR | `2a01:c000::/20` | `2a01:c000:0000:0000:0000:0000:0000:0000-2a01:cfff:ffff:ffff:ffff:ffff:ffff:ffff` |  (4,096 networks `/32`) - (GLOBAL-UNICAST-ADDRESS IPV6)
FR | subnet-level I | `2a01:cb1d::/32` 	| `2a01:cb1d:0000:0000:0000:0000:0000:0000-2a01:cb1d:ffff:ffff:ffff:ffff:ffff:ffff` |  (256 networks `/40`) - (GLOBAL-UNICAST-ADDRESS IPV6)
FR | subnet-level I | `2a01:cb1d::/32` 	|
# Example - ISP City
VA | subnet-level II | `2a01:cb1d:836::/48`	| `2a01:cb1d:0836:0000:0000:0000:0000:0000-2a01:cb1d:0836:ffff:ffff:ffff:ffff:ffff` (4 networks `/50`) - (GLOBAL-UNICAST-ADDRESS IPV6)
RO | subnet-level III | `2a01:cb1d:836:8000::/50`	| `2a01:cb1d:0836:8000:0000:0000:0000:0000-2a01:cb1d:0836:bfff:ffff:ffff:ffff:ffff` (16,384 networks `/64`) - (GLOBAL-UNICAST-ADDRESS IPV6)
   |				  |					| |
   |				  |					| +-- `FA` (RESERVED) `::/7` - `fa00:0000:0000:0000:0000:0000:0000:0000-fbff:ffff:ffff:ffff:ffff:ffff:ffff:ffff` ; `F(A-B)0::/8`)
   |				  |					| |
   |				  |					| +-- `FC` (client) `/8` - Unique-Local Unicast (Unique Local Address (ULA)
   |				  |					| +-- `FD` (dlink) `/8` - Unique-Local Unicast (Unique Local Address (ULA)
   |				  |					| +-- `FE` (encrypted) `/10` - Unique-Local Unicast (Unique Local Address (ULA)
   |				  |					| |     |  \
   |				  |					| |     |   + `80` (ICMPv6) LINK-LOCAL-UNICAST `::/7` 
   |				  |					| |     |   + `C0` (Site-Local scoped address prefix `::/10` ; `FE(C-D-E-F)00::/16`)
   |				  |					| |     |   + `00` (RESERVED `::/10`)
   |				  |					| |     |   
   |				  |					| |     +-- `8` (encrypted) `/10` - Unique-Local Unicast (Unique Local Address (ULA)
   |				  |					| |
   |				  |					| +-- `FF` (MULTICAST) `::/8` - `ff00:0000:0000:0000:0000:0000:0000:0000-ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff`
   |				  |					| |     |
   |				  |					| |     +-- (`F-0`) (....) `/7` - Unique-Local Unicast (Unique Local Address (ULA)
   |				  |					| | 
   |				  |					| |
# Example - The citizen's Internet Service Provider
ST | subnet-level IV |  `2a01:cb1d:836:8700::1/56`	| `2a01:cb1d:0836:8700:0000:0000:0000:0000-2a01:cb1d:0836:87ff:ffff:ffff:ffff:ffff`  (256 networks `/64` MULTICASTs OF 16,777,216 addresses `/128`)) - (GLOBAL-UNICAST-ADDRESS IPV6) 
ST | subnet-level  V |  `2a01:cb1d:836:874d::1/64`	| `2a01:cb1d:0836:874d:0000:0000:0000:0000-2a01:cb1d:0836:874d:ffff:ffff:ffff:ffff`  (1,099,511,627,776 networks `/104` MULTICASTs OF 16,777,216 addresses `/128`)) - (GLOBAL-UNICAST-ADDRESS IPV6) 
   |				  |					| | | 
   |				  |					| | +-- ISP
   |				  |					| | +-- `FA` (RESERVED) `::/7` - `fa00:0000:0000:0000:0000:0000:0000:0000-fbff:ffff:ffff:ffff:ffff:ffff:ffff:ffff`
   |				  |					| | +-- HOME LAB
   |				  |					| | +-- `FF` (MULTICAST) `::/8` - `ff00:0000:0000:0000:0000:0000:0000:0000-ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff`
   |				  |					| |
   |				  |					| + -- NEIGHBOR
```

🛠 [GestióIP : IPv4/IPv6 subnet calculator](http://www.gestioip.net/cgi-bin/subnet_calculator.cgi)

🤠

🇪🇺 Whois  ?
> 🇫🇷 Qui suis-je ?



```bash
jeu. déc. 10 03:54:51 ⛔🔜 root@srv-fr : ~ # whois 2a01:cb1d:836:874d::1
% This is the RIPE Database query service.
% The objects are in RPSL format.
%
% The RIPE Database is subject to Terms and Conditions.
% See https://docs.db.ripe.net/terms-conditions.html

% Note: this output has been filtered.
%       To receive output for a database update, use the "-B" flag.

% Information related to '2a01:c000::/20'

% Abuse contact for '2a01:c000::/20' is 'gestionip.ft@orange.com'

inet6num:       2a01:c000::/20
netname:        FR-TELECOM-20051230
country:        FR
org:            ORG-FT2-RIPE
admin-c:        HJ2944-RIPE
tech-c:         BRX1-RIPE
status:         ALLOCATED-BY-RIR
mnt-by:         RIPE-NCC-HM-MNT
mnt-by:         FT-BRX
mnt-routes:     FT-BRX
created:        2024-07-22T11:04:09Z
last-modified:  2026-10-22T10:05:35Z
source:         RIPE # Filtered

organisation:   ORG-FT2-RIPE
org-name:       Orange S.A.
country:        FR
reg-nr:         380 129 866  R.C.S. NANTERRE
org-type:       LIR
address:        44 Avenue de la République
address:        92326
address:        Chatillon Cedex
address:        FRANCE
phone:          +33
admin-c:        HC5303-RIPE
admin-c:        BRX1-RIPE
mnt-ref:        OLEANE-NOC
mnt-ref:        FT-BRX
mnt-ref:        RAIN-TRANSPAC
mnt-ref:        RIPE-NCC-HM-MNT
mnt-by:         RIPE-NCC-HM-MNT
mnt-by:         FT-BRX
abuse-c:        BRX1-RIPE
created:        2004-04-17T11:23:51Z
last-modified:  2026-05-13T07:31:03Z
source:         RIPE # Filtered

role:           Local Internet Registry Orange fr.telecom
address:        Orange
address:        111, quai du Président Roosevelt
address:        92130 ISSY-LES-MOULINEAUX
admin-c:        HC5303-RIPE
tech-c:         HJ2944-RIPE
tech-c:         LR7754-RIPE
abuse-mailbox:  gestionip.ft@orange.com
nic-hdl:        BRX1-RIPE
mnt-by:         FT-BRX
created:        1970-01-01T00:00:00Z
last-modified:  2025-12-22T09:10:32Z
source:         RIPE # Filtered

person:         Herve JEANNE
address:        Orange France
address:        Orange/OF/DTSI/DTR/RSB/DIP/ICC
nic-hdl:        HJ2944-RIPE
phone:          +336
mnt-by:         FT-BRX
created:        2025-09-08T14:06:26Z
last-modified:  2025-09-10T06:55:00Z
source:         RIPE

% Information related to '2a01:c000::/20AS5511'

route6:         2a01:c000::/20
descr:          Orange S.A.
origin:         AS5511
mnt-by:         FT-BRX
mnt-routes:     FT-BRX
mnt-routes:     MNT-AS47377
created:        2024-04-30T07:32:03Z
last-modified:  2024-04-30T07:32:03Z
source:         RIPE

% This query was served by the RIPE Database Query Service version 1.125 (DEXTER)
``` 

---

##### Configuration of "`sysctl net.ipv6.conf.*.*`" variables :

```
# /etc/sysctl.conf

net.ipv6.conf.net0.forwarding = 1
net.ipv6.conf.net0.autoconf = 0
net.ipv6.conf.net0.accept_redirects = 1
net.ipv6.conf.net0.accept_ra = 2
net.ipv6.conf.net0.proxy_ndp = 0
net.ipv6.conf.net0.accept_source_route = 0

net.ipv6.conf.vlan0.forwarding = 1
net.ipv6.conf.vlan0.autoconf = 0
net.ipv6.conf.vlan0.accept_redirects = 1
net.ipv6.conf.vlan0.accept_ra = 2
net.ipv6.conf.vlan0.proxy_ndp = 0
net.ipv6.conf.vlan0.accept_source_route = 0
```

Configure "`accept_ra` on `2`" if you want forwarding between network interfaces with Router Association - Make the interfaces visible to the downstream RADvD (Router Advertisement Daemon) router. Example above the interface "`net0`" is connected and visible to the router automatically but not "`vlan0`" by default (`0` or `1`) 

Configure "`proxy_ndp` on `1`" if you want to send packets from a network interface to NDP such as ICMPv6 packets of `133` (Router Solicitation), `134` (Router Advertisement), `135` (Neighbor Solicitation), `136` (Neighbor Advertisement), `137` (Redirect Message) etc.

[🇫🇷 My RADvD File](https://github.com/LAB3W/docs/wiki/%F0%9F%87%AB%F0%9F%87%B7-My-RADvD-File) Router Advertisement Daemon (Periodic advertisements (RA), Response to solicitations (RS), Automatic configuration).

> [!NOTE]
> Redirect (R): `137`
> Could be used by routers to send hosts a better first hop router for a destination (from a link-local address to the source address of the packet that triggered the redirect).

IANA : [Internet Control Message Protocol version 6 (ICMPv6) Parameters](https://www.iana.org/assignments/icmpv6-parameters/icmpv6-parameters.xhtml) _Last Updated : 2024-12-20_  - [Crypto-Types](https://www.iana.org/assignments/icmpv6-parameters/icmpv6-parameters.xhtml#icmpv6-crypto-types) Reference : [[RFC8928](https://www.rfc-editor.org/rfc/rfc8928.html)].

----

IANA : [IPv6 Multicast Address Space Registry](https://www.iana.org/assignments/ipv6-multicast-addresses/ipv6-multicast-addresses.xhtml) - [Variable Scope Multicast Addresses](https://www.iana.org/assignments/ipv6-multicast-addresses/ipv6-multicast-addresses.xhtml#variable) : Network Time Protocol (NTP) Reference [[RFC5905](https://www.iana.org/go/rfc5905)]

> _Note of Me - According to the IETF doc for the addresses of all these multicast blocks and for info on this page, I copy/paste this here :_
> [RFC4291 : IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291.html) (February 2006)

#### IPv6 Addressing Architecture - [2.7. Multicast Addresses](https://www.rfc-editor.org/rfc/rfc4291.html#section-2.7)

An IPv6 multicast address is an identifier for a group of interfaces (typically on different nodes).  An interface may belong to any number of multicast groups.  Multicast addresses have the following format :

|||||
| :--: | :--: | :--: | :--: |
|   8    |  4 |  4 |                  112 bits                   |
|11111111|_flgs_|_scop_|                  _group ID_                   |

binary 11111111 at the start of the address identifies the address as being a multicast address.

||||||
| :--: | :--: | :--: | :--: | :--: |
|_flgs_ is a set of 4 flags : |`0`|`R`|`P`|`T`|

The high-order flag is reserved, and must be initialized to 0.

- _T_ = `0` indicates a permanently-assigned ("well-known") multicast address, assigned by the Internet Assigned Numbers Authority (IANA).
- _T_ = `1` indicates a non-permanently-assigned ("transient" or "dynamically" assigned) multicast address.

* The _P_ flag's definition and usage can be found in [[RFC3306](https://www.rfc-editor.org/rfc/rfc3306)].
* The _R_ flag's definition and usage can be found in [[RFC3956](https://www.rfc-editor.org/rfc/rfc3956)].

_scop_ is a 4-bit multicast scope value used to limit the scope of the multicast group.  The values are as follows :

> [!IMPORTANT]
> `0`  reserved
> `1`  Interface-Local scope
> `2`  Link-Local scope
> `3`  reserved
> `4`  Admin-Local scope
> `5`  Site-Local scope
> `6`  (unassigned)
> `7`  (unassigned)
> `8`  Organization-Local scope
> `9`  (unassigned)
> `A`  (unassigned)
> `B`  (unassigned)
> `C`  (unassigned)
> `D`  (unassigned)
> `E`  Global scope
> `F`  reserved

* _Interface-Local scope_ (`1`) spans only a single interface on a node **and is useful only for loopback transmission of multicast**.
* _Link-Local multicast scope_ (`2`) spans the same topological region as the corresponding unicast scope.
* _Admin-Local scope_ (`4`) is the smallest scope that must be administratively configured, i.e., not automatically derived from physical connectivity or other, non-multicast-related configuration.
* _Site-Local scope_ (`5`) is intended to span a single site.
* _Organization-Local scope_ (`8`) is intended to span multiple sites belonging to a single organization.
* scopes labeled "(_unassigned_)" are available for administrators to define additional multicast regions
* _group ID_ identifies the multicast group, either permanent or transient, within the given scope.  Additional definitions of the multicast group ID field structure are provided in [[RFC3306](https://www.rfc-editor.org/rfc/rfc3306)].

The "meaning" of a permanently-assigned multicast address is independent of the scope value.  For example, if the "NTP servers group" is assigned a permanent multicast address with a group ID of 101 (hex), then

**FF01**:0:0:0:0:0:0:101 means all NTP (Network Time Protocol) servers on the **same interface** (i.e., the same node) as the sender.
**FF02**:0:0:0:0:0:0:101 means all NTP (Network Time Protocol) servers on the **same link** as the sender.
**FF05**:0:0:0:0:0:0:101 means all NTP (Network Time Protocol) servers in the **same site** as the sender.
**FF0E**:0:0:0:0:0:0:101 means all NTP (Network Time Protocol) servers in the **Internet**.

Non-permanently-assigned multicast addresses are meaningful only within a given scope.  For example, a group identified by the non-permanent, site-local multicast address `FF15:0:0:0:0:0:0:101` at one site bears no relationship to a group using the same address at a different site, nor to a non-permanent group using the same _group ID_ with a different scope, nor to a permanent group with the same _group ID_.

Routers must not forward any multicast packets beyond of the scope indicated by the _scop_ field in the destination multicast address.

Nodes must not originate a packet to a multicast address whose scop field contains the reserved value `0` ; if such a packet is received, it must be silently dropped.  Nodes should not originate a packet to a multicast address whose _scop_ field contains the reserved value `F` ; if such a packet is sent or received, it must be treated the same as packets destined to a global (_scop_ `E`) multicast address.



##### IPv6 Addressing Architecture - [2.7.1. Pre-Defined Multicast Addresses](https://www.rfc-editor.org/rfc/rfc4291.html#section-2.7.1)

The following well-known multicast addresses are pre-defined.  The group IDs defined in this section are defined for explicit scope values.

Use of these group IDs for any other scope values, with the T flag equal to 0, is not allowed.

|||
| :--: | :--: |
|Reserved Multicast Addresses : |FF00:0:0:0:0:0:0:0|
||FF01:0:0:0:0:0:0:0|
||FF02:0:0:0:0:0:0:0|
||FF03:0:0:0:0:0:0:0|
||FF04:0:0:0:0:0:0:0|
||FF05:0:0:0:0:0:0:0|
||FF06:0:0:0:0:0:0:0|
||FF07:0:0:0:0:0:0:0|
||FF08:0:0:0:0:0:0:0|
||FF09:0:0:0:0:0:0:0|
||FF0A:0:0:0:0:0:0:0|
||FF0B:0:0:0:0:0:0:0|
||FF0C:0:0:0:0:0:0:0|
||FF0D:0:0:0:0:0:0:0|
||FF0E:0:0:0:0:0:0:0|
||FF0F:0:0:0:0:0:0:0|

The above multicast addresses are reserved and shall never be assigned to any multicast group.

|||
| :--: | :--: |
|All Nodes Addresses : |FF01:0:0:0:0:0:0:1|
||FF02:0:0:0:0:0:0:1|

The above multicast addresses identify the group of all IPv6 nodes, within scope **1** (interface-local) or **2** (link-local).

|||
| :--: | :--: |
|All Routers Addresses : |FF01:0:0:0:0:0:0:2|
||FF02:0:0:0:0:0:0:2|
||FF05:0:0:0:0:0:0:2|

The above multicast addresses identify the group of all IPv6 routers, within scope **1** (interface-local), **2** (link-local), or **5** (site-local).

|||
| :--: | :--: |
|Solicited-Node Address :  |FF02:0:0:0:0:1:FF**XX:XXXX**|

_Solicited-Node multicast address_ are computed as a function of a node's unicast and anycast addresses.  A Solicited-Node multicast    address is formed by taking the low-order 24 bits of an address (unicast or anycast) and appending those bits to the prefix    "FF02:0:0:0:0:1:FF00::/104" resulting in a multicast address in the range range "FF02:0:0:0:0:1:FF**00:0000**" to "FF02:0:0:0:0:1:FF**FF:FFFF**".

For example, the _Solicited-Node multicast address_ corresponding to the IPv6 address `4037::01:800:200E:8C6C` is `FF02::1:FF0E:8C6C`. IPv6 addresses that differ only in the high-order bits (e.g., due to multiple high-order prefixes associated with different aggregations) will map to the same Solicited-Node address, thereby reducing the number of multicast addresses a node must join.

A node is required to compute and join (on the appropriate interface) the associated Solicited-Node multicast addresses for all unicast and anycast addresses that have been configured for the node's interfaces (manually or automatically).

----

Example, I think 😉

My bloc client : ``FFFF:FFFF:FFFF:FF15::/64``

|ISP|Addresses&nbsp;that&nbsp;i&nbsp;administer|Prefix&nbsp;length|My Desc|
| -- | -- | -- | -- |
|FFFF:FFFF:FFFF:FF**15**|**0000:0000:0000:0000**|`/64`|My Multicast client block  that can access anything|
||FF**15:0000:0000:0000**|`/80`|In the IPv6::/64 block, lots of addresses "nodes or routers, NTP etc." |
||FFFF:FFFF:**1500:0000**|`/104`|A one multicast block that can access all IPv6::/112; IPv6::/124 blocks with lots of "node or router, NTP etc. addresses.|

🛠 [GestióIP : IPv4/IPv6 subnet calculator](http://www.gestioip.net/cgi-bin/subnet_calculator.cgi)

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