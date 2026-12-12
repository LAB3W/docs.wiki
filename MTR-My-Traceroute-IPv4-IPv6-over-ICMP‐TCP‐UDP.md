Depending on the communication protocol, paths may vary across the globe ; "tracing the path over the HTTPS protocol" makes it possible to identify a potential attacker or man-in-the-middle spying on web requests and responses, in addition to verifying service availability on the specific port and at the IPv4 and/or IPv6 layer.
> 🇫🇷 Pour informations selon le protocole de communication les chemins peuvent différencier à travers le monde ; "Tracer le chemin sur le protocole HTTPS" permet d'identifier un possible attaquant ou homme du milieu qui espionnerait les requêtes et rendus Web ; en plus de vérifier la disponibilité du service sur le port en question et la couche IPv4 et/ou IPv6.

Discussion on LaFibre.info > MTR - My Traceroute IPv4, IPv6 over ICMP - TCP/UDP : https://lafibre.info/tcpip/mtr-my-traceroute-ipv4-ipv6-over-icmp-tcpudp

---

## MTR :-: INFOS :-: SRV.🇨🇦.◕‿◕.ST (On OVH)

My Traceroute (over ICMP)  : 
* https://srv.🇨🇦.◕‿◕.st/infos/my-traceroute/mtr-traceroute.html

My Traceroute (over TCP) on port 443 (HTTPS)
* https://srv.🇨🇦.◕‿◕.st/infos/my-traceroute/mtr-tcp_443.html

## MTR :-: INFOS :-: SRV.🇫🇷.◕‿◕.ST (On Orange_FR)

My Traceroute (over ICMP) 
* https://srv.🇫🇷.◕‿◕.st/infos/my-traceroute/mtr-traceroute.html

My Traceroute (over TCP) on port 443 (HTTPS)
* https://srv.🇫🇷.◕‿◕.st/infos/my-traceroute/mtr-tcp_443.html

---

The HTML pages for MTR results are updated every 5 minutes : 
- https://srv.🇨🇦.◕‿◕.st/infos/my-traceroute/
- https://srv.🇫🇷.◕‿◕.st/infos/my-traceroute/

