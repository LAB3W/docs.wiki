## RADvD (Router Advertisement Daemon)

RADvD (Router Advertisement Daemon) is an open-source daemon that broadcasts IPv6 router advertisements on a local network to enable stateless address autoconfiguration (SLAAC) for machines.
It operates primarily on Linux (and partially on BSD) using the Neighbor Discovery Protocol (NDP, RFC 2461 / RFC 4861).

### [GATE.🇫🇷.◕‿◕.ST](https://github.com/LAB3W/docs/wiki/GATE.%F0%9F%87%AB%F0%9F%87%B7.%E2%97%95%E2%80%BF%E2%97%95.ST) - My File `/etc/radvd.conf`

```bash
# /etc/radvd.conf

# RadvD is used to send ICMPv6 packets for neighbor discovery, 
# facilitating the association between routers (via Router Advertisements, or RAs) and nodes (via Router Solicitations, or RS).

interface srvbr0 {
        # L'option IgnoreIfMissing on; (dont la valeur par défaut est on dans les versions récentes de radvd, après avoir été off historiquement) 
        # indique à radvd de ne pas planter ou refuser de démarrer si l'interface réseau spécifiée n'existe pas encore au moment du lancement du service.

        # IgnoreIfMissing off; : Si une seule des interfaces déclarées dans /etc/radvd.conf est absente au démarrage, 
        # radvd affiche une erreur fatale dans les logs et refuse complètement de démarrer.
        
        # IgnoreIfMissing on; : Si une interface dynamique (comme un tunnel WireGuard wg0, un lien PPPoE ppp0, un pont Docker, un VLAN 
        # ou une clé Wi-Fi USB) n'est pas encore créée lorsque radvd démarre au boot, 
        # le démon ignore simplement cette interface et continue de fonctionner pour les autres interfaces. 
        # Dès que l'interface manquante apparaît dans le système, radvd la détecte automatiquement (via Netlink) et commence à y diffuser ses annonces.
        IgnoreIfMissing on;

        # Active l'envoi périodique des annonces de routeur (RA)
        AdvSendAdvert on;

        # Indique aux clients de demander une adresse IP à un serveur DHCPv6
        AdvManagedFlag on;

        # Souvent activé en complément pour les autres options (DNS, NTP, etc.)
        AdvOtherConfigFlag on;

        # AdvSourceLLAddress on; radvd inclut l'adresse MAC de l'interface du routeur dans l'annonce (RA). 
        # Les clients peuvent donc contacter le routeur immédiatement sans faire de requête NDP (Neighbor Solicitation) préalable.
        AdvSourceLLAddress on; # d:on

        # AdvSourceLLAddress off; Vous forcez radvd à ne pas envoyer cette adresse MAC 
        # (utile uniquement sur les interfaces sans adresse MAC comme des tunnels, ou pour certains scénarios VRRP).
        # AdvSourceLLAddress off; # d:on

        # UnicastOnly off; Le routeur diffuse périodiquement ses annonces en multicast (vers l'adresse ff02::1, tous les nœuds du lien) 
        # et répond également en multicast aux requêtes Router Solicitation (RS) des clients qui viennent de se connecter. 
        # C'est le mode normal sur Ethernet et Wi-Fi.

        # UnicastOnly on; : Le routeur désactive complètement les annonces périodiques 
        # et ne répond qu'en unicast (directement à l'adresse du demandeur) lorsqu'un client lui envoie explicitement un message Router Solicitation (RS)
        # UnicastOnly off; # d:off

        # Désactive les annonces périodiques multicast (ff02::1).
        # Le routeur répond uniquement en unicast lorsqu'un client envoie un Router Solicitation (RS).
        UnicastOnly on;

        # Les réponses aux sollicitations (RS) d'un client qui vient de se connecter
        # sont envoyées en unicast uniquement à ce client (comportement par défaut)
        AdvRASolicitedUnicast on; # d:on

        # Optionnel : restreint les réponses unicast uniquement aux clients listés ci-dessous
        # (si ce bloc est omis, le routeur répondra à n'importe quel client qui le sollicite)
        clients
        {
                # %srvbr0%gatebr0
                fe80::21b:21ff:febc:c70e;
                # %srvbr0%vmbr0
                fe80::a8c4:abff:fea0:393b;
                # %srvbr0%vmbr1
                fe80::14f3:3eff:fe8c:f93;
        };

        # Intervalles d'envoi en secondes (min et max)
        # MinRtrAdvInterval 30; # d:30
        # MaxRtrAdvInterval 100; # d:100

        # Intervalles courts pour réagir rapidement en cas de changement de préfixe
        MinRtrAdvInterval 15;
        MaxRtrAdvInterval 60;

        # Indique à radvd de détecter automatiquement le préfixe /64 attribué à "netbr0"
        prefix ::/64
        {
                Base6Interface netbr0;

                AdvOnLink on;
                AdvAutonomous on;        
                AdvRouterAddr off;

                # Durées de vie réduites adaptées aux préfixes dynamiques
                AdvPreferredLifetime 1800; # 30 minutes
                AdvValidLifetime 3600;     # 1 heure

                # Envoie immédiatement une annonce avec durée de vie = 0 lors d'un changement
                DeprecatePrefix on; # d:off
        };

        # Annonce également un serveur DNS dynamique (:: prend l'IPv6 de vlan0)
        RDNSS ::
        {
                # AdvRDNSSLifetime <= 2*MaxRtrAdvInterval permettrait une suppression plus rapide des serveurs DNS obsolètes.
                # AdvRDNSSLifetime 180;
                AdvRDNSSLifetime 120;
        };

        # Intervalles d'envoi en secondes (min et max)
        MinRtrAdvInterval 30; # d:30
        MaxRtrAdvInterval 100; # d:100

        # Intervalles courts pour réagir rapidement en cas de changement de préfixe
        # MinRtrAdvInterval 15;
        # MaxRtrAdvInterval 60;

        # Préfixe IPv6 à distribuer aux clients
        prefix 2a01:cb1d:836:8700:1ab3:116::/80 {
                # Cette option active le bit Router Address (R-flag) prévu pour Mobile IPv6. 
                # Dans ce cas précis, le routeur envoie son adresse IPv6 complète au lieu d'un simple préfixe avec des zéros à la fin, 
                # afin que des nœuds mobiles puissent retrouver leur Home Agent.
                # AdvRouterAddr on; # d:off
                # Adresse IPv6 complète du routeur dans la ligne prefix (par exemple 2001:db8:1234:1::1/64) au lieu du préfixe générique.
                AdvRouterAddr off; # d:off

                # (Client Isolation / Réseaux publics)
                # Réseaux NBMA (Non-Broadcast Multiple Access) 
                # AdvOnLink off; # d:on
                # Le client ajoute automatiquement une route directe vers ce sous-réseau dans sa table de routage. 
                # S'il veut joindre une autre machine du même préfixe (par exemple 2001:db8:1234:1::50), 
                # il résout directement son adresse MAC via le protocole NDP (Neighbor Discovery Protocol) et lui parle en direct sur le réseau local.
                AdvOnLink on; # d:on

                # AdvAutonomous on; # Permet aux clients de générer leur IP (SLAAC)
                # Désactive SLAAC (sinon le client aura une IP SLAAC + une IP DHCPv6)
                AdvAutonomous off;

                # Les options AdvPreferredLifetime et AdvValidLifetime (définies en secondes dans le bloc prefix) gèrent le cycle de vie 
                # et l'expiration des adresses IPv6 générées par les clients via SLAAC. 
                # Ce mécanisme permet de changer de préfixe réseau sans couper brutalement les connexions actives.

                # Le cycle de vie d'une adresse IPv6.
                # Une adresse IPv6 passe par trois états successifs 
                # définis par ces deux compteurs (remis à zéro à chaque nouvelle annonce de routeur reçue) :

                # 1. État Préféré (Preferred) — de 0 à AdvPreferredLifetime :
                # • L'adresse est pleinement active et utilisée pour toutes les nouvelles connexions sortantes et entrantes.
                # • Valeur par défaut dans radvd : 14400 secondes (4 heures).

                # 2. État Déprécié (Deprecated) — entre AdvPreferredLifetime et AdvValidLifetime :
                # • Si le routeur cesse d'annoncer le préfixe (ou passe sa durée préférée à 0), l'adresse devient dépréciée.
                # • Ce qu'il se passe : Le client n'utilise plus cette adresse pour initier de nouvelles connexions, 
                #   mais il la conserve pour maintenir les sessions déjà ouvertes (téléchargements en cours, SSH, appels)
                #   jusqu'à ce qu'elles se terminent proprement.

                # 3. État Invalide (Invalid) — après AdvValidLifetime :
                # • L'adresse est définitivement supprimée de l'interface réseau du client et ne peut plus envoyer ni recevoir aucun paquet.
                # • Valeur par défaut dans radvd : 86400 secondes (24 heures).
        
                # (Règle impérative : AdvPreferredLifetime doit toujours être inférieur ou égal à AdvValidLifetime).

                # Durée pendant laquelle l'IP est utilisée pour les nouvelles connexions (ex: 1 heure)
                # AdvPreferredLifetime 0; # d:14400 (4h)
                AdvPreferredLifetime 3600; 

                # Durée totale avant suppression complète de l'IP (ex: 2 heures)
                # AdvValidLifetime 86400; # d:86400 (24 heures)
                AdvValidLifetime 7200;

                # Préfixe IPv6 fixe (entreprise ou FAI avec IP fixe) : 14400 et 86400
                # Préfixe IPv6 dynamique (FAI grand public qui change de préfixe au redémarrage de la box) 1800 et 3600;, voire 600 et 1800
                # Option DeprecatePrefix on; : Très utile avec les préfixes dynamiques

        };

        # Préfixe IPv6 à distribuer aux clients
        prefix 2a01:cb1d:836:8700:1ab3:126::/80 {

                # Cette option active le bit Router Address (R-flag) prévu pour Mobile IPv6. 
                # Dans ce cas précis, le routeur envoie son adresse IPv6 complète au lieu d'un simple préfixe avec des zéros à la fin, 
                # afin que des nœuds mobiles puissent retrouver leur Home Agent.
                AdvRouterAddr on;
                # Adresse IPv6 complète du routeur dans la ligne prefix (par exemple 2001:db8:1234:1::1/64) au lieu du préfixe générique.
                AdvRouterAddr off; d:off

                # (Client Isolation / Réseaux publics)
                # Réseaux NBMA (Non-Broadcast Multiple Access) 
                AdvOnLink off; # d:on
                # Le client ajoute automatiquement une route directe vers ce sous-réseau dans sa table de routage. 
                # S'il veut joindre une autre machine du même préfixe (par exemple 2001:db8:1234:1::50), 
                # il résout directement son adresse MAC via le protocole NDP (Neighbor Discovery Protocol) et lui parle en direct sur le réseau local.
                AdvOnLink on; # d:on

                # AdvAutonomous on; # Permet aux clients de générer leur IP (SLAAC)
                # Désactive SLAAC (sinon le client aura une IP SLAAC + une IP DHCPv6)
                AdvAutonomous off;
        };

        # Diffusion des serveurs DNS (RDNSS - optionnel mais recommandé)
        # RDNSS 2001:4860:4860::8888 2606:4700:4700::1111      
        RDNSS 2a01:cb1d:836:8700:1ab3::1 2607:5300:60:9389:15:1:a:1000 2607:5300:60:9389:15:2:a:1000 
        {        
                # AdvRDNSSLifetime <= 2*MaxRtrAdvInterval permettrait une suppression plus rapide des serveurs DNS obsolètes.
                # AdvRDNSSLifetime 300;
                AdvRDNSSLifetime 200;
     
        };
};
```

