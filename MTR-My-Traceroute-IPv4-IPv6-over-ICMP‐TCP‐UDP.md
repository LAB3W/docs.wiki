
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

Depending on the communication protocol, paths may vary across the globe ; "tracing the path over the HTTPS protocol" makes it possible to identify a potential attacker or man-in-the-middle spying on web requests and responses, in addition to verifying service availability on the specific port and at the IPv4 and/or IPv6 layer.
> 🇫🇷 Pour informations selon le protocole de communication les chemins peuvent différencier à travers le monde ; "Tracer le chemin sur le protocole HTTPS" permet d'identifier un possible attaquant ou homme du milieu qui espionnerait les requêtes et rendus Web ; en plus de vérifier la disponibilité du service sur le port en question et la couche IPv4 et/ou IPv6.

Discussion on LaFibre.info > MTR - My Traceroute IPv4, IPv6 over ICMP - TCP/UDP : https://lafibre.info/tcpip/mtr-my-traceroute-ipv4-ipv6-over-icmp-tcpudp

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