[<img width="50%" height="50%" alt="Screenshot 2026-08-13 at 13-21-05 MTR SRV-CA TO GATE-FR over TCP 443" src="https://github.com/user-attachments/assets/52e7cf6c-6d23-4b2e-b057-48500468af42" />](https://srv.xn--e77hd.xn--hwgz2tba.st/infos/my-traceroute/Screenshot%202026-08-14%20at%2012-52-27%20MTR%20SRV-CA%20TO%20GATE-FR%20over%20TCP%20443.png)

[<img width="50%" height="50%" alt="Screenshot 2026-08-13 at 16-57-19 MTR SRV-CA TO HST-FR over TCP 443" src="https://github.com/user-attachments/assets/6aa655b8-ce10-476d-bdc9-f90f309e7fe6" />](https://srv.xn--e77hd.xn--hwgz2tba.st/infos/my-traceroute/Screenshot%202026-08-14%20at%2012-53-24%20MTR%20SRV-CA%20TO%20HST-FR%20over%20TCP%20443.png)

```
@LAB3W/O.Romain.Jaillet-ramey : +33 61621****
Freelance | Consultant LAMP (W3C.Master : Analyste.SSI/Dev.OpS)
ZW3B’s LAB3W : The Web’s Laboratory ; Engineering of the Internet.
```

---

Additionally, if you wish, you can "copy/paste" the HTML/CSS (and JavaScript) source code from this page ("[mtr-tcp_443.html](https://srv.xn--e77hd.xn--hwgz2tba.st/infos/my-traceroute/mtr-tcp_443.html)") and this one ("[mtr-traceroute.html](https://srv.xn--e77hd.xn--hwgz2tba.st/infos/my-traceroute/traceroute.html)"), then modify the "urls[]" JavaScript values ​​with your own JSON responses and server names. I’ve put everything into a single HTML file—creating something like a dynamic HTML page to practice "fetch requests and responses"—so I can use it without PHP and keep the data up-to-date :D
> 🇫🇷 Sinon vous pouvez si vous le souhaitez "copier/coller" le code source HTML/CSS (et JAVASCRIPT) de cette page "[mtr-tcp_443.html](https://srv.xn--e77hd.xn--hwgz2tba.st/infos/my-traceroute/mtr-tcp_443.html)" ainsi que de celle-ci "[mtr-traceroute.html](https://srv.xn--e77hd.xn--hwgz2tba.st/infos/my-traceroute/mtr-traceroute.html)" et modifier les valeurs javascript "urls []" avec vos retours "JSON" et nom de serveurs. J'ai TOUT mis (dans un seul fichier HTML pour avoir comme une page HTML dynamique ; apprendre les "requests et réponses fetch") que je puisse utiliser sans PHP ; pour avoir des données "à jour"  ;D

It’s a great starting point for displaying service availability results via MTR with HTML rendering. Hope this proves useful to you 8)
> 🇫🇷 C'est un bon départ pour les retours des disponibilté des services via MTR avec rendu HTML. Ci-cela peut vous servir  8)

This is the default command that returns the "MTR" result :
> 🇫🇷 Ceci est la commande par default qui retourne le résultat "MTR" : 

```bash
# mtr dns.google -6 -c 3 -brwz -T -P 443 --json > /var/www/html/infos/my-traceroute/mtr-json-result_srv.fr_TO_dns.google_tcp_443_ipv6.json
```

```javascript
const urls = [
	{
    servers: "srv-fr",
    description: "MTR from this server",
    mtrs: [
      {
    	  id: 1,
    	  name: "srv-ca (Canada, Montreal)",
    	  url:
    	      {
    	    	  ipv4: "https://srv.fr.domain.tld/infos/my-traceroute/mtr-json-result_srv.fr_TO_srv.ca_tcp_443_ipv4.json",
    	    	  ipv6: "https://srv.fr.domain.tld/infos/my-traceroute/mtr-json-result_srv.fr_TO_srv.ca_tcp_443_ipv6.json",
    	      },
      },
      {
          id: 2,
           name: "dns.google (Mountain View)",
           url:
              {
             	  ipv4: "https://srv.fr.domain.tld/infos/my-traceroute/mtr-json-result_srv.fr_TO_dns.google_tcp_443_ipv4.json",
              	  ipv6: "https://srv.fr.domain.tld/infos/my-traceroute/mtr-json-result_srv.fr_TO_dns.google_tcp_443_ipv6.json",
              },
	    },
        {
       	  id: 3,
       	  name: "lafibre.info (France, Paris)",
       	  url:
       	      {
       	    	  ipv4: "https://srv.fr.domain.tld/infos/my-traceroute/mtr-json-result_srv.fr_TO_lafibre.info_tcp_443_ipv4.json",
       	    	  ipv6: "https://srv.fr.domain.tld/infos/my-traceroute/mtr-json-result_srv.fr_TO_lafibre.info_tcp_443_ipv6.json",
       	      },
          }
    	]
	},
	{
	servers: "srv-ca",
    description: "MTR from this server",
    mtrs: [
        {
      	  id: 1,
      	  name: "gate-fr (France, Valdeblore)",
      	  url:
      	      {
      	    	  ipv4: "https://srv.ca.domain.tld/infos/my-traceroute/mtr-json-result_srv.ca_TO_gate.fr_tcp_443_ipv4.json",
      	    	  ipv6: "https://srv.ca.domain.tld/infos/my-traceroute/mtr-json-result_srv.ca_TO_gate.fr_tcp_443_ipv6.json",
      	      },
        },
        {
              id: 2,
               name: "dns.google (Mountain View)",
               url:
                  {
                 	  ipv4: "https://srv.ca.domain.tld/infos/my-traceroute/mtr-json-result_srv.ca_TO_dns.google_tcp_443_ipv4.json",
                  	  ipv6: "https://srv.ca.domain.tld/infos/my-traceroute/mtr-json-result_srv.ca_TO_dns.google_tcp_443_ipv6.json",
                  },
    	    },
            {
           	  id: 3,
           	  name: "lafibre.info (France, Paris)",
           	  url:
           	      {
           	    	  ipv4: "https://srv.ca.domain.tld/infos/my-traceroute/mtr-json-result_srv.ca_TO_lafibre.info_tcp_443_ipv4.json",
           	    	  ipv6: "https://srv.ca.domain.tld/infos/my-traceroute/mtr-json-result_srv.ca_TO_lafibre.info_tcp_443_ipv6.json",
           	      },
             }
      	]
	}
];
```

I use the Linux command "`jq`" to add information to the JSON file — the script is as follows :
> 🇫🇷 J'utilise la commande Linux "`jq`" pour ajouter des informations au fichier JSON - le script est le suivant :

```bash
# cat /root/mtr-command.sh
# ---------------------------------------------------------------------------------------------
#!/bin/bash

# Owner : ZW3B’s LAB3W : The Web’s Laboratory ; Engineering of the Internet
# Author : O.Romain.Jaillet-ramey (orj AT lab3w.fr)

# Date Created : 2026-01-05
# Date Modified : 2026-08-12

# Description : "mtr" script with JSON output and added output variables – My ICMP traceroute.
# More : Render HTML output (copy/paste) and change the "urls" variables "/var/www/html/infos/my-traceroute/mtr-traceroute.html".
# You could share "your" HTML page, hosted on your servers, with the relevant IT support teams.

# man 8 mtr
# man 0 jq

# MTR : My Traceroute

# Other example : mtr -o 'J M X LSR NA B W V' -wzbc 50 addr_IP

#    ┌───┬─────────────────────┐
#    │ L │ Loss ratio          │
#    ├───┼─────────────────────┤
#    │ D │ Dropped packets     │
#    ├───┼─────────────────────┤
#    │ R │ Received packets    │
#    ├───┼─────────────────────┤
#    │ S │ Sent Packets        │
#    ├───┼─────────────────────┤
#    │ N │ Newest RTT(ms)      │
#    ├───┼─────────────────────┤
#    │ B │ Min/Best RTT(ms)    │
#    ├───┼─────────────────────┤
#    │ A │ Average RTT(ms)     │
#    ├───┼─────────────────────┤
#    │ W │ Max/Worst RTT(ms)   │
#    ├───┼─────────────────────┤
#    │ V │ Standard Deviation  │
#    ├───┼─────────────────────┤
#    │ G │ Geometric Mean      │
#    ├───┼─────────────────────┤
#    │ J │ Current Jitter      │
#    ├───┼─────────────────────┤
#    │ M │ Jitter Mean/Avg.    │
#    ├───┼─────────────────────┤
#    │ X │ Worst Jitter        │
#    ├───┼─────────────────────┤
#    │ I │ Interarrival Jitter │
#    └───┴─────────────────────┘ 

# Example: -o "LSD NBAW  X"

# ----

HST="srv.fr.domain.tld"

TITLE="MTR";

DATE=$(TZ="Europe/Paris" date +"%Y-%m-%d %H:%M:%S GMT%z")

# --------------------
# MTR --count 3 ~= 10 seconds

DESC="My Traceroute (over ICMP)"

mtr dns.google -4 -c 3 -brwz --json | jq --arg date "$DATE" --arg title "$TITLE" --arg desc "$DESC" --arg server "$HST" '.report.infos |= . + { "server": $server, "title": $title, "desc", $desc, "date": $date, "file": "mtr-json-result_srv-fr_TO_srv-ca_ipv4.json" }' > /var/www/html/infos/my-traceroute/mtr-json-result_srv-fr_TO_dns.google_ipv4.json

mtr dns.google -6 -c 3 -brwz --json | jq --arg date "$DATE" --arg title "$TITLE" --arg desc "$DESC" --arg server "$HST" '.report.infos |= . + { "server": $server, "title": $title, "desc", $desc, "date": $date, "file": "mtr-json-result_srv-fr_TO_srv-ca_ipv4.json" }' > /var/www/html/infos/my-traceroute/mtr-json-result_srv-fr_TO_dns.google_ipv6.json

DESC="My Traceroute (over TCP) on port 443 (HTTPS)"

mtr dns.google -4 -c 3 -brwz -T -P 443 --json | jq --arg date "$DATE" --arg title "$TITLE" --arg desc "$DESC" --arg server "$HST" '.report.infos |= . + { "server": $server, "title": $title, "desc", $desc, "date": $date, "file": "mtr-json-result_srv-fr_TO_srv-ca_ipv4.json" }' > /var/www/html/infos/my-traceroute/mtr-json-result_srv-fr_TO_dns.google_tcp_443_ipv4.json

mtr dns.google -6 -c 3 -brwz -T -P 443 --json | jq --arg date "$DATE" --arg title "$TITLE" --arg desc "$DESC" --arg server "$HST" '.report.infos |= . + { "server": $server, "title": $title, "desc", $desc, "date": $date, "file": "mtr-json-result_srv-fr_TO_srv-ca_ipv4.json" }' > /var/www/html/infos/my-traceroute/mtr-json-result_srv-fr_TO_dns.google_tcp_443_ipv6.json
```

Personally, I created two files—one for each type of traceroute—which I run every 5 minutes :
> 🇫🇷 Personnelement j'ai fait 2 fichiers ; pour les 2 types de traceroutes.

Which I launch every 5 minutes :
> 🇫🇷 Que je lance toutes les 5 minutes :

```bash
#|   hour (0-23)
#|   |     day of the month (1-31)
#|   |     |    month of the year (1-12)
#|   |     |    |   day of the week (0-6 with 0=Sun)
#|   |     |    |   |   commands
#|   |     |    |   |   |
#---------------------------------------------------------------------------------------------------

# --------------------
# A Traceroute

# MTR over ICMP
*/5 * * * * sh /root/mtr-command-one.sh 2>/dev/null 2>&1

# MTR over TCP 443
*/5 * * * * sleep $(shuf -i 60-60 -n1) ; sh /root/mtr-command-tcp-443-one.sh 2>/dev/null 2>&1
```

---

There are 2 or 3 variables to modify or delete; hope this helps ;-)
> 🇫🇷 Il y a 2,3 variables à modifier ou supprimer ; si çà peut vous servir ;-)