```bash
⛔🔜 root@gate:~ # systemctl status radvd
● radvd.service - Router advertisement daemon for IPv6
     Loaded: loaded (/lib/systemd/system/radvd.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-12-12 06:38:11 CET; 2min 59s ago
       Docs: man:radvd(8)
    Process: 2025485 ExecStartPre=/usr/sbin/radvd --logmethod stderr_clean --configtest (code=exited, status=0/SUCCESS)
    Process: 2025487 ExecStart=/usr/sbin/radvd --logmethod stderr_clean (code=exited, status=0/SUCCESS)
   Main PID: 2025488 (radvd)
      Tasks: 2 (limit: 4591)
     Memory: 488.0K
        CPU: 44ms
     CGroup: /system.slice/radvd.service
             ├─2025488 /usr/sbin/radvd --logmethod stderr_clean
             └─2025489 /usr/sbin/radvd --logmethod stderr_clean

déc. 12 06:38:11 gate systemd[1]: Starting radvd.service - Router advertisement daemon for IPv6...
déc. 12 06:38:11 gate radvd[2025485]: config file, /etc/radvd.conf, syntax ok
déc. 12 06:38:11 gate radvd[2025487]: version 2.19 started
déc. 12 06:38:11 gate systemd[1]: Started radvd.service - Router advertisement daemon for IPv6.
```
----

