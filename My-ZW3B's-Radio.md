Le streaming c'est bien pour tester si la connexion est stable - çà envoi "peu" de paquets et en continu.

J'ai donc mis en place un web Service chez moi avec une configuration DNS qui se tient (Certificats TLS/SSL).

Un serveur "[Icecast2](https://icecast.org/)" pour récupérer des flux streaming et les diffuser sur Internet (par le(s) protocole HTTP(s)) - et - en utilisant le langage.liq "[LiquidSoap](https://www.liquidsoap.info/)" pour la gestion des flux audio et video.

> _Icecast Server_ est un logiciel libre (sous licence GPL) de type serveur de diffusion de flux (streaming), audio et vidéo.

> _Liquidsoap_ est un outil puissant permettant de créer des générateurs de flux audio et vidéo complexes, généralement destinés aux radios internet et aux webtv.

- My ZW3B's LAB3W : The Web Radio (at home) : [https://📻.🇫🇷.◕‿◕.st](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/) (en France chez moi).

Le son du bureau est ici 😉

Écouter la musique (VLC, Winamp..)

- [https://📻.🇫🇷.◕‿◕.st/listen](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/listen)
- [https://📻.🇫🇷.◕‿◕.st/reggae](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/reggae)

Soundtracks Electro, Deep House, Groove, SoulFull, Funky, Reggae

---

J'ai fais une playlist : [https://zw3b.tv/pub/📻.◕‿◕.st.pls](https://zw3b.tv/pub/%F0%9F%93%BB.%E2%97%95%E2%80%BF%E2%97%95.st.pls) de mes web radios..

![Capture d'écran 2026-04-18 225329 radio.◕‿◕.st - Winamp](https://zw3b.tv/pub/screens/Capture%20d'%c3%a9cran%202026-04-18%20225329%20radio.%e2%97%95%e2%80%bf%e2%97%95.st%20-%20Winamp.png)

À lancer avec votre player audio préféré [VLC](https://www.videolan.org), [Winamp](https://www.winamp.com) ou votre naviguateur Web..

---

### Configuration DNS avec IDNA pour les futurs services

IDNA (Internationalized Domain Names in Applications) : [https://en.wikipedia.org/wiki/Internationalized_domain_name](https://en.wikipedia.org/wiki/Internationalized_domain_name)

Je vous colle le code à coller dans le formulaire Punycoder : https://www.punycoder.com/ en changeant "◕‿◕.st" par votre nom de domaine pour faire vos alias DNS (et installer les services qui vont bien) et pouvoir faire vos Certificats SSL/TLS :

Changes ton drapeau si tu n'es pas français ou met le dans l'URL pour essayer.

Full Emoji List and more : https://unicode.org/emoji/charts/full-emoji-list.html

```
# SSL Certificat 1
fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
🇫🇷.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
*.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
*.🇫🇷.◕‿◕.st ; (alias AAAA ; A for identificate IPs)

# SSL Certificat 2
radio.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
📻.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
radio.🇫🇷.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
📻.🇫🇷.◕‿◕.st ; (alias / reverse PTR IP6.ARPA for identificate Container/Docker)

# SSL Certificat 3
tv.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
📺.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
tv.🇫🇷.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
📺.🇫🇷.◕‿◕.st ; (alias / reverse PTR IP6.ARPA for identificate Container/Docker)

# SSL Certificat 4
clap.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
🎬.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
clap.🇫🇷.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
🎬.🇫🇷.◕‿◕.st ; (alias AAAA ; A / reverse PTR IP6.ARPA for identificate Container/Docker)

# SSL Certificat 5 or SSL Certificat 1
media.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
media.🇫🇷.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
💿.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
💿.🇫🇷.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
📀.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
📀.🇫🇷.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
💽.fr.◕‿◕.st ; (alias AAAA ; A for identificate IPs)
💽.🇫🇷.◕‿◕.st ; (alias AAAA ; A / reverse PTR IP6.ARPA for identificate Container/Docker)
```

### Installation et configuration des services pour la Web Radio

Installer et configurer "icecast2" et "liquidsoap"

 * Liquidsoap / [Docs](https://www.liquidsoap.info/doc-dev/)

Pour pouvoir utiliser "`jingle = single("say: My Radio !")`" dans un script "`.liq`"

- Installer la librairie Text-to-Speech pico2wave "`libttspico-utils`".

😉

---

Infos : 

![Screenshot 2026-04-19 at 03-17-03 Certificat pour radio.fr.◕‿◕.st](https://zw3b.tv/pub/screens/Screenshot%202026-04-19%20at%2003-17-03%20Certificat%20pour%20radio.fr.%e2%97%95%e2%80%bf%e2%97%95.st.png)

![Capture d'écran 2026-04-19 032732 radio.fr.◕‿◕.st](https://zw3b.tv/pub/screens/Capture%20d'%c3%a9cran%202026-04-19%20032732%20radio.fr.%e2%97%95%e2%80%bf%e2%97%95.st.png)