```javascript
var host="locahost";
if(
// SRV-CA
window.location.hostname == "srv.xn--e77hd.xn--hwgz2tba.st"
|| window.location.hostname == "srv.ca.xn--hwgz2tba.st"
|| window.location.hostname == "srv.ca.xn--hwgz2tba.st"
|| window.location.hostname == "158.69.126.137"
|| window.location.hostname == "2607:5300:60:9389::1"
) {
	var host="srv-ca";
	
		
}

if(
// SRV-FR
window.location.hostname == "srv.xn--j77hya.xn--hwgz2tba.st"
|| window.location.hostname == "srv.fr.xn--hwgz2tba.st"
//|| window.location.hostname == "109.210.49.186"
|| window.location.hostname == "2a01:cb1d:6aa:b400:1ab3::1"
) {
	var host="srv-fr";
	
	
}
	
console.log(host);
```
---

To run an MTR (My Traceroute) test using TCP port 443 on Windows, you cannot use native tracert or standard WinMTR because they only support ICMP. Instead, use WSL (Windows Subsystem for Linux), a third-party tool like tracetcp, or run the command via Docker
> 🇫🇷 Pour effectuer un test MTR (My Traceroute) via le port TCP 443 sous Windows, vous ne pouvez pas utiliser la commande native `tracert` ni l'outil standard WinMTR, car ils ne prennent en charge que l'ICMP. Utilisez plutôt WSL (Windows Subsystem for Linux), un outil tiers tel que tracetcp, ou exécutez la commande via Docker.