### Configuration of "`sysctl net.ipv6.conf.*.*`" variables :

```
# /etc/sysctl.conf
net.ipv6.conf.netbr0.forwarding = 1
net.ipv6.conf.netbr0.autoconf = 0
net.ipv6.conf.netbr0.accept_redirects = 1
net.ipv6.conf.netbr0.accept_dad = 0
net.ipv6.conf.netbr0.accept_ra = 2
net.ipv6.conf.netbr0.proxy_ndp = 0
net.ipv6.conf.netbr0.accept_source_route = 0

net.ipv6.conf.srvbr0.forwarding = 1
net.ipv6.conf.srvbr0.autoconf = 0
net.ipv6.conf.srvbr0.accept_redirects = 1
net.ipv6.conf.srvbr0.accept_dad = 0
net.ipv6.conf.srvbr0.accept_ra = 2
net.ipv6.conf.srvbr0.proxy_ndp = 1
net.ipv6.conf.srvbr0.accept_source_route = 0
```

Configure "`accept_ra` on `2`" if you want forwarding between network interfaces with Router Association - Make the interfaces visible to the downstream RADvD (Router Advertisement Daemon) router. Example above the interface "`net0`" is connected and visible to the router automatically but not "`vlan0`" by default (`0` or `1`) 

Configure "`proxy_ndp` on `1`" if you want to send packets from a network interface to NDP such as ICMPv6 packets of `133` (Router Solicitation), `134` (Router Advertisement), `135` (Neighbor Solicitation), `136` (Neighbor Advertisement), `137` (Redirect Message) etc.

> [!NOTE]
> Redirect (R): `137`
> Could be used by routers to send hosts a better first hop router for a destination (from a link-local address to the source address of the packet that triggered the redirect).

IANA : [Internet Control Message Protocol version 6 (ICMPv6) Parameters](https://www.iana.org/assignments/icmpv6-parameters/icmpv6-parameters.xhtml) _Last Updated : 2024-12-20_  - [Crypto-Types](https://www.iana.org/assignments/icmpv6-parameters/icmpv6-parameters.xhtml#icmpv6-crypto-types) Reference : [[RFC8928](https://www.rfc-editor.org/rfc/rfc8928.html)].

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