Running TCP MTR on Windows
> 🇫🇷 Exécution de TCP MTR sous Windows

Method 1: Using WSL (Recommended)
> 🇫🇷 Méthode 1 : Utilisation de WSL (recommandé)

- Install WSL on your Windows machine.
> - 🇫🇷 Installez WSL sur votre machine Windows.
- Open your Linux distribution terminal inside Windows.
> - 🇫🇷 Ouvrez le terminal de votre distribution Linux sous Windows.
- Install MTR: `sudo apt-get install mtr`
> - 🇫🇷 Installer MTR : `sudo apt-get install mtr`
- Run the TCP MTR command for port 443 :
> - 🇫🇷 Exécutez la commande TCP MTR pour le port 443 :

```bash
sudo mtr -T -P 443 <target-ip-or-domain>
```

Method 2: Using Tracetcp (Native Windows Alternative)
> 🇫🇷 Méthode 2 : Utilisation de Tracetcp (alternative native sous Windows)

- Download tracetcp for Windows.
> - 🇫🇷 Téléchargez tracetcp pour Windows.
- Open Command Prompt as Administrator.
> - 🇫🇷 Ouvrez l'invite de commande en tant qu'administrateur.
- Run the command specifying port 443 :
> - 🇫🇷 Exécutez la commande en spécifiant le port 443 :

```cmd
tracetcp <target-ip-or-domain>:443
```

Alternative: Testing Port 443 Connectivity
> 🇫🇷 Alternative : Test de la connectivité sur le port 443

If you only need to verify if TCP port 443 is reachable hop-by-hop or at the destination without full MTR stats, you can use PowerShell's `Test-NetConnection` : 
> 🇫🇷 Si vous avez uniquement besoin de vérifier si le port TCP 443 est accessible saut par saut ou à la destination, sans obtenir les statistiques MTR complètes, vous pouvez utiliser la commande PowerShell `Test-NetConnection` :

```powershell
Test-NetConnection -ComputerName <target-domain> -Port 443
```

-------------------------------

Windows Subsystem for Linux (WSL) is a Microsoft feature that allows you to run a Linux environment directly on Windows.
> 🇫🇷 Le Windows Subsystem for Linux (WSL) (ou Sous-système Windows pour Linux) une fonctionnalité de Microsoft qui permet d'exécuter un environnement Linux directement sur Windows.

The modern version (WSL 2) uses a genuine, official Linux kernel optimized by Microsoft, which runs invisibly in the background using ultra-lightweight virtualization technology.
> 🇫🇷 La version moderne (WSL 2) utilise un véritable noyau Linux officiel optimisé par Microsoft, qui s'exécute de manière invisible en arrière-plan grâce à une technologie de virtualisation ultra-légère.

To install the Windows Subsystem for Linux (WSL), you must use Command Prompt or PowerShell in administrator mode. The process is quick and easy.
> 🇫🇷 Pour installer le Windows Subsystem for Linux (WSL), vous devez utiliser l'Invite de commandes ou PowerShell en mode administrateur. La procédure est simple et rapide.


WSL installation steps
> 🇫🇷 Étapes d'installation de WSL

- Open the terminal: Right-click the Start menu and select Terminal (Admin) or Command Prompt (Admin).
> - 🇫🇷 Ouvrir le terminal : Faites un clic droit sur le menu Démarrer et sélectionnez Terminal (administrateur) ou Invite de commandes (admin).
- Run the command: Type the following command and press Enter:
> - 🇫🇷 Exécuter la commande : Tapez la commande suivante et appuyez sur Entrée :

```cmd
wsl --install
```
- Restart the machine: Once the process is complete, restart your computer to apply the changes.
> - 🇫🇷 Redémarrer la machine : Une fois le processus terminé, redémarrez votre ordinateur pour appliquer les changements.
- Create your login credentials: Upon restarting, an Ubuntu window will open automatically. Enter the username and password of your choice for your Linux session.
> - 🇫🇷 Créer vos identifiants : Au redémarrage, une fenêtre Ubuntu s'ouvrira automatiquement. Saisissez le nom d'utilisateur et le mot de passe de votre choix pour votre session Linux.

Useful commands if needed
> 🇫🇷 Commandes utiles si besoin

Change distribution: Ubuntu is installed by default. To see other options (Debian, Kali, etc.):
> 🇫🇷 Changer de distribution : Par défaut, Ubuntu est installé. Pour voir les autres choix (Debian, Kali, etc.) :
	
```cmd
wsl --list --online
```

Install another version: To install a specific distribution (e.g., Debian):
> 🇫🇷 Installer une autre version : Pour installer une distribution spécifique (par exemple Debian) :
```cmd
wsl --install -d Debian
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